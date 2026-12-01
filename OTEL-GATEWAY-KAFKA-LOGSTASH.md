# Journaux Windows avec OpenTelemetry Collector Contrib : agent → gateway → Kafka / Logstash

*Lab elk-lab, 2026-12-01. Test de deux architectures pour remplacer Winlogbeat par OpenTelemetry Collector Contrib avec Logstash en sortie.*

| | Architecture | Data stream |
|---|---|---|
| **A** | agent Contrib → gateway Contrib → **Kafka** ← Logstash → Elasticsearch | `logs-windows.gw_kafka-default` |
| **B** | agent Contrib → gateway Contrib → **Logstash** (HTTP) → Elasticsearch | `logs-windows.gw_logstash-default` |

**Conclusion : A est l'architecture à retenir.** B fonctionne, mais seulement avec des réglages fragiles. Avec les réglages par défaut, B a fait planter Logstash (manque de mémoire) et perdu environ 18 000 événements.

---

## Sommaire

1. [Objectif et principes](#1-objectif-et-principes)
2. [Architecture](#2-architecture)
3. [Composants et emplacements](#3-composants-et-emplacements)
4. [Sécurité : aucun certificat client](#4-sécurité--aucun-certificat-client)
5. [Mise en place pas à pas](#5-mise-en-place-pas-à-pas)
6. [Configurations complètes](#6-configurations-complètes)
7. [Tests et résultats](#7-tests-et-résultats)
8. [Problèmes rencontrés et enseignements](#8-problèmes-rencontrés-et-enseignements)
9. [Exploitation : vérifier, mesurer, dépanner](#9-exploitation--vérifier-mesurer-dépanner)
10. [Retour arrière](#10-retour-arrière)
11. [Écarts entre le lab et la production](#11-écarts-entre-le-lab-et-la-production)
12. [Suite proposée](#12-suite-proposée)

---

## 1. Objectif et principes

**Objectif.** Collecter les journaux d'événements Windows sur chaque host avec OpenTelemetry Collector **Contrib**, la distribution communautaire, sans composant Elastic. Les envoyer à une gateway OTel, puis à Logstash, directement ou par Kafka. Les documents doivent avoir les **champs Winlogbeat**, et Logstash doit avoir le moins de travail possible.

**Répartition du travail entre les niveaux :**

| Niveau | Rôle | Pourquoi |
|---|---|---|
| **Agent** (sur chaque host) | lire les journaux, résoudre les SID, poser l'identité du host (`host.name`, `agent.*`), garder le signet et la file d'envoi sur disque, envoyer | Ces tâches exigent un accès local. La configuration reste légère et stable, ce qui évite de redéployer sur des milliers de hosts. |
| **Gateway** | construire **tout** le document Winlogbeat (OTTL), choisir le data stream, envoyer vers Kafka ou Logstash | Un changement de format se redéploie sur N gateways et non sur tout le parc. Le CPU se mesure et se dimensionne en un seul point. |
| **Logstash** | A : lire Kafka en `codec => json`. B : déballer l'enveloppe OTLP | Le document arrive déjà prêt : pas de `de_dot`, `date`, `split` ni `mutate` de format. |

**Contraintes de Contrib qui imposent l'architecture :**
- Contrib n'a **pas d'exportateur `logstash`** (le protocole Beats est propre à Elastic).
- Logstash n'a **pas d'entrée OTLP**.
- Seul **Kafka** est donc un protocole propre commun aux deux. Sinon, il faut passer par OTLP/HTTP en JSON vers l'entrée `http` de Logstash, avec du Ruby.

---

## 2. Architecture

```
            win11-elk (Windows 11 ARM64)
 ┌──────────────────────────────────────────────────────────┐
 │ otelcol-contrib 0.166.0 — tâche planifiée SYSTEM          │
 │   windows_event_log : Application, System, Security,      │
 │                       PowerShell/Operational (resolve_sids)│
 │   resource : host.name, agent.*   file_storage : signet + │
 │   file d'envoi persistante                                │
 └───────────┬─────────────────────────────┬────────────────┘
             │ OTLP gRPC 4317               │ OTLP gRPC 5317
             │ TLS serveur + jeton bearer   │ TLS serveur + jeton bearer
             ▼                              ▼
 ┌───────────────────────── machine OrbStack otel-gateway (192.168.139.138) ─────────────────────────┐
 │ otelcol-gw-a (2 cœurs)                          │ otelcol-gw-b (2 cœurs)                            │
 │ memory_limiter → transform/winlogbeat → batch   │ memory_limiter → transform/winlogbeat → batch(100)│
 │ kafka exporter, encoding raw                    │ otlp_http JSON                                    │
 └───────────┬─────────────────────────────────────┴───────────────┬────────────────────────────────┘
             │ 1 message JSON = 1 événement                         │ 1 requête = 100 logRecords
             ▼                                                      ▼
 ┌──────────────────────────┐                        ┌──────────────────────────────┐
 │ Kafka 3.9.1 (kafka-lab)  │                        │ logstash-1:5048               │
 │ topic windows-eventlog   │                        │ pool1-gw_http_in (http+ruby)  │
 │ 6 partitions             │                        └──────────────┬───────────────┘
 └────────────┬─────────────┘                                       │
              │ groupe logstash-pool1-gw                            │
              ▼                                                     │
 ┌──────────────────────────────────┐                               │
 │ logstash-1 + logstash-2          │                               │
 │ pool1-gw_kafka_in (codec json)   │                               │
 └────────────┬─────────────────────┘                               │
              └──────────────► pool1-elasticsearch_out ◄─────────────┘
                               (data_stream_auto_routing, file persistée)
                                        │
                                        ▼
                      logs-windows.gw_kafka-default / logs-windows.gw_logstash-default
```

Pour le test, l'agent envoie **les mêmes événements aux deux gateways**, ce qui permet une comparaison événement par événement. En production, un agent n'a qu'un exportateur, pointé sur la VIP des gateways.

---

## 3. Composants et emplacements

| Composant | Emplacement | Version / détail |
|---|---|---|
| Agent | VM `win11-elk`, `C:\otelcol-contrib\` (`otelcol-contrib.exe`, `agent-gw.yaml`, `gw.token`, `ca.crt`, `storage-gw\`, `agent-gw.log`) | Contrib 0.166.0, tâche `otelcol-contrib-gw` (SYSTEM, au démarrage) |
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
| `otel-gateway/agent-contrib-windows.yaml` | configuration de l'agent Windows |
| `otel-gateway/gen-transform.py` | génère `gw-transform.yaml` à partir de la transformation OTTL du lab |
| `otel-gateway/gw-transform.yaml` | **généré** : processeur `transform/winlogbeat`, commun aux deux gateways |
| `otel-gateway/gw-a-kafka.yaml` | gateway A (Kafka) |
| `otel-gateway/gw-a-capture.yaml` | ajout à gw-a : capture des lots reçus des agents (pour le rejeu) |
| `otel-gateway/gw-b-logstash.yaml` | gateway B (Logstash HTTP) |
| `otel-gateway/run-gateways.sh` | déploie, valide et (re)lance les deux gateways |
| `otel-gateway/replay.py` | test de charge : rejoue les lots capturés vers une gateway |
| `otel-gateway/compare-fields.py` | comparaison champ par champ de deux data streams |
| `logstash/pipelines/pool1-gw_kafka_in.conf` | Logstash, cas A |
| `logstash/pipelines/pool1-gw_http_in.conf` (+ `.settings.json`) | Logstash, cas B |
| `windows/contrib-gw-setup-admin.ps1` | installation de l'agent sous SYSTEM (à lancer en administrateur) |
| `windows/proc-sampler.ps1` | mesure CPU et mémoire des collecteurs sur la VM (reconnaît `otelcol-contrib`) |

---

## 4. Sécurité : aucun certificat client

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

## 5. Mise en place pas à pas

Toutes les commandes se lancent depuis `elk-lab/` sur le Mac (`orb` = `~/.orbstack/bin/orb`).

### 5.1 Kafka (conteneur `kafka-lab`)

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

### 5.2 Binaire Contrib sur la gateway

```bash
orb -m otel-gateway -u root sh -c 'mkdir -p /opt/otelcol-gw/bin /opt/otelcol-gw/capture && cd /opt/otelcol-gw &&
  curl -sSfL -o contrib.tgz https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_linux_arm64.tar.gz &&
  tar -xzf contrib.tgz -C bin otelcol-contrib && bin/otelcol-contrib --version'
```

Le paquet soc-lab déjà installé (`/usr/bin/otelcol-contrib` 0.164.0, service `otelcol-contrib`) n'est pas modifié. Mais **son service doit être arrêté**, car il utilise le même port 4317 :

```bash
orb -m otel-gateway -u root systemctl stop otelcol-contrib
```

### 5.3 Certificat serveur des gateways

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

### 5.4 Jeton des agents

Il est créé une fois dans `.env` et n'est jamais affiché :

```bash
grep -q '^OTEL_GW_TOKEN=' .env || printf '\nOTEL_GW_TOKEN=%s\n' "$(openssl rand -hex 32)" >> .env
```

### 5.5 Gateways

```bash
./otel-gateway/run-gateways.sh                          # mode normal : data streams gw_kafka / gw_logstash, capture active
GW_DATASET_SUFFIX=_load ./otel-gateway/run-gateways.sh  # test de charge : gw_kafka_load / gw_logstash_load, sans capture
./otel-gateway/run-gateways.sh stop                     # arrêt
```

Le script fait cinq choses :
1. il régénère `gw-transform.yaml` ;
2. il copie les configurations dans `/etc/otelcol-gw/` ;
3. il écrit `gw-a.env` et `gw-b.env` (`GW_TOKEN`, `GW_NAME`, `GW_DATASET`, `GOMAXPROCS=2`) ;
4. il valide les deux configurations (`otelcol-contrib validate`) ;
5. il relance `otelcol-gw-a` et `otelcol-gw-b` avec `systemd-run` (`MemoryMax=2G`).

### 5.6 Pipelines Logstash (gestion centralisée)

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

### 5.7 Agent Windows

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

---

## 6. Configurations complètes

### 6.1 Agent Windows — `otel-gateway/agent-contrib-windows.yaml`

```yaml
# Agent OpenTelemetry Collector Contrib 0.166.0 sur win11-elk — test des architectures A et B.
# Déployé dans C:\otelcol-contrib\agent-gw.yaml, tâche planifiée SYSTEM « otelcol-contrib-gw »
# (windows/contrib-gw-setup-admin.ps1). SYSTEM : lecture du journal Security.
#
# Rôle de l'agent (léger, configuration stable) : lire, résoudre les SID, poser l'identité du poste
# (host.name, agent.*) en attributs de ressource, garder signet et file d'envoi sur disque, envoyer.
# Le format Winlogbeat est construit par la gateway (otel-gateway/gw-transform.yaml).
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

### 6.2 Gateway A (Kafka) — `otel-gateway/gw-a-kafka.yaml`

```yaml
# Gateway OTel Contrib 0.166.0 — cas A : agent → gateway → Kafka ← Logstash.
# Machine OrbStack otel-gateway (192.168.139.138), lancée par otel-gateway/run-gateways.sh :
#   otelcol-contrib --config gw-transform.yaml --config gw-a-kafka.yaml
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
      processors: [memory_limiter, transform/winlogbeat, batch/kafka]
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

### 6.3 Capture des lots des agents — `otel-gateway/gw-a-capture.yaml`

Ce fichier n'est ajouté à gw-a qu'en mode normal. Il fournit les données réelles du test de charge.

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

### 6.4 Gateway B (Logstash HTTP) — `otel-gateway/gw-b-logstash.yaml`

```yaml
# Gateway OTel Contrib 0.166.0 — cas B : agent → gateway → Logstash (sans Kafka).
# Machine OrbStack otel-gateway, lancée par otel-gateway/run-gateways.sh :
#   otelcol-contrib --config gw-transform.yaml --config gw-b-logstash.yaml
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
      processors: [memory_limiter, transform/winlogbeat, batch/logstash]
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

### 6.5 Transformation Winlogbeat (commune) — `otel-gateway/gw-transform.yaml`

**Fichier généré** par `otel-gateway/gen-transform.py` à partir de `transform/winlog` du collecteur du lab (`otel-opamp/otelcol-contrib-windows.yaml`). Ne pas le modifier à la main : modifier la source, puis relancer `run-gateways.sh`, qui le régénère.

Les règles de génération sont les suivantes :
- le body d'origine (sortie du récepteur) est copié dans `cache["src"]`, puis le body est vidé et reconstruit **imbriqué** (`body["winlog"]["channel"]`) ;
- chaque copie d'une valeur lue dans l'événement est protégée par `valeur != nil`, car OTTL crée sinon un champ vide `{}` ;
- `agent.*` et `host.name` viennent des **attributs de ressource posés par l'agent** ;
- `data_stream.*` et `event.dataset` sont posés ici (`GW_DATASET`) : Logstash route sans rien calculer ;
- `@timestamp` est pris dans `system_time` (TimeCreated, comme Winlogbeat), avec ses 7 décimales, et le codec json de Logstash le lit directement ;
- tous les attributs sont supprimés à la fin, puisque l'exportateur kafka `raw` ne garde que le body.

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
          - 'delete_matching_keys(attributes, ".*")'
```

### 6.6 Générateur — `otel-gateway/gen-transform.py`

```python
#!/usr/bin/env python3
"""Génère otel-gateway/gw-transform.yaml (processeur transform/winlogbeat des gateways) à partir de la
transformation OTTL du lab (otel-opamp/otelcol-contrib-windows.yaml, transform/winlog, contexte log).

Différences avec la version « agent » du lab :
  - le document Winlogbeat est construit dans le body, en map IMBRIQUÉE (body["winlog"]["channel"]), et non
    en attributs à noms pointés : l'exportateur kafka (encoding raw) ne garde que le body, et Logstash
    reçoit directement des champs imbriqués (pas de de_dot) ;
  - le body d'origine (sortie du récepteur windows_event_log) est lu depuis cache["src"] ;
  - chaque instruction qui copie une valeur est protégée par « valeur != nil » : sinon OTTL crée un champ vide ;
  - agent.* et host.name viennent des attributs de ressource posés par l'agent (identité du poste émetteur) ;
  - data_stream.* posé ici : Logstash n'a plus qu'à transmettre (data_stream_auto_routing).

Usage : python3 otel-gateway/gen-transform.py > otel-gateway/gw-transform.yaml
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

### 6.7 Script de déploiement des gateways — `otel-gateway/run-gateways.sh`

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
python3 "$LAB_DIR/otel-gateway/gen-transform.py" > "$LAB_DIR/otel-gateway/gw-transform.yaml"
for f in gw-transform.yaml gw-a-kafka.yaml gw-a-capture.yaml gw-b-logstash.yaml; do
  r sh -c "cat > /etc/otelcol-gw/$f" < "$LAB_DIR/otel-gateway/$f"
done
# Fichiers d'environnement (mode 600) : le jeton passe par l'entrée standard, jamais en argument
# GW_DATASET_SUFFIX (ex. _load) : data streams séparés pour le test de charge (otel-gateway/replay.py)
SUF="${GW_DATASET_SUFFIX:-}"
printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway-a\nGW_DATASET=windows.gw_kafka%s\nGOMAXPROCS=2\n' "$TOKEN" "$SUF" |
  r sh -c 'umask 077; cat > /etc/otelcol-gw/gw-a.env'
printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway-b\nGW_DATASET=windows.gw_logstash%s\nGOMAXPROCS=2\n' "$TOKEN" "$SUF" |
  r sh -c 'umask 077; cat > /etc/otelcol-gw/gw-b.env'

# Capture des lots des agents (gw-a) sauf en test de charge
CAP=""; [ -n "$SUF" ] || CAP="--config /etc/otelcol-gw/gw-a-capture.yaml"
extra() { [ "$1" = a-kafka ] && echo "$CAP"; true; }

echo "==> Validation"
for g in a-kafka b-logstash; do
  r sh -c "set -a; . /etc/otelcol-gw/gw-${g%%-*}.env; /opt/otelcol-gw/bin/otelcol-contrib validate \
    --config /etc/otelcol-gw/gw-transform.yaml --config /etc/otelcol-gw/gw-$g.yaml $(extra $g)" && echo "    gw-$g : valide"
done

echo "==> Démarrage"
for g in a-kafka b-logstash; do
  u=otelcol-gw-${g%%-*}
  r systemctl stop "$u" 2>/dev/null || true
  r systemctl reset-failed "$u" 2>/dev/null || true
  r systemd-run --unit="$u" --property=EnvironmentFile="/etc/otelcol-gw/gw-${g%%-*}.env" \
    --property=MemoryMax=2G /opt/otelcol-gw/bin/otelcol-contrib \
    --config /etc/otelcol-gw/gw-transform.yaml --config "/etc/otelcol-gw/gw-$g.yaml" $(extra $g) >/dev/null
done
sleep 5
for u in otelcol-gw-a otelcol-gw-b; do printf '    %s : %s\n' "$u" "$(r systemctl is-active "$u")"; done
r ss -ltn | awk '$4 ~ /:(4317|4318|5317|5318|8888|8889)$/ {print "    écoute " $4}'
```

### 6.8 Logstash, cas A — `logstash/pipelines/pool1-gw_kafka_in.conf`

Réglages : par défaut (`pipeline.workers` 2, `queue.type` memory).

```ruby
# Pipeline _IN du pool1 — test de l'architecture A : agent OTel Contrib → gateway OTel → Kafka ← Logstash.
# Topic windows-eventlog (conteneur kafka-lab), 1 message = 1 événement JSON déjà au format Winlogbeat, construit
# par la gateway (otel-gateway/gw-transform.yaml), data_stream.* compris -> logs-windows.gw_kafka-default.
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

### 6.9 Logstash, cas B — `logstash/pipelines/pool1-gw_http_in.conf`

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
  ruby {
    id   => "otlp_bodies"
    init => '
      def otlp_value(v)
        return nil if v.nil?
        if    v.key?("stringValue") then v["stringValue"]
        elsif v.key?("intValue")    then v["intValue"].to_i
        elsif v.key?("doubleValue") then v["doubleValue"].to_f
        elsif v.key?("boolValue")   then v["boolValue"]
        elsif v.key?("arrayValue")  then (v["arrayValue"]["values"] || []).map { |x| otlp_value(x) }
        elsif v.key?("kvlistValue") then
          h = {}
          (v["kvlistValue"]["values"] || []).each { |kv| h[kv["key"]] = otlp_value(kv["value"]) }
          h
        elsif v.key?("bytesValue")  then v["bytesValue"]
        else nil
        end
      end
    '
    code => '
      (event.get("resourceLogs") || []).each do |rl|
        (rl["scopeLogs"] || []).each do |sl|
          (sl["logRecords"] || []).each do |lr|
            doc = otlp_value(lr["body"])
            next unless doc.is_a?(Hash)
            new_event_block.call(LogStash::Event.new(doc))
          end
        end
      end
      event.cancel
    '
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

Réglages — `logstash/pipelines/pool1-gw_http_in.settings.json` (**indispensables**, voir §8.1) :

```json
{
  "pipeline.workers": 1,
  "pipeline.batch.size": 2,
  "queue.type": "memory"
}
```

### 6.10 Sortie Elasticsearch commune — `logstash/pipelines/per-pool/elasticsearch_out.conf` (existante, inchangée)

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

### 6.11 Installation de l'agent sous SYSTEM — `windows/contrib-gw-setup-admin.ps1`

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

### 6.12 Test de charge — `otel-gateway/replay.py`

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

### 6.13 Comparaison des champs — `otel-gateway/compare-fields.py`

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

---

## 7. Tests et résultats

### 7.1 Test de bout en bout (événement 4624 synthétique)

On a envoyé un faux événement 4624 en OTLP/HTTP aux deux gateways (`curl --cacert certs/ca.crt -H "Authorization: Bearer …"`) :
- **A et B** produisent le même document Winlogbeat imbriqué : `event.action logged-in`, `event.outcome success`, `event.category authentication`, `user.name`/`domain`, `source.ip`/`port`, `winlog.logon.type`, `message`, et `@timestamp` venant de TimeCreated ;
- **sans jeton** : HTTP 401.

Les documents de test ont été supprimés (`_delete_by_query?q=host.name:smoke-test`).

### 7.2 Rafale réelle : l'historique des 4 journaux

Au premier démarrage, l'agent (`start_at: beginning`) a envoyé **22 879 événements** à chacune des deux gateways.

| | A (Kafka) | B (Logstash HTTP, réglages par défaut) |
|---|---|---|
| Reçus par la gateway | 22 879 | 22 879 |
| Remis à Kafka / Logstash | 22 879 (retard de lecture Kafka : 0) | 10 401, puis blocage |
| Incident | logstash-1 a planté à cause de B | **logstash-1 : `OutOfMemoryError` dans `pool1-gw_http_in` (22:04:50)** |
| Indexés, événements distincts | 22 778 | 4 860 |
| Perdus | ~100 (déjà validés dans Kafka, encore en mémoire de logstash-1) | **~18 000** (file mémoire de Logstash, puis file de la gateway B, arrêtée) |
| Doublons | 1 167 (Kafka relivre à logstash-2) | 450 (relecture de la file persistée de `elasticsearch_out`) |

### 7.3 Test de charge : rejeu des mêmes lots réels

`replay.py` rejoue 3 fois les 51 lots capturés, soit **68 637 événements**, avec 4 connexions, vers chaque gateway. Chaque gateway est limitée à 2 cœurs. B a été réglé comme au §8.1.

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

### 7.4 Champs : A contre B, A contre Winlogbeat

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

### 7.5 Ressources de l'agent sur Windows (régime normal)

Mesure par les compteurs de performance (`Get-Counter`, 24 relevés espacés de 5 s), VM de 4 cœurs :

| Processus | CPU (% machine) moy / max | Mémoire privée | Threads |
|---|---|---|---|
| **otelcol-contrib (agent)** — 2 exportateurs, `resolve_sids` | **0,59 % / 1,40 %** | **59 Mo** | 16 |
| winlogbeat | 0,46 % / 6,07 % | 53 Mo | 18 |
| elastic-otel-collector (EDOT du test précédent) | 9,62 % / 32,45 % | 554 Mo | 26 |

L'agent Contrib léger est **presque à égalité avec Winlogbeat**. EDOT est faussé ici : il ne joint plus Elasticsearch depuis le changement d'IP d'es01 (§8.5).

---

## 8. Problèmes rencontrés et enseignements

### 8.1 Cas B : plantage mémoire de Logstash

**Cause.** Une requête de la gateway contient 100 événements, mais pour Logstash elle **compte pour un seul événement**. Avec les réglages par défaut (2 workers, `pipeline.batch.size` 125), Logstash peut avoir jusqu'à 250 requêtes en vol, soit environ 25 000 événements décodés en objets Ruby. C'est beaucoup trop pour un tas de 512 Mo.

**Correction appliquée :**
- `pool1-gw_http_in.settings.json` : `pipeline.workers` 1, `pipeline.batch.size` 2 ;
- gateway B : `send_batch_size`/`send_batch_max_size` 100, `sending_queue.num_consumers` 2.

**Ce qui reste fragile avec B :**
- le réglage dépend de la taille des événements ;
- la gateway absorbe tout le retard en mémoire (1,1 Go pendant le test) ;
- `otlp_http` ne vise qu'une adresse, ce qui exige un répartiteur HTTP devant Logstash ;
- l'entrée http **répond 200 avant que l'événement soit persisté**, donc un plantage fait perdre ce qui était en mémoire.

### 8.2 Cas A : au moins une fois, avec doublons

Au plantage de logstash-1, Kafka a relivré à logstash-2 les messages non validés : **1 167 doublons**. Environ 100 événements déjà validés dans Kafka mais encore dans la file mémoire de `pool1-gw_kafka_in` ont été perdus.

En production, deux mesures s'imposent :
- une file persistée sur le pipeline `*_in` ;
- un `_id` déterministe (empreinte de `computer_name` + `channel` + `record_id`, sortie `elasticsearch` avec `document_id`) pour supprimer les doublons.

### 8.3 OTTL (Contrib 0.166.0)

- **Pas de fonction `Unflatten` ni `unflatten`.** On construit donc le body imbriqué directement.
- **OTTL crée lui-même les niveaux intermédiaires** d'une map : `set(body["winlog"]["process"]["thread"]["id"], 42)` fonctionne sans initialisation.
- **Écrire une valeur nil crée un champ vide** (`"ip": {}`). Il faut garder chaque instruction avec `where … != nil`.
- **`FormatTime(time, "%Y-%m-%dT%H:%M:%S.%LZ")` perd les millisecondes.** On utilise `system_time`, la chaîne ISO du récepteur.
- **Les noms d'exportateurs ont changé :** `otlp_grpc`, `otlp_http`, `kafka`.
- **Avec l'exportateur `kafka`, `encoding: raw` sérialise un body map en JSON, un message par enregistrement, et ignore les attributs.**

### 8.4 Récepteur `windows_event_log`

- Le défaut du nom de tâche est **toujours présent en 0.166.0** (§7.4).
- `resolve_sids` existe en 0.166 : il ajoute `<Champ>Sid_Resolved` / `_Account` / `_Domain` / `_Type` dans `event_data`.
- Les GUID sont rendus en minuscules, et les codes `%%` ne sont pas traduits.

### 8.5 Environnement du lab

- **Les IP des conteneurs Elasticsearch ont changé** au redémarrage (es01 : 192.168.138.15 → **192.168.97.7**).
  - `proc-sampler` (VM) n'envoie plus rien : il vise encore .15.
  - La télémétrie de l'EDOT de la VM est cassée pour la même raison.
  - Les deux sont à corriger, ce qui demande un passage administrateur pour `proc-sampler`.
- **Le redémarrage de la machine `otel-gateway` relance la gateway soc-lab** (service activé), qui occupe le port 4317.
- **Unités systemd transitoires :** les gateways ne survivent pas à un redémarrage de la machine. Il faut relancer `run-gateways.sh`.
- **Outil de sécurité de Claude Code :** il refuse un `rm` dans un `orb … sh -c`. Les scripts écrivent donc dans de nouveaux fichiers plutôt que de supprimer.

---

## 9. Exploitation : vérifier, mesurer, dépanner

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
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/_cat/indices/.fs-logs-windows.gw*?v&expand_wildcards=all"   # failure store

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
| `logs-windows.gw_kafka-default` | cas A, en continu |
| `logs-windows.gw_logstash-default` | cas B, en continu (rafale initiale en partie perdue) |
| `logs-windows.gw_kafka_load-default`, `logs-windows.gw_logstash_load-default` | tests de charge (événements rejoués, doublons voulus) |
| `logs-windows.gw_kafka_wlbpipe-default` | A réindexé à travers `winlogbeat-9.5.4-routing` |

---

## 10. Retour arrière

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
for ds in logs-windows.gw_kafka-default logs-windows.gw_logstash-default logs-windows.gw_kafka_load-default \
          logs-windows.gw_logstash_load-default logs-windows.gw_kafka_wlbpipe-default; do
  curl -s --cacert certs/ca.crt -u "elastic:$P" -X DELETE "https://localhost:9200/_data_stream/$ds"; echo; done
```

Dans la VM, en administrateur :

```powershell
Stop-ScheduledTask otelcol-contrib-gw; Unregister-ScheduledTask otelcol-contrib-gw -Confirm:$false
Get-Process otelcol-contrib -ErrorAction SilentlyContinue | Stop-Process
# facultatif : Remove-Item C:\otelcol-contrib\agent-gw.yaml, gw.token, run-agent-gw.ps1, storage-gw\ -Recurse
```

---

## 11. Écarts entre le lab et la production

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

## 12. Suite proposée

1. **Parité Winlogbeat :**
   - ajouter `pipeline => "winlogbeat-9.5.4-routing"` (sortie dédiée ou `pool1-elasticsearch_out` conditionnel) ;
   - simplifier la transformation de la gateway : garder la forme brute Winlogbeat et supprimer les règles ECS que l'ingest pipeline refait ;
   - corriger sur la gateway les GUID en majuscules, `\r\n` → `\n`, `host.name` non modifié, `opcode`, et une table des codes `%%` courants ;
   - refaire `compare-fields.py`.
2. **Mesure de l'agent :** corriger l'IP d'es01 dans `proc-sampler.ps1` (passage administrateur), puis mesurer une rafale et le régime normal sur plusieurs heures.
3. **Fiabilité de A :** file persistée sur `pool1-gw_kafka_in`, `document_id` déterministe, puis nouveau test de plantage de Logstash.
4. **Sécurité de Kafka :** SASL_SSL (SCRAM) sur `kafka-lab`, côté gateway et côté Logstash.
5. **Gateways permanentes :** unités systemd définitives, ou abandon du service soc-lab sur cette machine.
