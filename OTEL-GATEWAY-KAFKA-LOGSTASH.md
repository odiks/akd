# Journaux Windows avec OpenTelemetry Collector Contrib : agent → gateway → Kafka / Logstash

*Lab elk-lab. Test du 2026-12-01 (architectures A et B), mis à jour le 2026-12-07 : config agent `configotel-win-modif.yml`,
gateway en mode relais, transformation `snr` sur les gateways, chemin B brut.*

| | Architecture | Data stream actuel |
|---|---|---|
| **A** | agent Contrib → gateway Contrib → **Kafka** ← Logstash → Elasticsearch | `logs-windowseventlogreceiver_gw_kafka.otel-default` |
| **B** | agent Contrib → gateway Contrib → **Logstash** (HTTP) → Elasticsearch | `logs-windows.gw_http_raw-default` (enveloppes OTLP brutes, Ruby désactivé) |

**Conclusion : A est l'architecture à retenir.** B fonctionne, mais seulement avec des réglages fragiles. Avec les réglages par défaut, B a fait planter Logstash (manque de mémoire) et perdu environ 18 000 événements. En HTTP, Logstash reçoit des lots OTLP qu'il doit découper lui-même ; par Kafka (encodage `raw`), il reçoit un document par événement.

**État au 2026-12-07 :**
- **agent** (win11-elk) : votre config [windows/configotel-win-modif.yml](../windows/configotel-win-modif.yml) — 33 récepteurs filtrés par XPath, `filter/security`, identité et classification en ressource, envoi aux deux gateways ;
- **gateways** : mode **relais** (`GW_MODE=passthrough`) : `transform/snr` puis `transform/passthrough` ; l'événement est transmis tel que l'agent le produit ;
- **Logstash** : A lit Kafka tel quel ; B reçoit les enveloppes OTLP sans les découper (partie Ruby en commentaire).

Cette doc est générée : modifier `docs/OTEL-GATEWAY-KAFKA-LOGSTASH.src.md`, puis `python3 docs/render-otel-gateway-doc.py`. Les configurations de la section « Configurations complètes » sont recopiées depuis les fichiers en place.

---

## Sommaire

1. [Objectif et principes](#1-objectif-et-principes)
2. [Architecture](#2-architecture)
3. [Modèle de données OTel et modes de la gateway](#3-modèle-de-données-otel-et-modes-de-la-gateway)
4. [Composants et emplacements](#4-composants-et-emplacements)
5. [Sécurité : aucun certificat client](#5-sécurité--aucun-certificat-client)
6. [Mise en place pas à pas](#6-mise-en-place-pas-à-pas)
7. [Configurations complètes](#7-configurations-complètes)
8. [Tests et résultats](#8-tests-et-résultats)
9. [Problèmes rencontrés et enseignements](#9-problèmes-rencontrés-et-enseignements)
10. [Exploitation : vérifier, mesurer, dépanner](#10-exploitation--vérifier-mesurer-dépanner)
11. [Retour arrière](#11-retour-arrière)
12. [Écarts entre le lab et la production](#12-écarts-entre-le-lab-et-la-production)
13. [Suite proposée](#13-suite-proposée)

---

## 1. Objectif et principes

**Objectif.** Collecter les journaux d'événements Windows sur chaque host avec OpenTelemetry Collector **Contrib**, la distribution communautaire, sans composant Elastic. Les envoyer à une gateway OTel, puis à Logstash, directement ou par Kafka. Les documents doivent avoir les **champs Winlogbeat**, et Logstash doit avoir le moins de travail possible.

**Répartition du travail entre les niveaux :**

| Niveau | Rôle | Pourquoi |
|---|---|---|
| **Agent** (sur chaque host) | lire les journaux, résoudre les SID, poser l'identité du host (`host.name`, `agent.*`), garder le signet et la file d'envoi sur disque, envoyer | Ces tâches exigent un accès local. La configuration reste légère et stable, ce qui évite de redéployer sur des milliers de hosts. |
| **Gateway** | les transformations communes (ligne `snr`, champs `event.*`), puis la mise en forme pour le transport : soit le format Winlogbeat (mode `winlogbeat`), soit l'événement OTel tel quel (mode relais) ; envoi vers Kafka ou Logstash | Un changement de format se redéploie sur N gateways et non sur tout le parc. Le CPU se mesure et se dimensionne en un seul point. |
| **Logstash** | A : lire Kafka en `codec => json`. B : déballer l'enveloppe OTLP | Le document arrive déjà prêt : pas de `de_dot`, `date`, `split` ni `mutate` de format. |

**Contraintes de Contrib qui imposent l'architecture :**
- Contrib n'a **pas d'exportateur `logstash`** (le protocole Beats est propre à Elastic).
- Logstash n'a **pas d'entrée OTLP**.
- Seul **Kafka** est donc un protocole propre commun aux deux. Sinon, il faut passer par OTLP/HTTP en JSON vers l'entrée `http` de Logstash, avec du Ruby.

---

## 2. Architecture

```
            win11-elk (Windows 11 ARM64)
 ┌───────────────────────────────────────────────────────────────┐
 │ otelcol-contrib 0.166.0 — tâche planifiée SYSTEM               │
 │ config windows/configotel-win-modif.yml                        │
 │   33 récepteurs windows_event_log (requêtes XPath, Suppress)    │
 │   filter/security → resource/agent → attributes/elasticsearch  │
 │   → batch                                                      │
 └───────────┬──────────────────────────────────┬────────────────┘
             │ OTLP gRPC 4317                    │ OTLP gRPC 5317
             │ TLS serveur + jeton bearer        │ TLS serveur + jeton bearer
             ▼                                   ▼
 ┌──────────────────── machine OrbStack otel-gateway (192.168.139.138) ────────────────────┐
 │ otelcol-gw-a (2 cœurs)                    │ otelcol-gw-b (2 cœurs)                       │
 │ memory_limiter → transform/snr            │ memory_limiter → transform/snr               │
 │ → transform/passthrough → batch           │ → transform/passthrough → batch(100)         │
 │ kafka exporter, encoding raw              │ otlp_http JSON                               │
 └───────────┬───────────────────────────────┴──────────────┬──────────────────────────────┘
             │ 1 message JSON = 1 événement                  │ 1 requête = 1 lot OTLP (≤ 100 événements)
             ▼                                               ▼
 ┌──────────────────────────┐                  ┌──────────────────────────────────┐
 │ Kafka 3.9.1 (kafka-lab)  │                  │ logstash-1:5048                   │
 │ topic windows-eventlog   │                  │ pool1-gw_http_in (http, Ruby      │
 │ 6 partitions             │                  │ en commentaire : lot non découpé)  │
 └────────────┬─────────────┘                  └──────────────┬───────────────────┘
              │ groupe logstash-pool1-gw                       │
              ▼                                                │
 ┌──────────────────────────────────┐                          │
 │ logstash-1 + logstash-2          │                          │
 │ pool1-gw_kafka_in (codec json)   │                          │
 └────────────┬─────────────────────┘                          │
              └──────────► pool1-elasticsearch_out ◄────────────┘
                          (data_stream_auto_routing, file persistée)
                                       │
                                       ▼
   A : logs-windowseventlogreceiver_gw_kafka.otel-default     B : logs-windows.gw_http_raw-default
```

Pour le test, l'agent envoie **les mêmes événements aux deux gateways**, ce qui permet une comparaison événement par événement. En production, un agent n'a qu'un exportateur, pointé sur la VIP des gateways.

**Historique des destinations :**

| Période | Mode gateway | A | B |
|---|---|---|---|
| 01/12 → 04/12 | `winlogbeat` | `logs-windows.gw_kafka-default` | `logs-windows.gw_logstash-default` |
| 04/12 | relais, avant séparation | `logs-windowseventlogreceiver.otel-default` (A et B mélangés, **supprimé**) | idem |
| depuis le 04/12 | relais + suffixe par gateway | `logs-windowseventlogreceiver_gw_kafka.otel-default` | `logs-windowseventlogreceiver_gw_logstash.otel-default` (Ruby actif), puis `logs-windows.gw_http_raw-default` (Ruby en commentaire) |

---

## 3. Modèle de données OTel et modes de la gateway

### 3.1 Les trois niveaux d'un log OTel

```
ResourceLogs
 ├─ resource.attributes     QUI émet : host.name, agent.*, tags, environment   (commun à tout le lot)
 └─ ScopeLogs
     └─ LogRecord (× N)      UN événement
          ├─ time / observed_time / severity
          ├─ body            le contenu : l'événement Windows décodé par le récepteur
          └─ attributes      les étiquettes de CET événement : data_stream.*, snr, event.code, log.record.original…
```

| Partie | Contenu dans ce montage | Posé par |
|---|---|---|
| `body` | l'événement Windows **décodé** : `channel`, `computer`, `event_id`, `record_id`, `provider`, `event_data`, `rendering_info` (message, keywords, level), `system_time`, `details`… | récepteur `windows_event_log` (agent) |
| `resource.attributes` | `host.name`, `agent.type`, `agent.name`, `agent.id`, `agent.version`, `tags`, `environment` | `resource/agent` (agent) |
| `attributes` | `data_stream.*`, `event.dataset`, `log.record.original` (XML brut) | `attributes/elasticsearch` et récepteur (agent) |
| `attributes` (suite) | `snr`, `event.code`, `log.channel`, `event.provider`, `event.record_id`, `event.keywords`, `host.name` | `transform/snr` (**gateway**) |

Règle de rangement : une valeur **fixe pour le poste** va dans la ressource (une fois par lot) ; une valeur **propre à l'événement** va dans les attributs.

### 3.2 Enveloppe OTLP et encodage Kafka `raw`

Entre l'agent et la gateway, OTLP transporte des **lots** (enveloppes) : `resourceLogs[].scopeLogs[].logRecords[]`, chaque valeur typée (`{"stringValue": …}`, `{"kvlistValue": {"values": [{"key": …, "value": …}]}}`).

| Sortie de la gateway | Ce que reçoit Logstash |
|---|---|
| `kafka`, `encoding: raw` (A) | **un JSON par événement** : uniquement le `body` (les `attributes` et la `resource` sont ignorés par l'exportateur) |
| `kafka`, `encoding: otlp_json` | une enveloppe OTLP par lot (à découper) |
| `kafka`, `encoding: otlp_proto` (défaut) | une enveloppe OTLP binaire (illisible par `codec => json`) |
| `otlp_http`, `encoding: json` (B) | une enveloppe OTLP par requête (à découper : Ruby) |

### 3.3 Les modes de la gateway

Comme `raw` ne transmet que le `body`, la gateway **range tout dans le `body`** avant l'envoi. Deux façons de le faire, au choix au lancement (`run-gateways.sh`) :

| | `transform/winlogbeat` (`GW_MODE` absent) | `transform/passthrough` (`GW_MODE=passthrough`, **actif**) |
|---|---|---|
| Fichier | `gw-transform-winlogbeat.yaml` (généré par `gen-transform.py`) | `gw-transform-passthrough.yaml` |
| Document produit | format **Winlogbeat / ECS** : `winlog.*`, `event.*`, `user.*`, `message`… | événement **OTel tel quel** : `body.structured.*`, `attributes.*`, `resource.attributes.*` |
| Qui décide du format | la gateway | l'agent |
| Destination | `GW_DATASET` de la gateway | `data_stream.*` de l'agent + suffixe de la gateway (`GW_DS_SUFFIX`) avant `.otel` |
| Modèle d'index | `logs-*-*` (ECS) | `logs-*.otel-*` (OTel) |

`transform/snr` (`gw-transform-snr.yaml`) passe **avant** dans les deux modes : il lit le `body` encore intact et ajoute ses attributs.

**Document produit par `transform/passthrough` (message Kafka réel, abrégé) :**

```json
{
  "@timestamp": "2026-12-04T17:56:17.8935996Z",
  "observed_timestamp": "2026-12-04T17:56:18Z",
  "severity_text": "Information",
  "body": { "structured": { "channel": "Security", "computer": "WIN11-ELK", "event_id": { "id": "4688" }, "event_data": { … }, "rendering_info": { … } } },
  "attributes": { "snr": "WIN11-ELK\tMSWinEventLog\t1\tSecurity\t…", "event.code": "4688", "log.record.original": "<Event …>" },
  "resource": { "attributes": { "host.name": "WIN11-ELK", "agent.name": "WIN11-ELK", "tags": "GDPR,GDPR_DP0", "environment": "PRD" } },
  "data_stream": { "type": "logs", "dataset": "windowseventlogreceiver_gw_kafka.otel", "namespace": "default" },
  "labels": { "otel_gateway": "otel-gateway-a" }
}
```

**Essai sans `transform/passthrough` (04/12, gateway A) :** le message Kafka ne contient plus que l'événement Windows (`channel`, `event_data`, `message`… au premier niveau) ; `snr`, `agent.*`, `tags`, `data_stream` sont perdus et `@timestamp` devient l'heure de lecture par Logstash. Dans le data stream `.otel`, **Elasticsearch refuse 100 % des documents** (`Cannot write to a field alias [message]` : `message` est un alias de `body.text` dans le modèle OTel) et les range dans le failure store, alors que Logstash compte un succès. `transform/passthrough` a été rétabli le jour même.

---

## 4. Composants et emplacements

| Composant | Emplacement | Version / détail |
|---|---|---|
| Agent | VM `win11-elk`, `C:\otelcol-contrib\` (`otelcol-contrib.exe`, `agent-gw.yaml` = copie de `windows/configotel-win-modif.yml`, `gw.token`, `ca.crt`, `storage-gw\`, `agent-gw.log`) | Contrib 0.166.0, tâche `otelcol-contrib-gw` (SYSTEM, au démarrage) |
| Gateways | machine OrbStack `otel-gateway`, binaire `/opt/otelcol-gw/bin/otelcol-contrib`, configurations et environnements dans `/etc/otelcol-gw/` | Contrib 0.166.0 linux arm64, unités systemd **transitoires** `otelcol-gw-a` et `otelcol-gw-b` |
| Certificat des gateways | `/etc/otelcol-gw/certs/otel-gateway.{crt,key}` | signé par la CA du lab, DNS `otel-gateway.orb.local`, `otel-gateway`, IP 192.168.139.138, 365 jours |
| Kafka | conteneur Docker `kafka-lab` (`kafka-lab.orb.local:9092`) | apache/kafka:3.9.1, un seul nœud KRaft, PLAINTEXT |
| Logstash | `logstash-1`, `logstash-2` (pool1, gestion centralisée Kibana) | pipelines `pool1-gw_kafka_in`, `pool1-gw_http_in` |
| Sources dans le dépôt | `otel-gateway/`, `logstash/pipelines/pool1-gw_*`, `windows/contrib-gw-setup-admin.ps1`, `windows/proc-sampler.ps1` | — |

**Ports :**

| Port | Où | Usage |
|---|---|---|
| 4317 / 4318 | otel-gateway | gw-a, OTLP gRPC / HTTP (TLS + jeton) |
| 5317 / 5318 | otel-gateway | gw-b, OTLP gRPC / HTTP (TLS + jeton) |
| 8888 / 8889 | otel-gateway | métriques Prometheus de gw-a / gw-b |
| 13133 / 13134 | otel-gateway | `health_check` de gw-a / gw-b |
| 9092 | kafka-lab | broker Kafka |
| 5048 | logstash-1, logstash-2 | entrée http de `pool1-gw_http_in` (cas B) |
| 8899 | win11-elk (127.0.0.1) | métriques de l'agent |

**Fichiers du dépôt :**

| Fichier | Rôle |
|---|---|
| `windows/configotel-win-modif.yml` | **configuration de l'agent en place** (reconstruite des captures, corrigée) |
| `otel-gateway/agent-contrib-windows.yaml` | configuration de l'agent du premier test A/B (historique) |
| `otel-gateway/gw-transform-snr.yaml` | processeur `transform/snr` des gateways (ligne Snare, champs `event.*`) |
| `otel-gateway/gw-transform-passthrough.yaml` | processeur `transform/passthrough` (mode relais, actif) |
| `otel-gateway/gen-transform.py` | génère `gw-transform-winlogbeat.yaml` à partir de la transformation OTTL du lab |
| `otel-gateway/gw-transform-winlogbeat.yaml` | **généré** : processeur `transform/winlogbeat` (mode Winlogbeat) |
| `otel-gateway/gw-a-kafka.yaml` | gateway A (Kafka) |
| `otel-gateway/gw-a-capture.yaml` | ajout à gw-a : capture des lots reçus des agents (pour le rejeu) |
| `otel-gateway/gw-b-logstash.yaml` | gateway B (Logstash HTTP) |
| `otel-gateway/run-gateways.sh` | déploie, valide et (re)lance les deux gateways |
| `otel-gateway/replay.py` | test de charge : rejoue les lots capturés vers une gateway |
| `otel-gateway/compare-fields.py` | comparaison champ par champ de deux data streams |
| `logstash/pipelines/pool1-gw_kafka_in.conf` | Logstash, cas A |
| `logstash/pipelines/pool1-gw_http_in.conf` (+ `.settings.json`) | Logstash, cas B |
| `windows/contrib-gw-setup-admin.ps1` | installation de l'agent sous SYSTEM (à lancer en administrateur, une fois) |
| `windows/contrib-gw-apply-admin.ps1` | remplacement de la configuration de l'agent et relance (administrateur) |
| `alerting/data-views.json` | vues de données Kibana, dont celles des chemins A et B |
| `docs/render-otel-gateway-doc.py` | régénère cette doc depuis `docs/OTEL-GATEWAY-KAFKA-LOGSTASH.src.md` |
| `windows/proc-sampler.ps1` | mesure CPU et mémoire des collecteurs sur la VM (reconnaît `otelcol-contrib`) |

---

## 5. Sécurité : aucun certificat client

Pour un parc de plus de 10 000 hosts, un certificat par host n'est pas gérable. Le montage n'en utilise aucun :

- **TLS côté serveur seulement.** Les agents vérifient le certificat de la gateway avec la CA (`ca_file`). En production, la CA d'entreprise est déjà dans le magasin Windows de toutes les machines du domaine (`include_system_ca_certs_pool: true`). La VM ne résout pas `*.orb.local` : l'agent vise l'IP et vérifie le nom par `server_name_override`.
- **Authentification des agents par jeton bearer** (extension `bearertokenauth`) :
  - côté agent, le jeton est lu dans un fichier (`filename`) que seuls SYSTEM et les administrateurs peuvent lire ;
  - côté gateway, une **liste** de jetons (`tokens`) permet un jeton par site, la rotation sans coupure et la révocation d'un site ;
  - vérifié dans le lab : **HTTP 401 sans jeton**.
- **Le jeton n'est jamais affiché ni passé en argument :**
  - sur le Mac, il est dans `.env` (`OTEL_GW_TOKEN`) ;
  - sur la gateway, il est dans `/etc/otelcol-gw/gw-{a,b}.env` (mode 600), écrit par l'entrée standard ;
  - sur la VM, il est dans `C:\otelcol-contrib\gw.token`, avec une ACL qui ne laisse que SYSTEM en lecture et les administrateurs ; la copie de dépôt `C:\elk\gw.token` est supprimée.
- **Kafka (lab) :** PLAINTEXT. En production : SASL_SSL (SCRAM-SHA-512), avec **2 comptes** seulement (producteur des gateways, consommateur Logstash). Les hosts ne parlent jamais à Kafka.
- **Entrée http de Logstash (B, lab) :** ni TLS ni authentification.

---

## 6. Mise en place pas à pas

Toutes les commandes se lancent depuis `elk-lab/` sur le Mac (`orb` = `~/.orbstack/bin/orb`).

### 6.1 Kafka (conteneur `kafka-lab`)

```bash
docker run -d --name kafka-lab --hostname kafka-lab --restart unless-stopped \
  -e KAFKA_NODE_ID=1 -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://kafka-lab.orb.local:9092 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 -e KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS=0 \
  -e KAFKA_NUM_PARTITIONS=6 -e KAFKA_AUTO_CREATE_TOPICS_ENABLE=false \
  -e KAFKA_HEAP_OPTS="-Xms512m -Xmx512m" \
  apache/kafka:3.9.1

# Topic : 6 partitions (3 consommateurs par nœud Logstash × 2 nœuds), rétention 24 h
docker exec kafka-lab /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic windows-eventlog --partitions 6 --replication-factor 1 \
  --config retention.ms=86400000 --config compression.type=producer
```

Les machines OrbStack (gateway, Logstash) joignent le broker par `kafka-lab.orb.local:9092`, l'adresse annoncée.

### 6.2 Binaire Contrib sur la gateway

```bash
orb -m otel-gateway -u root sh -c 'mkdir -p /opt/otelcol-gw/bin /opt/otelcol-gw/capture && cd /opt/otelcol-gw &&
  curl -sSfL -o contrib.tgz https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_linux_arm64.tar.gz &&
  tar -xzf contrib.tgz -C bin otelcol-contrib && bin/otelcol-contrib --version'
```

Le paquet soc-lab déjà installé (`/usr/bin/otelcol-contrib` 0.164.0, service `otelcol-contrib`) n'est pas modifié. Mais **son service doit être arrêté**, car il utilise le même port 4317 :

```bash
orb -m otel-gateway -u root systemctl stop otelcol-contrib
```

### 6.3 Certificat serveur des gateways

Il est émis par la CA du lab (volume `elk-lab_certs`), avec l'outil d'Elasticsearch :

```bash
docker exec elk-lab-es01-1 bash -c '/usr/share/elasticsearch/bin/elasticsearch-certutil cert --silent --pem \
  --ca-cert /usr/share/elasticsearch/config/certs/ca/ca.crt --ca-key /usr/share/elasticsearch/config/certs/ca/ca.key \
  --name otel-gateway --dns otel-gateway.orb.local,otel-gateway --ip 192.168.139.138 --days 365 \
  --out /tmp/otel-gateway-cert.zip'
docker cp elk-lab-es01-1:/tmp/otel-gateway-cert.zip <dossier temporaire>/ && unzip <…>/otel-gateway-cert.zip
orb -m otel-gateway -u root mkdir -p /etc/otelcol-gw/certs
orb -m otel-gateway -u root sh -c 'umask 077; cat > /etc/otelcol-gw/certs/otel-gateway.key' < otel-gateway/otel-gateway.key
orb -m otel-gateway -u root sh -c 'cat > /etc/otelcol-gw/certs/otel-gateway.crt' < otel-gateway/otel-gateway.crt
orb -m otel-gateway -u root chmod 700 /etc/otelcol-gw/certs
```

> L'IP d'une machine OrbStack peut changer. Si c'est le cas, réémettez le certificat avec la nouvelle IP, ou faites viser le nom par les agents.

### 6.4 Jeton des agents

Il est créé une fois dans `.env` et n'est jamais affiché :

```bash
grep -q '^OTEL_GW_TOKEN=' .env || printf '\nOTEL_GW_TOKEN=%s\n' "$(openssl rand -hex 32)" >> .env
```

### 6.5 Gateways

```bash
GW_MODE=passthrough ./otel-gateway/run-gateways.sh      # mode relais (actif) : transform/snr + transform/passthrough
./otel-gateway/run-gateways.sh                          # mode Winlogbeat : transform/snr + transform/winlogbeat
GW_DATASET_SUFFIX=_load ./otel-gateway/run-gateways.sh  # test de charge (mode Winlogbeat) : gw_kafka_load / gw_logstash_load, sans capture
./otel-gateway/run-gateways.sh stop                     # arrêt
```

Le script fait cinq choses :
1. il régénère `gw-transform-winlogbeat.yaml` et copie le fichier du mode choisi en `/etc/otelcol-gw/gw-transform-active.yaml` ;
2. il copie `gw-transform-snr.yaml`, `gw-a-kafka.yaml`, `gw-a-capture.yaml` et `gw-b-logstash.yaml` dans `/etc/otelcol-gw/` ;
3. il écrit `gw-a.env` et `gw-b.env` (`GW_TOKEN`, `GW_NAME`, `GW_DATASET`, `GW_DS_SUFFIX`, `GW_TRANSFORM`, `GOMAXPROCS=2`) ;
4. il valide les deux configurations (`otelcol-contrib validate`) ;
5. il relance `otelcol-gw-a` et `otelcol-gw-b` avec `systemd-run` (`MemoryMax=2G`).

Composition d'une gateway : `--config gw-transform-active.yaml --config gw-transform-snr.yaml --config gw-a-kafka.yaml [--config gw-a-capture.yaml]`. Les pipelines citent le processeur du mode par une variable : `processors: [memory_limiter, transform/snr, "${env:GW_TRANSFORM}", batch/kafka]`.

### 6.6 Pipelines Logstash (gestion centralisée)

Les deux pipelines sont publiés **un par un**. `./logstash/deploy.sh pipelines` republierait tout le dossier, y compris l'ancien `pool1-otlp_in.conf` (celui du plantage mémoire du 25/11).

```bash
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
for id in pool1-gw_kafka_in pool1-gw_http_in; do
  python3 - "$id" > /tmp/$id.json <<'PY'
import json, os, sys
i = sys.argv[1]; conf = f"logstash/pipelines/{i}.conf"; st = f"logstash/pipelines/{i}.settings.json"
settings = {"pipeline.workers": 2, "queue.type": "memory"}
if os.path.exists(st): settings.update(json.load(open(st)))
print(json.dumps({"description": "Géré par elk-lab/" + conf, "pipeline": open(conf).read(), "settings": settings}))
PY
  curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -H 'Content-Type: application/json' \
    -X PUT "http://localhost:5601/api/logstash/pipeline/$id" -d @/tmp/$id.json -w "$id : %{http_code}\n"
done
```

Les deux nœuds du pool1 chargent les pipelines en 30 à 40 secondes (`curl 127.0.0.1:9600/_node/pipelines` sur chaque nœud).

### 6.7 Agent Windows

Depuis le Mac, on dépose les fichiers dans `C:\elk\` de la VM. Le jeton est mis dans un fichier temporaire, sans retour à la ligne, et jamais affiché.

```bash
umask 077; printf '%s' "$(grep '^OTEL_GW_TOKEN=' .env | cut -d= -f2-)" > /tmp/gw.token
./windows/winrun.sh - otel-gateway/agent-contrib-windows.yaml /tmp/gw.token \
  windows/proc-sampler.ps1 windows/contrib-gw-setup-admin.ps1 <<'EOF'
foreach ($p in 4317, 5317) { (Test-NetConnection 192.168.139.138 -Port $p -WarningAction SilentlyContinue).TcpTestSucceeded }
EOF
```

Puis, **dans la VM, dans un PowerShell « Exécuter en tant qu'administrateur »** :

```powershell
powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-setup-admin.ps1
```

Ce script fait quatre choses :
1. il valide la configuration ;
2. il installe la configuration et le jeton (avec l'ACL), puis supprime `C:\elk\gw.token` ;
3. il crée la tâche SYSTEM `otelcol-contrib-gw` et met `proc-sampler` à jour ;
4. il vérifie le tout au bout de 60 s.

Le collecteur doit tourner sous **SYSTEM** pour lire Security. `vmrun` n'a qu'un jeton filtré par l'UAC, sans droits d'administrateur.

**Changer la configuration de l'agent** (config en place : `windows/configotel-win-modif.yml`) :

```bash
./windows/winrun.sh - windows/configotel-win-modif.yml <<'EOF'
"copié : $((Get-Item C:\elk\configotel-win-modif.yml).LastWriteTime)"
EOF
```

puis, dans la VM, en administrateur :

```powershell
powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-apply-admin.ps1     # option -Config <autre fichier>
```

Le script valide, sauvegarde l'ancienne config (`agent-gw.yaml.bak-<date>`), installe la nouvelle, relance la tâche et affiche au bout de 45 s les compteurs et **les erreurs du lancement en cours seulement** (lignes du journal après le dernier « Everything is ready »).

---

## 7. Configurations complètes

Contenu des fichiers en place, recopié à la génération de cette doc.

### 7.1 Agent Windows en place — `windows/configotel-win-modif.yml`

Reconstruite le 04/12 à partir de captures d'écran, puis :
- corrigée : chemins `Program-Inventory` et `SMBClient/Operational`, EventID CAPI2 (11, 70, 90), TPM lu dans System, USBHUB3 désactivé (journal « Analytic »), motifs `[^<]*` des règles 4 et 5, `error_mode` ;
- règles 3 (4648 `taskhost.exe`) et 6 (4657 hors `%%1904/1905/1906`) déplacées de `filter/security` vers des blocs `<Suppress>` de la requête Security ;
- processeur `attributes` supprimé : `tags` et `environment` passés dans `resource/agent` (une fois par lot) ; `mosbeatsversion` retiré ;
- `transform/snr` (réécrit pour lire le `body` au lieu du XML) puis **déplacé sur les gateways** ;
- exporters et service : ceux de l'agent du test A/B (les captures s'arrêtaient à `exporters:`).

```yaml
# Reconstruit le 2026-12-04 à partir de 16 photos d'écran de « configotel-win-modif.yml » (OTEL > Otel Windows Conf).
# Les lignes 1 à 606 (receivers et processors) recopient les captures. Les sections exporters et service
# (ligne 607 et suivantes) N'APPARAISSENT PAS sur les captures : elles sont proposées en fin de fichier,
# à remplacer par l'original.
# « ⚠ » signale un point à vérifier dans l'original (voir aussi le compte rendu).
# 2026-12-04 : points signalés corrigés (« CORRIGÉ » dans les commentaires) ; restent à vérifier : EventID=6424, GDPR_DP0.
receivers:
  windows_event_log/security:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Security">
          <Select Path="Security">
            *[System[(
              EventID=12 or EventID=13 or EventID=1100 or EventID=1102 or
              EventID=4608 or EventID=4610 or EventID=4611 or EventID=4614 or
              EventID=4622 or EventID=4624 or EventID=4626 or EventID=4627 or
              EventID=4634 or EventID=4647 or EventID=4648 or EventID=4649
            )]]
          </Select>

          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4656 and EventID &lt;= 4658) or
              EventID=4660 or EventID=4662 or EventID=4663 or EventID=4670 or
              (EventID &gt;= 4672 and EventID &lt;= 4675) or
              EventID=4688 or EventID=4689 or EventID=4697 or EventID=4698
            )]]
          </Select>


          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4702 and EventID &lt;= 4707) or
              (EventID &gt;= 4713 and EventID &lt;= 4720) or
              EventID=4722 or EventID=4735 or EventID=4737 or EventID=4739 or EventID=4740
            )]]
          </Select>


          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4767 and EventID &lt;= 4774) or
              EventID=4779 or EventID=4782 or EventID=4793 or EventID=4794 or
              EventID=4798 or EventID=4799 or EventID=4800 or EventID=4826
            )]]
          </Select>


          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4864 and EventID &lt;= 4867) or
              EventID=4902 or (EventID &gt;= 4904 and EventID &lt;= 4906) or
              EventID=4908 or EventID=4912 or
              (EventID &gt;= 4944 and EventID &lt;= 4954) or
              EventID=4958 or EventID=4964 or EventID=4985
            )]]
          </Select>


          <Select Path="Security">
            *[System[(
              EventID=5024 or EventID=5027 or EventID=5030 or EventID=5032 or
              EventID=5035 or EventID=5037 or EventID=5136 or
              (EventID &gt;= 5138 and EventID &lt;= 5141) or
              EventID=5144 or EventID=5145 or EventID=5168 or EventID=5178
            )]]
          </Select>


          <Select Path="Security">
            *[System[(
              (EventID &gt;= 5376 and EventID &lt;= 5378) or
              EventID=5632 or EventID=5633 or EventID=6144 or EventID=6145 or
              EventID=6281 or EventID=6410 or EventID=6416 or EventID=6419 or EventID=6424
            )]]
          </Select>

          <!-- 2026-12-04 : règle 3 de filter/security déplacée ici. 4648 (connexion avec identifiants explicites)
               émis par taskhost.exe, à ses deux emplacements standard (System32, SysWOW64). Comme l'ancienne
               règle, taskhostw.exe (Windows 10 et suivants) n'est PAS écarté : l'ajouter ici si c'est voulu. -->
          <Suppress Path="Security">
            *[System[(EventID=4648)]] and
            *[EventData[Data[@Name='ProcessName']='C:\Windows\System32\taskhost.exe' or
                        Data[@Name='ProcessName']='C:\Windows\SysWOW64\taskhost.exe']]
          </Suppress>

          <!-- 2026-12-04 : règle 6 de filter/security déplacée ici. 4657 (valeur de registre modifiée) :
               ne garder que OperationType %%1904 (créée), %%1905 (modifiée), %%1906 (supprimée). -->
          <Suppress Path="Security">
            *[System[(EventID=4657)]] and
            *[EventData[Data[@Name='OperationType']!='%%1904' and
                        Data[@Name='OperationType']!='%%1905' and
                        Data[@Name='OperationType']!='%%1906']]
          </Suppress>
        </Query>
      </QueryList>
    # ⚠ la ligne « … EventID=6424 » touche le bord droit de la photo : vérifier qu'elle ne continue pas.

  windows_event_log/setup:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Setup">
          <Select Path="Setup">
            *[System[(
              EventID=2 or EventID=13 or EventID=1009
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/system:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="System">
          <Select Path="System">
            *[System[(
              EventID=41 or EventID=104 or EventID=1001 or EventID=1074 or
              EventID=1085 or EventID=1125 or EventID=1127 or EventID=1129 or
              EventID=4621 or EventID=6008 or
              (EventID &gt;= 7022 and EventID &lt;= 7024)
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/windows_powershell:
    channel: Windows PowerShell
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/program_inventory:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    # CORRIGÉ : « Program-Inventor » (capture) -> Program-Inventory, nom réel du journal
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Application-Experience/Program-Inventory">
          <Select Path="Microsoft-Windows-Application-Experience/Program-Inventory">
            *[System[(
              EventID=800 or
              (EventID &gt;= 903 and EventID &lt;= 908)
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/auth_policy_dc:
    channel: Microsoft-Windows-Authentication/AuthenticationPolicyFailures-DomainController
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/protected_user_dc:
    channel: Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/bits:
    channel: Microsoft-Windows-Bits-Client/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/capi2:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    # CORRIGÉ : les EventID 3001-3004, 3010, 3023 (copiés de codeintegrity) n'existent pas dans CAPI2.
    #   11 = échec de construction de chaîne de certificats, 70 = accès à une clé privée,
    #   90 = objets X509 consultés lors de la construction de chaîne. CAPI2/Operational est désactivé par
    #   défaut : l'activer par GPO ou « wevtutil sl Microsoft-Windows-CAPI2/Operational /e:true ».
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-CAPI2/Operational">
          <Select Path="Microsoft-Windows-CAPI2/Operational">
            *[System[(
              EventID=11 or EventID=70 or EventID=90
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/codeintegrity:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-CodeIntegrity/Operational">
          <Select Path="Microsoft-Windows-CodeIntegrity/Operational">
            *[System[(
              (EventID &gt;= 3001 and EventID &lt;= 3004) or
              EventID=3010 or EventID=3023
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/dhcp:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Dhcp-Client/Operational">
          <Select Path="Microsoft-Windows-Dhcp-Client/Operational">
            *[System[(
              EventID=50013
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/driverframework:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-DriverFrameworks-UserMode/Operational">
          <Select Path="Microsoft-Windows-DriverFrameworks-UserMode/Operational">
            *[System[(
              EventID=2004
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/forwarding:
    channel: Microsoft-Windows-Forwarding/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/kernel_pnp:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Kernel-PnP/Configuration">
          <Select Path="Microsoft-Windows-Kernel-PnP/Configuration">
            *[System[(
              EventID=400 or EventID=410
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/lsa:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-LSA/Operational">
          <Select Path="Microsoft-Windows-LSA/Operational">
            *[System[(
              EventID=300
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/networkprofile:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-NetworkProfile/Operational">
          <Select Path="Microsoft-Windows-NetworkProfile/Operational">
            *[System[(
              EventID=10000 or EventID=10001
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ntlm:
    channel: Microsoft-Windows-NTLM/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/powershell_operational:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/dsc:
    channel: Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_audit:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-SMBServer/Audit">
          <Select Path="Microsoft-Windows-SMBServer/Audit">
            *[System[(
              EventID=3000
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/smartcard:
    channel: Microsoft-Windows-SmartCard-Audit/Authentication
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbclient_operational:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    # CORRIGÉ : espace retiré en tête du chemin SMBClient/Operational (journal introuvable sinon)
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-SMBClient/Operational">
          <Select Path="Microsoft-Windows-SMBClient/Operational">
            *[System[(
              EventID=30622 or EventID=30624
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/smbclient_security:
    channel: Microsoft-Windows-SMBClient/Security
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_security:
    channel: Microsoft-Windows-SMBServer/Security
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/taskscheduler:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TaskScheduler/Operational">
          <Select Path="Microsoft-Windows-TaskScheduler/Operational">
            *[System[(
              EventID=106 or EventID=129 or EventID=141 or
              EventID=142 or EventID=200 or EventID=201
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ts_remote:
    channel: Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/tpm:
    # CORRIGÉ : Microsoft-Windows-TPM-WMI est un fournisseur (pas un journal) qui écrit dans System :
    #   on lit System filtré sur ce fournisseur.
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="System">
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-TPM-WMI']]]
          </Select>
        </Query>
      </QueryList>

  # CORRIGÉ : windows_event_log/usbhub3 désactivé. Microsoft-Windows-USB-USBHUB3-Analytic est un journal
  #   « Analytic » : pas d'abonnement en temps réel (EvtSubscribe), il ne remontait rien.
  #   Les branchements de périphériques USB sont couverts par kernel_pnp (400/410) et driverframework (2004).
  # windows_event_log/usbhub3:
  #   channel: Microsoft-Windows-USB-USBHUB3-Analytic
  #   start_at: end
  #   include_log_record_original: true
  #   ignore_channel_errors: true

  windows_event_log/windowsupdate:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-WindowsUpdateClient/Operational">
          <Select Path="Microsoft-Windows-WindowsUpdateClient/Operational">
            *[System[(
              EventID=19 or EventID=20 or EventID=24 or EventID=25 or
              EventID=31 or EventID=34 or EventID=35
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/wmi:
    channel: Microsoft-Windows-WMI-Activity/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/firewall:
    channel: Microsoft-Windows-Windows Firewall With Advanced Security/Firewall
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/printservice:
    channel: Microsoft-Windows-PrintService/Operational
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/defender:
    start_at: end
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Windows Defender/Operational">
          <Select Path="Microsoft-Windows-Windows Defender/Operational">
            *[System[(
              EventID=5001 or EventID=5010 or EventID=5012
            )]]
          </Select>
        </Query>
      </QueryList>

processors:
  # 2026-12-04 : processeur « attributes » supprimé. Ses valeurs sont fixes pour le poste : elles décrivent
  #   l'émetteur, pas l'événement. tags et environment sont passés dans resource/agent (une fois
  #   par lot au lieu d'une fois par événement) ; host.name et agent.type y étaient déjà (doublons retirés).
  #   Dans Elasticsearch (relais) : resource.attributes.tags… au lieu de attributes.tags…

  attributes/elasticsearch:
    actions:
      - { key: data_stream.type,      value: logs,                         action: upsert }
      - { key: data_stream.dataset,   value: windowseventlogreceiver.otel, action: upsert }
      - { key: data_stream.namespace, value: default,                      action: upsert }
      - { key: event.dataset,         value: windowseventlogreceiver.otel, action: upsert }


  # Émetteur (attributs de RESSOURCE, communs à tous les événements du poste) : identité du poste et de l'agent,
  #   classification. La gateway lit host.name et agent.* ici.
  resource/agent:
    attributes:
      - { key: host.name,       value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.type,      value: otelcol-contrib,                      action: upsert }
      - { key: agent.name,      value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.id,        value: 57540d5f-35c7-4c70-8c73-9fb2f42dfe1a, action: upsert }
      - { key: agent.version,   value: 0.166.0,                              action: upsert }
      - { key: tags,            value: "GDPR,GDPR_DP0",                      action: insert }   # ⚠ « DP0 » (zéro) ou « DPO » (lettre) ?
      - { key: environment,     value: "PRD",                                action: insert }

  batch:
    send_batch_size: 2048
    timeout: 1s

  filter/security:
    error_mode: ignore

    logs:
      log_record:

        # 2 - DROP 4688 + SYMANTEC
        #   Reste ici : le chemin de brkrprcs64.exe contient le numéro de version de Symantec
        #   (…\Symantec Endpoint Protection\<version>\Bin64\), et une requête Windows ne compare que des
        #   valeurs exactes (ni regex, ni « contient »).
        - IsMatch(attributes["log.record.original"], "<EventID>4688</EventID>")
          and
          IsMatch(attributes["log.record.original"], "brkrprcs64\\.exe")

        # 3 - DROP 4648 + TASKHOST : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur ProcessName).

        # 4 - DROP 4624 MACHINE ACCOUNT
        #   Reste ici (comme la règle 5) : « se termine par $ » est impossible dans une requête Windows.
        #   CORRIGÉ : [^<]* au lieu de .* (sinon le motif déborde sur les <Data> suivants et peut supprimer
        #   des connexions d'utilisateurs dont un autre champ finit par $)
        - IsMatch(attributes["log.record.original"], "<EventID>4624</EventID>")
          and
          IsMatch(attributes["log.record.original"], "<Data Name=\"TargetUserName\">[^<]*\\$</Data>")

        # 5 - DROP 4799 MACHINE ACCOUNT (même correction)
        - IsMatch(attributes["log.record.original"], "<EventID>4799</EventID>")
          and
          IsMatch(attributes["log.record.original"], "<Data Name=\"TargetUserName\">[^<]*\\$</Data>")

        # 6 - EVENT 4657 : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur OperationType) : l'événement n'est plus lu ni rendu par l'agent.

  # CORRIGÉ : filter/usbhub3 désactivé avec son récepteur. Sa 1re règle supprime tout ce qui n'est pas l'EventID 43 :
  #   s'il est réactivé, il ne doit être que dans le pipeline du récepteur usbhub3, jamais dans un pipeline commun.
  # filter/usbhub3:
  #   error_mode: ignore
  #   logs:
  #     log_record:
  #       - not (
  #           IsMatch(attributes["log.record.original"], "<EventID>43</EventID>")
  #         )
  #       - IsMatch(attributes["log.record.original"], "<EventID>43</EventID>")
  #         and
  #         not(
  #           IsMatch(attributes["log.record.original"], "USB Mass Storage Device")
  #         )

  # 2026-12-04 : transform/snr DÉPLACÉ sur les gateways (otel-gateway/gw-transform-snr.yaml) : l'agent transmet le body
  #   brut du récepteur, la gateway calcule host.name, log.channel, event.*, snr. Même résultat, moins de travail par poste,
  #   et un seul endroit à modifier pour tout le parc.

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. 2026-12-04 : exporters, extensions et télémétrie de l'agent
# déjà en place sur win11-elk (otel-gateway/agent-contrib-windows.yaml) : envoi aux deux gateways du test
#   otlp_grpc/gw_a -> otel-gateway:4317 -> Kafka -> Logstash -> logs-windows.gw_kafka-default
#   otlp_grpc/gw_b -> otel-gateway:5317 -> Logstash (http) -> logs-windows.gw_logstash-default
# TLS côté serveur (CA du lab) + jeton bearer (C:\otelcol-contrib\gw.token), aucun certificat client.
# filter/usbhub3 reste désactivé (sa 1re règle viderait un pipeline commun).
# ============================================================================================================
extensions:
  file_storage/agent:
    directory: C:\otelcol-contrib\storage-gw
    create_directory: true
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

exporters:
  otlp_grpc/gw_a:
    endpoint: 192.168.139.138:4317
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    sending_queue: { enabled: true, storage: file_storage/agent }
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }
  otlp_grpc/gw_b:
    endpoint: 192.168.139.138:5317
    tls: *tls
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    sending_queue: { enabled: true, storage: file_storage/agent }
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/agent, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [filter/security, resource/agent, attributes/elasticsearch, batch]
      exporters: [otlp_grpc/gw_a, otlp_grpc/gw_b]
    # logs/usbhub3 : désactivé (voir windows_event_log/usbhub3)
    logs/autres:
      receivers:
        - windows_event_log/setup
        - windows_event_log/system
        - windows_event_log/windows_powershell
        - windows_event_log/program_inventory
        - windows_event_log/auth_policy_dc
        - windows_event_log/protected_user_dc
        - windows_event_log/bits
        - windows_event_log/capi2
        - windows_event_log/codeintegrity
        - windows_event_log/dhcp
        - windows_event_log/driverframework
        - windows_event_log/forwarding
        - windows_event_log/kernel_pnp
        - windows_event_log/lsa
        - windows_event_log/networkprofile
        - windows_event_log/ntlm
        - windows_event_log/powershell_operational
        - windows_event_log/dsc
        - windows_event_log/smbserver_audit
        - windows_event_log/smartcard
        - windows_event_log/smbclient_operational
        - windows_event_log/smbclient_security
        - windows_event_log/smbserver_security
        - windows_event_log/taskscheduler
        - windows_event_log/ts_remote
        - windows_event_log/tpm
        - windows_event_log/windowsupdate
        - windows_event_log/wmi
        - windows_event_log/firewall
        - windows_event_log/printservice
        - windows_event_log/defender
      processors: [resource/agent, attributes/elasticsearch, batch]
      exporters: [otlp_grpc/gw_a, otlp_grpc/gw_b]
  telemetry:
    logs:
      level: info
    metrics:
      level: basic
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
```

### 7.2 Gateway A (Kafka) — `otel-gateway/gw-a-kafka.yaml`

```yaml
# Gateway OTel Contrib 0.166.0 — cas A : agent → gateway → Kafka ← Logstash.
# Machine OrbStack otel-gateway (192.168.139.138), lancée par otel-gateway/run-gateways.sh :
#   otelcol-contrib --config gw-transform-<mode>.yaml --config gw-transform-snr.yaml --config gw-a-kafka.yaml [--config gw-a-capture.yaml]
#   (<mode> = winlogbeat ou passthrough, selon GW_MODE)
# Variables (fichier /etc/otelcol-gw/gw.env, mode 600) : GW_TOKEN (jeton des agents), GW_NAME, GW_DATASET.
#
# Entrée : OTLP gRPC 4317 / HTTP 4318, TLS côté serveur (certificat signé par la CA du lab), AUCUN certificat
# client : les agents s'authentifient par jeton bearer.
# Sortie : topic Kafka windows-eventlog, encoding raw = 1 message JSON par événement (le body Winlogbeat).
# Capture des lots reçus (avant transformation) : gw-a-capture.yaml, ajouté hors test de charge (run-gateways.sh).
extensions:
  bearertokenauth/agents:
    scheme: Bearer
    tokens: ["${env:GW_TOKEN}"]
  health_check:
    endpoint: 0.0.0.0:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
        tls: &tls
          cert_file: /etc/otelcol-gw/certs/otel-gateway.crt
          key_file: /etc/otelcol-gw/certs/otel-gateway.key
        auth: { authenticator: bearertokenauth/agents }
        keepalive:
          server_parameters:
            max_connection_age: 10m          # rééquilibre les connexions gRPC longues derrière un répartiteur
            max_connection_age_grace: 30s
      http:
        endpoint: 0.0.0.0:4318
        tls: *tls
        auth: { authenticator: bearertokenauth/agents }

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1536
    spike_limit_mib: 384
  batch/kafka:
    send_batch_size: 1000
    send_batch_max_size: 2000
    timeout: 1s

exporters:
  kafka:
    brokers: ["kafka-lab.orb.local:9092"]   # lab : PLAINTEXT ; production : SASL_SSL (SCRAM), 1 compte producteur
    logs:
      topic: windows-eventlog
      encoding: raw                         # body map -> JSON ; attributs de ressource et d'enregistrement ignorés
    producer:
      compression: zstd
      required_acks: -1                     # tous les réplicas
      max_message_bytes: 1000000
    sending_queue:
      enabled: true
      queue_size: 20000
    retry_on_failure:
      enabled: true

service:
  extensions: [bearertokenauth/agents, health_check]
  pipelines:
    logs:
      receivers: [otlp]
      # 2026-12-04 : essai SANS transform/passthrough -> message Kafka = body seul, documents tous refusés par Elasticsearch
      #   (failure store : « Cannot write to a field alias [message] », modèle logs-*.otel-*). Rétabli le même jour.
      processors: [memory_limiter, transform/snr, "${env:GW_TRANSFORM}", batch/kafka]   # transform/winlogbeat ou transform/passthrough (GW_MODE)
      exporters: [kafka]
  telemetry:
    logs:
      level: info
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
```

### 7.3 Gateway B (Logstash HTTP) — `otel-gateway/gw-b-logstash.yaml`

```yaml
# Gateway OTel Contrib 0.166.0 — cas B : agent → gateway → Logstash (sans Kafka).
# Machine OrbStack otel-gateway, lancée par otel-gateway/run-gateways.sh :
#   otelcol-contrib --config gw-transform-<mode>.yaml --config gw-transform-snr.yaml --config gw-b-logstash.yaml
#   (<mode> = winlogbeat ou passthrough, selon GW_MODE)
# Variables : GW_TOKEN, GW_NAME, GW_DATASET (fichier /etc/otelcol-gw/gw.env).
#
# Contrib n'a pas d'exportateur « logstash » (protocole Beats) et Logstash n'a pas d'entrée OTLP :
# OTLP/HTTP en JSON vers l'entrée http de Logstash (pipeline pool1-gw_http_in, port 5048), qui extrait le body
# de chaque logRecord (déjà au format Winlogbeat). Une requête = un lot : 100 événements au plus, pour le tas
# de Logstash (512 Mo dans le lab).
# Pas de répartition entre logstash-1 et logstash-2 : otlp_http n'a qu'une adresse (il faudrait un répartiteur
# HTTP devant Logstash).
extensions:
  bearertokenauth/agents:
    scheme: Bearer
    tokens: ["${env:GW_TOKEN}"]
  health_check:
    endpoint: 0.0.0.0:13134

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:5317
        tls: &tls
          cert_file: /etc/otelcol-gw/certs/otel-gateway.crt
          key_file: /etc/otelcol-gw/certs/otel-gateway.key
        auth: { authenticator: bearertokenauth/agents }
        keepalive:
          server_parameters:
            max_connection_age: 10m
            max_connection_age_grace: 30s
      http:
        endpoint: 0.0.0.0:5318
        tls: *tls
        auth: { authenticator: bearertokenauth/agents }

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 1536
    spike_limit_mib: 384
  batch/logstash:
    send_batch_size: 100
    send_batch_max_size: 100
    timeout: 1s

exporters:
  otlp_http/logstash:
    endpoint: http://logstash-1.orb.local:5048
    logs_endpoint: http://logstash-1.orb.local:5048/v1/logs
    encoding: json
    compression: none
    timeout: 30s
    sending_queue:
      enabled: true
      queue_size: 2000
      num_consumers: 2        # 2026-12-01 : 4 envois simultanés + pipeline Logstash par défaut = OOM de logstash-1
    retry_on_failure:
      enabled: true

service:
  extensions: [bearertokenauth/agents, health_check]
  pipelines:
    logs:
      receivers: [otlp]
      processors: [memory_limiter, transform/snr, "${env:GW_TRANSFORM}", batch/logstash]   # transform/winlogbeat ou transform/passthrough (GW_MODE)
      exporters: [otlp_http/logstash]
  telemetry:
    logs:
      level: info
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8889
```

### 7.4 Transformation `snr` (les deux gateways) — `otel-gateway/gw-transform-snr.yaml`

Ligne au format **Snare MSWinEventLog** (15 champs séparés par des tabulations, lue par un SIEM) et champs `host.name`, `log.channel`, `event.code`, `event.provider`, `event.record_id`, `event.keywords`. Lit le `body` décodé par le récepteur (et non le XML brut) : message décodé et nettoyé **avant** insertion, EventID correct avec `Qualifiers`, keywords en texte (`Audit Success`) avec l'hexadécimal en secours, listes vides gérées (`Len(…) > 0`). Valeurs de secours en cascade : chaque `set … where X == nil` ne s'applique que si les précédents n'ont rien trouvé ; `cache` est une mémoire de travail non exportée.

```yaml
# Transformation snr (ligne au format Snare MSWinEventLog + champs event.*, log.channel, host.name), faite par les
# GATEWAYS depuis le 2026-12-04 (avant : sur l'agent, windows/configotel-win-modif.yml). Ajoutée aux deux gateways par
# run-gateways.sh, AVANT transform/winlogbeat ou transform/passthrough : elle lit le body tel que le récepteur windows_event_log de l'agent l'a produit
# et écrit des attributs ; le processeur du mode (relais ou Winlogbeat) les transmet ensuite.
# Seulement pour les événements Windows (conditions) : les autres logs passent sans rien recevoir.
# Même contenu que la version agent (valeurs de secours en cascade, message nettoyé avant la ligne snr).
processors:
  transform/snr:
    error_mode: ignore
    log_statements:
      - context: log
        conditions:
          - IsMap(body) and body["channel"] != nil and body["event_id"] != nil
        statements:
          # 1. Valeurs lues dans le body (mémoire de travail cache : non exportée)
          - set(cache["computer"], body["computer"])
          - set(cache["channel"],  body["channel"])
          - set(cache["recordid"], String(body["record_id"])) where body["record_id"] != nil
          - set(cache["eventid"],  String(body["event_id"]["id"])) where body["event_id"]["id"] != nil
          - set(cache["provider"], body["provider"]["name"])
          # keywords : texte rendu par Windows (liste ou texte), sinon valeur brute hexadécimale
          - set(cache["keywords"], body["rendering_info"]["keywords"][0]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
          - set(cache["keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"])
          - set(cache["keywords"], body["keywords"][0]) where cache["keywords"] == nil and IsList(body["keywords"]) and Len(body["keywords"]) > 0
          - set(cache["keywords"], body["keywords"]) where cache["keywords"] == nil and IsString(body["keywords"])
          # message : texte rendu, sinon message brut ; tabulations et retours à la ligne -> une espace
          - set(cache["message"], body["rendering_info"]["message"]) where IsString(body["rendering_info"]["message"])
          - set(cache["message"], body["message"]) where cache["message"] == nil and IsString(body["message"])
          - replace_pattern(cache["message"], "[\\r\\n\\t]+", " ") where cache["message"] != nil
          # valeurs absentes
          - set(cache["computer"], "N/A") where cache["computer"] == nil
          - set(cache["channel"],  "N/A") where cache["channel"] == nil
          - set(cache["recordid"], "N/A") where cache["recordid"] == nil
          - set(cache["eventid"],  "N/A") where cache["eventid"] == nil
          - set(cache["provider"], "N/A") where cache["provider"] == nil
          - set(cache["keywords"], "N/A") where cache["keywords"] == nil
          - set(cache["message"],  "")    where cache["message"] == nil

          #
          # Champs standards utiles pour Elasticsearch/OpenSearch
          #
          - set(attributes["host.name"],       cache["computer"])
          - set(attributes["log.channel"],     cache["channel"])
          - set(attributes["event.code"],      cache["eventid"])
          - set(attributes["event.provider"],  cache["provider"])
          - set(attributes["event.record_id"], cache["recordid"])
          - set(attributes["event.keywords"],  cache["keywords"])

          # Ligne snr (format Snare MSWinEventLog) : mêmes champs et séparateurs qu'avant
          - set(attributes["snr"], Concat([cache["computer"], "\tMSWinEventLog\t1\t", cache["channel"], "\t", cache["recordid"], "\tN/A\t", cache["eventid"], "\t", cache["provider"], "\tN/A\tN/A\t", cache["keywords"], "\t", cache["computer"], "\tN/A\t\t", cache["message"]], ""))
```

### 7.5 Mode relais — `otel-gateway/gw-transform-passthrough.yaml`

```yaml
# Mode RELAIS des gateways (GW_MODE=passthrough ./otel-gateway/run-gateways.sh) — 2026-12-04.
# La gateway transmet l'événement TEL QUE L'AGENT LE PRODUIT, sans format Winlogbeat. Le seul travail est de le mettre
# dans le body (l'exportateur kafka « raw » ne transmet que le body, et Logstash ne lit que lui), avec la structure
# OTel de l'exportateur elasticsearch en mode otel :
#   @timestamp             heure de l'événement (system_time du récepteur Windows, sinon heure du log)
#   observed_timestamp     heure de lecture par l'agent
#   severity_text
#   body.structured        body produit par le récepteur (ou body.text si c'est une chaîne)
#   attributes             TOUS les attributs posés par l'agent (tags, environment, snr, event.code, log.record.original…)
#   resource.attributes    ressource de l'agent (host.name, agent.*)
#   data_stream.*          pris dans les attributs data_stream.* de l'agent (retirés de attributes),
#                          sinon logs / GW_DATASET / default
#                          + suffixe de la gateway (GW_DS_SUFFIX) inséré avant « .otel »
# -> avec configotel-win-modif.yml : logs-windowseventlogreceiver_gw_kafka.otel-default (A)
#    et logs-windowseventlogreceiver_gw_logstash.otel-default (B) (modèle d'index logs-*.otel-*).
processors:
  transform/passthrough:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(cache["src"], body)
          - set(body, {})
          - set(body["@timestamp"], cache["src"]["system_time"]) where IsMap(cache["src"]) and cache["src"]["system_time"] != nil
          - set(body["@timestamp"], FormatTime(time, "%Y-%m-%dT%H:%M:%SZ")) where body["@timestamp"] == nil and time_unix_nano > 0
          - set(body["@timestamp"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ")) where body["@timestamp"] == nil
          - set(body["observed_timestamp"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ"))
          - set(body["severity_text"], severity_text) where severity_text != ""
          - set(body["body"]["structured"], cache["src"]) where IsMap(cache["src"])
          - set(body["body"]["text"], cache["src"]) where IsString(cache["src"])
          - set(body["attributes"], attributes)
          - set(body["resource"]["attributes"], resource.attributes)
          - set(body["data_stream"]["type"], attributes["data_stream.type"]) where attributes["data_stream.type"] != nil
          - set(body["data_stream"]["type"], "logs") where body["data_stream"]["type"] == nil
          - set(body["data_stream"]["dataset"], attributes["data_stream.dataset"]) where attributes["data_stream.dataset"] != nil
          # suffixe propre à chaque gateway, inséré avant « .otel » (modèle d'index logs-*.otel-*) : un data stream par chemin
          #   windowseventlogreceiver.otel -> windowseventlogreceiver_gw_kafka.otel (A) / windowseventlogreceiver_gw_logstash.otel (B)
          - replace_pattern(body["data_stream"]["dataset"], "^(.*?)(\\.otel)?$", "$${1}${env:GW_DS_SUFFIX}$${2}") where attributes["data_stream.dataset"] != nil
          - set(body["data_stream"]["dataset"], "${env:GW_DATASET}") where body["data_stream"]["dataset"] == nil
          - set(body["data_stream"]["namespace"], attributes["data_stream.namespace"]) where attributes["data_stream.namespace"] != nil
          - set(body["data_stream"]["namespace"], "default") where body["data_stream"]["namespace"] == nil
          - delete_matching_keys(body["attributes"], "^data_stream\\.")
          - set(body["labels"]["otel_gateway"], "${env:GW_NAME}")
          - delete_matching_keys(attributes, ".*")
```

### 7.6 Mode Winlogbeat — `otel-gateway/gw-transform-winlogbeat.yaml`

**Fichier généré** par `otel-gateway/gen-transform.py` à partir de `transform/winlog` du collecteur du lab (`otel-opamp/otelcol-contrib-windows.yaml`) : document Winlogbeat **imbriqué** dans le body, chaque copie gardée par `valeur != nil`, `agent.*` et `host.name` lus dans la ressource, `data_stream.*` posé par la gateway, `@timestamp` = `system_time`. Ne pas le modifier à la main.

```yaml
# GÉNÉRÉ par otel-gateway/gen-transform.py depuis otel-opamp/otelcol-contrib-windows.yaml : ne pas modifier à la main.
# Document Winlogbeat imbriqué dans le body (voir l'en-tête du générateur).
processors:
  transform/winlogbeat:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - 'set(cache["src"], body)'
          - 'set(body, {})'
          - 'set(body["winlog"]["api"], "wineventlog")'
          - 'set(body["winlog"]["channel"], cache["src"]["channel"]) where cache["src"]["channel"] != nil'
          - 'set(body["winlog"]["computer_name"], cache["src"]["computer"]) where cache["src"]["computer"] != nil'
          - 'set(body["winlog"]["event_id"], String(cache["src"]["event_id"]["id"])) where cache["src"]["event_id"]["id"] != nil'
          - 'set(body["winlog"]["record_id"], String(cache["src"]["record_id"])) where cache["src"]["record_id"] != nil'
          - 'set(body["winlog"]["provider_name"], cache["src"]["provider"]["name"]) where cache["src"]["provider"]["name"] != nil'
          - 'set(body["winlog"]["provider_guid"], cache["src"]["provider"]["guid"]) where cache["src"]["provider"]["guid"] != nil and (cache["src"]["provider"]["guid"] != nil and cache["src"]["provider"]["guid"] != "")'
          - 'set(body["winlog"]["event_source"], cache["src"]["provider"]["event_source"]) where cache["src"]["provider"]["event_source"] != nil and (cache["src"]["provider"]["event_source"] != nil and cache["src"]["provider"]["event_source"] != "")'
          - 'set(body["winlog"]["process"]["pid"], Int(cache["src"]["execution"]["process_id"])) where cache["src"]["execution"]["process_id"] != nil and (cache["src"]["execution"]["process_id"] != nil)'
          - 'set(body["winlog"]["process"]["thread"]["id"], Int(cache["src"]["execution"]["thread_id"])) where cache["src"]["execution"]["thread_id"] != nil and (cache["src"]["execution"]["thread_id"] != nil)'
          - 'set(body["winlog"]["activity_id"], cache["src"]["correlation"]["activity_id"]) where cache["src"]["correlation"]["activity_id"] != nil and (cache["src"]["correlation"]["activity_id"] != nil)'
          - 'set(body["winlog"]["related_activity_id"], cache["src"]["correlation"]["related_activity_id"]) where cache["src"]["correlation"]["related_activity_id"] != nil and (cache["src"]["correlation"]["related_activity_id"] != nil)'
          - 'set(body["winlog"]["user"]["identifier"], cache["src"]["security"]["user_id"]) where cache["src"]["security"]["user_id"] != nil and (cache["src"]["security"]["user_id"] != nil)'
          - 'set(body["winlog"]["version"], Int(cache["src"]["version"])) where cache["src"]["version"] != nil and (cache["src"]["version"] != nil and cache["src"]["version"] != "")'
          - 'set(body["winlog"]["time_created"], cache["src"]["system_time"]) where cache["src"]["system_time"] != nil'
          - 'set(body["winlog"]["opcode"], cache["src"]["opcode"]) where cache["src"]["opcode"] != nil and (cache["src"]["opcode"] != nil and cache["src"]["opcode"] != "")'
          - 'set(body["winlog"]["opcode"], cache["src"]["rendering_info"]["opcode"]) where cache["src"]["rendering_info"]["opcode"] != nil and (cache["src"]["rendering_info"]["opcode"] != nil and cache["src"]["rendering_info"]["opcode"] != "")'
          - 'set(body["winlog"]["keywords"], cache["src"]["keywords"]) where cache["src"]["keywords"] != nil and (IsString(cache["src"]["keywords"]) and cache["src"]["keywords"] != "" and not IsMatch(cache["src"]["keywords"], "^0x"))'
          - 'set(body["winlog"]["keywords"], cache["src"]["rendering_info"]["keywords"]) where cache["src"]["rendering_info"]["keywords"] != nil and (IsString(cache["src"]["rendering_info"]["keywords"]) and cache["src"]["rendering_info"]["keywords"] != "")'
          - 'set(body["winlog"]["keywords"], cache["src"]["rendering_info"]["keywords"]) where cache["src"]["rendering_info"]["keywords"] != nil and (IsList(cache["src"]["rendering_info"]["keywords"]) and Len(cache["src"]["rendering_info"]["keywords"]) > 0)'
          - 'set(body["winlog"]["level"], ToLowerCase(cache["src"]["level"])) where cache["src"]["level"] != nil and (cache["src"]["level"] != nil and cache["src"]["level"] != "")'
          - 'set(body["winlog"]["level"], ToLowerCase(cache["src"]["rendering_info"]["level"])) where cache["src"]["rendering_info"]["level"] != nil and (cache["src"]["rendering_info"]["level"] != nil and cache["src"]["rendering_info"]["level"] != "")'
          - 'set(body["winlog"]["level"], "critical") where body["winlog"]["level"] == "1"'
          - 'set(body["winlog"]["level"], "error") where body["winlog"]["level"] == "2"'
          - 'set(body["winlog"]["level"], "warning") where body["winlog"]["level"] == "3"'
          - 'set(body["winlog"]["level"], "information") where body["winlog"]["level"] == "4" or body["winlog"]["level"] == "0"'
          - 'set(body["winlog"]["level"], "verbose") where body["winlog"]["level"] == "5"'
          - 'set(body["winlog"]["event_data"], cache["src"]["event_data"]) where cache["src"]["event_data"] != nil and (cache["src"]["event_data"] != nil)'
          - 'set(body["winlog"]["user_data"], cache["src"]["user_data"]) where cache["src"]["user_data"] != nil and (cache["src"]["user_data"] != nil)'
          - 'set(body["event"]["kind"], "event")'
          - 'set(body["event"]["module"], "windows")'
          - 'set(body["event"]["code"], body["winlog"]["event_id"]) where body["winlog"]["event_id"] != nil'
          - 'set(body["event"]["provider"], body["winlog"]["provider_name"]) where body["winlog"]["provider_name"] != nil'
          - 'set(body["event"]["action"], "logged-in") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4624")'
          - 'set(body["event"]["action"], "logon-failed") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4625")'
          - 'set(body["event"]["action"], "logged-out") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4634" or body["event"]["code"] == "4647")'
          - 'set(body["event"]["action"], "logged-in-explicit") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4648")'
          - 'set(body["event"]["action"], "logged-in-special") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4672")'
          - 'set(body["event"]["action"], "created-process") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688")'
          - 'set(body["event"]["action"], "exited-process") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4689")'
          - 'set(body["event"]["action"], "added-user-account") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4720")'
          - 'set(body["event"]["action"], "modified-user-account") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4738")'
          - 'set(body["event"]["action"], "deleted-user-account") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4726")'
          - 'set(body["event"]["action"], "added-member-to-group") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4732" or body["event"]["code"] == "4728")'
          - 'set(body["event"]["action"], "removed-member-from-group") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4733" or body["event"]["code"] == "4729")'
          - 'set(body["event"]["action"], "locked-out-user-account") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4740")'
          - 'set(body["event"]["action"], "group-membership-enumerated") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4798")'
          - 'set(body["event"]["action"], "user-member-enumerated") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4799")'
          - 'set(body["event"]["action"], "audit-log-cleared") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "1102")'
          - 'set(body["event"]["action"], "changed-audit-config") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4719" or body["event"]["code"] == "4907")'
          - 'set(body["event"]["action"], "credential-manager-read") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "5379")'
          - 'set(body["event"]["action"], "system-time-changed") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4616")'
          - 'set(body["event"]["action"], "password-hash-check") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4797")'
          - 'set(body["event"]["action"], "key-file-operation") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "5058")'
          - 'set(body["event"]["action"], "cryptographic-operation") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "5061")'
          - 'set(body["event"]["action"], "credential-manager-read") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "5382")'
          - 'set(body["event"]["outcome"], "success") where body["winlog"]["channel"] == "Security" and IsMatch(String(body["winlog"]["keywords"]), "Audit Success")'
          - 'set(body["event"]["outcome"], "failure") where body["winlog"]["channel"] == "Security" and IsMatch(String(body["winlog"]["keywords"]), "Audit Failure")'
          - 'set(body["event"]["outcome"], "failure") where IsMatch(body["event"]["code"], "^(4625|4771|4777)$") and body["winlog"]["channel"] == "Security"'
          - 'set(severity_text, body["winlog"]["level"]) where body["winlog"]["level"] != nil and (body["winlog"]["level"] != nil)'
          - 'set(body["ecs"]["version"], "8.17.0")'
          - 'set(body["event"]["category"], "authentication") where body["winlog"]["channel"] == "Security" and (IsMatch(body["event"]["code"], "^(4624|4625|4634|4647|4648|4672)$"))'
          - 'set(body["user"]["name"], cache["src"]["event_data"]["TargetUserName"]) where cache["src"]["event_data"]["TargetUserName"] != nil and (body["winlog"]["channel"] == "Security" and (IsMatch(body["event"]["code"], "^(4624|4625|4634|4647|4648)$")))'
          - 'set(body["user"]["domain"], cache["src"]["event_data"]["TargetDomainName"]) where cache["src"]["event_data"]["TargetDomainName"] != nil and (body["winlog"]["channel"] == "Security" and (IsMatch(body["event"]["code"], "^(4624|4625|4634|4647|4648)$")))'
          - 'set(body["user"]["id"], cache["src"]["event_data"]["TargetUserSid"]) where cache["src"]["event_data"]["TargetUserSid"] != nil and (body["winlog"]["channel"] == "Security" and (IsMatch(body["event"]["code"], "^(4624|4625|4634|4647)$")))'
          - 'set(body["user"]["name"], cache["src"]["event_data"]["SubjectUserName"]) where cache["src"]["event_data"]["SubjectUserName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4672"))'
          - 'set(body["user"]["domain"], cache["src"]["event_data"]["SubjectDomainName"]) where cache["src"]["event_data"]["SubjectDomainName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4672"))'
          - 'set(body["user"]["id"], cache["src"]["event_data"]["SubjectUserSid"]) where cache["src"]["event_data"]["SubjectUserSid"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4672"))'
          - 'set(body["winlog"]["logon"]["type"], cache["src"]["event_data"]["LogonType"]) where cache["src"]["event_data"]["LogonType"] != nil and (cache["src"]["event_data"]["LogonType"] != nil)'
          - 'set(body["winlog"]["logon"]["id"], cache["src"]["event_data"]["TargetLogonId"]) where cache["src"]["event_data"]["TargetLogonId"] != nil and (cache["src"]["event_data"]["TargetLogonId"] != nil)'
          - 'set(body["source"]["ip"], cache["src"]["event_data"]["IpAddress"]) where cache["src"]["event_data"]["IpAddress"] != nil and (cache["src"]["event_data"]["IpAddress"] != nil and IsMatch(cache["src"]["event_data"]["IpAddress"], "^[0-9a-fA-F:.]+$") and cache["src"]["event_data"]["IpAddress"] != "::1" and cache["src"]["event_data"]["IpAddress"] != "127.0.0.1")'
          - 'set(body["source"]["port"], Int(cache["src"]["event_data"]["IpPort"])) where cache["src"]["event_data"]["IpPort"] != nil and (cache["src"]["event_data"]["IpPort"] != nil and IsMatch(cache["src"]["event_data"]["IpPort"], "^[0-9]+$") and cache["src"]["event_data"]["IpPort"] != "0")'
          - 'set(body["source"]["domain"], cache["src"]["event_data"]["WorkstationName"]) where cache["src"]["event_data"]["WorkstationName"] != nil and (cache["src"]["event_data"]["WorkstationName"] != nil and cache["src"]["event_data"]["WorkstationName"] != "-")'
          - 'set(body["process"]["executable"], cache["src"]["event_data"]["ProcessName"]) where cache["src"]["event_data"]["ProcessName"] != nil and (body["winlog"]["channel"] == "Security" and (IsMatch(body["event"]["code"], "^(4624|4625|4648)$") and cache["src"]["event_data"]["ProcessName"] != "-"))'
          - 'set(body["event"]["category"], "process") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688")'
          - 'set(body["event"]["type"], "start") where body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688")'
          - 'set(body["process"]["executable"], cache["src"]["event_data"]["NewProcessName"]) where cache["src"]["event_data"]["NewProcessName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688"))'
          - 'set(body["process"]["command_line"], cache["src"]["event_data"]["CommandLine"]) where cache["src"]["event_data"]["CommandLine"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688" and cache["src"]["event_data"]["CommandLine"] != ""))'
          - 'set(body["process"]["parent"]["executable"], cache["src"]["event_data"]["ParentProcessName"]) where cache["src"]["event_data"]["ParentProcessName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688"))'
          - 'set(body["user"]["name"], cache["src"]["event_data"]["SubjectUserName"]) where cache["src"]["event_data"]["SubjectUserName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688"))'
          - 'set(body["user"]["domain"], cache["src"]["event_data"]["SubjectDomainName"]) where cache["src"]["event_data"]["SubjectDomainName"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688"))'
          - 'set(body["user"]["id"], cache["src"]["event_data"]["SubjectUserSid"]) where cache["src"]["event_data"]["SubjectUserSid"] != nil and (body["winlog"]["channel"] == "Security" and (body["event"]["code"] == "4688"))'
          - 'set(body["message"], cache["src"]["rendering_info"]["message"]) where cache["src"]["rendering_info"]["message"] != nil'
          - 'set(body["message"], cache["src"]["message"]) where body["message"] == nil and cache["src"]["message"] != nil'
          - 'set(body["log"]["level"], body["winlog"]["level"]) where body["winlog"]["level"] != nil'
          - 'set(body["@timestamp"], cache["src"]["system_time"]) where cache["src"]["system_time"] != nil'
          - 'set(body["event"]["created"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ"))'
          - 'set(body["host"]["name"], resource.attributes["host.name"]) where resource.attributes["host.name"] != nil'
          - 'set(body["agent"]["type"], resource.attributes["agent.type"]) where resource.attributes["agent.type"] != nil'
          - 'set(body["agent"]["name"], resource.attributes["agent.name"]) where resource.attributes["agent.name"] != nil'
          - 'set(body["agent"]["id"], resource.attributes["agent.id"]) where resource.attributes["agent.id"] != nil'
          - 'set(body["agent"]["version"], resource.attributes["agent.version"]) where resource.attributes["agent.version"] != nil'
          - 'set(body["data_stream"]["type"], "logs")'
          - 'set(body["data_stream"]["dataset"], "${env:GW_DATASET}")'
          - 'set(body["data_stream"]["namespace"], "default")'
          - 'set(body["event"]["dataset"], "${env:GW_DATASET}")'
          - 'set(body["labels"]["otel_gateway"], "${env:GW_NAME}")'
          - 'set(body["tags"], Split(attributes["tags"], ",")) where attributes["tags"] != nil'
          - 'set(body["tags"], Split(resource.attributes["tags"], ",")) where body["tags"] == nil and resource.attributes["tags"] != nil'
          - 'set(body["labels"]["environment"], attributes["environment"]) where attributes["environment"] != nil'
          - 'set(body["labels"]["environment"], resource.attributes["environment"]) where body["labels"]["environment"] == nil and resource.attributes["environment"] != nil'
          - 'set(body["snr"], attributes["snr"]) where attributes["snr"] != nil'
          - 'delete_matching_keys(attributes, ".*")'
```

### 7.7 Générateur — `otel-gateway/gen-transform.py`

```python
#!/usr/bin/env python3
"""Génère otel-gateway/gw-transform-winlogbeat.yaml (processeur transform/winlogbeat des gateways) à partir de la
transformation OTTL du lab (otel-opamp/otelcol-contrib-windows.yaml, transform/winlog, contexte log).

Différences avec la version « agent » du lab :
  - le document Winlogbeat est construit dans le body, en map IMBRIQUÉE (body["winlog"]["channel"]), et non
    en attributs à noms pointés : l'exportateur kafka (encoding raw) ne garde que le body, et Logstash
    reçoit directement des champs imbriqués (pas de de_dot) ;
  - le body d'origine (sortie du récepteur windows_event_log) est lu depuis cache["src"] ;
  - chaque instruction qui copie une valeur est protégée par « valeur != nil » : sinon OTTL crée un champ vide ;
  - agent.* et host.name viennent des attributs de ressource posés par l'agent (identité du poste émetteur) ;
  - data_stream.* posé ici : Logstash n'a plus qu'à transmettre (data_stream_auto_routing).

Usage : python3 otel-gateway/gen-transform.py > otel-gateway/gw-transform-winlogbeat.yaml
"""
import re
import sys
from pathlib import Path

LAB = Path(__file__).resolve().parent.parent
src = (LAB / "otel-opamp/otelcol-contrib-windows.yaml").read_text().splitlines()

# Instructions du contexte log de transform/winlog
start = next(i for i, l in enumerate(src) if l.strip() == "- context: log")
stmts = []
for l in src[start + 2:]:
    if not l.startswith("      - "):
        break
    stmts.append(l[len("      - "):])

PATH = re.compile(r'(?:cache\["src"\]|body)(?:\["[^"]+"\])+')


def attr_to_body(m):
    return "body" + "".join(f'["{k}"]' for k in m.group(1).split("."))


def convert(s):
    s = s.replace('body[', 'cache["src"][')                       # body source -> cache["src"]
    s = re.sub(r'attributes\["([^"]+)"\]', attr_to_body, s)       # attributs pointés -> body imbriqué
    return s


out = [
    'set(cache["src"], body)',
    'set(body, {})',
]
for s in stmts:
    if s.startswith('set(attributes["agent.') or s.startswith('set(attributes["event.dataset"]'):
        continue                                                   # posés plus bas (ressource / data_stream)
    if s.startswith('set(body, '):
        continue                                                   # message : traité plus bas
    c = convert(s)
    m = re.match(r'set\((.+?), (.+?)\)( where (.+))?$', c)
    target, value, cond = m.group(1), m.group(2), m.group(4)
    p = PATH.search(value)
    if p:                                                          # valeur lue dans l'événement : jamais nil
        guard = f"{p.group(0)} != nil"
        cond = guard if not cond else f"{guard} and ({cond})"
    out.append(f"set({target}, {value})" + (f" where {cond}" if cond else ""))

out += [
    # message : texte rendu par Windows (rendering_info.message), sinon message brut
    'set(body["message"], cache["src"]["rendering_info"]["message"]) where cache["src"]["rendering_info"]["message"] != nil',
    'set(body["message"], cache["src"]["message"]) where body["message"] == nil and cache["src"]["message"] != nil',
    'set(body["log"]["level"], body["winlog"]["level"]) where body["winlog"]["level"] != nil',
    # @timestamp = TimeCreated de l'événement, comme Winlogbeat (ISO 8601, 7 décimales, lu par le codec json de Logstash)
    'set(body["@timestamp"], cache["src"]["system_time"]) where cache["src"]["system_time"] != nil',
    'set(body["event"]["created"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ"))',
    # identité de l'agent émetteur : attributs de ressource posés par l'agent
    'set(body["host"]["name"], resource.attributes["host.name"]) where resource.attributes["host.name"] != nil',
    'set(body["agent"]["type"], resource.attributes["agent.type"]) where resource.attributes["agent.type"] != nil',
    'set(body["agent"]["name"], resource.attributes["agent.name"]) where resource.attributes["agent.name"] != nil',
    'set(body["agent"]["id"], resource.attributes["agent.id"]) where resource.attributes["agent.id"] != nil',
    'set(body["agent"]["version"], resource.attributes["agent.version"]) where resource.attributes["agent.version"] != nil',
    # destination : Logstash route sur data_stream.* (pool1-elasticsearch_out, data_stream_auto_routing)
    'set(body["data_stream"]["type"], "logs")',
    'set(body["data_stream"]["dataset"], "${env:GW_DATASET}")',
    'set(body["data_stream"]["namespace"], "default")',
    'set(body["event"]["dataset"], "${env:GW_DATASET}")',
    # trace de la gateway qui a traité l'événement
    'set(body["labels"]["otel_gateway"], "${env:GW_NAME}")',
    # champs ajoutés par l'agent (configotel-win-modif.yml, processeurs attributes et transform/snr), recopiés
    # dans le document avant la suppression des attributs ; absents des autres agents -> rien n'est écrit
    'set(body["tags"], Split(attributes["tags"], ",")) where attributes["tags"] != nil',
    'set(body["tags"], Split(resource.attributes["tags"], ",")) where body["tags"] == nil and resource.attributes["tags"] != nil',
    'set(body["labels"]["environment"], attributes["environment"]) where attributes["environment"] != nil',
    'set(body["labels"]["environment"], resource.attributes["environment"]) where body["labels"]["environment"] == nil and resource.attributes["environment"] != nil',
    'set(body["snr"], attributes["snr"]) where attributes["snr"] != nil',
    # rien d'autre ne part : l'exportateur kafka raw ignore les attributs, otlp_http les enverrait pour rien
    'delete_matching_keys(attributes, ".*")',
]

w = sys.stdout.write
w("# GÉNÉRÉ par otel-gateway/gen-transform.py depuis otel-opamp/otelcol-contrib-windows.yaml : ne pas modifier à la main.\n")
w("# Document Winlogbeat imbriqué dans le body (voir l'en-tête du générateur).\n")
w("processors:\n  transform/winlogbeat:\n    error_mode: ignore\n    log_statements:\n      - context: log\n        statements:\n")
for s in out:
    w("          - " + s.replace("'", "''").join(["'", "'"]) + "\n")
```

### 7.8 Capture des lots des agents — `otel-gateway/gw-a-capture.yaml`

Ajoutée à gw-a hors test de charge : copie sur disque des lots reçus des agents, tels quels (source de `replay.py`).

```yaml
# Ajouté à gw-a par run-gateways.sh, SAUF en test de charge (GW_DATASET_SUFFIX) : capture des lots reçus des agents,
# tels quels (avant transformation), pour les rejouer ensuite (otel-gateway/replay.py).
exporters:
  file/capture:
    path: /opt/otelcol-gw/capture/agent-batches.jsonl
    format: json
    rotation:
      max_megabytes: 200
      max_backups: 3
service:
  pipelines:
    logs/capture:
      receivers: [otlp]
      exporters: [file/capture]
```

### 7.9 Déploiement des gateways — `otel-gateway/run-gateways.sh`

```bash
#!/bin/bash
# Test des architectures A (agent → gateway → Kafka ← Logstash) et B (agent → gateway → Logstash) :
# déploie et (re)lance les deux gateways OTel Contrib sur la machine OrbStack otel-gateway.
#
#   ./otel-gateway/run-gateways.sh            # copie les configurations, valide, relance gw-a et gw-b
#   ./otel-gateway/run-gateways.sh stop       # arrête les deux gateways
#
# Prérequis (une fois) :
#   - /opt/otelcol-gw/bin/otelcol-contrib (0.166.0, linux arm64) ;
#   - /etc/otelcol-gw/certs/otel-gateway.{crt,key} : certificat serveur signé par la CA du lab
#     (elasticsearch-certutil, DNS otel-gateway.orb.local + IP) ;
#   - OTEL_GW_TOKEN dans .env : jeton bearer des agents (créé une fois, jamais affiché).
# Unités systemd TRANSITOIRES (systemd-run) : elles ne survivent pas à un redémarrage de la machine (test).
# GW_MODE=passthrough : relais, l'événement de l'agent est transmis tel quel (gw-transform-passthrough.yaml) ;
#   défaut winlogbeat : document Winlogbeat construit par la gateway (gw-transform-winlogbeat.yaml, généré).
# GOMAXPROCS=2 : chaque gateway est limitée à 2 cœurs, pour mesurer une capacité par vCPU.
# La gateway soc-lab (service otelcol-contrib, port 4317) doit être arrêtée : même port que gw-a.
set -euo pipefail
LAB_DIR="$(cd "$(dirname "$0")/.." && pwd)"
ORB="$(command -v orb || echo "$HOME/.orbstack/bin/orb")"
M=otel-gateway
r() { "$ORB" -m "$M" -u root "$@"; }

if [ "${1:-}" = stop ]; then
  r systemctl stop otelcol-gw-a otelcol-gw-b 2>/dev/null || true
  echo "gateways arrêtées"; exit 0
fi

TOKEN=$(grep '^OTEL_GW_TOKEN=' "$LAB_DIR/.env" | cut -d= -f2-)
[ -n "$TOKEN" ] || { echo "OTEL_GW_TOKEN absent de .env" >&2; exit 1; }

r systemctl is-active -q otelcol-contrib && { echo "La gateway soc-lab (otelcol-contrib) tourne : port 4317 pris." >&2; exit 1; }

echo "==> Configurations"
python3 "$LAB_DIR/otel-gateway/gen-transform.py" > "$LAB_DIR/otel-gateway/gw-transform-winlogbeat.yaml"
TRANSFORM=gw-transform-winlogbeat.yaml; PROC=transform/winlogbeat
[ "${GW_MODE:-winlogbeat}" = passthrough ] && { TRANSFORM=gw-transform-passthrough.yaml; PROC=transform/passthrough; }
echo "    mode ${GW_MODE:-winlogbeat} : $TRANSFORM ($PROC)"
r sh -c "cat > /etc/otelcol-gw/gw-transform-active.yaml" < "$LAB_DIR/otel-gateway/$TRANSFORM"
for f in gw-transform-snr.yaml gw-a-kafka.yaml gw-a-capture.yaml gw-b-logstash.yaml; do
  r sh -c "cat > /etc/otelcol-gw/$f" < "$LAB_DIR/otel-gateway/$f"
done
# Fichiers d'environnement (mode 600) : le jeton passe par l'entrée standard, jamais en argument
# GW_DATASET_SUFFIX (ex. _load) : data streams séparés pour le test de charge (otel-gateway/replay.py)
SUF="${GW_DATASET_SUFFIX:-}"
printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway-a\nGW_DATASET=windows.gw_kafka%s\nGW_DS_SUFFIX=_gw_kafka\nGW_TRANSFORM=%s\nGOMAXPROCS=2\n' "$TOKEN" "$SUF" "$PROC" |
  r sh -c 'umask 077; cat > /etc/otelcol-gw/gw-a.env'
printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway-b\nGW_DATASET=windows.gw_logstash%s\nGW_DS_SUFFIX=_gw_logstash\nGW_TRANSFORM=%s\nGOMAXPROCS=2\n' "$TOKEN" "$SUF" "$PROC" |
  r sh -c 'umask 077; cat > /etc/otelcol-gw/gw-b.env'

# Capture des lots des agents (gw-a) sauf en test de charge
CAP=""; [ -n "$SUF" ] || CAP="--config /etc/otelcol-gw/gw-a-capture.yaml"
extra() { [ "$1" = a-kafka ] && echo "$CAP"; true; }

echo "==> Validation"
for g in a-kafka b-logstash; do
  r sh -c "set -a; . /etc/otelcol-gw/gw-${g%%-*}.env; /opt/otelcol-gw/bin/otelcol-contrib validate \
    --config /etc/otelcol-gw/gw-transform-active.yaml --config /etc/otelcol-gw/gw-transform-snr.yaml --config /etc/otelcol-gw/gw-$g.yaml $(extra $g)" && echo "    gw-$g : valide"
done

echo "==> Démarrage"
for g in a-kafka b-logstash; do
  u=otelcol-gw-${g%%-*}
  r systemctl stop "$u" 2>/dev/null || true
  r systemctl reset-failed "$u" 2>/dev/null || true
  r systemd-run --unit="$u" --property=EnvironmentFile="/etc/otelcol-gw/gw-${g%%-*}.env" \
    --property=MemoryMax=2G /opt/otelcol-gw/bin/otelcol-contrib \
    --config /etc/otelcol-gw/gw-transform-active.yaml --config /etc/otelcol-gw/gw-transform-snr.yaml --config "/etc/otelcol-gw/gw-$g.yaml" $(extra $g) >/dev/null
done
sleep 5
for u in otelcol-gw-a otelcol-gw-b; do printf '    %s : %s\n' "$u" "$(r systemctl is-active "$u")"; done
r ss -ltn | awk '$4 ~ /:(4317|4318|5317|5318|8888|8889)$/ {print "    écoute " $4}'
```

### 7.10 Logstash, chemin A — `logstash/pipelines/pool1-gw_kafka_in.conf`

Réglages : par défaut (`pipeline.workers` 2, `queue.type` memory). Le bloc `if ![data_stream]` (marqué TEST) date de l'essai sans `transform/passthrough` ; il est sans effet tant que les messages portent `data_stream`.

```ruby
# Pipeline _IN du pool1 — test de l'architecture A : agent OTel Contrib → gateway OTel → Kafka ← Logstash.
# Topic windows-eventlog (conteneur kafka-lab), 1 message = 1 événement JSON déjà au format Winlogbeat, construit
# par la gateway (otel-gateway/gw-transform-winlogbeat.yaml), data_stream.* compris -> logs-windows.gw_kafka-default.
# Logstash ne transforme rien : lecture (codec json, qui lit aussi @timestamp), deux champs de traçabilité, envoi.
# Groupe de consommateurs commun à logstash-1 et logstash-2 : les 6 partitions sont réparties entre les deux nœuds.
# Lab : PLAINTEXT. Production : SASL_SSL (SCRAM), 1 compte consommateur.
input {
  kafka {
    id                => "gw_kafka"
    bootstrap_servers => "kafka-lab.orb.local:9092"
    topics            => ["windows-eventlog"]
    group_id          => "logstash-pool1-gw"
    consumer_threads  => 3
    auto_offset_reset => "earliest"
    codec             => json
  }
}

filter {
  # TEST 2026-12-04 (gateway A sans transform/passthrough) : le message n'a plus de data_stream.* -> destination par
  #   défaut = data stream de la vue « gateway A », au lieu de logs-generic-default. Sans effet quand data_stream existe.
  if ![data_stream] {
    mutate {
      add_field => {
        "[data_stream][type]"      => "logs"
        "[data_stream][dataset]"   => "windowseventlogreceiver_gw_kafka.otel"
        "[data_stream][namespace]" => "default"
      }
    }
  }
  mutate {
    remove_field => ["@version", "[event][original]"]
  }
  mutate {
    replace => {
      "[pipeline][name]" => "pool1-gw_kafka_in"
      "[logstash][pool]" => "${LS_POOL}"
    }
  }
}

output {
  pipeline {
    send_to => ["pool1-elasticsearch_out"]
  }
}
```

### 7.11 Logstash, chemin B — `logstash/pipelines/pool1-gw_http_in.conf`

Partie Ruby **en commentaire** depuis le 04/12 : un document par lot OTLP, dans `logs-windows.gw_http_raw-default`. Pour revenir à un document par événement : décommenter le Ruby et retirer le `mutate` qui fixe `data_stream`.

```ruby
# Pipeline _IN du pool1 — test de l'architecture B : agent OTel Contrib → gateway OTel → Logstash (sans Kafka).
# La gateway (otel-gateway/gw-b-logstash.yaml) envoie en OTLP/HTTP JSON (Contrib n'a pas d'exportateur logstash,
# Logstash n'a pas d'entrée OTLP) sur le port 5048. Une requête = un lot de 100 logRecords au plus ; le body de
# chaque logRecord est DÉJÀ le document Winlogbeat (imbriqué, data_stream.* compris) -> logs-windows.gw_logstash-default.
# Ce pipeline ne fait que déballer l'enveloppe OTLP : un événement par logRecord, créé à partir de son body.
# Pas de filtre split (copie de l'enveloppe entière par élément : mémoire en n², cause de l'OOM du 2026-11-25).
# Pas de TLS ni d'authentification sur 5048 (lab).
input {
  http {
    id                 => "gw_http"
    port               => 5048
    max_content_length => 10485760     # 10 Mo : protège le tas (512 Mo dans le lab)
  }
}

filter {
  # 2026-12-04 : partie ruby COMMENTÉE à la demande — réception « telle quelle », comme le chemin Kafka.
  #   Différence avec Kafka : la gateway B envoie une requête OTLP/HTTP par LOT. Sans le ruby, un événement Logstash =
  #   une enveloppe OTLP entière (resourceLogs[].scopeLogs[].logRecords[], jusqu'à 100 événements Windows), avec les
  #   champs ajoutés par l'entrée http (http.*, url.*, user_agent.*). L'enveloppe n'a pas de data_stream.* : elle est
  #   envoyée dans un data stream dédié, logs-windows.gw_http_raw-default.
  #   Pour revenir à un document par événement : décommenter le bloc ruby et retirer le mutate « data_stream » ci-dessous.
  # ruby {
  #   id   => "otlp_bodies"
  #   init => '
  #     def otlp_value(v)
  #       return nil if v.nil?
  #       if    v.key?("stringValue") then v["stringValue"]
  #       elsif v.key?("intValue")    then v["intValue"].to_i
  #       elsif v.key?("doubleValue") then v["doubleValue"].to_f
  #       elsif v.key?("boolValue")   then v["boolValue"]
  #       elsif v.key?("arrayValue")  then (v["arrayValue"]["values"] || []).map { |x| otlp_value(x) }
  #       elsif v.key?("kvlistValue") then
  #         h = {}
  #         (v["kvlistValue"]["values"] || []).each { |kv| h[kv["key"]] = otlp_value(kv["value"]) }
  #         h
  #       elsif v.key?("bytesValue")  then v["bytesValue"]
  #       else nil
  #       end
  #     end
  #   '
  #   code => '
  #     (event.get("resourceLogs") || []).each do |rl|
  #       (rl["scopeLogs"] || []).each do |sl|
  #         (sl["logRecords"] || []).each do |lr|
  #           doc = otlp_value(lr["body"])
  #           next unless doc.is_a?(Hash)
  #           new_event_block.call(LogStash::Event.new(doc))
  #         end
  #       end
  #     end
  #     event.cancel
  #   '
  # }

  mutate {
    replace => {
      "[data_stream][type]"      => "logs"
      "[data_stream][dataset]"   => "windows.gw_http_raw"
      "[data_stream][namespace]" => "default"
    }
  }
  mutate {
    remove_field => ["@version", "[event][original]"]
  }
  mutate {
    replace => {
      "[pipeline][name]" => "pool1-gw_http_in"
      "[logstash][pool]" => "${LS_POOL}"
    }
  }
}

output {
  pipeline {
    send_to => ["pool1-elasticsearch_out"]
  }
}
```

Réglages — `logstash/pipelines/pool1-gw_http_in.settings.json` (**indispensables** avec le Ruby, voir « Cas B : plantage mémoire de Logstash ») :

```json
{
  "pipeline.workers": 1,
  "pipeline.batch.size": 2,
  "queue.type": "memory"
}
```

### 7.12 Sortie Elasticsearch commune — `logstash/pipelines/per-pool/elasticsearch_out.conf` (existante, inchangée)

```ruby
# MODÈLE par pool : déployé en "<pool>-elasticsearch_out" pour chaque pool de LS_POOLS
# (@POOL@ remplacé par le nom du pool). Ne tourne donc que sur les nœuds du pool.
#
# Pipeline _OUT du pool : unique point d'écriture vers Elasticsearch, alimenté par
# les pipelines *_in du même pool via pipeline-to-pipeline (adresse virtuelle, en
# mémoire, dans la même instance Logstash).
#
# La destination n'est pas codée ici : chaque pipeline _in renseigne
# [data_stream][type|dataset|namespace] et l'output route l'événement vers
# <type>-<dataset>-<namespace>.
input {
  pipeline {
    address => "@POOL@-elasticsearch_out"
  }
}

output {
  elasticsearch {
    hosts => ["https://es01.elk-lab.orb.local:9200", "https://es02.elk-lab.orb.local:9200", "https://es03.elk-lab.orb.local:9200"]
    user => "logstash_internal"
    password => "${LS_WRITER_PASSWORD}"
    ssl_enabled => true
    ssl_certificate_authorities => ["/DATA/logstash/config/certs/ca.crt"]
    data_stream => true
    data_stream_auto_routing => true
  }
}
```

Réglages — `logstash/pipelines/per-pool/elasticsearch_out.settings.json` (file persistée : les événements déjà acceptés survivent à un plantage de Logstash) :

```json
{
  "pipeline.workers": 2,
  "queue.type": "persisted",
  "queue.max_bytes": "256mb"
}
```

### 7.13 Installation de l'agent sous SYSTEM — `windows/contrib-gw-setup-admin.ps1`

```powershell
# Test des architectures A / B : agent OTel Collector Contrib sur win11-elk, sous SYSTEM (lecture de Security).
# À lancer UNE FOIS dans la VM, dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-setup-admin.ps1
#
# Prérequis (déposés depuis le Mac par windows/winrun.sh) :
#   C:\elk\agent-contrib-windows.yaml   configuration de l'agent (otel-gateway/agent-contrib-windows.yaml)
#   C:\elk\gw.token                     jeton bearer des gateways (supprimé de C:\elk après copie)
#   C:\elk\proc-sampler.ps1             mesure des processus, qui reconnaît maintenant C:\otelcol-contrib\
#   C:\otelcol-contrib\otelcol-contrib.exe et ca.crt (déjà installés)
#
# Ce que fait le script :
#   1. valide la configuration ; copie configuration et jeton dans C:\otelcol-contrib (jeton : SYSTEM en lecture,
#      Administrateurs) ;
#   2. tâche planifiée « otelcol-contrib-gw » (SYSTEM, au démarrage, relancée en cas d'échec), démarrage ;
#   3. met à jour proc-sampler et relance sa tâche ;
#   4. vérification après 60 s.
# Retour arrière : Stop-ScheduledTask otelcol-contrib-gw ; Unregister-ScheduledTask otelcol-contrib-gw -Confirm:$false
$ErrorActionPreference = 'Stop'
$dir = 'C:\otelcol-contrib'
$exe = "$dir\otelcol-contrib.exe"
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')) {
  throw "Lancer ce script dans un PowerShell « Exécuter en tant qu'administrateur »." }
foreach ($f in 'C:\elk\agent-contrib-windows.yaml', 'C:\elk\gw.token', 'C:\elk\proc-sampler.ps1', $exe, "$dir\ca.crt") {
  if (-not (Test-Path $f)) { throw "Fichier absent : $f" } }

"==> 1. Configuration et jeton"
& $exe validate --config 'C:\elk\agent-contrib-windows.yaml'
if ($LASTEXITCODE -ne 0) { throw "Configuration invalide : rien n'a été modifié." }
Copy-Item 'C:\elk\agent-contrib-windows.yaml' "$dir\agent-gw.yaml" -Force
Copy-Item 'C:\elk\gw.token' "$dir\gw.token" -Force
icacls "$dir\gw.token" /inheritance:r /grant:r 'SYSTEM:(R)' '*S-1-5-32-544:(F)' | Out-Null
Remove-Item 'C:\elk\gw.token' -Force
# Script lancé par la tâche : sortie du collecteur dans agent-gw.log
Set-Content "$dir\run-agent-gw.ps1" -Encoding UTF8 -Value @"
& '$exe' --config '$dir\agent-gw.yaml' *>> '$dir\agent-gw.log'
"@
"    configuration : $dir\agent-gw.yaml ; jeton : $dir\gw.token (SYSTEM, Administrateurs)"

"==> 2. Tâche planifiée otelcol-contrib-gw (SYSTEM)"
$a = New-ScheduledTaskAction -Execute powershell.exe -Argument "-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File $dir\run-agent-gw.ps1"
$t = New-ScheduledTaskTrigger -AtStartup
$p = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$s = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1) `
       -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -MultipleInstances IgnoreNew -StartWhenAvailable
Register-ScheduledTask -TaskName otelcol-contrib-gw -Action $a -Trigger $t -Principal $p -Settings $s -Force |
  Select-Object TaskName, State, @{n='User';e={$_.Principal.UserId}}
Start-ScheduledTask -TaskName otelcol-contrib-gw

"==> 3. proc-sampler (mesure, reconnaît otelcol-contrib)"
Copy-Item 'C:\elk\proc-sampler.ps1' 'C:\proc-sampler\proc-sampler.ps1' -Force
Stop-ScheduledTask -TaskName proc-sampler -ErrorAction SilentlyContinue
Start-Sleep 2
Start-ScheduledTask -TaskName proc-sampler

"==> 4. Vérification (60 s)"
Start-Sleep 60
"    tâche otelcol-contrib-gw : $((Get-ScheduledTask -TaskName otelcol-contrib-gw).State)"
"    tâche proc-sampler       : $((Get-ScheduledTask -TaskName proc-sampler).State)"
$proc = Get-Process otelcol-contrib -ErrorAction SilentlyContinue
"    processus otelcol-contrib : $(if ($proc) { 'pid ' + ($proc.Id -join ',') } else { 'ABSENT' })"
try {
  $m = (Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics -TimeoutSec 5).Content -split "`n"
  $m | Where-Object { $_ -match '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records' } | ForEach-Object { "    $_" }
} catch { "    métriques indisponibles : $($_.Exception.Message)" }
"    dernières erreurs du collecteur :"
Get-Content "$dir\agent-gw.log" -Tail 300 -ErrorAction SilentlyContinue | Select-String -Pattern '\berror\b' | Select-Object -Last 5 |
  ForEach-Object { "      $($_.Line.Substring(0, [Math]::Min(250, $_.Line.Length)))" }
"Terminé."
```

### 7.14 Changement de configuration de l'agent — `windows/contrib-gw-apply-admin.ps1`

```powershell
# Remplace la configuration de l'agent OTel Contrib de win11-elk (tâche SYSTEM « otelcol-contrib-gw ») et le relance.
# À lancer dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-apply-admin.ps1                       # C:\elk\configotel-win-modif.yml
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-apply-admin.ps1 -Config C:\elk\autre.yml
#
# 1. valide la nouvelle configuration (rien n'est modifié si elle est invalide) ;
# 2. sauvegarde C:\otelcol-contrib\agent-gw.yaml en agent-gw.yaml.bak-<date>, copie la nouvelle ;
# 3. arrête la tâche et le collecteur, relance la tâche ;
# 4. vérification après 45 s (tâche, processus, compteurs reçus / envoyés, erreurs récentes).
# Retour arrière : relancer ce script avec -Config C:\otelcol-contrib\agent-gw.yaml.bak-<date>
param([string]$Config = 'C:\elk\configotel-win-modif.yml')
$ErrorActionPreference = 'Stop'
$dir = 'C:\otelcol-contrib'
$exe = "$dir\otelcol-contrib.exe"
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')) {
  throw "Lancer ce script dans un PowerShell « Exécuter en tant qu'administrateur »." }
foreach ($f in $Config, $exe, "$dir\gw.token", "$dir\ca.crt") { if (-not (Test-Path $f)) { throw "Fichier absent : $f" } }

"==> 1. Validation de $Config"
& $exe validate --config $Config
if ($LASTEXITCODE -ne 0) { throw "Configuration invalide : rien n'a été modifié." }

"==> 2. Remplacement"
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'
Copy-Item "$dir\agent-gw.yaml" "$dir\agent-gw.yaml.bak-$stamp" -Force
Copy-Item $Config "$dir\agent-gw.yaml" -Force
"    ancienne configuration : agent-gw.yaml.bak-$stamp"

"==> 3. Redémarrage"
Stop-ScheduledTask -TaskName otelcol-contrib-gw -ErrorAction SilentlyContinue
Get-Process otelcol-contrib -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep 3
Start-ScheduledTask -TaskName otelcol-contrib-gw

"==> 4. Vérification (45 s)"
Start-Sleep 45
"    tâche : $((Get-ScheduledTask -TaskName otelcol-contrib-gw).State)"
$proc = Get-Process otelcol-contrib -ErrorAction SilentlyContinue
"    processus : $(if ($proc) { 'pid ' + ($proc.Id -join ',') } else { 'ABSENT' })"
try {
  $m = (Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics -TimeoutSec 5).Content -split "`n"
  $m | Where-Object { $_ -match '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records' } | ForEach-Object { "    $_" }
} catch { "    métriques indisponibles : $($_.Exception.Message)" }
# Erreurs du lancement en cours seulement : agent-gw.log n'est jamais vidé (chaque lancement ajoute à la suite),
# on ne garde que les lignes après le dernier « Everything is ready ». Une entrée du journal tient sur plusieurs
# lignes (retour à la ligne de PowerShell) : on affiche la ligne horodatée qui précède chaque erreur.
$log = @(Get-Content "$dir\agent-gw.log" -Tail 5000 -ErrorAction SilentlyContinue)
$ready = @(0..([Math]::Max(0, $log.Count - 1)) | Where-Object { $log[$_] -match 'Everything is ready' })
if ($ready.Count -eq 0) {
  "    collecteur pas (encore) prêt : aucune ligne « Everything is ready » dans le journal"
} else {
  $from = $ready[-1]
  "    démarré : $($log[$from].Substring(0, [Math]::Min(29, $log[$from].Length)))"
  $err = @(($from + 1)..([Math]::Max($from + 1, $log.Count - 1)) | Where-Object { $_ -lt $log.Count -and $log[$_] -match '"error"|\terror\t' })
  "    erreurs depuis ce démarrage : $($err.Count)"
  $err | Select-Object -Last 5 | ForEach-Object {
    $t = $_; while ($t -gt $from -and $log[$t] -notmatch '^\d{4}-\d{2}-\d{2}T') { $t-- }
    "      $($log[$t].Substring(0, [Math]::Min(29, $log[$t].Length)))  $($log[$_].Trim().Substring(0, [Math]::Min(200, $log[$_].Trim().Length)))"
  }
}
"Terminé."
```

### 7.15 Agent du premier test A/B (historique) — `otel-gateway/agent-contrib-windows.yaml`

```yaml
# Agent OpenTelemetry Collector Contrib 0.166.0 sur win11-elk — test des architectures A et B.
# Déployé dans C:\otelcol-contrib\agent-gw.yaml, tâche planifiée SYSTEM « otelcol-contrib-gw »
# (windows/contrib-gw-setup-admin.ps1). SYSTEM : lecture du journal Security.
#
# Rôle de l'agent (léger, configuration stable) : lire, résoudre les SID, poser l'identité du poste
# (host.name, agent.*) en attributs de ressource, garder signet et file d'envoi sur disque, envoyer.
# Le format Winlogbeat est construit par la gateway (otel-gateway/gw-transform-winlogbeat.yaml).
#
# Pour le test, l'agent envoie les MÊMES événements aux deux gateways (comparaison champ à champ A / B / Winlogbeat) :
#   otlp_grpc/gw_a -> otel-gateway:4317 -> Kafka          -> Logstash -> logs-windows.gw_kafka-default
#   otlp_grpc/gw_b -> otel-gateway:5317 -> Logstash (http) ->            logs-windows.gw_logstash-default
# En production, un agent n'a qu'un exportateur (la VIP des gateways).
#
# Sécurité : TLS côté serveur seulement (CA du lab), AUCUN certificat client ; jeton bearer lu dans
# C:\otelcol-contrib\gw.token (lisible par SYSTEM et Administrateurs seulement).
# La VM ne résout pas *.orb.local : adresse IP + server_name_override (nom du certificat).
# agent.id : 57540d5f-35c7-4c70-8c73-9fb2f42dfe1a
extensions:
  file_storage/agent:
    directory: C:\otelcol-contrib\storage-gw
    create_directory: true
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

receivers:
  windows_event_log/application:
    channel: Application
    start_at: beginning
    storage: file_storage/agent
    resolve_sids: { enabled: true }
  windows_event_log/system:
    channel: System
    start_at: beginning
    storage: file_storage/agent
    resolve_sids: { enabled: true }
  windows_event_log/powershell:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: beginning
    storage: file_storage/agent
    resolve_sids: { enabled: true }
  windows_event_log/security:
    channel: Security
    start_at: beginning
    storage: file_storage/agent
    resolve_sids: { enabled: true }

processors:
  resource/agent:
    attributes:
      - { key: host.name,     value: "${env:COMPUTERNAME}", action: upsert }
      - { key: agent.type,    value: otelcol-contrib, action: upsert }
      - { key: agent.name,    value: "${env:COMPUTERNAME}", action: upsert }
      - { key: agent.id,      value: 57540d5f-35c7-4c70-8c73-9fb2f42dfe1a, action: upsert }
      - { key: agent.version, value: 0.166.0, action: upsert }
  transform/agent:
    error_mode: ignore
    log_statements:
      - context: resource
        statements:
          - set(attributes["host.name"], ToLowerCase(attributes["host.name"]))
  batch/agent:
    send_batch_size: 500
    send_batch_max_size: 1000
    timeout: 2s

exporters:
  otlp_grpc/gw_a:
    endpoint: 192.168.139.138:4317
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    sending_queue: { enabled: true, storage: file_storage/agent }
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }
  otlp_grpc/gw_b:
    endpoint: 192.168.139.138:5317
    tls: *tls
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    sending_queue: { enabled: true, storage: file_storage/agent }
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/agent, bearertokenauth/gw]
  pipelines:
    logs:
      receivers:
        - windows_event_log/application
        - windows_event_log/system
        - windows_event_log/powershell
        - windows_event_log/security
      processors: [resource/agent, transform/agent, batch/agent]
      exporters: [otlp_grpc/gw_a, otlp_grpc/gw_b]
  telemetry:
    logs:
      level: info
    metrics:
      level: basic
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
```

### 7.16 Test de charge — `otel-gateway/replay.py`

```python
#!/usr/bin/env python3
"""Test de charge des gateways : rejoue les lots OTLP réellement envoyés par l'agent Windows (capturés par gw-a
dans /opt/otelcol-gw/capture/agent-batches.jsonl, une requête ExportLogsServiceRequest JSON par ligne) vers
l'entrée OTLP/HTTP d'une gateway, en TLS avec le jeton des agents. À lancer SUR la machine otel-gateway (root) :

  python3 replay.py --port 4318 --repeat 3 --concurrency 4     # gateway A
  python3 replay.py --port 5318 --repeat 3 --concurrency 4     # gateway B

Affiche le nombre d'enregistrements envoyés, la durée, le débit et les refus (HTTP != 200).
"""
import argparse
import http.client
import json
import queue
import ssl
import threading
import time

ap = argparse.ArgumentParser()
ap.add_argument("--port", type=int, required=True)
ap.add_argument("--file", default="/opt/otelcol-gw/capture/agent-batches.jsonl")
ap.add_argument("--repeat", type=int, default=1)
ap.add_argument("--concurrency", type=int, default=4)
ap.add_argument("--env", default="/etc/otelcol-gw/gw-a.env", help="fichier contenant GW_TOKEN=")
ap.add_argument("--ca", default="/etc/otelcol-contrib/certs/ca.crt")
a = ap.parse_args()

token = next(l.split("=", 1)[1].strip() for l in open(a.env) if l.startswith("GW_TOKEN="))
lines = open(a.file, "rb").read().splitlines()
counts = [sum(len(s["logRecords"]) for r in json.loads(l)["resourceLogs"] for s in r["scopeLogs"]) for l in lines]
work = queue.Queue()
for _ in range(a.repeat):
    for i in range(len(lines)):
        work.put(i)

ctx = ssl.create_default_context(cafile=a.ca)
stats = {"sent": 0, "refused": 0, "errors": {}}
lock = threading.Lock()


def worker():
    conn = http.client.HTTPSConnection("otel-gateway.orb.local", a.port, context=ctx, timeout=120)
    while True:
        try:
            i = work.get_nowait()
        except queue.Empty:
            return
        for attempt in range(20):
            try:
                conn.request("POST", "/v1/logs", body=lines[i], headers={
                    "Content-Type": "application/json", "Authorization": "Bearer " + token})
                r = conn.getresponse()
                r.read()
            except Exception as e:                         # connexion coupée : on rouvre et on réessaie
                conn = http.client.HTTPSConnection("otel-gateway.orb.local", a.port, context=ctx, timeout=120)
                code = type(e).__name__
            else:
                code = r.status
                if code == 200:
                    with lock:
                        stats["sent"] += counts[i]
                    break
            with lock:
                stats["errors"][str(code)] = stats["errors"].get(str(code), 0) + 1
            time.sleep(1)                                  # 429/503 : la gateway applique la contre-pression
        else:
            with lock:
                stats["refused"] += counts[i]


t0 = time.time()
th = [threading.Thread(target=worker) for _ in range(a.concurrency)]
for t in th:
    t.start()
for t in th:
    t.join()
dt = time.time() - t0
print(json.dumps({"port": a.port, "records_sent": stats["sent"], "records_refused": stats["refused"],
                  "seconds": round(dt, 1), "records_per_sec": round(stats["sent"] / dt), "retries": stats["errors"]}))
```

### 7.17 Comparaison des champs — `otel-gateway/compare-fields.py`

```python
#!/usr/bin/env python3
"""Compare champ par champ deux data streams sur les mêmes événements Windows (clé : winlog.channel + winlog.record_id).

  python3 otel-gateway/compare-fields.py logs-windows.gw_kafka-default logs-windows.gw_logstash-default
  python3 otel-gateway/compare-fields.py logs-windows.gw_kafka-default logs-windows.winlogbeat-default

Pour chaque champ (chemin aplati) : présent seulement d'un côté, ou présent des deux côtés avec des valeurs
différentes. Les champs propres au transport (data_stream, pipeline.name, labels.otel_gateway…) sont listés à part.
Mot de passe elastic lu dans .env (jamais affiché).
"""
import base64
import json
import ssl
import sys
import urllib.request
from collections import Counter
from pathlib import Path

LAB = Path(__file__).resolve().parent.parent
PW = next(l.split("=", 1)[1].strip() for l in open(LAB / ".env") if l.startswith("ELASTIC_PASSWORD="))
AUTH = "Basic " + base64.b64encode(f"elastic:{PW}".encode()).decode()
CTX = ssl.create_default_context(cafile=str(LAB / "certs/ca.crt"))
TRANSPORT = ("data_stream.", "event.dataset", "pipeline.name", "labels.otel_gateway", "logstash.pool", "@version",
             "agent.", "event.created", "event.ingested", "input.type", "ecs.version", "labels.inventory_hostname")


def es(path, body=None):
    req = urllib.request.Request("https://localhost:9200" + path, method="POST" if body else "GET",
                                 data=json.dumps(body).encode() if body else None,
                                 headers={"Authorization": AUTH, "Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req, context=CTX))


def flat(d, p=""):
    out = {}
    for k, v in d.items():
        key = p + k
        if isinstance(v, dict):
            out.update(flat(v, key + "."))
        else:
            out[key] = v
    return out


def load(index):
    docs, r = {}, es(f"/{index}/_search?scroll=2m", {"size": 2000, "sort": ["_doc"]})
    while r["hits"]["hits"]:
        for h in r["hits"]["hits"]:
            s = h["_source"]
            w = s.get("winlog", {})
            if "channel" in w and "record_id" in w:
                docs.setdefault((w["channel"], str(w["record_id"])), flat(s))
        r = es("/_search/scroll", {"scroll": "2m", "scroll_id": r["_scroll_id"]})
    return docs


def norm(v):
    if isinstance(v, list):
        return sorted(json.dumps(x, sort_keys=True) for x in v)
    return str(v)


a_name, b_name = sys.argv[1], sys.argv[2]
A, B = load(a_name), load(b_name)
common = sorted(set(A) & set(B))
only_a, only_b, diff, both = Counter(), Counter(), Counter(), Counter()
examples = {}
for k in common:
    a, b = A[k], B[k]
    for f in set(a) | set(b):
        if f in a and f not in b:
            only_a[f] += 1
        elif f in b and f not in a:
            only_b[f] += 1
        else:
            both[f] += 1
            if norm(a[f]) != norm(b[f]):
                diff[f] += 1
                examples.setdefault(f, (k, a[f], b[f]))

is_t = lambda f: f.startswith(TRANSPORT)
print(f"{a_name} : {len(A)} événements ; {b_name} : {len(B)} ; communs : {len(common)}")
for title, c in ((f"présents seulement dans {a_name}", only_a), (f"présents seulement dans {b_name}", only_b)):
    real = [(f, n) for f, n in c.most_common() if not is_t(f)]
    print(f"\n== {title} : {len(real)} champs (hors transport)")
    for f, n in real[:60]:
        print(f"   {n:6d}  {f}")
    if len(real) > 60:
        print(f"   … {len(real) - 60} autres")
print(f"\n== valeurs différentes (hors transport)")
for f, n in diff.most_common():
    if not is_t(f):
        k, va, vb = examples[f]
        print(f"   {n:6d}/{both[f]:<6d} {f}   ex. {k[0]}/{k[1]} : {str(va)[:60]!r} ≠ {str(vb)[:60]!r}")
print(f"\n== transport (attendus) : " + ", ".join(sorted({f for f in list(only_a) + list(only_b) + list(diff) if is_t(f)})))
```

### 7.18 Source du mode Winlogbeat — `otel-opamp/otelcol-contrib-windows.yaml`

Configuration Contrib du premier test du lab (envoi direct en OTLP/HTTP vers Logstash, abandonné) ; `gen-transform.py` en lit la transformation `transform/winlog` (contexte log) pour produire `gw-transform-winlogbeat.yaml`.

```yaml
# OpenTelemetry Collector Contrib 0.166.0 (distribution communautaire, sans composant Elastic) sur win11-elk.
# Même configuration que le collecteur EDOT (otel-opamp/otel-opamp-windows.yaml) pour comparer :
#   - mêmes 4 journaux (windows_event_log), même transformation Winlogbeat (transform/winlog, OTTL), même OpAMP vers Fleet ;
#   - sortie vers Logstash : Contrib n'a pas d'exportateur « logstash » (protocole Beats, propre à Elastic), donc
#     OTLP/HTTP en JSON vers l'entrée http de Logstash (pipeline pool1-otlp_in, port 5047, logstash-1), qui découpe
#     l'enveloppe OTLP et écrit dans logs-windows.eventlog_contrib-default ;
#   - mapping.mode retiré : option supprimée dans Contrib 0.166 (EDOT 9.5.4 l'ignorait) ; le mode ecs reste choisi par
#     l'attribut de scope elastic.mapping.mode, sans effet ici puisque les journaux ne vont plus à l'exportateur elasticsearch ;
#   - télémétrie du collecteur sur 127.0.0.1:14317 (4317 est pris par EDOT).
# Installé dans C:\otelcol-contrib, tâche planifiée « otelcol-contrib » (SYSTEM, au démarrage) : windows/contrib-setup-admin.ps1.
# Secrets : C:\otel-opamp\env.ps1 (mêmes clés OPAMP_API_KEY / ES_API_KEY que le collecteur EDOT), chargé par run-contrib.ps1.
# instance_uid OpAMP = agent.id : 6b71865e-68b1-404b-87e2-87ac76d90848
extensions:
  opamp:
    server:
      http:
        endpoint: https://192.168.138.6:8220/v1/opamp
        headers:
          Authorization: ApiKey ${env:OPAMP_API_KEY}
        tls:
          ca_file: C:\otelcol-contrib\ca.crt
          server_name_override: fleet-server.orb.local
    instance_uid: 6b71865e-68b1-404b-87e2-87ac76d90848
    agent_description:
      non_identifying_attributes:
        elastic.collector.group_name: Windows lab
        elastic.collector.group: windows-lab
        elastic.display.name: ${env:COMPUTERNAME}
        config.name: otelcol-contrib-windows
        config.description: OTel Collector Contrib 0.166.0 on Windows 11 (comparison with EDOT and Winlogbeat)
        tags: windows,contrib-test
        deployment.environment.name: lab
  file_storage/eventlog:
    directory: C:\otelcol-contrib\storage
    create_directory: true
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:14317
  windows_event_log/application:
    channel: Application
    start_at: beginning
    storage: file_storage/eventlog
  windows_event_log/system:
    channel: System
    start_at: beginning
    storage: file_storage/eventlog
  windows_event_log/powershell:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: beginning
    storage: file_storage/eventlog
  windows_event_log/security:
    channel: Security
    start_at: beginning
    storage: file_storage/eventlog
    ignore_channel_errors: true
processors:
  resource/eventlog:
    attributes:
    - key: data_stream.dataset
      value: windows.eventlog_contrib
      action: upsert
    - key: host.name
      value: ${env:COMPUTERNAME}
      action: upsert
    - key: deployment.environment.name
      value: lab
      action: upsert
  transform/winlog:
    error_mode: ignore
    log_statements:
    - context: resource
      statements:
      - set(attributes["host.name"], ToLowerCase(attributes["host.name"]))
    - context: scope
      statements:
      - set(attributes["elastic.mapping.mode"], "ecs")
    - context: log
      statements:
      - set(attributes["agent.type"], "otelcol-contrib")
      - set(attributes["agent.name"], "${env:COMPUTERNAME}")
      - set(attributes["agent.id"], "6b71865e-68b1-404b-87e2-87ac76d90848")
      - set(attributes["agent.version"], "0.166.0")
      - set(attributes["winlog.api"], "wineventlog")
      - set(attributes["winlog.channel"], body["channel"])
      - set(attributes["winlog.computer_name"], body["computer"])
      - set(attributes["winlog.event_id"], String(body["event_id"]["id"]))
      - set(attributes["winlog.record_id"], String(body["record_id"]))
      - set(attributes["winlog.provider_name"], body["provider"]["name"])
      - set(attributes["winlog.provider_guid"], body["provider"]["guid"]) where body["provider"]["guid"] != nil and body["provider"]["guid"] != ""
      - set(attributes["winlog.event_source"], body["provider"]["event_source"]) where body["provider"]["event_source"] != nil and body["provider"]["event_source"] != ""
      - set(attributes["winlog.process.pid"], Int(body["execution"]["process_id"])) where body["execution"]["process_id"] != nil
      - set(attributes["winlog.process.thread.id"], Int(body["execution"]["thread_id"])) where body["execution"]["thread_id"] != nil
      - set(attributes["winlog.activity_id"], body["correlation"]["activity_id"]) where body["correlation"]["activity_id"] != nil
      - set(attributes["winlog.related_activity_id"], body["correlation"]["related_activity_id"]) where body["correlation"]["related_activity_id"] != nil
      - set(attributes["winlog.user.identifier"], body["security"]["user_id"]) where body["security"]["user_id"] != nil
      - set(attributes["winlog.version"], Int(body["version"])) where body["version"] != nil and body["version"] != ""
      - set(attributes["winlog.time_created"], body["system_time"])
      - set(attributes["winlog.opcode"], body["opcode"]) where body["opcode"] != nil and body["opcode"] != ""
      - set(attributes["winlog.opcode"], body["rendering_info"]["opcode"]) where body["rendering_info"]["opcode"] != nil and body["rendering_info"]["opcode"] != ""
      - set(attributes["winlog.keywords"], body["keywords"]) where IsString(body["keywords"]) and body["keywords"] != "" and not IsMatch(body["keywords"], "^0x")
      - set(attributes["winlog.keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"]) and body["rendering_info"]["keywords"] != ""
      - set(attributes["winlog.keywords"], body["rendering_info"]["keywords"]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
      - set(attributes["winlog.level"], ToLowerCase(body["level"])) where body["level"] != nil and body["level"] != ""
      - set(attributes["winlog.level"], ToLowerCase(body["rendering_info"]["level"])) where body["rendering_info"]["level"] != nil and body["rendering_info"]["level"] != ""
      - set(attributes["winlog.level"], "critical") where attributes["winlog.level"] == "1"
      - set(attributes["winlog.level"], "error") where attributes["winlog.level"] == "2"
      - set(attributes["winlog.level"], "warning") where attributes["winlog.level"] == "3"
      - set(attributes["winlog.level"], "information") where attributes["winlog.level"] == "4" or attributes["winlog.level"] == "0"
      - set(attributes["winlog.level"], "verbose") where attributes["winlog.level"] == "5"
      - set(attributes["winlog.event_data"], body["event_data"]) where body["event_data"] != nil
      - set(attributes["winlog.user_data"], body["user_data"]) where body["user_data"] != nil
      - set(attributes["event.kind"], "event")
      - set(attributes["event.module"], "windows")
      - set(attributes["event.code"], attributes["winlog.event_id"])
      - set(attributes["event.provider"], attributes["winlog.provider_name"])
      - set(attributes["event.dataset"], "windows.eventlog_contrib")
      - set(attributes["event.action"], "logged-in") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4624")
      - set(attributes["event.action"], "logon-failed") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4625")
      - set(attributes["event.action"], "logged-out") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4634" or attributes["event.code"] == "4647")
      - set(attributes["event.action"], "logged-in-explicit") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4648")
      - set(attributes["event.action"], "logged-in-special") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4672")
      - set(attributes["event.action"], "created-process") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["event.action"], "exited-process") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4689")
      - set(attributes["event.action"], "added-user-account") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4720")
      - set(attributes["event.action"], "modified-user-account") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4738")
      - set(attributes["event.action"], "deleted-user-account") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4726")
      - set(attributes["event.action"], "added-member-to-group") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4732" or attributes["event.code"] == "4728")
      - set(attributes["event.action"], "removed-member-from-group") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4733" or attributes["event.code"] == "4729")
      - set(attributes["event.action"], "locked-out-user-account") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4740")
      - set(attributes["event.action"], "group-membership-enumerated") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4798")
      - set(attributes["event.action"], "user-member-enumerated") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4799")
      - set(attributes["event.action"], "audit-log-cleared") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "1102")
      - set(attributes["event.action"], "changed-audit-config") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4719" or attributes["event.code"] == "4907")
      - set(attributes["event.action"], "credential-manager-read") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "5379")
      - set(attributes["event.action"], "system-time-changed") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4616")
      - set(attributes["event.action"], "password-hash-check") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4797")
      - set(attributes["event.action"], "key-file-operation") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "5058")
      - set(attributes["event.action"], "cryptographic-operation") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "5061")
      - set(attributes["event.action"], "credential-manager-read") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "5382")
      - set(attributes["event.outcome"], "success") where attributes["winlog.channel"] == "Security" and IsMatch(String(attributes["winlog.keywords"]), "Audit Success")
      - set(attributes["event.outcome"], "failure") where attributes["winlog.channel"] == "Security" and IsMatch(String(attributes["winlog.keywords"]), "Audit Failure")
      - set(attributes["event.outcome"], "failure") where IsMatch(attributes["event.code"], "^(4625|4771|4777)$") and attributes["winlog.channel"] == "Security"
      - set(severity_text, attributes["winlog.level"]) where attributes["winlog.level"] != nil
      - set(attributes["ecs.version"], "8.17.0")
      - set(attributes["event.category"], "authentication") where attributes["winlog.channel"] == "Security" and (IsMatch(attributes["event.code"], "^(4624|4625|4634|4647|4648|4672)$"))
      - set(attributes["user.name"], body["event_data"]["TargetUserName"]) where attributes["winlog.channel"] == "Security" and (IsMatch(attributes["event.code"], "^(4624|4625|4634|4647|4648)$"))
      - set(attributes["user.domain"], body["event_data"]["TargetDomainName"]) where attributes["winlog.channel"] == "Security" and (IsMatch(attributes["event.code"], "^(4624|4625|4634|4647|4648)$"))
      - set(attributes["user.id"], body["event_data"]["TargetUserSid"]) where attributes["winlog.channel"] == "Security" and (IsMatch(attributes["event.code"], "^(4624|4625|4634|4647)$"))
      - set(attributes["user.name"], body["event_data"]["SubjectUserName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4672")
      - set(attributes["user.domain"], body["event_data"]["SubjectDomainName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4672")
      - set(attributes["user.id"], body["event_data"]["SubjectUserSid"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4672")
      - set(attributes["winlog.logon.type"], body["event_data"]["LogonType"]) where body["event_data"]["LogonType"] != nil
      - set(attributes["winlog.logon.id"], body["event_data"]["TargetLogonId"]) where body["event_data"]["TargetLogonId"] != nil
      - set(attributes["source.ip"], body["event_data"]["IpAddress"]) where body["event_data"]["IpAddress"] != nil and IsMatch(body["event_data"]["IpAddress"], "^[0-9a-fA-F:.]+$") and body["event_data"]["IpAddress"] != "::1" and body["event_data"]["IpAddress"] != "127.0.0.1"
      - set(attributes["source.port"], Int(body["event_data"]["IpPort"])) where body["event_data"]["IpPort"] != nil and IsMatch(body["event_data"]["IpPort"], "^[0-9]+$") and body["event_data"]["IpPort"] != "0"
      - set(attributes["source.domain"], body["event_data"]["WorkstationName"]) where body["event_data"]["WorkstationName"] != nil and body["event_data"]["WorkstationName"] != "-"
      - set(attributes["process.executable"], body["event_data"]["ProcessName"]) where attributes["winlog.channel"] == "Security" and (IsMatch(attributes["event.code"], "^(4624|4625|4648)$") and body["event_data"]["ProcessName"] != "-")
      - set(attributes["event.category"], "process") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["event.type"], "start") where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["process.executable"], body["event_data"]["NewProcessName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["process.command_line"], body["event_data"]["CommandLine"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688" and body["event_data"]["CommandLine"] != "")
      - set(attributes["process.parent.executable"], body["event_data"]["ParentProcessName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["user.name"], body["event_data"]["SubjectUserName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["user.domain"], body["event_data"]["SubjectDomainName"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(attributes["user.id"], body["event_data"]["SubjectUserSid"]) where attributes["winlog.channel"] == "Security" and (attributes["event.code"] == "4688")
      - set(body, body["rendering_info"]["message"]) where IsMap(body) and body["rendering_info"]["message"] != nil
      - set(body, body["message"]) where IsMap(body)
  batch/eventlog:
    send_batch_size: 100
    send_batch_max_size: 100   # une requête OTLP = 100 événements au plus (entrée http de Logstash, tas limité)
    timeout: 5s
exporters:
  elasticsearch/otel:
    endpoints:
    - https://192.168.138.15:9200
    api_key: ${env:ES_API_KEY}
    tls:
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: es01.elk-lab.orb.local
  otlp_http/logstash:
    endpoint: http://192.168.139.242:5047
    encoding: json
    compression: none
    retry_on_failure:
      enabled: true
    sending_queue:
      enabled: true
service:
  extensions:
  - opamp
  - file_storage/eventlog
  pipelines:
    logs/eventlog:
      receivers:
      - windows_event_log/application
      - windows_event_log/system
      - windows_event_log/powershell
      - windows_event_log/security
      processors:
      - resource/eventlog
      - transform/winlog
      - batch/eventlog
      exporters:
      - otlp_http/logstash
    logs:
      receivers:
      - otlp
      exporters:
      - elasticsearch/otel
    metrics:
      receivers:
      - otlp
      exporters:
      - elasticsearch/otel
    traces:
      receivers:
      - otlp
      exporters:
      - elasticsearch/otel
  telemetry:
    logs:
      processors:
      - batch:
          exporter:
            otlp:
              endpoint: http://127.0.0.1:14317
              protocol: grpc
    metrics:
      readers:
      - periodic:
          exporter:
            otlp:
              endpoint: http://127.0.0.1:14317
              protocol: grpc
    resource:
      deployment.environment.name: lab
      elastic.collector.group: windows-lab
      elastic.collector.group_name: Windows lab
      service.instance.id: ${env:COMPUTERNAME}
      service.name: otelcol-contrib
      service.namespace: windows-lab
    traces:
      processors:
      - batch:
          exporter:
            otlp:
              endpoint: http://127.0.0.1:14317
              protocol: grpc
```

### 7.19 Mesure CPU / mémoire des collecteurs sur la VM — `windows/proc-sampler.ps1`

Tâche SYSTEM `proc-sampler` ; reconnaît `otelcol-contrib` depuis le 01/12. Vise encore es01 à l'ancienne IP (192.168.138.15) : à corriger (voir « Environnement du lab »).

```powershell
# Mesure neutre de la consommation des deux collecteurs de journaux Windows de win11-elk :
#   - collecteur OTel (EDOT)  : processus dont l'exécutable est sous C:\otel-opamp\
#   - Winlogbeat              : processus dont l'exécutable est sous C:\Program Files\Winlogbeat\
#   - OTel Contrib (agent)    : processus dont l'exécutable est sous C:\otelcol-contrib\ (2026-12-01, test gateways A/B)
# Toutes les $Interval secondes : CPU (% de la machine et % d'un cœur), mémoire (working set, privée),
# entrées-sorties disque/réseau du processus, handles, threads ; un document par processus (compare.scope =
# process) et un total par collecteur (compare.scope = total). Envoi groupé à Elasticsearch par curl.exe
# (_bulk, data stream metrics-windows.process_compare-default, clé API « win11-proc-sampler »).
#
# Tourne sous SYSTEM (tâche planifiée « proc-sampler », installée par windows/compare-setup-admin.ps1) :
# sous un compte standard, le temps CPU des processus SYSTEM n'est pas lisible.
# Ce script ne dépend ni du collecteur OTel ni de Winlogbeat (aucun des deux ne se mesure lui-même).
param(
  [int]$Interval = 10,        # secondes entre deux mesures
  [int]$FlushEvery = 6,       # envoi toutes les N mesures (60 s)
  [switch]$Once               # test : 2 mesures, un envoi, puis arrêt
)
$ErrorActionPreference = 'Continue'
$dir   = 'C:\proc-sampler'
$es    = 'https://es01.elk-lab.orb.local:9200'
$esIp  = '192.168.138.15'      # es01 : le nom est forcé vers cette adresse (--resolve), le certificat reste vérifié
$key   = (Get-Content "$dir\sampler.key" -Raw).Trim()   # format id:clé
$auth  = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($key))
$cores = [Environment]::ProcessorCount
$hostName = $env:COMPUTERNAME.ToLower()
$prev  = @{}
$lines = New-Object System.Collections.Generic.List[string]
$n = 0

function Get-Agent([string]$path) {
  if ($path -like 'C:\otel-opamp\*') { return 'otel-collector' }
  if ($path -like 'C:\Program Files\Winlogbeat\*') { return 'winlogbeat' }
  if ($path -like 'C:\otelcol-contrib\*') { return 'otelcol-contrib' }
  return $null
}
function Add-Doc($doc) {
  $lines.Add('{"create":{}}')
  $lines.Add(($doc | ConvertTo-Json -Compress -Depth 5))
}
function Send-Bulk {
  if ($lines.Count -eq 0) { return }
  $file = "$dir\bulk.ndjson"
  [IO.File]::WriteAllText($file, (($lines -join "`n") + "`n"), (New-Object Text.UTF8Encoding($false)))
  $out = & curl.exe -s -m 30 --cacert "$dir\ca.crt" --ssl-no-revoke --resolve "es01.elk-lab.orb.local:9200:$esIp" `
           -H "Authorization: ApiKey $auth" -H 'Content-Type: application/x-ndjson' `
           -X POST "$es/metrics-windows.process_compare-default/_bulk" --data-binary "@$file" 2>&1
  $ok = ($out -match '"errors":false')
  Add-Content "$dir\sampler.log" ("{0} envoi {1} docs : {2}" -f (Get-Date -Format s), ($lines.Count / 2), $(if ($ok) { 'ok' } else { ($out | Out-String).Substring(0, [Math]::Min(400, ($out | Out-String).Length)) }))
  $lines.Clear()
}

while ($true) {
  $t0 = Get-Date
  $now = [DateTime]::UtcNow
  $ts = $now.ToString('yyyy-MM-ddTHH:mm:ss.fffZ')
  $totals = @{}
  $procs = Get-CimInstance Win32_Process -Filter "Name='elastic-agent.exe' OR Name='elastic-otel-collector.exe' OR Name='winlogbeat.exe' OR Name='otelcol-contrib.exe'"
  foreach ($p in $procs) {
    $agent = Get-Agent $p.ExecutablePath
    if (-not $agent) { continue }
    $gp = Get-Process -Id $p.ProcessId -ErrorAction SilentlyContinue
    if (-not $gp) { continue }
    $cpuSec = $null; try { $cpuSec = $gp.TotalProcessorTime.TotalSeconds } catch { }
    $rd = [double]$p.ReadTransferCount; $wr = [double]$p.WriteTransferCount
    $c = [ordered]@{
      agent = $agent; scope = 'process'
      memory_working_set_bytes = [long]$gp.WorkingSet64
      memory_private_bytes     = [long]$gp.PrivateMemorySize64
      handles = [int]$gp.HandleCount; threads = [int]$gp.Threads.Count
    }
    if ($null -ne $cpuSec) { $c.cpu_seconds_total = [double]$cpuSec }
    $k = [string]$p.ProcessId
    if ($prev.ContainsKey($k) -and $null -ne $cpuSec) {
      $dt = ($now - $prev[$k].t).TotalSeconds
      if ($dt -gt 0) {
        $core = [Math]::Max(0.0, ($cpuSec - $prev[$k].cpu) / $dt * 100.0)
        $c.cpu_core_pct = [double]$core
        $c.cpu_pct = [double]($core / $cores)
        $c.io_read_bytes_per_sec  = [double][Math]::Max(0.0, ($rd - $prev[$k].r) / $dt)
        $c.io_write_bytes_per_sec = [double][Math]::Max(0.0, ($wr - $prev[$k].w) / $dt)
      }
    }
    if ($null -ne $cpuSec) { $prev[$k] = @{ t = $now; cpu = $cpuSec; r = $rd; w = $wr } }
    Add-Doc ([ordered]@{
      '@timestamp' = $ts
      data_stream = @{ type = 'metrics'; dataset = 'windows.process_compare'; namespace = 'default' }
      host = @{ name = $hostName }
      process = @{ name = $p.Name; pid = [long]$p.ProcessId; executable = $p.ExecutablePath }
      compare = $c
    })
    if (-not $totals.ContainsKey($agent)) {
      $totals[$agent] = [ordered]@{ agent = $agent; scope = 'total'; process_count = 0; memory_working_set_bytes = [long]0; memory_private_bytes = [long]0; handles = 0; threads = 0 }
    }
    $T = $totals[$agent]
    $T.process_count++; $T.memory_working_set_bytes += $c.memory_working_set_bytes; $T.memory_private_bytes += $c.memory_private_bytes
    $T.handles += $c.handles; $T.threads += $c.threads
    foreach ($f in 'cpu_pct', 'cpu_core_pct', 'io_read_bytes_per_sec', 'io_write_bytes_per_sec') {
      if ($c.Contains($f)) { $T[$f] = [double]($(if ($T.Contains($f)) { $T[$f] } else { 0.0 }) + $c[$f]) }
    }
  }
  foreach ($T in $totals.Values) {
    Add-Doc ([ordered]@{
      '@timestamp' = $ts
      data_stream = @{ type = 'metrics'; dataset = 'windows.process_compare'; namespace = 'default' }
      host = @{ name = $hostName }
      compare = $T
    })
  }
  # processus disparus (redémarrage) : oublier leur dernière mesure
  foreach ($k in @($prev.Keys)) { if (-not ($procs | Where-Object { [string]$_.ProcessId -eq $k })) { $prev.Remove($k) } }

  $n++
  if ($Once -and $n -ge 2) { Send-Bulk; break }
  if (-not $Once -and ($n % $FlushEvery) -eq 0) { Send-Bulk }
  $wait = $Interval - ((Get-Date) - $t0).TotalSeconds
  if ($wait -gt 0) { Start-Sleep -Milliseconds ([int]($wait * 1000)) }
}
```

### 7.20 Exécution dans la VM depuis le Mac — `windows/winrun.sh`

Utilisé pour déposer les fichiers dans `C:\elk\` et lancer les vérifications sans droits d'administrateur (vmrun, compte `elk`).

```bash
#!/bin/bash
# Exécute un script PowerShell dans la VM Windows win11-elk via VMware Tools (vmrun, sans réseau) et
# affiche sa sortie. Compte local « elk », mot de passe WIN_ELK_PASSWORD (.env).
#
#   ./windows/winrun.sh script.ps1 [fichier ...]      # fichiers copiés dans C:\elk\ avant l'exécution
#   ./windows/winrun.sh - <<'EOF' ... EOF             # script sur l'entrée standard
#
# La VM ne doit pas être chiffrée (sinon vmrun exige le mot de passe de chiffrement).
set -euo pipefail
LAB_DIR="$(cd "$(dirname "$0")/.." && pwd)"
VMX="${WIN_VMX:-$HOME/Virtual Machines.localized/win11-elk.vmwarevm/win11-elk.vmx}"
R="/Applications/VMware Fusion.app/Contents/Library/vmrun"
PW=$(grep '^WIN_ELK_PASSWORD=' "$LAB_DIR/.env" | cut -d= -f2-)
g() { "$R" -T fusion -gu elk -gp "$PW" "$@"; }

src="${1:?usage : $0 script.ps1|- [fichier ...]}"; shift
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
if [ "$src" = - ]; then cat > "$tmp/run.ps1"; else cp "$src" "$tmp/run.ps1"; fi

g createDirectoryInGuest "$VMX" 'C:\elk' >/dev/null 2>&1 || true
for f in "$@"; do g copyFileFromHostToGuest "$VMX" "$f" "C:\\elk\\$(basename "$f")"; done
g copyFileFromHostToGuest "$VMX" "$tmp/run.ps1" 'C:\elk\run.ps1'
# Sortie redirigée dans un fichier (vmrun ne renvoie pas la sortie standard du programme invité)
g runProgramInGuest "$VMX" -activeWindow 'C:\Windows\System32\cmd.exe' \
  '/c powershell -NoProfile -ExecutionPolicy Bypass -File C:\elk\run.ps1 > C:\elk\run.out 2>&1' || true
g copyFileFromGuestToHost "$VMX" 'C:\elk\run.out' "$tmp/run.out"
# Encodage : UTF-16 si en-tête FF FE, sinon ANSI (Windows-1252)
if [ "$(head -c2 "$tmp/run.out" | xxd -p)" = fffe ]; then iconv -f UTF-16LE -t UTF-8 "$tmp/run.out"
else iconv -f CP1252 -t UTF-8 "$tmp/run.out"; fi | tr -d '\r'
```

### 7.21 Génération de cette doc — `docs/render-otel-gateway-doc.py`

````python
#!/usr/bin/env python3
"""Produit docs/OTEL-GATEWAY-KAFKA-LOGSTASH.md à partir du modèle docs/OTEL-GATEWAY-KAFKA-LOGSTASH.src.md.

Dans le modèle, chaque marqueur « @@FILE <chemin relatif à elk-lab> <langage>@@ » est remplacé par le contenu ACTUEL du
fichier, dans un bloc de code : la doc recopie toujours les configurations en place. Le sommaire est recalculé à partir
des titres « ## N. … ».

  python3 docs/render-otel-gateway-doc.py
"""
import re
from pathlib import Path

LAB = Path(__file__).resolve().parent.parent
SRC = LAB / "docs/OTEL-GATEWAY-KAFKA-LOGSTASH.src.md"
OUT = LAB / "docs/OTEL-GATEWAY-KAFKA-LOGSTASH.md"


def embed(m):
    path, lang = m.group(1), m.group(2)
    body = (LAB / path).read_text(encoding="utf-8-sig").rstrip("\n")
    fence = "````" if "```" in body else "```"
    return f"{fence}{lang}\n{body}\n{fence}"


def slug(title):
    s = title.strip().lower()
    s = re.sub(r"[^\w\s-]", "", s)          # ponctuation retirée, lettres accentuées gardées (ancres GitHub)
    return s.replace(" ", "-")


text = SRC.read_text(encoding="utf-8")
# Sommaire et contrôle des marqueurs sur le MODÈLE, avant d'insérer les fichiers : les fichiers insérés (dont ce
# script) peuvent eux-mêmes contenir « @@ » sans être des marqueurs.
heads = re.findall(r"^## (\d+\. .+)$", text, flags=re.M)
toc = "\n".join(f"{h.split('.', 1)[0]}. [{h.split('. ', 1)[1]}](#{slug(h)})" for h in heads)
assert text.count("@@TOC@@") == 1, "marqueur @@TOC@@ absent ou en double"
text = text.replace("@@TOC@@", toc)
missing = [p for p in re.findall(r"@@FILE (\S+) \S+@@", text) if not (LAB / p).is_file()]
assert not missing, f"fichiers introuvables : {missing}"
text = re.sub(r"@@FILE (\S+) (\S+)@@", embed, text)     # une seule passe : le contenu inséré n'est pas relu
OUT.write_text(text, encoding="utf-8")
print(f"{OUT.relative_to(LAB)} : {len(text.splitlines())} lignes, {len(heads)} sections")
````

### 7.22 Vues de données Kibana

| Vue (nom affiché) | Motif | Contenu |
|---|---|---|
| Windows – agent OTel via gateway A (Kafka) | `logs-windowseventlogreceiver_gw_kafka.otel-*` | chemin A, mode relais |
| Windows – agent OTel via gateway B (Logstash direct) | `logs-windowseventlogreceiver_gw_logstash.otel-*` | chemin B avec Ruby (alimenté jusqu'au 04/12) |
| Windows – gateway B brut (enveloppes OTLP, sans ruby) | `logs-windows.gw_http_raw-*` | chemin B actuel : un document par lot |
| Windows – gateway A (Kafka) : documents REFUSÉS (failure store) | `logs-windowseventlogreceiver_gw_kafka.otel-default::failures` | documents refusés par Elasticsearch (essai sans passthrough) |

Les trois premières sont dans `alerting/data-views.json` (recréées par `./alerting/deploy.sh`). Dans les vues `.otel` : `body.structured.*` (événement), `attributes.*` (dont `snr`), `resource.attributes.*` (poste, agent).

---

## 8. Tests et résultats

### 8.1 Test de bout en bout (événement 4624 synthétique)

On a envoyé un faux événement 4624 en OTLP/HTTP aux deux gateways (`curl --cacert certs/ca.crt -H "Authorization: Bearer …"`) :
- **A et B** produisent le même document Winlogbeat imbriqué : `event.action logged-in`, `event.outcome success`, `event.category authentication`, `user.name`/`domain`, `source.ip`/`port`, `winlog.logon.type`, `message`, et `@timestamp` venant de TimeCreated ;
- **sans jeton** : HTTP 401.

Les documents de test ont été supprimés (`_delete_by_query?q=host.name:smoke-test`).

### 8.2 Rafale réelle : l'historique des 4 journaux

Au premier démarrage, l'agent (`start_at: beginning`) a envoyé **22 879 événements** à chacune des deux gateways.

| | A (Kafka) | B (Logstash HTTP, réglages par défaut) |
|---|---|---|
| Reçus par la gateway | 22 879 | 22 879 |
| Remis à Kafka / Logstash | 22 879 (retard de lecture Kafka : 0) | 10 401, puis blocage |
| Incident | logstash-1 a planté à cause de B | **logstash-1 : `OutOfMemoryError` dans `pool1-gw_http_in` (22:04:50)** |
| Indexés, événements distincts | 22 778 | 4 860 |
| Perdus | ~100 (déjà validés dans Kafka, encore en mémoire de logstash-1) | **~18 000** (file mémoire de Logstash, puis file de la gateway B, arrêtée) |
| Doublons | 1 167 (Kafka relivre à logstash-2) | 450 (relecture de la file persistée de `elasticsearch_out`) |

### 8.3 Test de charge : rejeu des mêmes lots réels

`replay.py` rejoue 3 fois les 51 lots capturés, soit **68 637 événements**, avec 4 connexions, vers chaque gateway. Chaque gateway est limitée à 2 cœurs. B a été réglé comme au §9.1.

| | **A (Kafka)** à chaud | A (1er passage, à froid) | **B (réglé)** |
|---|---|---|---|
| Débit accepté par la gateway | 6 528 évts/s | 4 660 évts/s | 7 201 évts/s |
| Indexés / envoyés | 68 653 / 68 637 | 68 656 / 68 637 | 68 653 / 68 637 |
| **Débit de bout en bout** | **1 807 évts/s** (2 Logstash) | 723 évts/s | 1 073 évts/s (1 seul Logstash) |
| **CPU de la gateway** | **4 660 évts par seconde CPU** | 3 893 | 3 724 |
| **Mémoire de la gateway (RSS max)** | **257 Mo** | 286 Mo | **1 141 Mo** (la gateway garde tout le retard) |
| Tas Logstash (pic) | 89 % / 89 % | 93 % / 92 % | 94 % / 92 % |
| Refus | 0 | 0 | 0 |

Le débit de bout en bout est limité par l'indexation du lab (Logstash au tas de 512 Mo, Elasticsearch), **pas par les gateways**.

**Dimensionnement :** une gateway de 4 vCPU traite environ **15 000 à 19 000 événements/s** avec la transformation Winlogbeat complète. Chargée à 70 % au plus, cela donne environ 10 000 à 12 000 événements/s utiles. Ces chiffres confirment l'hypothèse de dimensionnement retenue pour 10 000 hosts.

### 8.4 Champs : A contre B, A contre Winlogbeat

Le script `compare-fields.py` compare les mêmes événements, avec pour clé (`winlog.channel`, `winlog.record_id`).

| Comparaison | Événements communs | Résultat |
|---|---|---|
| A ↔ B | 4 860 | **identiques** ; seuls diffèrent les champs de transport (`data_stream.dataset`, `event.dataset`, `pipeline.name`, `labels.otel_gateway`) |
| A ↔ Winlogbeat (avec ses ingest pipelines) | 22 171 | socle `winlog.*` identique ; **61 champs Winlogbeat absents de A** |
| A **+ `winlogbeat-9.5.4-routing`** ↔ Winlogbeat | 22 171 | **plus que 14 champs absents** |

Pour la troisième ligne, les événements de A ont été réindexés à travers le pipeline officiel de Winlogbeat, dans `logs-windows.gw_kafka_wlbpipe-default` (`_reindex` avec `pipeline`). En production, cela revient à une ligne dans la sortie Logstash : `pipeline => "winlogbeat-9.5.4-routing"`.

**Les 61 champs absents de A sans pipeline** viennent de l'enrichissement ECS des ingest pipelines Winlogbeat : `related.user`, `process.pid`/`name`/`executable`/`args`, `process.parent.*`, `event.type`/`category`, `user.*`, `user.effective.*`, `user.target.*`, `group.*`, `powershell.*`, `file.*`, `host.os.*`, `winlog.logon.id`, `winlog.task`, `winlog.user.*`.

**Les 14 restants avec le pipeline :**

| Champ | Événements | Cause | Correction possible |
|---|---|---|---|
| `winlog.task` | 22 171 | exclu volontairement : **défaut du récepteur, toujours présent en 0.166** | aucune fiable côté récepteur |
| `event.action` (hors Security) | 1 659 | Winlogbeat le tire du nom de tâche | dépend de `winlog.task` |
| `winlog.user.name`/`domain`/`type` | 1 258 | utilisateur de l'événement (`security.user_id`) non résolu | mapper la résolution de SID, si le récepteur la fournit |
| `winlog.keywords` | 121 | absents de certains événements | à analyser |
| `error.message` | 70 | erreurs propres à Winlogbeat | — |
| `winlog.user_data.*`, `event_data.Binary` | < 40 | structure de `user_data` différente | mineur |

**Valeurs qui diffèrent, toutes corrigeables sur la gateway :**

| Écart | Exemple (A ≠ Winlogbeat) | Correction OTTL |
|---|---|---|
| `host.name` en minuscules | `win11-elk` ≠ `WIN11-ELK` | ne plus passer en minuscules sur l'agent |
| GUID en minuscules | `{0ead09bd-…}` ≠ `{0EAD09BD-…}` | `ToUpperCase` sur `provider_guid`, `activity_id` et les GUID d'`event_data` |
| `message` en `\r\n` | `…type 5\r\nEvent…` ≠ `…type 5\nEvent…` | `replace_pattern(…, "\r\n", "\n")` |
| codes `%%` non traduits | `%%1843` ≠ `No`, `%%1936` ≠ `TokenElevationTypeDefault (1)` | table des codes courants (Winlogbeat les traduit sur le poste) |
| dates d'`event_data` | `2026-11-27T05:57:00.8453345Z` ≠ `2026-11-27 05:57:00.8453345 +0000 UTC` | format propre à Winlogbeat ; facultatif |
| `winlog.opcode` | `0` ≠ `Info` (562 cas) | prendre `rendering_info.opcode` en priorité |

**Champs en plus dans A**, à retirer ou à garder :
- `winlog.event_data.*Sid_Resolved` / `_Account` / `_Domain` / `_Type`, ajoutés par `resolve_sids` ;
- `winlog.time_created`, `winlog.api`, `winlog.level`, `winlog.version`.

**Défaut du nom de tâche (`windows_event_log`, Contrib 0.166.0)** : nom de tâche comparé à Winlogbeat, sur les mêmes `record_id`.

| Journal | identique | **faux** |
|---|---|---|
| Security | 16 295 | **4 329 (21 %)** |
| System | 358 | **673 (65 %)** |
| PowerShell/Operational | 111 | 28 |
| Application | 84 | 394 |

Exemple : `Execute a Remote Command` au lieu de `Executing Pipeline`. Le récepteur réutilise un nom de tâche déjà lu pour le même fournisseur.

### 8.5 Ressources de l'agent sur Windows (régime normal)

Mesure par les compteurs de performance (`Get-Counter`, 24 relevés espacés de 5 s), VM de 4 cœurs :

| Processus | CPU (% machine) moy / max | Mémoire privée | Threads |
|---|---|---|---|
| **otelcol-contrib (agent)** — 2 exportateurs, `resolve_sids` | **0,59 % / 1,40 %** | **59 Mo** | 16 |
| winlogbeat | 0,46 % / 6,07 % | 53 Mo | 18 |
| elastic-otel-collector (EDOT du test précédent) | 9,62 % / 32,45 % | 554 Mo | 26 |

L'agent Contrib léger est **presque à égalité avec Winlogbeat**. EDOT est faussé ici : il ne joint plus Elasticsearch depuis le changement d'IP d'es01 (§9.5).

### 8.6 Config agent `configotel-win-modif.yml` et mode relais (04/12)

| Vérification | Résultat |
|---|---|
| Flux | agent : 255 événements lus, 255 envoyés à chaque gateway, file vide ; aucun refus Elasticsearch |
| Séparation A / B | un data stream par gateway (suffixe avant `.otel`) : 149 / 149 documents au premier contrôle |
| Requêtes XPath avec `<Suppress>` (règles 3 et 6) | syntaxe acceptée par Windows (`Get-WinEvent -FilterXml`, testé sur System) ; filtrage réel non vérifié (pas de 4648/4657 dans le lab) |
| `snr` depuis le `body` (315 événements réels rejoués) | 15 champs dans 100 % des cas ; message identique après décodage ; **24 EventID corrigés** (`<nil>` → vrai numéro, cas `Qualifiers`) ; keywords `0x8020…` → `Audit Success` (305) |
| Keywords en liste / liste vide | corrigés (`[0]` avec `Len(…) > 0`) : `["0x0"]` → `0x0`, plus d'erreur `index 0 out of bounds` |
| Ligne `snr` sur une seule ligne | sortie identique octet pour octet à la version multi-lignes |
| `snr` sur la gateway | ligne de 15 champs produite pour un événement arrivé sans `snr` |
| Taille moyenne d'un document (relais) | ~22 Ko : XML brut + message (×4 : XML, `snr`, `details`, `rendering_info`) |

---

## 9. Problèmes rencontrés et enseignements

### 9.1 Cas B : plantage mémoire de Logstash

**Cause.** Une requête de la gateway contient 100 événements, mais pour Logstash elle **compte pour un seul événement**. Avec les réglages par défaut (2 workers, `pipeline.batch.size` 125), Logstash peut avoir jusqu'à 250 requêtes en vol, soit environ 25 000 événements décodés en objets Ruby. C'est beaucoup trop pour un tas de 512 Mo.

**Correction appliquée :**
- `pool1-gw_http_in.settings.json` : `pipeline.workers` 1, `pipeline.batch.size` 2 ;
- gateway B : `send_batch_size`/`send_batch_max_size` 100, `sending_queue.num_consumers` 2.

**Ce qui reste fragile avec B :**
- le réglage dépend de la taille des événements ;
- la gateway absorbe tout le retard en mémoire (1,1 Go pendant le test) ;
- `otlp_http` ne vise qu'une adresse, ce qui exige un répartiteur HTTP devant Logstash ;
- l'entrée http **répond 200 avant que l'événement soit persisté**, donc un plantage fait perdre ce qui était en mémoire.

### 9.2 Cas A : au moins une fois, avec doublons

Au plantage de logstash-1, Kafka a relivré à logstash-2 les messages non validés : **1 167 doublons**. Environ 100 événements déjà validés dans Kafka mais encore dans la file mémoire de `pool1-gw_kafka_in` ont été perdus.

En production, deux mesures s'imposent :
- une file persistée sur le pipeline `*_in` ;
- un `_id` déterministe (empreinte de `computer_name` + `channel` + `record_id`, sortie `elasticsearch` avec `document_id`) pour supprimer les doublons.

### 9.3 OTTL (Contrib 0.166.0)

- **Pas de fonction `Unflatten` ni `unflatten`.** On construit donc le body imbriqué directement.
- **OTTL crée lui-même les niveaux intermédiaires** d'une map : `set(body["winlog"]["process"]["thread"]["id"], 42)` fonctionne sans initialisation.
- **Écrire une valeur nil crée un champ vide** (`"ip": {}`). Il faut garder chaque instruction avec `where … != nil`.
- **`FormatTime(time, "%Y-%m-%dT%H:%M:%S.%LZ")` perd les millisecondes.** On utilise `system_time`, la chaîne ISO du récepteur.
- **Les noms d'exportateurs ont changé :** `otlp_grpc`, `otlp_http`, `kafka`.
- **Avec l'exportateur `kafka`, `encoding: raw` sérialise un body map en JSON, un message par enregistrement, et ignore les attributs.**

### 9.4 Récepteur `windows_event_log`

- Le défaut du nom de tâche est **toujours présent en 0.166.0** (§8.4).
- `resolve_sids` existe en 0.166 : il ajoute `<Champ>Sid_Resolved` / `_Account` / `_Domain` / `_Type` dans `event_data`.
- Les GUID sont rendus en minuscules, et les codes `%%` ne sont pas traduits.

### 9.5 Environnement du lab

- **Les IP des conteneurs Elasticsearch ont changé** au redémarrage (es01 : 192.168.138.15 → **192.168.97.7**).
  - `proc-sampler` (VM) n'envoie plus rien : il vise encore .15.
  - La télémétrie de l'EDOT de la VM est cassée pour la même raison.
  - Les deux sont à corriger, ce qui demande un passage administrateur pour `proc-sampler`.
- **Le redémarrage de la machine `otel-gateway` relance la gateway soc-lab** (service activé), qui occupe le port 4317.
- **Unités systemd transitoires :** les gateways ne survivent pas à un redémarrage de la machine. Il faut relancer `run-gateways.sh`.
- **Outil de sécurité de Claude Code :** il refuse un `rm` dans un `orb … sh -c`. Les scripts écrivent donc dans de nouveaux fichiers plutôt que de supprimer.

### 9.6 Failure store : refus silencieux

Sans `transform/passthrough`, tous les documents A étaient refusés (`Cannot write to a field alias [message]`) et rangés dans le failure store ; Logstash comptait des succès (réponse 200). À surveiller en permanence : `GET <data stream>::failures/_search` ou la vue « documents REFUSÉS ».

### 9.7 Récepteur : formes variables de `keywords`

`rendering_info.keywords` est une liste, un texte ou une liste vide ; `body.keywords` (hexadécimal) est un texte ou une liste. Lire `[0]` d'une liste vide échoue (`index 0 out of bounds`) : toujours garder par `IsList(…) and Len(…) > 0`.

### 9.8 Chemin B : enveloppes

L'exportateur `otlp_http` envoie toujours des lots. Sans le Ruby, Logstash indexe un document par lot (tableaux imbriqués, recherche par événement impossible). Contrib n'a pas d'exportateur HTTP « un JSON par événement » : c'est Kafka `raw` qui l'offre.

### 9.9 Journal de l'agent

`agent-gw.log` n'est jamais vidé : après un redémarrage, ses dernières lignes contiennent encore les erreurs de l'ancien processus. `contrib-gw-apply-admin.ps1` ne montre que les lignes après le dernier « Everything is ready ».

---

## 10. Exploitation : vérifier, mesurer, dépanner

```bash
orb() { ~/.orbstack/bin/orb "$@"; }
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)

# Gateways : état, journaux
orb -m otel-gateway -u root systemctl status otelcol-gw-a otelcol-gw-b --no-pager
orb -m otel-gateway -u root journalctl -u otelcol-gw-a -o cat --no-pager | tail -20

# Métriques des gateways (reçus, envoyés, file, CPU, mémoire)
for p in 8888 8889; do orb -m otel-gateway curl -s http://127.0.0.1:$p/metrics |
  grep -E '^otelcol_(receiver_accepted|receiver_refused|exporter_sent|exporter_send_failed)_log_records|^otelcol_exporter_queue_size|^otelcol_process_(cpu_seconds|memory_rss)'; done

# Kafka : retard du groupe Logstash par partition
docker exec kafka-lab /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group logstash-pool1-gw

# Logstash : pipelines chargés, compteurs, tas
orb -m logstash-1 curl -s 'http://127.0.0.1:9600/_node/stats/pipelines/pool1-gw_kafka_in?pretty' | grep -A4 '"events"'
orb -m logstash-1 curl -s http://127.0.0.1:9600/_node/stats/jvm | python3 -c 'import sys,json;print(json.load(sys.stdin)["jvm"]["mem"]["heap_used_percent"])'

# Elasticsearch : volumes, doublons
for ds in logs-windows.gw_kafka-default logs-windows.gw_logstash-default; do
  curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/$ds/_count"; echo; done
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/_cat/indices/.fs-logs-windows*?v&expand_wildcards=all"   # failure store
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/logs-windowseventlogreceiver_gw_kafka.otel-default::failures/_count"

# Comparaison des champs
python3 otel-gateway/compare-fields.py logs-windows.gw_kafka-default logs-windows.winlogbeat-default

# Test de charge (sur la gateway, après GW_DATASET_SUFFIX=_load ./otel-gateway/run-gateways.sh)
orb -m otel-gateway -u root python3 /opt/otelcol-gw/replay.py --port 4318 --repeat 3 --concurrency 4 \
  --file /opt/otelcol-gw/capture/replay-source.jsonl
```

**Agent Windows** (dans la VM ; métriques lisibles sans droits d'administrateur) :

```powershell
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics).Content -split "`n" |
  Select-String '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records'
Get-Content C:\otelcol-contrib\agent-gw.log -Tail 50          # administrateur
Get-ScheduledTask otelcol-contrib-gw                           # administrateur (tâche SYSTEM)
Get-Counter '\Process(otelcol-contrib)\% Processor Time','\Process(otelcol-contrib)\Working Set - Private' -SampleInterval 5 -MaxSamples 12
```

**Data streams créés :**

| Data stream | Contenu |
|---|---|
| `logs-windowseventlogreceiver_gw_kafka.otel-default` | **A, en continu** (mode relais) ; failure store : `::failures` |
| `logs-windows.gw_http_raw-default` | **B, en continu** (enveloppes OTLP, Ruby en commentaire) |
| `logs-windowseventlogreceiver_gw_logstash.otel-default` | B mode relais avec Ruby (jusqu'au 04/12) |
| `logs-windows.gw_kafka-default` | A, mode Winlogbeat (01/12 → 04/12) |
| `logs-windows.gw_logstash-default` | B, mode Winlogbeat (rafale initiale en partie perdue) |
| `logs-windows.gw_kafka_load-default`, `logs-windows.gw_logstash_load-default` | tests de charge (événements rejoués, doublons voulus) |
| `logs-windows.gw_kafka_wlbpipe-default` | A réindexé à travers `winlogbeat-9.5.4-routing` |

---

## 11. Retour arrière

```bash
# Gateways de test (puis, si voulu, relancer la gateway soc-lab)
./otel-gateway/run-gateways.sh stop
~/.orbstack/bin/orb -m otel-gateway -u root systemctl start otelcol-contrib

# Kafka
docker rm -f kafka-lab

# Pipelines Logstash (gestion centralisée)
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
for id in pool1-gw_kafka_in pool1-gw_http_in; do
  curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -X DELETE "http://localhost:5601/api/logstash/pipeline/$id" -w "$id : %{http_code}\n"; done

# Data streams de test (à vérifier avant suppression)
for ds in logs-windowseventlogreceiver_gw_kafka.otel-default logs-windowseventlogreceiver_gw_logstash.otel-default \
          logs-windows.gw_http_raw-default logs-windows.gw_kafka-default logs-windows.gw_logstash-default \
          logs-windows.gw_kafka_load-default logs-windows.gw_logstash_load-default logs-windows.gw_kafka_wlbpipe-default; do
  curl -s --cacert certs/ca.crt -u "elastic:$P" -X DELETE "https://localhost:9200/_data_stream/$ds"; echo; done
```

Revenir à une config agent précédente (dans la VM, en administrateur) : `contrib-gw-apply-admin.ps1 -Config C:\otelcol-contrib\agent-gw.yaml.bak-<date>`.

Désinstaller l'agent, dans la VM, en administrateur :

```powershell
Stop-ScheduledTask otelcol-contrib-gw; Unregister-ScheduledTask otelcol-contrib-gw -Confirm:$false
Get-Process otelcol-contrib -ErrorAction SilentlyContinue | Stop-Process
# facultatif : Remove-Item C:\otelcol-contrib\agent-gw.yaml, gw.token, run-agent-gw.ps1, storage-gw\ -Recurse
```

---

## 12. Écarts entre le lab et la production

| Sujet | Lab | Production |
|---|---|---|
| Kafka | 1 nœud, PLAINTEXT, réplication 1 | ≥ 3 brokers, SASL_SSL (SCRAM), `replication.factor` 3, `min.insync.replicas` 2 |
| Gateways | 2 processus sur 1 machine, unités transitoires | pool de N VM (≥ 2 par site) derrière une VIP L4, service systemd permanent |
| Certificat gateway | CA du lab, IP dans le certificat | CA d'entreprise, nom de la VIP ; agents avec `include_system_ca_certs_pool: true` |
| Jeton | un seul | un par site ou par OU, liste `tokens` sur la gateway, rotation |
| Agent | 2 exportateurs (A et B), 4 journaux complets, `start_at: beginning` | 1 exportateur, requêtes XPath par rôle (`query`), `start_at: end` au premier démarrage, déploiement MSI + configuration par GPO/SCCM/Intune |
| Logstash | tas de 512 Mo, file mémoire sur `*_in` | tas dimensionné, file persistée, `document_id` déterministe contre les doublons |
| Champs | transformation OTTL complète (Security partielle) | document Winlogbeat brut sur la gateway + `pipeline => "winlogbeat-<version>-routing"` dans Logstash |

---

## 13. Suite proposée

1. **Parité Winlogbeat :**
   - ajouter `pipeline => "winlogbeat-9.5.4-routing"` (sortie dédiée ou `pool1-elasticsearch_out` conditionnel) ;
   - simplifier la transformation de la gateway : garder la forme brute Winlogbeat et supprimer les règles ECS que l'ingest pipeline refait ;
   - corriger sur la gateway les GUID en majuscules, `\r\n` → `\n`, `host.name` non modifié, `opcode`, et une table des codes `%%` courants ;
   - refaire `compare-fields.py`.
2. **Mesure de l'agent :** corriger l'IP d'es01 dans `proc-sampler.ps1` (passage administrateur), puis mesurer une rafale et le régime normal sur plusieurs heures.
3. **Fiabilité de A :** file persistée sur `pool1-gw_kafka_in`, `document_id` déterministe, puis nouveau test de plantage de Logstash.
4. **Sécurité de Kafka :** SASL_SSL (SCRAM) sur `kafka-lab`, côté gateway et côté Logstash.
5. **Gateways permanentes :** unités systemd définitives, ou abandon du service soc-lab sur cette machine.
6. **Agent sans valeurs propres au poste :** `agent.id` depuis `resourcedetection` (`host.id` = MachineGuid), `agent.version` par une variable posée au lancement (`OTELCOL_VERSION`).
7. **Alléger les documents :** passer `filter/security` sur le `body` (règles 2, 4, 5), puis retirer `include_log_record_original` (~moitié du volume).
8. **Nettoyage :** retirer le bloc TEST de `pool1-gw_kafka_in` ; capture `gw-a-capture.yaml` à activer seulement à la demande ; choisir le sort du chemin B (Ruby ou abandon).
