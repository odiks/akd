# Journaux Windows avec OpenTelemetry Collector Contrib : agent → gateway → Kafka ← Logstash → Elasticsearch

*Lab elk-lab. Test des architectures le 2026-12-01 ; architecture retenue le 2026-12-07 ; test des récepteurs, HAProxy, tests de pannes, Splunk et format Snare le 2026-12-11 ; format du message, empreinte et routage revus le 2026-12-18 ; fiabilité de l'agent et des gateways, passage en 0.167.0 et HAProxy en passthrough TLS le 2026-12-18 (soir) ; abonnements WEC analysés et transposés, 3 variantes de config de l'agent, fusion testée le 2026-12-24 ; doc à jour au 2026-12-24.*

**Architecture retenue :** agent OTel Contrib (Windows) → **HAProxy** → N gateways OTel Contrib → **Kafka** ← Logstash → **Splunk** (destination finale réelle, format **Snare** attendu par le SOC) et Elasticsearch.
Destinations : Splunk index `windows_snare` (sourcetype `snare`) ; Elasticsearch **`logs-windowseventlogreceiver_gw_kafka-default`** depuis le 16/12 (champs à plat, destination choisie par Logstash depuis le 18/12, vue Kibana « Windows – agent OTel via Kafka (champs à plat, depuis le 16/12) ») ; avant : `logs-windowseventlogreceiver_gw_kafka.otel-default` (vue « Windows – agent OTel via gateway A (Kafka) »).
Messages Kafka consultables dans **Redpanda Console** : http://localhost:8080. Splunk Web : http://localhost:8000.

**Objectif de fiabilité : ni perte ni doublon.** État au 18/12 (0.167.0) :
- **gateways → Kafka → Logstash → Elasticsearch / Splunk** : aucune perte et **aucun doublon** mesurés, gateway tuée en pleine charge ou Kafka arrêté 90 s (file persistante sur disque des gateways, 8.13) ; doublons encore possibles à la relance de Logstash (relecture Kafka) ;
- **agent** : bookmark sur les 7 journaux critiques, file d'envoi en mémoire avec `wait_for_result` ; pas de perte sur une panne de la gateway seule ; **perte d'au plus une lecture (`max_reads` = 100 événements) par journal critique si l'agent s'arrête pendant une panne de la gateway** (défaut du récepteur, 9.27 ; choix en attente, 13) ;
- reste ouvert : dédoublonnage avant Splunk, accusé HEC (13).

**État au 2026-12-18 :**
- **agent** (win11-elk), **Contrib 0.167.0** depuis le 18/12 : un fichier, [windows/configotel-win-modif.yml](../windows/configotel-win-modif.yml), repris le 18/12 d'après la config de référence (captures d'écran) — 33 récepteurs filtrés par XPath (Security : 136 EventID), `resolve_sids`, `retry_on_failure` sur tous les récepteurs, **bookmark** (`file_storage/bookmarks`, seule écriture disque de l'agent) sur 7 journaux critiques (Security, System, Windows PowerShell, PowerShell/Operational, TaskScheduler, RDP, Defender) ; `memory_limiter`, `resource_detection`, `filter/security` sur le body, `resource/agent`, **`transform/snare`** (ligne Snare 15 champs, utilisateur `TargetUserName` sinon `SubjectUserName`, champs `event.*`, `user.*`, `date2`, message nettoyé, **empreinte `event.fingerprint`**) ; **plus de processeur `batch`** ; **un seul exportateur** OTLP HTTP vers HAProxy, file d'envoi **en mémoire** (100 Mio) avec lots dans la file (500–1 000 événements, 1 s), `wait_for_result`, `block_on_overflow` ; exportateur `debug` retiré ; télémétrie interne par le récepteur local 127.0.0.1:4319 ;
- **HAProxy** (machine `otel-gateway`, :4318) : **passthrough TLS** (mode tcp) depuis le 18/12 : ne déchiffre rien, le TLS est terminé par les gateways ; répartition par connexion (`leastconn`), contrôle de santé, redistribution si une gateway refuse la connexion ; [otel-gateway/haproxy.cfg](../otel-gateway/haproxy.cfg) ;
- **gateways** : **3** processus `otelcol-gateway-1..3` (127.0.0.1:1431<i>), **Contrib 0.167.0** depuis le 18/12, un seul fichier [otel-gateway/gateway.yaml](../otel-gateway/gateway.yaml) — réception OTLP HTTP seule (TLS, jeton), requête jusqu'à 64 Mio ; `resource/collector` (`collector.*`) puis **`transform/raw`** : tout l'événement à plat, **`keep_keys`** (liste des champs envoyés, 3.7) ; Kafka en encodage `raw` ; **file persistante sur disque** devant Kafka (`file_storage/kafka`, 2 Gio par gateway) : réponse à l'agent dès l'écriture sur disque, envoi à Kafka ensuite, nouveaux essais sans limite ; plus de calcul de destination ni d'empreinte ;
- **Kafka** : conteneur `kafka-lab`, topic `windows-eventlog` ; **Redpanda Console** : conteneur `redpanda-console` ;
- **Logstash** : pipeline `pool1-gw_kafka_in` (logstash-1), lecture en `codec => json`, **choix de la destination** (`data_stream`, 18/12), envoi à `pool1-elasticsearch_out` **et** `pool1-splunk_out` (HEC, ligne Snare, `event.fingerprint`) ;
- **Splunk** : conteneur `splunk-lab` (Splunk Enterprise 9.4.4), index `windows_snare`, HEC avec le jeton `logstash` ;
- **Elasticsearch** : cluster recréé le 07/12, licence d'essai jusqu'au 06/01/2027.
- **Tests** : récepteurs 413/413 (8.9) ; pannes sans perte (8.10) ; chaîne complète jusqu'à Splunk (8.12) ; le 18/12, après chaque changement, vrais événements de l'agent retrouvés dans Splunk par `event.fingerprint`, 0 doublon (190/190, 200/200…) ; **18/12 (soir), 8.13** : gateway tuée et Kafka arrêté 90 s : 45 768/45 768, 0 doublon ; agent tué pendant une panne de la gateway : une lecture perdue par journal critique (61 événements en 0.167) ; **test de charge et dimensionnement pour 65 000 postes (8.14)** : 10 000 agents connectés en même temps, 0 erreur. Exportateurs `debug` retirés de l'agent et des gateways (18/12).
- **24/12 : migration des abonnements WEC.** Les 3 abonnements WEC du SOC (WEC-01, WEC-02 et WEC-03) ont été transcrits, nettoyés et traduits en récepteurs OTel ([windows/wec/](../windows/wec/), 7.19). Trois variantes de config de l'agent existent : Winlogbeat (la config actuelle), WEC et fusion des deux ([windows/agent-variantes/](../windows/agent-variantes/), 7.20). **La variante fusion, avec 35 récepteurs, est installée sur win11-elk depuis le 24/12 à 11 h 09.** Ses 35 filtres sont acceptés par Windows, et les 725 événements produits ont tous été retrouvés dans Elasticsearch et dans Splunk (8.15).
- **Supervision** : télémétrie interne des gateways et de l'agent dans `metrics-collectortelemetry.otel-default` (intégration Kibana « OpenTelemetry Collector Internal Telemetry », 10.1) ; comptage du flux (`otelflow`) et dashboard Grafana « Chaîne Windows : agent → Splunk » (10.2).
- **Point ouvert sur le format Snare :** catégorie (champ 13) fausse pour une partie des événements (« Process Creation » pour 4624, 4634, 4672…), défaut du récepteur (9.23) ; option 1 en attente.

**Abandonné :** gateway B (gateway → Logstash en HTTP, sans Kafka), mode Winlogbeat de la gateway, transformation `snr` sur la gateway. Les fichiers correspondants ont été supprimés le 07/12 (archive hors dépôt).

Cette doc est générée : modifier `docs/OTEL-GATEWAY-KAFKA-LOGSTASH.src.md`, puis `python3 docs/render-otel-gateway-doc.py`. Les configurations sont recopiées depuis les fichiers en place.

---

## Sommaire

1. [Objectif et principes](#1-objectif-et-principes)
2. [Architecture](#2-architecture)
3. [Modèle de données OTel, transport et exemples](#3-modèle-de-données-otel-transport-et-exemples)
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

**Objectif.** Collecter les journaux d'événements Windows sur chaque host avec OpenTelemetry Collector **Contrib** (distribution communautaire, sans composant Elastic), les envoyer à un pool de gateways OTel derrière un répartiteur, puis à Logstash par Kafka, et les livrer à **Splunk au format Snare** (attendu par le SOC), avec une copie dans Elasticsearch. **Aucune perte et aucun doublon** : c'est le critère de chaque choix ci-dessous. Logstash doit avoir le moins de travail possible.

**Répartition du travail :**

| Niveau | Rôle | Pourquoi |
|---|---|---|
| **Agent** (chaque host) | lire et filtrer les journaux (requêtes XPath, `filter/security`), garder sa position de lecture (bookmark, journaux critiques), poser l'identité et la classification du poste (ressource), calculer la ligne `snr`, les champs `event.*` / `user.*`, le message nettoyé et l'empreinte `event.fingerprint`, envoyer | accès local nécessaire ; données métier produites à la source |
| **HAProxy** | adresse unique des agents, répartition **par connexion** entre les gateways (passthrough TLS : rien n'est déchiffré), retrait d'une gateway en panne | une gateway peut tomber ou être relancée sans que les agents changent d'adresse |
| **Gateway** | authentifier les agents, signer le passage (`collector.*`), **adapter au transport** : mettre tout l'événement à plat dans le body (Kafka `raw` n'envoie que le body) et **ne garder que les champs voulus** (`keep_keys`), écrire dans sa **file persistante sur disque**, répondre, puis envoyer à Kafka | le format de transport est une contrainte de la sortie : il se change sur N gateways, pas sur tout le parc |
| **Kafka** | tampon, rejeu, répartition entre Logstash | Logstash reçoit un document par événement, sans découpage |
| **Logstash** | lire Kafka en `codec => json`, **choisir la destination Elasticsearch** (`data_stream`), transmettre à Elasticsearch ; pour Splunk : envoyer la ligne Snare et l'empreinte à HEC | le document arrive prêt ; la ligne Snare et l'empreinte sont calculées sur l'agent |
| **Splunk** | destination finale (SOC), index `windows_snare` | format Snare attendu par le SOC |

**Pourquoi Kafka :** Contrib n'a pas d'exportateur `logstash` (protocole Beats) et Logstash n'a pas d'entrée OTLP. Kafka en encodage `raw` est le seul lien propre : un message JSON par événement. La voie HTTP (gateway B) envoie des lots OTLP que Logstash doit découper en Ruby, avec un risque mémoire (voir 9.1).

---

## 2. Architecture

```
            win11-elk (Windows 11 ARM64)
 ┌───────────────────────────────────────────────────────────────┐
 │ otelcol-contrib 0.167.0 — tâche planifiée SYSTEM               │
 │ config windows/configotel-win-modif.yml                        │
 │   33 récepteurs windows_event_log (XPath, Suppress, resolve_sids;│
 │   bookmark sur les 7 journaux critiques)                       │
 │   memory_limiter → resource_detection → filter/security        │
 │   → resource/agent → transform/snare (Snare, event.fingerprint)│
 │   → otlp_http : file en mémoire 100 Mio, lots dans la file,    │
 │     wait_for_result (pas de processeur batch)                  │
 └──────────────────────────────┬────────────────────────────────┘
                                │ OTLP HTTP 4318 (HTTPS) — TLS serveur + jeton bearer
                                ▼
 ┌──────────── machine OrbStack otel-gateway (192.168.139.138) ─────────────────┐
 │ HAProxy :4318 — passthrough TLS (mode tcp, rien n'est déchiffré),             │
 │   leastconn par connexion, santé (health_check) ; stats 127.0.0.1:8404        │
 │        │                     │                     │                          │
 │        ▼                     ▼                     ▼                          │
 │ otelcol-gateway-1     otelcol-gateway-2     otelcol-gateway-3                 │
 │ 127.0.0.1:14311       127.0.0.1:14312       127.0.0.1:14313                   │
 │ memory_limiter → resource/collector → transform/raw (à plat, keep_keys)       │
 │ TLS terminé ici (certificat otel-gateway.orb.local), jeton vérifié            │
 │ → kafka (raw) via file persistante sur disque (2 Gio par gateway) :           │
 │ réponse à l'agent après l'écriture sur disque, puis envoi à Kafka             │
 └──────────────────────────────┬───────────────────────────────────────────────┘
                                │ 1 message JSON = 1 événement
                                ▼
 ┌──────────────────────────────┐        ┌──────────────────────────────┐
 │ Kafka 3.9.1 (kafka-lab)      │◄───────│ Redpanda Console (:8080)      │
 │ topic windows-eventlog (×6)  │        │ lecture des messages          │
 └──────────────┬───────────────┘        └──────────────────────────────┘
                │ groupe logstash-pool1-gw
                ▼
 ┌──────────────────────────────────┐
 │ logstash-1 (logstash-2 arrêté)   │
 │ pool1-gw_kafka_in (codec json,   │
 │   choix du data_stream)          │
 └───────┬───────────────────┬──────┘
         ▼                   ▼
 pool1-elasticsearch_out   pool1-splunk_out (file persistée)
         │                   │ HEC https://splunk-lab.orb.local:8088 (ligne Snare + event.fingerprint)
         ▼                   ▼
 logs-windowseventlog…     Splunk splunk-lab : index windows_snare, sourcetype snare
 receiver_gw_kafka-default
```

En production : un agent par host, un pool de gateways (≥ 2 par site) derrière une VIP ou un HAProxy redondant, Kafka à 3 brokers ou plus (voir 12).

---

## 3. Modèle de données OTel, transport et exemples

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

| Partie | Contenu dans ce montage | Posé par (agent) |
|---|---|---|
| `body` | l'événement Windows **décodé** : `channel`, `computer`, `event_id`, `record_id`, `provider`, `event_data`, `rendering_info`, `system_time`, `details`… | récepteur `windows_event_log` |
| `resource.attributes` | `host.name`, `agent.type`, `agent.name`, `agent.id`, `agent.version`, `tags`, `environment` | `resource/agent` |
| `attributes` | `log.record.original` (XML brut) | récepteur (`include_log_record_original`) |
| `attributes` | `snr` (ligne Snare, 3.6), `host.name`, `event.channel` (`log.channel` avant le 18/12), `event.code`, `event.provider`, `event.record_id`, `event.keywords`, `date2`, **`event.fingerprint`** | `transform/snare` (18/12 ; avant `transform/snr`) |
| `body` (ajouts de l'agent) | `user.name`, `user.domain`, `keywords` (texte), `message` (texte rendu complet, sans retours à la ligne) | `transform/snare` |

Depuis le 18/12, l'agent ne pose plus de `data_stream.*` ni d'`event.dataset` (processeur `attributes/elasticsearch` retiré) : la destination est choisie par Logstash.
| `body.security` | `user_id` (SID) et, depuis le 11/12, `account`, `account_type`, `user_name`, `domain` | récepteur (`resolve_sids`) |

Règle de rangement : une valeur **fixe pour le poste** va dans la ressource (une fois par lot) ; une valeur **propre à l'événement** va dans les attributs.

### 3.2 Enveloppe OTLP et encodage de l'exportateur Kafka

Entre l'agent et la gateway, OTLP transporte des **lots** : `resourceLogs[].scopeLogs[].logRecords[]`, chaque valeur typée.

| Encodage de l'exportateur `kafka` | Un message Kafka contient | Côté Logstash |
|---|---|---|
| **`raw`** (retenu) | **un événement** : uniquement son `body`, en JSON (attributs et ressource ignorés) | `codec => json` suffit |
| `otlp_json` | une enveloppe OTLP (un lot) | découpage nécessaire (Ruby) |
| `otlp_proto` (défaut) | une enveloppe OTLP binaire | illisible par `codec => json` |

### 3.3 `transform/passthrough` : pourquoi sur la gateway

> **Historique.** `transform/passthrough` a été remplacé le 18/12 par `transform/raw` (format décrit en 3.7). Les raisons ci-dessous (mise en forme sur la gateway et non sur l'agent) restent valables.

Comme `raw` n'envoie que le body, la gateway **range tout l'événement OTel dans le body** juste avant Kafka : `@timestamp` (TimeCreated), `body.structured` (événement), `attributes`, `resource.attributes`, `data_stream` (de l'agent, avec le suffixe `_gw_kafka` avant `.otel`) et `labels.otel_gateway`. C'est la structure de l'exportateur Elasticsearch d'OTel en mode `otel`, attendue par le modèle d'index `logs-*.otel-*`.

Sur l'agent, ce serait possible mais déconseillé : la ressource serait recopiée dans chaque événement (plus de réseau et de CPU sur chaque poste), la gateway ne pourrait plus filtrer ni router sur les attributs, et un changement de sortie imposerait de redéployer tous les postes. Le suffixe et `labels.otel_gateway` dépendent de toute façon de la gateway.

Une version plus courte (une map littérale, 5 instructions au lieu de 20) a été testée le 07/12 : résultat identique pour les événements Windows, mais elle échoue pour un log sans `system_time` ou sans `data_stream` (OTTL refuse une valeur absente dans une map). La version complète, avec valeurs de secours, est gardée.

**Essai sans `transform/passthrough` (04/12) :** le message ne contenait plus que l'événement Windows ; `snr`, `agent.*`, `tags`, `data_stream` perdus, `@timestamp` = heure de lecture par Logstash, et **Elasticsearch refusait 100 % des documents** (`Cannot write to a field alias [message]` dans le modèle `.otel`), rangés dans le failure store alors que Logstash comptait des succès.

**Essais du 07/12 sur la gateway :**

| Essai | Message Kafka | Résultat dans Elasticsearch |
|---|---|---|
| `otlp_json` sans `transform/passthrough` | une enveloppe OTLP = un lot (41 événements dans le message lu) | 24 documents acceptés, mais **un document par lot** (`resourceLogs` imbriqué, `@timestamp` = heure de lecture) : recherche par événement impossible |
| `raw` sans `transform/passthrough` | l'événement Windows seul | **444 refusés** (alias `message` du modèle `.otel`), plus aucun log win11 dans la vue |
| `raw` **avec** `transform/passthrough` (rétabli) | document complet | flux normal, 0 refus |

### 3.4 Messages bruts : traitement dans Logstash

Pour qu'un message **brut** (gateway en `raw` sans `transform/passthrough`) ne soit plus refusé, `pool1-gw_kafka_in` le reconnaît à l'absence de `data_stream` et :
1. le date avec `system_time` (TimeCreated de l'événement) au lieu de l'heure de lecture (filtre `date`) ;
2. l'envoie dans **`logs-windows.gw_kafka_raw-default`**, un data stream **sans `.otel`** : son modèle d'index standard (`logs-*-*`) accepte le champ `message`.

Les messages complets portent déjà `data_stream` et ne sont pas touchés. Ce traitement sert de filet de sécurité : il rend les messages bruts indexables, mais ne peut pas rendre `snr`, `agent.*`, `tags`, `environment` ni l'heure OTel, qui ne quittent pas la gateway en `raw` sans `transform/passthrough`.

**Vérifié le 07/12 :** un message brut réel republié dans Kafka a été indexé avec la bonne heure ; puis les **462 événements bruts de l'essai** (21:07 → 21:14 UTC), relus dans Kafka et republiés, ont tous été indexés (0 refus). Vue Kibana : « Windows – gateway A (Kafka) brut, sans transform/passthrough ».

### 3.5 Exemples de messages Kafka (07/12)

Le même vrai événement win11 (4624, enregistrement 130804), exporté de trois façons par un collecteur de test vers des topics de test (`exemple-raw-passthrough`, `exemple-raw`, `exemple-otlp-json`, visibles dans Redpanda Console). Fichiers mis en forme ; dans Kafka, un message tient sur une ligne.

| Fichier | Exportateur | Taille | Contenu |
|---|---|---|---|
| `otel-gateway/exemples/logs-exemple-1-raw-avec-passthrough.json` | `raw` + `transform/passthrough` (**en place**) | 17 Ko | document complet |
| `otel-gateway/exemples/logs-exemple-2-raw-sans-passthrough.json` | `raw` sans transformation | 6,5 Ko | événement Windows seul (`snr`, ressource, heure OTel, destination perdus) |
| `otel-gateway/exemples/logs-exemple-3-otlp_json-sans-passthrough.json` | `otlp_json` sans transformation | 19 Ko | enveloppe OTLP complète, valeurs typées |

**1. `raw` avec `transform/passthrough` (configuration en place) :**

```json
{
  "@timestamp": "2026-12-07T20:52:46.1086309Z",
  "attributes": {
    "event.code": "4624",
    "event.dataset": "windowseventlogreceiver.otel",
    "event.keywords": "Audit Success",
    "event.provider": "Microsoft-Windows-Security-Auditing",
    "event.record_id": "130804",
    "host.name": "WIN11-ELK",
    "log.channel": "Security",
    "log.record.original": "<Event xmlns='http://schemas.microsoft.com/win/2004/08/events/event'><System><Provider Name='Microsoft-Windows-Security-Auditing' Guid='{54849625-5478-4994-a5ba-3e3b0328c30d}'/><EventID>4624</EventID><Version>3</Version><Level>0</Level><Task>12544</Task><Opcode>0</Opcode><Keywords>0x8020000000000000</Keywords><TimeCreated SystemTime='2026-12-07T20:52:46.1086309Z'/><EventRecordID>130804</EventRecordID><Correlation ActivityID='{bacf5fe0-7e54-0000-7060-cfba547edd01}'/><Execution ProcessID='904' ThreadID='996'/><Channel>Security</Channel><Computer>WIN11-ELK</Computer><Security/></System><EventData><Data Name='SubjectUserSid'>S-1-5-18</Data><Data Name='SubjectUserName'>WIN11-ELK$</Data><Data Name='SubjectDomainName'>WORKGROUP</Data><Data Name='SubjectLogonId'>0x3e7</Data><Data Name='TargetUserSid'>S-1-5-21-754927779-2932696676-2775265478-1000</Data><Data Name='TargetUserName'>elk</Data><Data Name='TargetDomainName'>WIN11-ELK</Data><Data Name='TargetLogonId'>0x5b228a3</Data><Data Name='LogonType'>2</Data><Data Name='LogonProcessName'>Advapi  </Data><Data Name='AuthenticationPackageName'>MICROSOFT_AUTHENTICATION_PACKAGE_V1_0</Data><Data Name='WorkstationName'>WIN11-ELK</Data><Data Name='LogonGuid'>{00000000-0000-0000-0000-000000000000}</Data><Data Name='TransmittedServices'>-</Data><Data Name='LmPackageName'>-</Data><Data Name='KeyLength'>0</Data><Data Name='ProcessId'>0xcd0</Data><Data Name='ProcessName'>C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe</Data><Data Name='IpAddress'>-</Data><Data Name='IpPort'>-</Data><Data Name='ImpersonationLevel'>%%1833</Data><Data Name='RestrictedAdminMode'>-</Data><Data Name='RemoteCredentialGuard'>-</Data><Data Name='TargetOutboundUserName'>-</Data><Data Name='TargetOutboundDomainName'>-</Data><Data Name='VirtualAccount'>%%1843</Data><Data Name='TargetLinkedLogonId'>0x5b22873</Data><Data Name='ElevatedToken'>%%1843</Data></EventData><RenderingInfo Culture='en-US'><Message>An account was successfully logged on.&#13;&#10;&#13;&#10;Subject:&#13;&#10;&#9;Security ID:&#9;&#9;S-1-5-18&#13;&#10;&#9;Account Name:&#9;&#9;WIN11-ELK$&#13;&#10;&#9;Account Domain:&#9;&#9;WORKGROUP&#13;&#10;&#9;Logon ID:&#9;&#9;0x3E7&#13;&#10;&#13;&#10;Logon Information:&#13;&#10;&#9;Logon Type:&#9;&#9;2&#13;&#10;&#9;Restricted Admin Mode:&#9;-&#13;&#10;&#9;Remote Credential Guard:&#9;-&#13;&#10;&#9;Virtual Account:&#9;&#9;No&#13;&#10;&#9;Elevated Token:&#9;&#9;No&#13;&#10;&#13;&#10;Impersonation Level:&#9;&#9;Impersonation&#13;&#10;&#13;&#10;New Logon:&#13;&#10;&#9;Security ID:&#9;&#9;S-1-5-21-754927779-2932696676-2775265478-1000&#13;&#10;&#9;Account Name:&#9;&#9;elk&#13;&#10;&#9;Account Domain:&#9;&#9;WIN11-ELK&#13;&#10;&#9;Logon ID:&#9;&#9;0x5B228A3&#13;&#10;&#9;Linked Logon ID:&#9;&#9;0x5B22873&#13;&#10;&#9;Network Account Name:&#9;-&#13;&#10;&#9;Network Account Domain:&#9;-&#13;&#10;&#9;Logon GUID:&#9;&#9;{00000000-0000-0000-0000-000000000000}&#13;&#10;&#13;&#10;Process Information:&#13;&#10;&#9;Process ID:&#9;&#9;0xcd0&#13;&#10;&#9;Process Name:&#9;&#9;C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe&#13;&#10;&#13;&#10;Network Information:&#13;&#10;&#9;Workstation Name:&#9;WIN11-ELK&#13;&#10;&#9;Source Network Address:&#9;-&#13;&#10;&#9;Source Port:&#9;&#9;-&#13;&#10;&#13;&#10;Detailed Authentication Information:&#13;&#10;&#9;Logon Process:&#9;&#9;Advapi  &#13;&#10;&#9;Authentication Package:&#9;MICROSOFT_AUTHENTICATION_PACKAGE_V1_0&#13;&#10;&#9;Transited Services:&#9;-&#13;&#10;&#9;Package Name (NTLM only):&#9;-&#13;&#10;&#9;Key Length:&#9;&#9;0&#13;&#10;&#13;&#10;This event is generated when a logon session is created. It is generated on the computer that was accessed.&#13;&#10;&#13;&#10;The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.&#13;&#10;&#13;&#10;The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).&#13;&#10;&#13;&#10;The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.&#13;&#10;&#13;&#10;The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.&#13;&#10;&#13;&#10;The impersonation level field indicates the extent to which a process in the logon session can impersonate.&#13;&#10;&#13;&#10;The authentication information fields provide detailed information about this specific logon request.&#13;&#10;&#9;- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.&#13;&#10;&#9;- Transited services indicate which intermediate services have participated in this logon request.&#13;&#10;&#9;- Package name indicates which sub-protocol was used among the NTLM protocols.&#13;&#10;&#9;- Key length indicates the length of the generated session key. This will be 0 if no session key was requested.</Message><Level>Information</Level><Task>Process Creation</Task><Opcode>Info</Opcode><Channel>Security</Channel><Provider>Microsoft Windows security auditing.</Provider><Keywords><Keyword>Audit Success</Keyword></Keywords></RenderingInfo></Event>",
    "snr": "WIN11-ELK\tMSWinEventLog\t1\tSecurity\t130804\tN/A\t4624\tMicrosoft-Windows-Security-Auditing\tN/A\tN/A\tAudit Success\tWIN11-ELK\tN/A\t\tAn account was successfully logged on. Subject: Security ID: S-1-5-18 Account Name: WIN11-ELK$ Account Domain: WORKGROUP Logon ID: 0x3E7 Logon Information: Logon Type: 2 Restricted Admin Mode: - Remote Credential Guard: - Virtual Account: No Elevated Token: No Impersonation Level: Impersonation New Logon: Security ID: S-1-5-21-754927779-2932696676-2775265478-1000 Account Name: elk Account Domain: WIN11-ELK Logon ID: 0x5B228A3 Linked Logon ID: 0x5B22873 Network Account Name: - Network Account Domain: - Logon GUID: {00000000-0000-0000-0000-000000000000} Process Information: Process ID: 0xcd0 Process Name: C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe Network Information: Workstation Name: WIN11-ELK Source Network Address: - Source Port: - Detailed Authentication Information: Logon Process: Advapi   Authentication Package: MICROSOFT_AUTHENTICATION_PACKAGE_V1_0 Transited Services: - Package Name (NTLM only): - Key Length: 0 This event is generated when a logon session is created. It is generated on the computer that was accessed. The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe. The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network). The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on. The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases. The impersonation level field indicates the extent to which a process in the logon session can impersonate. The authentication information fields provide detailed information about this specific logon request. - Logon GUID is a unique identifier that can be used to correlate this event with a KDC event. - Transited services indicate which intermediate services have participated in this logon request. - Package name indicates which sub-protocol was used among the NTLM protocols. - Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
  },
  "body": {
    "structured": {
      "channel": "Security",
      "computer": "WIN11-ELK",
      "correlation": {
        "activity_id": "{bacf5fe0-7e54-0000-7060-cfba547edd01}"
      },
      "details": {
        "Additional Context": [
          "This event is generated when a logon session is created. It is generated on the computer that was accessed.",
          "The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.",
          "The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).",
          "The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.",
          "The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.",
          "The impersonation level field indicates the extent to which a process in the logon session can impersonate.",
          "The authentication information fields provide detailed information about this specific logon request.",
          "- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.",
          "- Transited services indicate which intermediate services have participated in this logon request.",
          "- Package name indicates which sub-protocol was used among the NTLM protocols.",
          "- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
        ],
        "Detailed Authentication Information": {
          "Authentication Package": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0",
          "Key Length": "0",
          "Logon Process": "Advapi",
          "Package Name (NTLM only)": "-",
          "Transited Services": "-"
        },
        "Impersonation Level": "Impersonation",
        "Logon Information": {
          "Elevated Token": "No",
          "Logon Type": "2",
          "Remote Credential Guard": "-",
          "Restricted Admin Mode": "-",
          "Virtual Account": "No"
        },
        "Network Information": {
          "Source Network Address": "-",
          "Source Port": "-",
          "Workstation Name": "WIN11-ELK"
        },
        "New Logon": {
          "Account Domain": "WIN11-ELK",
          "Account Name": "elk",
          "Linked Logon ID": "0x5B22873",
          "Logon GUID": "{00000000-0000-0000-0000-000000000000}",
          "Logon ID": "0x5B228A3",
          "Network Account Domain": "-",
          "Network Account Name": "-",
          "Security ID": "S-1-5-21-754927779-2932696676-2775265478-1000"
        },
        "Process Information": {
          "Process ID": "0xcd0",
          "Process Name": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe"
        },
        "Subject": {
          "Account Domain": "WORKGROUP",
          "Account Name": "WIN11-ELK$",
          "Logon ID": "0x3E7",
          "Security ID": "S-1-5-18"
        }
      },
      "event_data": {
        "AuthenticationPackageName": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0",
        "ElevatedToken": "%%1843",
        "ImpersonationLevel": "%%1833",
        "IpAddress": "-",
        "IpPort": "-",
        "KeyLength": "0",
        "LmPackageName": "-",
        "LogonGuid": "{00000000-0000-0000-0000-000000000000}",
        "LogonProcessName": "Advapi  ",
        "LogonType": "2",
        "ProcessId": "0xcd0",
        "ProcessName": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe",
        "RemoteCredentialGuard": "-",
        "RestrictedAdminMode": "-",
        "SubjectDomainName": "WORKGROUP",
        "SubjectLogonId": "0x3e7",
        "SubjectUserName": "WIN11-ELK$",
        "SubjectUserSid": "S-1-5-18",
        "TargetDomainName": "WIN11-ELK",
        "TargetLinkedLogonId": "0x5b22873",
        "TargetLogonId": "0x5b228a3",
        "TargetOutboundDomainName": "-",
        "TargetOutboundUserName": "-",
        "TargetUserName": "elk",
        "TargetUserSid": "S-1-5-21-754927779-2932696676-2775265478-1000",
        "TransmittedServices": "-",
        "VirtualAccount": "%%1843",
        "WorkstationName": "WIN11-ELK"
      },
      "event_id": {
        "id": "4624",
        "qualifiers": "0"
      },
      "execution": {
        "process_id": "904",
        "thread_id": "996"
      },
      "keywords": "Audit Success",
      "level": "Information",
      "message": "An account was successfully logged on.",
      "opcode": "Info",
      "provider": {
        "event_source": "",
        "guid": "{54849625-5478-4994-a5ba-3e3b0328c30d}",
        "name": "Microsoft-Windows-Security-Auditing"
      },
      "record_id": "130804",
      "rendering_info": {
        "channel": "Security",
        "culture": "en-US",
        "keywords": "Audit Success",
        "level": "Information",
        "message": "An account was successfully logged on.\r\n\r\nSubject:\r\n\tSecurity ID:\t\tS-1-5-18\r\n\tAccount Name:\t\tWIN11-ELK$\r\n\tAccount Domain:\t\tWORKGROUP\r\n\tLogon ID:\t\t0x3E7\r\n\r\nLogon Information:\r\n\tLogon Type:\t\t2\r\n\tRestricted Admin Mode:\t-\r\n\tRemote Credential Guard:\t-\r\n\tVirtual Account:\t\tNo\r\n\tElevated Token:\t\tNo\r\n\r\nImpersonation Level:\t\tImpersonation\r\n\r\nNew Logon:\r\n\tSecurity ID:\t\tS-1-5-21-754927779-2932696676-2775265478-1000\r\n\tAccount Name:\t\telk\r\n\tAccount Domain:\t\tWIN11-ELK\r\n\tLogon ID:\t\t0x5B228A3\r\n\tLinked Logon ID:\t\t0x5B22873\r\n\tNetwork Account Name:\t-\r\n\tNetwork Account Domain:\t-\r\n\tLogon GUID:\t\t{00000000-0000-0000-0000-000000000000}\r\n\r\nProcess Information:\r\n\tProcess ID:\t\t0xcd0\r\n\tProcess Name:\t\tC:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe\r\n\r\nNetwork Information:\r\n\tWorkstation Name:\tWIN11-ELK\r\n\tSource Network Address:\t-\r\n\tSource Port:\t\t-\r\n\r\nDetailed Authentication Information:\r\n\tLogon Process:\t\tAdvapi  \r\n\tAuthentication Package:\tMICROSOFT_AUTHENTICATION_PACKAGE_V1_0\r\n\tTransited Services:\t-\r\n\tPackage Name (NTLM only):\t-\r\n\tKey Length:\t\t0\r\n\r\nThis event is generated when a logon session is created. It is generated on the computer that was accessed.\r\n\r\nThe subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.\r\n\r\nThe logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).\r\n\r\nThe New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.\r\n\r\nThe network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.\r\n\r\nThe impersonation level field indicates the extent to which a process in the logon session can impersonate.\r\n\r\nThe authentication information fields provide detailed information about this specific logon request.\r\n\t- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.\r\n\t- Transited services indicate which intermediate services have participated in this logon request.\r\n\t- Package name indicates which sub-protocol was used among the NTLM protocols.\r\n\t- Key length indicates the length of the generated session key. This will be 0 if no session key was requested.",
        "opcode": "Info",
        "provider": "Microsoft Windows security auditing.",
        "task": "Process Creation"
      },
      "system_time": "2026-12-07T20:52:46.1086309Z",
      "task": "Process Creation",
      "version": "3"
    }
  },
  "data_stream": {
    "dataset": "windowseventlogreceiver_gw_kafka.otel",
    "namespace": "default",
    "type": "logs"
  },
  "labels": {
    "otel_gateway": "otel-gateway"
  },
  "observed_timestamp": "2026-12-07T20:52:46Z",
  "resource": {
    "attributes": {
      "agent.id": "57540d5f-35c7-4c70-8c73-9fb2f42dfe1a",
      "agent.name": "WIN11-ELK",
      "agent.type": "otelcol-contrib",
      "agent.version": "0.166.0",
      "environment": "PRD",
      "host.name": "WIN11-ELK",
      "tags": "GDPR,GDPR_DP0"
    }
  },
  "severity_text": "Information"
}
```

**2. `raw` sans `transform/passthrough` :**

```json
{
  "channel": "Security",
  "computer": "WIN11-ELK",
  "correlation": {
    "activity_id": "{bacf5fe0-7e54-0000-7060-cfba547edd01}"
  },
  "details": {
    "Additional Context": [
      "This event is generated when a logon session is created. It is generated on the computer that was accessed.",
      "The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.",
      "The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).",
      "The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.",
      "The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.",
      "The impersonation level field indicates the extent to which a process in the logon session can impersonate.",
      "The authentication information fields provide detailed information about this specific logon request.",
      "- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.",
      "- Transited services indicate which intermediate services have participated in this logon request.",
      "- Package name indicates which sub-protocol was used among the NTLM protocols.",
      "- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
    ],
    "Detailed Authentication Information": {
      "Authentication Package": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0",
      "Key Length": "0",
      "Logon Process": "Advapi",
      "Package Name (NTLM only)": "-",
      "Transited Services": "-"
    },
    "Impersonation Level": "Impersonation",
    "Logon Information": {
      "Elevated Token": "No",
      "Logon Type": "2",
      "Remote Credential Guard": "-",
      "Restricted Admin Mode": "-",
      "Virtual Account": "No"
    },
    "Network Information": {
      "Source Network Address": "-",
      "Source Port": "-",
      "Workstation Name": "WIN11-ELK"
    },
    "New Logon": {
      "Account Domain": "WIN11-ELK",
      "Account Name": "elk",
      "Linked Logon ID": "0x5B22873",
      "Logon GUID": "{00000000-0000-0000-0000-000000000000}",
      "Logon ID": "0x5B228A3",
      "Network Account Domain": "-",
      "Network Account Name": "-",
      "Security ID": "S-1-5-21-754927779-2932696676-2775265478-1000"
    },
    "Process Information": {
      "Process ID": "0xcd0",
      "Process Name": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe"
    },
    "Subject": {
      "Account Domain": "WORKGROUP",
      "Account Name": "WIN11-ELK$",
      "Logon ID": "0x3E7",
      "Security ID": "S-1-5-18"
    }
  },
  "event_data": {
    "AuthenticationPackageName": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0",
    "ElevatedToken": "%%1843",
    "ImpersonationLevel": "%%1833",
    "IpAddress": "-",
    "IpPort": "-",
    "KeyLength": "0",
    "LmPackageName": "-",
    "LogonGuid": "{00000000-0000-0000-0000-000000000000}",
    "LogonProcessName": "Advapi  ",
    "LogonType": "2",
    "ProcessId": "0xcd0",
    "ProcessName": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe",
    "RemoteCredentialGuard": "-",
    "RestrictedAdminMode": "-",
    "SubjectDomainName": "WORKGROUP",
    "SubjectLogonId": "0x3e7",
    "SubjectUserName": "WIN11-ELK$",
    "SubjectUserSid": "S-1-5-18",
    "TargetDomainName": "WIN11-ELK",
    "TargetLinkedLogonId": "0x5b22873",
    "TargetLogonId": "0x5b228a3",
    "TargetOutboundDomainName": "-",
    "TargetOutboundUserName": "-",
    "TargetUserName": "elk",
    "TargetUserSid": "S-1-5-21-754927779-2932696676-2775265478-1000",
    "TransmittedServices": "-",
    "VirtualAccount": "%%1843",
    "WorkstationName": "WIN11-ELK"
  },
  "event_id": {
    "id": "4624",
    "qualifiers": "0"
  },
  "execution": {
    "process_id": "904",
    "thread_id": "996"
  },
  "keywords": "Audit Success",
  "level": "Information",
  "message": "An account was successfully logged on.",
  "opcode": "Info",
  "provider": {
    "event_source": "",
    "guid": "{54849625-5478-4994-a5ba-3e3b0328c30d}",
    "name": "Microsoft-Windows-Security-Auditing"
  },
  "record_id": "130804",
  "rendering_info": {
    "channel": "Security",
    "culture": "en-US",
    "keywords": "Audit Success",
    "level": "Information",
    "message": "An account was successfully logged on.\r\n\r\nSubject:\r\n\tSecurity ID:\t\tS-1-5-18\r\n\tAccount Name:\t\tWIN11-ELK$\r\n\tAccount Domain:\t\tWORKGROUP\r\n\tLogon ID:\t\t0x3E7\r\n\r\nLogon Information:\r\n\tLogon Type:\t\t2\r\n\tRestricted Admin Mode:\t-\r\n\tRemote Credential Guard:\t-\r\n\tVirtual Account:\t\tNo\r\n\tElevated Token:\t\tNo\r\n\r\nImpersonation Level:\t\tImpersonation\r\n\r\nNew Logon:\r\n\tSecurity ID:\t\tS-1-5-21-754927779-2932696676-2775265478-1000\r\n\tAccount Name:\t\telk\r\n\tAccount Domain:\t\tWIN11-ELK\r\n\tLogon ID:\t\t0x5B228A3\r\n\tLinked Logon ID:\t\t0x5B22873\r\n\tNetwork Account Name:\t-\r\n\tNetwork Account Domain:\t-\r\n\tLogon GUID:\t\t{00000000-0000-0000-0000-000000000000}\r\n\r\nProcess Information:\r\n\tProcess ID:\t\t0xcd0\r\n\tProcess Name:\t\tC:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe\r\n\r\nNetwork Information:\r\n\tWorkstation Name:\tWIN11-ELK\r\n\tSource Network Address:\t-\r\n\tSource Port:\t\t-\r\n\r\nDetailed Authentication Information:\r\n\tLogon Process:\t\tAdvapi  \r\n\tAuthentication Package:\tMICROSOFT_AUTHENTICATION_PACKAGE_V1_0\r\n\tTransited Services:\t-\r\n\tPackage Name (NTLM only):\t-\r\n\tKey Length:\t\t0\r\n\r\nThis event is generated when a logon session is created. It is generated on the computer that was accessed.\r\n\r\nThe subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.\r\n\r\nThe logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).\r\n\r\nThe New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.\r\n\r\nThe network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.\r\n\r\nThe impersonation level field indicates the extent to which a process in the logon session can impersonate.\r\n\r\nThe authentication information fields provide detailed information about this specific logon request.\r\n\t- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.\r\n\t- Transited services indicate which intermediate services have participated in this logon request.\r\n\t- Package name indicates which sub-protocol was used among the NTLM protocols.\r\n\t- Key length indicates the length of the generated session key. This will be 0 if no session key was requested.",
    "opcode": "Info",
    "provider": "Microsoft Windows security auditing.",
    "task": "Process Creation"
  },
  "system_time": "2026-12-07T20:52:46.1086309Z",
  "task": "Process Creation",
  "version": "3"
}
```

**3. `otlp_json` sans `transform/passthrough` :**

```json
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {
            "key": "agent.id",
            "value": {
              "stringValue": "57540d5f-35c7-4c70-8c73-9fb2f42dfe1a"
            }
          },
          {
            "key": "agent.name",
            "value": {
              "stringValue": "WIN11-ELK"
            }
          },
          {
            "key": "agent.type",
            "value": {
              "stringValue": "otelcol-contrib"
            }
          },
          {
            "key": "agent.version",
            "value": {
              "stringValue": "0.166.0"
            }
          },
          {
            "key": "environment",
            "value": {
              "stringValue": "PRD"
            }
          },
          {
            "key": "host.name",
            "value": {
              "stringValue": "WIN11-ELK"
            }
          },
          {
            "key": "tags",
            "value": {
              "stringValue": "GDPR,GDPR_DP0"
            }
          }
        ]
      },
      "scopeLogs": [
        {
          "scope": {},
          "logRecords": [
            {
              "timeUnixNano": "1796676766108630016",
              "observedTimeUnixNano": "1796676766108630016",
              "severityNumber": 9,
              "severityText": "Information",
              "body": {
                "kvlistValue": {
                  "values": [
                    {
                      "key": "channel",
                      "value": {
                        "stringValue": "Security"
                      }
                    },
                    {
                      "key": "computer",
                      "value": {
                        "stringValue": "WIN11-ELK"
                      }
                    },
                    {
                      "key": "correlation",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "activity_id",
                              "value": {
                                "stringValue": "{bacf5fe0-7e54-0000-7060-cfba547edd01}"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "details",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "Additional Context",
                              "value": {
                                "arrayValue": {
                                  "values": [
                                    {
                                      "stringValue": "This event is generated when a logon session is created. It is generated on the computer that was accessed."
                                    },
                                    {
                                      "stringValue": "The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe."
                                    },
                                    {
                                      "stringValue": "The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network)."
                                    },
                                    {
                                      "stringValue": "The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on."
                                    },
                                    {
                                      "stringValue": "The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases."
                                    },
                                    {
                                      "stringValue": "The impersonation level field indicates the extent to which a process in the logon session can impersonate."
                                    },
                                    {
                                      "stringValue": "The authentication information fields provide detailed information about this specific logon request."
                                    },
                                    {
                                      "stringValue": "- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event."
                                    },
                                    {
                                      "stringValue": "- Transited services indicate which intermediate services have participated in this logon request."
                                    },
                                    {
                                      "stringValue": "- Package name indicates which sub-protocol was used among the NTLM protocols."
                                    },
                                    {
                                      "stringValue": "- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "Detailed Authentication Information",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Authentication Package",
                                      "value": {
                                        "stringValue": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0"
                                      }
                                    },
                                    {
                                      "key": "Key Length",
                                      "value": {
                                        "stringValue": "0"
                                      }
                                    },
                                    {
                                      "key": "Logon Process",
                                      "value": {
                                        "stringValue": "Advapi"
                                      }
                                    },
                                    {
                                      "key": "Package Name (NTLM only)",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Transited Services",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "Impersonation Level",
                              "value": {
                                "stringValue": "Impersonation"
                              }
                            },
                            {
                              "key": "Logon Information",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Elevated Token",
                                      "value": {
                                        "stringValue": "No"
                                      }
                                    },
                                    {
                                      "key": "Logon Type",
                                      "value": {
                                        "stringValue": "2"
                                      }
                                    },
                                    {
                                      "key": "Remote Credential Guard",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Restricted Admin Mode",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Virtual Account",
                                      "value": {
                                        "stringValue": "No"
                                      }
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "Network Information",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Source Network Address",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Source Port",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Workstation Name",
                                      "value": {
                                        "stringValue": "WIN11-ELK"
                                      }
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "New Logon",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Account Domain",
                                      "value": {
                                        "stringValue": "WIN11-ELK"
                                      }
                                    },
                                    {
                                      "key": "Account Name",
                                      "value": {
                                        "stringValue": "elk"
                                      }
                                    },
                                    {
                                      "key": "Linked Logon ID",
                                      "value": {
                                        "stringValue": "0x5B22873"
                                      }
                                    },
                                    {
                                      "key": "Logon GUID",
                                      "value": {
                                        "stringValue": "{00000000-0000-0000-0000-000000000000}"
                                      }
                                    },
                                    {
                                      "key": "Logon ID",
                                      "value": {
                                        "stringValue": "0x5B228A3"
                                      }
                                    },
                                    {
                                      "key": "Network Account Domain",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Network Account Name",
                                      "value": {
                                        "stringValue": "-"
                                      }
                                    },
                                    {
                                      "key": "Security ID",
                                      "value": {
                                        "stringValue": "S-1-5-21-754927779-2932696676-2775265478-1000"
                                      }
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "Process Information",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Process ID",
                                      "value": {
                                        "stringValue": "0xcd0"
                                      }
                                    },
                                    {
                                      "key": "Process Name",
                                      "value": {
                                        "stringValue": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe"
                                      }
                                    }
                                  ]
                                }
                              }
                            },
                            {
                              "key": "Subject",
                              "value": {
                                "kvlistValue": {
                                  "values": [
                                    {
                                      "key": "Account Domain",
                                      "value": {
                                        "stringValue": "WORKGROUP"
                                      }
                                    },
                                    {
                                      "key": "Account Name",
                                      "value": {
                                        "stringValue": "WIN11-ELK$"
                                      }
                                    },
                                    {
                                      "key": "Logon ID",
                                      "value": {
                                        "stringValue": "0x3E7"
                                      }
                                    },
                                    {
                                      "key": "Security ID",
                                      "value": {
                                        "stringValue": "S-1-5-18"
                                      }
                                    }
                                  ]
                                }
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "event_data",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "AuthenticationPackageName",
                              "value": {
                                "stringValue": "MICROSOFT_AUTHENTICATION_PACKAGE_V1_0"
                              }
                            },
                            {
                              "key": "ElevatedToken",
                              "value": {
                                "stringValue": "%%1843"
                              }
                            },
                            {
                              "key": "ImpersonationLevel",
                              "value": {
                                "stringValue": "%%1833"
                              }
                            },
                            {
                              "key": "IpAddress",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "IpPort",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "KeyLength",
                              "value": {
                                "stringValue": "0"
                              }
                            },
                            {
                              "key": "LmPackageName",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "LogonGuid",
                              "value": {
                                "stringValue": "{00000000-0000-0000-0000-000000000000}"
                              }
                            },
                            {
                              "key": "LogonProcessName",
                              "value": {
                                "stringValue": "Advapi  "
                              }
                            },
                            {
                              "key": "LogonType",
                              "value": {
                                "stringValue": "2"
                              }
                            },
                            {
                              "key": "ProcessId",
                              "value": {
                                "stringValue": "0xcd0"
                              }
                            },
                            {
                              "key": "ProcessName",
                              "value": {
                                "stringValue": "C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe"
                              }
                            },
                            {
                              "key": "RemoteCredentialGuard",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "RestrictedAdminMode",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "SubjectDomainName",
                              "value": {
                                "stringValue": "WORKGROUP"
                              }
                            },
                            {
                              "key": "SubjectLogonId",
                              "value": {
                                "stringValue": "0x3e7"
                              }
                            },
                            {
                              "key": "SubjectUserName",
                              "value": {
                                "stringValue": "WIN11-ELK$"
                              }
                            },
                            {
                              "key": "SubjectUserSid",
                              "value": {
                                "stringValue": "S-1-5-18"
                              }
                            },
                            {
                              "key": "TargetDomainName",
                              "value": {
                                "stringValue": "WIN11-ELK"
                              }
                            },
                            {
                              "key": "TargetLinkedLogonId",
                              "value": {
                                "stringValue": "0x5b22873"
                              }
                            },
                            {
                              "key": "TargetLogonId",
                              "value": {
                                "stringValue": "0x5b228a3"
                              }
                            },
                            {
                              "key": "TargetOutboundDomainName",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "TargetOutboundUserName",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "TargetUserName",
                              "value": {
                                "stringValue": "elk"
                              }
                            },
                            {
                              "key": "TargetUserSid",
                              "value": {
                                "stringValue": "S-1-5-21-754927779-2932696676-2775265478-1000"
                              }
                            },
                            {
                              "key": "TransmittedServices",
                              "value": {
                                "stringValue": "-"
                              }
                            },
                            {
                              "key": "VirtualAccount",
                              "value": {
                                "stringValue": "%%1843"
                              }
                            },
                            {
                              "key": "WorkstationName",
                              "value": {
                                "stringValue": "WIN11-ELK"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "event_id",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "id",
                              "value": {
                                "stringValue": "4624"
                              }
                            },
                            {
                              "key": "qualifiers",
                              "value": {
                                "stringValue": "0"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "execution",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "process_id",
                              "value": {
                                "stringValue": "904"
                              }
                            },
                            {
                              "key": "thread_id",
                              "value": {
                                "stringValue": "996"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "keywords",
                      "value": {
                        "stringValue": "Audit Success"
                      }
                    },
                    {
                      "key": "level",
                      "value": {
                        "stringValue": "Information"
                      }
                    },
                    {
                      "key": "message",
                      "value": {
                        "stringValue": "An account was successfully logged on."
                      }
                    },
                    {
                      "key": "opcode",
                      "value": {
                        "stringValue": "Info"
                      }
                    },
                    {
                      "key": "provider",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "event_source",
                              "value": {
                                "stringValue": ""
                              }
                            },
                            {
                              "key": "guid",
                              "value": {
                                "stringValue": "{54849625-5478-4994-a5ba-3e3b0328c30d}"
                              }
                            },
                            {
                              "key": "name",
                              "value": {
                                "stringValue": "Microsoft-Windows-Security-Auditing"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "record_id",
                      "value": {
                        "stringValue": "130804"
                      }
                    },
                    {
                      "key": "rendering_info",
                      "value": {
                        "kvlistValue": {
                          "values": [
                            {
                              "key": "channel",
                              "value": {
                                "stringValue": "Security"
                              }
                            },
                            {
                              "key": "culture",
                              "value": {
                                "stringValue": "en-US"
                              }
                            },
                            {
                              "key": "keywords",
                              "value": {
                                "stringValue": "Audit Success"
                              }
                            },
                            {
                              "key": "level",
                              "value": {
                                "stringValue": "Information"
                              }
                            },
                            {
                              "key": "message",
                              "value": {
                                "stringValue": "An account was successfully logged on.\r\n\r\nSubject:\r\n\tSecurity ID:\t\tS-1-5-18\r\n\tAccount Name:\t\tWIN11-ELK$\r\n\tAccount Domain:\t\tWORKGROUP\r\n\tLogon ID:\t\t0x3E7\r\n\r\nLogon Information:\r\n\tLogon Type:\t\t2\r\n\tRestricted Admin Mode:\t-\r\n\tRemote Credential Guard:\t-\r\n\tVirtual Account:\t\tNo\r\n\tElevated Token:\t\tNo\r\n\r\nImpersonation Level:\t\tImpersonation\r\n\r\nNew Logon:\r\n\tSecurity ID:\t\tS-1-5-21-754927779-2932696676-2775265478-1000\r\n\tAccount Name:\t\telk\r\n\tAccount Domain:\t\tWIN11-ELK\r\n\tLogon ID:\t\t0x5B228A3\r\n\tLinked Logon ID:\t\t0x5B22873\r\n\tNetwork Account Name:\t-\r\n\tNetwork Account Domain:\t-\r\n\tLogon GUID:\t\t{00000000-0000-0000-0000-000000000000}\r\n\r\nProcess Information:\r\n\tProcess ID:\t\t0xcd0\r\n\tProcess Name:\t\tC:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe\r\n\r\nNetwork Information:\r\n\tWorkstation Name:\tWIN11-ELK\r\n\tSource Network Address:\t-\r\n\tSource Port:\t\t-\r\n\r\nDetailed Authentication Information:\r\n\tLogon Process:\t\tAdvapi  \r\n\tAuthentication Package:\tMICROSOFT_AUTHENTICATION_PACKAGE_V1_0\r\n\tTransited Services:\t-\r\n\tPackage Name (NTLM only):\t-\r\n\tKey Length:\t\t0\r\n\r\nThis event is generated when a logon session is created. It is generated on the computer that was accessed.\r\n\r\nThe subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.\r\n\r\nThe logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).\r\n\r\nThe New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.\r\n\r\nThe network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.\r\n\r\nThe impersonation level field indicates the extent to which a process in the logon session can impersonate.\r\n\r\nThe authentication information fields provide detailed information about this specific logon request.\r\n\t- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.\r\n\t- Transited services indicate which intermediate services have participated in this logon request.\r\n\t- Package name indicates which sub-protocol was used among the NTLM protocols.\r\n\t- Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
                              }
                            },
                            {
                              "key": "opcode",
                              "value": {
                                "stringValue": "Info"
                              }
                            },
                            {
                              "key": "provider",
                              "value": {
                                "stringValue": "Microsoft Windows security auditing."
                              }
                            },
                            {
                              "key": "task",
                              "value": {
                                "stringValue": "Process Creation"
                              }
                            }
                          ]
                        }
                      }
                    },
                    {
                      "key": "system_time",
                      "value": {
                        "stringValue": "2026-12-07T20:52:46.1086309Z"
                      }
                    },
                    {
                      "key": "task",
                      "value": {
                        "stringValue": "Process Creation"
                      }
                    },
                    {
                      "key": "version",
                      "value": {
                        "stringValue": "3"
                      }
                    }
                  ]
                }
              },
              "attributes": [
                {
                  "key": "event.code",
                  "value": {
                    "stringValue": "4624"
                  }
                },
                {
                  "key": "event.dataset",
                  "value": {
                    "stringValue": "windowseventlogreceiver.otel"
                  }
                },
                {
                  "key": "event.keywords",
                  "value": {
                    "stringValue": "Audit Success"
                  }
                },
                {
                  "key": "event.provider",
                  "value": {
                    "stringValue": "Microsoft-Windows-Security-Auditing"
                  }
                },
                {
                  "key": "event.record_id",
                  "value": {
                    "stringValue": "130804"
                  }
                },
                {
                  "key": "host.name",
                  "value": {
                    "stringValue": "WIN11-ELK"
                  }
                },
                {
                  "key": "log.channel",
                  "value": {
                    "stringValue": "Security"
                  }
                },
                {
                  "key": "log.record.original",
                  "value": {
                    "stringValue": "<Event xmlns='http://schemas.microsoft.com/win/2004/08/events/event'><System><Provider Name='Microsoft-Windows-Security-Auditing' Guid='{54849625-5478-4994-a5ba-3e3b0328c30d}'/><EventID>4624</EventID><Version>3</Version><Level>0</Level><Task>12544</Task><Opcode>0</Opcode><Keywords>0x8020000000000000</Keywords><TimeCreated SystemTime='2026-12-07T20:52:46.1086309Z'/><EventRecordID>130804</EventRecordID><Correlation ActivityID='{bacf5fe0-7e54-0000-7060-cfba547edd01}'/><Execution ProcessID='904' ThreadID='996'/><Channel>Security</Channel><Computer>WIN11-ELK</Computer><Security/></System><EventData><Data Name='SubjectUserSid'>S-1-5-18</Data><Data Name='SubjectUserName'>WIN11-ELK$</Data><Data Name='SubjectDomainName'>WORKGROUP</Data><Data Name='SubjectLogonId'>0x3e7</Data><Data Name='TargetUserSid'>S-1-5-21-754927779-2932696676-2775265478-1000</Data><Data Name='TargetUserName'>elk</Data><Data Name='TargetDomainName'>WIN11-ELK</Data><Data Name='TargetLogonId'>0x5b228a3</Data><Data Name='LogonType'>2</Data><Data Name='LogonProcessName'>Advapi  </Data><Data Name='AuthenticationPackageName'>MICROSOFT_AUTHENTICATION_PACKAGE_V1_0</Data><Data Name='WorkstationName'>WIN11-ELK</Data><Data Name='LogonGuid'>{00000000-0000-0000-0000-000000000000}</Data><Data Name='TransmittedServices'>-</Data><Data Name='LmPackageName'>-</Data><Data Name='KeyLength'>0</Data><Data Name='ProcessId'>0xcd0</Data><Data Name='ProcessName'>C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe</Data><Data Name='IpAddress'>-</Data><Data Name='IpPort'>-</Data><Data Name='ImpersonationLevel'>%%1833</Data><Data Name='RestrictedAdminMode'>-</Data><Data Name='RemoteCredentialGuard'>-</Data><Data Name='TargetOutboundUserName'>-</Data><Data Name='TargetOutboundDomainName'>-</Data><Data Name='VirtualAccount'>%%1843</Data><Data Name='TargetLinkedLogonId'>0x5b22873</Data><Data Name='ElevatedToken'>%%1843</Data></EventData><RenderingInfo Culture='en-US'><Message>An account was successfully logged on.&#13;&#10;&#13;&#10;Subject:&#13;&#10;&#9;Security ID:&#9;&#9;S-1-5-18&#13;&#10;&#9;Account Name:&#9;&#9;WIN11-ELK$&#13;&#10;&#9;Account Domain:&#9;&#9;WORKGROUP&#13;&#10;&#9;Logon ID:&#9;&#9;0x3E7&#13;&#10;&#13;&#10;Logon Information:&#13;&#10;&#9;Logon Type:&#9;&#9;2&#13;&#10;&#9;Restricted Admin Mode:&#9;-&#13;&#10;&#9;Remote Credential Guard:&#9;-&#13;&#10;&#9;Virtual Account:&#9;&#9;No&#13;&#10;&#9;Elevated Token:&#9;&#9;No&#13;&#10;&#13;&#10;Impersonation Level:&#9;&#9;Impersonation&#13;&#10;&#13;&#10;New Logon:&#13;&#10;&#9;Security ID:&#9;&#9;S-1-5-21-754927779-2932696676-2775265478-1000&#13;&#10;&#9;Account Name:&#9;&#9;elk&#13;&#10;&#9;Account Domain:&#9;&#9;WIN11-ELK&#13;&#10;&#9;Logon ID:&#9;&#9;0x5B228A3&#13;&#10;&#9;Linked Logon ID:&#9;&#9;0x5B22873&#13;&#10;&#9;Network Account Name:&#9;-&#13;&#10;&#9;Network Account Domain:&#9;-&#13;&#10;&#9;Logon GUID:&#9;&#9;{00000000-0000-0000-0000-000000000000}&#13;&#10;&#13;&#10;Process Information:&#13;&#10;&#9;Process ID:&#9;&#9;0xcd0&#13;&#10;&#9;Process Name:&#9;&#9;C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe&#13;&#10;&#13;&#10;Network Information:&#13;&#10;&#9;Workstation Name:&#9;WIN11-ELK&#13;&#10;&#9;Source Network Address:&#9;-&#13;&#10;&#9;Source Port:&#9;&#9;-&#13;&#10;&#13;&#10;Detailed Authentication Information:&#13;&#10;&#9;Logon Process:&#9;&#9;Advapi  &#13;&#10;&#9;Authentication Package:&#9;MICROSOFT_AUTHENTICATION_PACKAGE_V1_0&#13;&#10;&#9;Transited Services:&#9;-&#13;&#10;&#9;Package Name (NTLM only):&#9;-&#13;&#10;&#9;Key Length:&#9;&#9;0&#13;&#10;&#13;&#10;This event is generated when a logon session is created. It is generated on the computer that was accessed.&#13;&#10;&#13;&#10;The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.&#13;&#10;&#13;&#10;The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network).&#13;&#10;&#13;&#10;The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on.&#13;&#10;&#13;&#10;The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases.&#13;&#10;&#13;&#10;The impersonation level field indicates the extent to which a process in the logon session can impersonate.&#13;&#10;&#13;&#10;The authentication information fields provide detailed information about this specific logon request.&#13;&#10;&#9;- Logon GUID is a unique identifier that can be used to correlate this event with a KDC event.&#13;&#10;&#9;- Transited services indicate which intermediate services have participated in this logon request.&#13;&#10;&#9;- Package name indicates which sub-protocol was used among the NTLM protocols.&#13;&#10;&#9;- Key length indicates the length of the generated session key. This will be 0 if no session key was requested.</Message><Level>Information</Level><Task>Process Creation</Task><Opcode>Info</Opcode><Channel>Security</Channel><Provider>Microsoft Windows security auditing.</Provider><Keywords><Keyword>Audit Success</Keyword></Keywords></RenderingInfo></Event>"
                  }
                },
                {
                  "key": "snr",
                  "value": {
                    "stringValue": "WIN11-ELK\tMSWinEventLog\t1\tSecurity\t130804\tN/A\t4624\tMicrosoft-Windows-Security-Auditing\tN/A\tN/A\tAudit Success\tWIN11-ELK\tN/A\t\tAn account was successfully logged on. Subject: Security ID: S-1-5-18 Account Name: WIN11-ELK$ Account Domain: WORKGROUP Logon ID: 0x3E7 Logon Information: Logon Type: 2 Restricted Admin Mode: - Remote Credential Guard: - Virtual Account: No Elevated Token: No Impersonation Level: Impersonation New Logon: Security ID: S-1-5-21-754927779-2932696676-2775265478-1000 Account Name: elk Account Domain: WIN11-ELK Logon ID: 0x5B228A3 Linked Logon ID: 0x5B22873 Network Account Name: - Network Account Domain: - Logon GUID: {00000000-0000-0000-0000-000000000000} Process Information: Process ID: 0xcd0 Process Name: C:\\Program Files\\VMware\\VMware Tools\\vmtoolsd.exe Network Information: Workstation Name: WIN11-ELK Source Network Address: - Source Port: - Detailed Authentication Information: Logon Process: Advapi   Authentication Package: MICROSOFT_AUTHENTICATION_PACKAGE_V1_0 Transited Services: - Package Name (NTLM only): - Key Length: 0 This event is generated when a logon session is created. It is generated on the computer that was accessed. The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe. The logon type field indicates the kind of logon that occurred. The most common types are 2 (interactive) and 3 (network). The New Logon fields indicate the account for whom the new logon was created, i.e. the account that was logged on. The network fields indicate where a remote logon request originated. Workstation name is not always available and may be left blank in some cases. The impersonation level field indicates the extent to which a process in the logon session can impersonate. The authentication information fields provide detailed information about this specific logon request. - Logon GUID is a unique identifier that can be used to correlate this event with a KDC event. - Transited services indicate which intermediate services have participated in this logon request. - Package name indicates which sub-protocol was used among the NTLM protocols. - Key length indicates the length of the generated session key. This will be 0 if no session key was requested."
                  }
                },
                {
                  "key": "data_stream.type",
                  "value": {
                    "stringValue": "logs"
                  }
                },
                {
                  "key": "data_stream.dataset",
                  "value": {
                    "stringValue": "windowseventlogreceiver.otel"
                  }
                },
                {
                  "key": "data_stream.namespace",
                  "value": {
                    "stringValue": "default"
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### 3.6 Ligne Snare (`attributes.snr`) et événement Splunk

La ligne Snare est calculée **sur l'agent** par `transform/snr`, depuis le body décodé : 15 champs séparés par des tabulations, format `MSWinEventLog`.

| N° | Champ Snare | Source (body / récepteur) | Si absent |
|---|---|---|---|
| 1 | poste | `computer` | – |
| 2 | `MSWinEventLog` | fixe | – |
| 3 | criticité | fixe `1` | – |
| 4 | journal | `channel` | – |
| 5 | n° d'enregistrement | `record_id` | – |
| 6 | date | `time` (TimeCreated), `FormatTime(time, "%a %b %d %H:%M:%S %Y")`, **UTC** | `N/A` |
| 7 | EventID | `event_id.id` | – |
| 8 | source | `provider.name` | – |
| 9 | utilisateur | depuis le 18/12 : `DOMAINE\utilisateur` de `event_data.TargetUserName`, sinon `SubjectUserName` (avant : `security.account` de `resolve_sids`) | `-\-` |
| 10 | type de SID | depuis le 18/12 : toujours `N/A` (avant : `security.account_type`) | `N/A` |
| 11 | type d'événement | keywords (`Audit Success`, `0x80…`…) | – |
| 12 | ordinateur | `computer` | – |
| 13 | catégorie | `rendering_info.task` (**faux pour une partie des événements**, 9.23) | `None` |
| 14 | (vide) | – | – |
| 15 | message | rendu du message, retours à la ligne et tabulations remplacés par des espaces | vide |

Les événements d'audit Security n'ont pas d'utilisateur dans `<System><Security>` : champs 9 et 10 à `N/A`, comme chez Snare.

**Événement Splunk** (construit par `pool1-splunk_out`, 7.13) : `event` = ligne Snare ; `time` = `@timestamp` (TimeCreated) en secondes, **en chaîne** (9.21) ; `host` ; `source` = `WinEventLog:<journal>` ; `sourcetype` = `snare` ; `index` = `windows_snare` ; champs indexés `event_uid`, `event_code`, `record_id`, `channel`, `otel_gateway`.

**`event.fingerprint`** (nommé `event_uid` jusqu'au 18/12) : empreinte SHA-256 de chaque événement, **calculée par l'agent** depuis le 18/12 (`transform/snare`), transmise telle quelle par la gateway ; du 16/12 au 18/12 calculée par la gateway, avant par Logstash dans `splunk_out` (filtre `fingerprint`). Formule (inchangée) :

```
SHA256( "|[attributes][event.record_id]|" + record_id + "|[attributes][log.channel]|" + journal   (libellés fixes : noms d'origine, gardés pour la continuité)
      + "|[body][structured][system_time]|" + system_time + "|[resource][attributes][host.name]|" + poste + "|" )
```

Pourquoi pas de collision :
- **clé** : poste + journal + n° d'enregistrement + heure de l'événement (TimeCreated, 100 ns). `record_id` seul ne suffit pas : il repart de 1 si le journal est recréé ; il faudrait alors le même numéro **et** la même heure au 100 ns près ;
- **concaténation sans ambiguïté** : chaque valeur précédée de son libellé, ordre fixe (pas de confusion « a|bc » / « ab|c ») ;
- **SHA-256** : probabilité de collision ~2⁻¹²⁸, négligeable même pour des milliards d'événements ;
- **limite** : deux postes de même nom (clones, domaines différents). Parade : ajouter un identifiant machine (`host.id` = MachineGuid, 13) ; cela changerait les empreintes à partir de ce jour-là.

Les libellés sont ceux de l'ancien format (noms des champs de Logstash) : les empreintes calculées avant et après le 16/12 sont identiques pour un même événement. Vérifié : 15/15 vrais événements avec la même empreinte côté gateway (ES) et côté Logstash (Splunk), et un log de test identique au calcul de référence. `splunk_out` reprend `event_uid` du message et ne le recalcule (même formule) que s'il manque.

Même événement Windows = même `event_uid`, quel que soit le nombre de passages (relivraison Kafka, republication). Recherche des doublons : `index=windows_snare | eval fp=coalesce('event.fingerprint', event_uid) | stats count by fp | where count > 1`.

**Champ `punct` de Splunk :** signature de ponctuation calculée par Splunk sur les 30 premiers signes de `_raw` (`\t` pour les tabulations, `_` pour les espaces). Toutes les lignes Snare bien formées ont le même `punct` (à date égale de format) : `| stats count by punct` repère une ligne mal formée. Sans rôle pour le SOC ; désactivable par `ANNOTATE_PUNCT = false` (props.conf, sourcetype `snare`).


### 3.7 Format du message Kafka et du document (depuis le 18/12)

Un message Kafka = un événement, JSON **à plat** (pas d'objets `attributes`, `resource`, `body`). La gateway (`transform/raw`) fusionne l'événement Windows, la ressource et les attributs de l'agent, puis **`keep_keys`** ne laisse partir que la liste ci-dessous. Logstash ajoute la destination et deux champs de traçabilité.

| Champ | Contenu | Posé par |
|---|---|---|
| `@timestamp` | heure de l'événement (TimeCreated, 7 décimales) | gateway (`transform/raw`) |
| `snr` | ligne Snare, 15 champs (3.6) | agent (`transform/snare`) |
| `message` | texte rendu complet, sans retours à la ligne ni tabulations | agent (`transform/snare`) |
| `event.channel` | journal (Security, System…) ; `log.channel` jusqu'au 18/12 11:52 | agent |
| `event.code`, `event.record_id`, `event.provider`, `event.keywords` | EventID, n° d'enregistrement, source, type d'événement | agent |
| `event.fingerprint` | empreinte SHA-256 de l'événement (3.6) | agent |
| `user.name`, `user.domain` | utilisateur de la ligne Snare (Target, sinon Subject) | agent |
| `date2` | date au format Snare | agent |
| `event_data` | **seulement** `TargetUserName`, `TargetDomainName`, `SubjectUserName`, `SubjectDomainName` | récepteur, réduit par la gateway |
| `log.record.original` | XML brut de l'événement | récepteur (`include_log_record_original`) |
| `host.name` | poste | agent (`resource/agent`) |
| `host.id` | identifiant unique de la machine (MachineGuid) | agent (`resource_detection`, 18/12) |
| `host.region`, `host.country` | région et pays du poste (`OTEL_REGION`, `OTEL_COUNTRY` ; `lab` / `FR` par défaut) | agent (`resource/agent`, 18/12) |
| `agent.id`, `agent.version`, `agent.region` | identifiant de l'agent (= `host.id`), version, région | agent (`resource/agent`, 18/12) |
| `event.created` | heure de lecture par l'agent (`observed_time`) | gateway (`transform/raw`, 18/12) |
| `collector.received` | heure de réception par la gateway | gateway (`transform/raw`, 18/12) |
| `pipeline.in`, `logstash.node.in`, `logstash.time.in` | pipeline d'entrée (`pool1-gw_kafka_in`), nœud qui l'a traité, heure de lecture dans Kafka | Logstash (`pool1-gw_kafka_in`, 18/12) |
| `pipeline.out`, `logstash.node.out`, `logstash.time.out` | pipeline de sortie (`pool1-elasticsearch_out` dans ES, `pool1-splunk_out` dans Splunk), nœud, heure d'envoi | Logstash (pipelines `_out`, 18/12) |
| `logstash.region`, `logstash.version`, `logstash.pool` | région du nœud (`LS_REGION`, `lab` par défaut), version, pool | Logstash (`pool1-gw_kafka_in`) |
| `agent.type`, `agent.name`, `tags`, `environment` | identité et classification du poste | agent (`resource/agent`) |
| `collector.name`, `collector.type`, `collector.version`, `collector.region` | gateway qui a transmis (`otel-gateway-<i>`, `gateway`, `0.166.0`, `lab`) | gateway (`resource/collector`) |
| `loadtest.run`, `loadtest.seq` | marquage des tests de charge (absents des vrais événements) | `replay.py` |
| `data_stream.*`, `event.dataset` | destination (`windowseventlogreceiver_gw_kafka`) | **Logstash** (`pool1-gw_kafka_in`) |
| `@version`, `logstash.pool`, `pipeline.name` | traçabilité | Logstash |

Liste `keep_keys` en place :

```
@timestamp, collector.name, collector.region, collector.type, collector.version, log.record.original, snr,
host.name, host.id, host.region, host.country, agent.id, agent.version, agent.region, event.created,
collector.received, agent.type, agent.name, tags, environment, date2, event.channel, event.code,
event.record_id, event.provider, user.name, user.domain, event.keywords, event_data, message,
event.fingerprint, loadtest.run, loadtest.seq
```

**Ne partent plus** : le reste de l'événement Windows (`computer`, `channel`, `record_id`, `event_id`, `provider`, `keywords`, `rendering_info`, `security`, `system_time`, reste d'`event_data`…), `agent.id`, `agent.version`, `os.type`. Plusieurs champs répètent volontairement un champ de `snr` (journal, n°, date, EventID, source, utilisateur, type, message) pour la recherche par champ dans Elasticsearch.

**Champs des anciens formats** encore visibles dans Kibana (documents du 16/12 au 18/12 dans le même data stream) : `channel`, `log.channel`, `record.id`, `provider.name`, `keywords`, `computer`, `record_id`, `event_uid`, `pipeline.name.in`… Les documents envoyés depuis le 18/12 11:00 n'ont qu'un nom par information.

Vérifié le 18/12 sur de vrais événements : tous les champs ci-dessus présents, aucun ancien nom, Splunk alimenté (source `WinEventLog:<journal>`, empreinte retrouvée, 0 doublon).

---

## 4. Composants et emplacements

| Composant | Emplacement | Détail |
|---|---|---|
| Agent | VM `win11-elk`, `C:\otelcol-contrib\` (`otelcol-contrib.exe`, `agent-gw.yaml` = copie de `windows/configotel-win-modif.yml`, `gw.token`, `ca.crt`, `data\queue\` (bookmarks), `agent-gw.log`, `otelcol-contrib-0.166.0.exe` (ancien binaire)) | Contrib **0.167.0** depuis le 18/12, tâche `otelcol-contrib-gw` (SYSTEM, au démarrage) |
| HAProxy | machine OrbStack `otel-gateway` : `/etc/haproxy/haproxy.cfg` (généré depuis `otel-gateway/haproxy.cfg`) ; passthrough TLS depuis le 18/12 : plus de certificat (`/etc/haproxy/certs/otel-gateway.pem`, inutile, à supprimer) | paquet `haproxy`, service non activé (lancé par `run-gateway.sh`) |
| Gateways | machine OrbStack `otel-gateway` : binaire `/opt/otelcol-gw/bin/otelcol-contrib`, `/etc/otelcol-gw/gateway.yaml` (commun) et `gateway-<i>.env` (mode 600) ; file persistante `/var/lib/otelcol-gw/queue/otel-gateway-<i>/` ; ancien binaire `bin/otelcol-contrib-0.166.0` | Contrib **0.167.0** linux arm64 depuis le 18/12, unités systemd **transitoires** `otelcol-gateway-<i>` (`MemoryMax=1G`), 3 en place |
| Certificat des gateways | `/etc/otelcol-gw/certs/otel-gateway.{crt,key}` (servi par chaque gateway ; HAProxy le transmet sans le déchiffrer) | CA du lab, DNS `otel-gateway.orb.local`, IP 192.168.139.138 |
| Kafka | conteneur Docker `kafka-lab` (`kafka-lab.orb.local:9092`) | apache/kafka:3.9.1, un nœud KRaft, PLAINTEXT, topic `windows-eventlog` (6 partitions, 24 h) |
| Redpanda Console | conteneur Docker `redpanda-console`, http://localhost:8080 | redpandadata/console:v2.8.5 |
| Logstash | `logstash-1`, `logstash-2` (pool1, gestion centralisée ; Logstash arrêté sur logstash-2 depuis le 11/12) | pipelines `pool1-gw_kafka_in`, `pool1-elasticsearch_out`, `pool1-splunk_out` |
| Splunk | conteneur Docker `splunk-lab` (`splunk-lab.orb.local`), volume `splunk-lab-var` | splunk/splunk:9.4.4 (amd64 émulé), 3 Go, index `windows_snare`, HEC jeton `logstash` (sourcetype `snare`, useACK désactivé) |

**Ports :**

| Port | Où | Usage |
|---|---|---|
| 4318 | otel-gateway (HAProxy) | OTLP HTTP des agents (TLS + jeton, transmis tel quel aux gateways) ; gRPC 4317 désactivé le 11/12 (limite de 4 Mio, voir 9.16) |
| 1431<i> | otel-gateway (127.0.0.1) | OTLP HTTP de la gateway <i> (TLS), derrière HAProxy |
| 1313<i> | otel-gateway (127.0.0.1) | `health_check` de la gateway <i> (contrôle de santé HAProxy) |
| 888<i> | otel-gateway | métriques Prometheus de la gateway <i> |
| 1432<i> | otel-gateway (127.0.0.1) | OTLP HTTP local (sans TLS) : télémétrie interne de la gateway <i> (13/12) |
| 8404 | otel-gateway (127.0.0.1) | HAProxy : `/stats` et `/metrics` (Prometheus) |
| 9092 | kafka-lab | broker Kafka |
| 8080 | Mac (localhost) | Redpanda Console |
| 8000 / 8088 / 8089 | Mac (localhost), splunk-lab | Splunk Web / HEC (HTTPS) / API de gestion |
| 8899 | win11-elk (127.0.0.1) | métriques de l'agent |

**Fichiers du dépôt :**

| Fichier | Rôle |
|---|---|
| `windows/configotel-win-modif.yml` | **configuration de l'agent** (un fichier) |
| `otel-gateway/gateway.yaml` | **configuration des gateways** (un fichier pour toutes, variables `GW_*`) |
| `otel-gateway/haproxy.cfg` | **configuration de HAProxy** (modèle : serveurs ajoutés au déploiement) |
| `otel-gateway/run-gateway.sh` | déploie, valide et (re)lance N gateways et HAProxy |
| `otel-gateway/exemples/*.json` | exemples de messages Kafka (3 encodages) |
| `otel-gateway/replay.py` | agent simulé : rejoue des lots OTLP (ou des événements synthétiques) marqués `loadtest.run` / `loadtest.seq` |
| `otel-gateway/loadtest.py` | test de charge et de pannes de bout en bout : compte manquants et doublons dans Kafka et Elasticsearch |
| `logstash/pipelines/per-pool/splunk_out.conf` (+ `.settings.json`) | Logstash : sortie Splunk HEC (ligne Snare, `event_uid`) |
| `splunk/run-splunk.sh` | crée ou démarre Splunk, pose l'index et le jeton HEC |
| `windows/agent-test/agent-crash-admin.ps1` | test du plantage de l'agent pendant une rafale (administrateur) |
| `windows/agent-test/agent-outage-crash-admin.ps1` | test : gateway injoignable, événements écrits, agent tué puis relancé (administrateur, 8.13) |
| `windows/contrib-gw-upgrade-admin.ps1` | mise à jour du binaire de l'agent avec sa config (administrateur) |
| `otel-gateway/compare-fields.py` | comparaison de champs entre data streams (format Winlogbeat `winlog.*`, test A/B) |
| `logstash/pipelines/pool1-gw_kafka_in.conf` | Logstash : lecture de Kafka |
| `windows/contrib-gw-setup-admin.ps1` | première installation de l'agent sous SYSTEM (administrateur) |
| `windows/contrib-gw-apply-admin.ps1` | changement de configuration de l'agent et relance (administrateur) |
| `windows/winrun.sh` | exécution de scripts dans la VM depuis le Mac (sans droits d'administrateur) |
| `windows/agent-test/gen-spec.py` | lit la config de l'agent et écrit `receivers-spec.json` (canaux, requête, EventID autorisés, `<Suppress>` par récepteur) |
| `windows/agent-test/test-receivers-admin.ps1` | test des récepteurs dans la VM (administrateur) : contrôles statiques, actions qui provoquent les événements, relevé, nettoyage |
| `windows/agent-test/analyse.py` | compare le rapport du test à la config, à Elasticsearch et à Splunk (par `event_uid`), événement par événement |
| `windows/agent-test/filter-compare/` | comparaison `filter/security` sur le XML et sur le body (cas pièges, vrais événements, coût CPU) |
| `alerting/data-views.json` | vues de données Kibana, dont celle du chemin Kafka |
| `grafana/build-windows-flow.py` | génère le dashboard Grafana « Chaîne Windows : agent → Splunk » (`grafana/dashboards/windows-flow.json`) |
| `docs/render-otel-gateway-doc.py` | régénère cette doc |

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
  - sur la gateway, il est dans `/etc/otelcol-gw/gateway.env` (mode 600), écrit par l'entrée standard ;
  - sur la VM, il est dans `C:\otelcol-contrib\gw.token`, avec une ACL qui ne laisse que SYSTEM en lecture et les administrateurs ; la copie de dépôt `C:\elk\gw.token` est supprimée.
- **HAProxy :** depuis le 18/12, **passthrough TLS** (mode tcp) : il ne déchiffre rien et ne détient plus ni certificat ni clé ; la connexion TLS de l'agent est terminée par la gateway (certificat `otel-gateway.orb.local`), qui vérifie aussi le jeton. Vérifié : certificat `CN=otel-gateway` présenté sur :4318, HTTP 401 sans jeton. Avant le 18/12 : TLS terminé par HAProxy puis rechiffré vers les gateways.
- **Chiffrement, état au 18/12 :** agent → HAProxy → gateway : TLS de bout en bout ; Logstash → Elasticsearch et gateways → Elasticsearch (télémétrie) : HTTPS vérifié ; **gateways → Kafka → Logstash : en clair** (PLAINTEXT) ; Logstash → Splunk HEC : HTTPS **sans vérification du certificat** ; au repos : rien n'est chiffré (file des gateways, segments Kafka, files Logstash, index). Production : point 18 de 13 (Kafka SASL_SSL) et chiffrement des disques.
- **Splunk HEC :** jeton `SPLUNK_HEC_TOKEN` dans `.env`, copié dans le **keystore** Logstash par `logstash/deploy.sh install` (référencé `${SPLUNK_HEC_TOKEN}`, jamais en clair dans le pipeline). Mot de passe admin `SPLUNK_PASSWORD` dans `.env`, passé au conteneur par l'environnement et à `curl` par un fichier (`-K`). Lab : certificat auto-signé de Splunk, vérification désactivée (`ssl_verification_mode => "none"`) ; production : certificat de la PKI et `full`.
- **Télémétrie vers Elasticsearch :** clé API `otel-gateway-telemetry` (`OTEL_GW_ES_APIKEY` de `.env`, copiée dans `gateway-<i>.env`), limitée à `auto_configure` + `create_doc` sur `metrics-collectortelemetry.otel-*` (et `monitor` sur le cluster). Les agents n'ont aucun accès à Elasticsearch : leur télémétrie passe par HAProxy et les gateways, avec le jeton bearer.
- **Kafka (lab) :** PLAINTEXT. En production : SASL_SSL (SCRAM-SHA-512), avec **2 comptes** seulement (producteur des gateways, consommateur Logstash). Les hosts ne parlent jamais à Kafka.
- **Entrée http de Logstash (B, lab) :** ni TLS ni authentification.

---

## 6. Mise en place pas à pas

Commandes lancées depuis `elk-lab/` sur le Mac (`orb` = `~/.orbstack/bin/orb`).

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

docker exec kafka-lab /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic windows-eventlog --partitions 6 --replication-factor 1 \
  --config retention.ms=86400000 --config compression.type=producer
```

### 6.2 Redpanda Console

```bash
docker run -d --name redpanda-console --hostname redpanda-console --restart unless-stopped \
  -p 8080:8080 -e KAFKA_BROKERS=kafka-lab.orb.local:9092 redpandadata/console:v2.8.5
```

http://localhost:8080 → *Topics* → `windows-eventlog` → *Messages* : un message par événement (JSON).

### 6.3 Binaire Contrib sur la gateway

```bash
orb -m otel-gateway -u root sh -c 'mkdir -p /opt/otelcol-gw/bin && cd /opt/otelcol-gw &&
  curl -sSfL -o contrib.tgz https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.167.0/otelcol-contrib_0.167.0_linux_arm64.tar.gz &&
  tar -xzf contrib.tgz -C bin otelcol-contrib && bin/otelcol-contrib --version'
orb -m otel-gateway -u root systemctl stop otelcol-contrib     # gateway soc-lab : même port 4317
```

### 6.4 Certificat serveur de la gateway

```bash
docker exec elk-lab-es01-1 bash -c '/usr/share/elasticsearch/bin/elasticsearch-certutil cert --silent --pem \
  --ca-cert /usr/share/elasticsearch/config/certs/ca/ca.crt --ca-key /usr/share/elasticsearch/config/certs/ca/ca.key \
  --name otel-gateway --dns otel-gateway.orb.local,otel-gateway --ip 192.168.139.138 --days 365 \
  --out /tmp/otel-gateway-cert.zip'
docker cp elk-lab-es01-1:/tmp/otel-gateway-cert.zip <dossier temporaire>/ && unzip <…>/otel-gateway-cert.zip
orb -m otel-gateway -u root mkdir -p /etc/otelcol-gw/certs
orb -m otel-gateway -u root sh -c 'umask 077; cat > /etc/otelcol-gw/certs/otel-gateway.key' < otel-gateway/otel-gateway.key
orb -m otel-gateway -u root sh -c 'cat > /etc/otelcol-gw/certs/otel-gateway.crt' < otel-gateway/otel-gateway.crt
```

La CA du lab est conservée lors d'une recréation du cluster (volume `elk-lab_certs`) : ce certificat reste valable.

### 6.5 Jeton des agents

```bash
grep -q '^OTEL_GW_TOKEN=' .env || printf '\nOTEL_GW_TOKEN=%s\n' "$(openssl rand -hex 32)" >> .env
```

### 6.6 Gateways et HAProxy

Prérequis, une fois : `orb -m otel-gateway -u root dnf install -y haproxy` ; CA du lab dans `/etc/otelcol-contrib/certs/ca.crt` (HAProxy vérifie les gateways).

```bash
./otel-gateway/run-gateway.sh 3        # 3 gateways + HAProxy (défaut : 2 ; 1 à 9)
./otel-gateway/run-gateway.sh stop     # HAProxy et toutes les gateways
GW_MEM_LIMIT_MIB=200 GW_MEM_SPIKE_MIB=50 ./otel-gateway/run-gateway.sh 3   # memory_limiter (défaut 768 / 192 Mio)
```

Le script, pour chaque gateway <i> : écrit `/etc/otelcol-gw/gateway-<i>.env` (mode 600, jeton par l'entrée standard), valide `gateway.yaml`, lance l'unité `otelcol-gateway-<i>` (`MemoryMax=1G`) ; puis construit `otel-gateway.pem`, génère `haproxy.cfg` (une ligne `server gw<i>` par gateway à la place du marqueur), le valide (`haproxy -c`, **échec bloquant**) et (re)lance HAProxy. Il affiche l'état de chaque serveur vu par HAProxy (UP / DOWN).

Unités transitoires et service haproxy non activé : à relancer après un redémarrage de la machine `otel-gateway`.

### 6.7 Pipeline Logstash

Publié par la gestion centralisée : `./logstash/deploy.sh pipelines` (tous les fichiers de `logstash/pipelines/`), ou seul :

```bash
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
python3 -c 'import json; c="logstash/pipelines/pool1-gw_kafka_in.conf"; print(json.dumps({"description":"Géré par elk-lab/"+c,"pipeline":open(c).read(),"settings":{"pipeline.workers":2,"queue.type":"memory"}}))' |
  curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -H 'Content-Type: application/json' -X PUT http://localhost:5601/api/logstash/pipeline/pool1-gw_kafka_in -d @- -w "%{http_code}\n"
```

La gestion centralisée exige une licence payante ou d'essai (voir 9.10).

Sortie Splunk : `splunk_out.conf` est un modèle par pool (`@POOL@`), publié en `pool1-splunk_out` par `./logstash/deploy.sh pipelines`, avec ses réglages (`splunk_out.settings.json` : 2 workers, file persistée de 512 Mo). `./logstash/deploy.sh install` (étape keystore de chaque nœud) copie `SPLUNK_HEC_TOKEN` de `.env` dans le keystore Logstash. `pool1-gw_kafka_in` envoie à `["pool1-elasticsearch_out", "pool1-splunk_out"]`.

### 6.9 Splunk

```bash
grep -q '^SPLUNK_PASSWORD=' .env  || printf '\nSPLUNK_PASSWORD=%s\n'  "$(openssl rand -base64 18)" >> .env
grep -q '^SPLUNK_HEC_TOKEN=' .env || printf 'SPLUNK_HEC_TOKEN=%s\n' "$(uuidgen | tr A-Z a-z)" >> .env
./splunk/run-splunk.sh          # crée / démarre splunk-lab, index windows_snare, HEC + jeton « logstash », événement de test
./splunk/run-splunk.sh stop
```

Premier démarrage : plusieurs minutes (image amd64 émulée sur le Mac ARM). Recherche : http://localhost:8000, `index=windows_snare sourcetype=snare`.

### 6.8 Agent Windows

Première installation (dépôt des fichiers dans `C:\elk\`, jeton sans retour à la ligne, jamais affiché) :

```bash
umask 077; printf '%s' "$(grep '^OTEL_GW_TOKEN=' .env | cut -d= -f2-)" > /tmp/gw.token
./windows/winrun.sh - windows/configotel-win-modif.yml /tmp/gw.token windows/proc-sampler.ps1 windows/contrib-gw-setup-admin.ps1 <<'EOF'
(Test-NetConnection 192.168.139.138 -Port 4318 -WarningAction SilentlyContinue).TcpTestSucceeded
EOF
```

puis, dans la VM, en administrateur : `powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-setup-admin.ps1`.

Changement de configuration :

```bash
./windows/winrun.sh - windows/configotel-win-modif.yml <<'EOF'
"copié : $((Get-Item C:\elk\configotel-win-modif.yml).LastWriteTime)"
EOF
```

puis, dans la VM, en administrateur : `powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-apply-admin.ps1` (validation, sauvegarde `agent-gw.yaml.bak-<date>`, relance, compteurs et erreurs du lancement en cours).

Changement de version (18/12 : 0.166.0 → 0.167.0) : binaire Windows ARM64 téléchargé et vérifié (sha256) sur le Mac, copié avec la config :

```bash
./windows/winrun.sh - windows/configotel-win-modif.yml windows/contrib-gw-upgrade-admin.ps1 <dossier>/otelcol-contrib-0.167.0.exe <<'EOF'
& C:\elk\otelcol-contrib-0.167.0.exe --version
EOF
```

puis, dans la VM, en administrateur : `powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-upgrade-admin.ps1` (validation de la config avec le nouveau binaire, sauvegarde de l'ancien `otelcol-contrib-<version>.exe` et de la config, installation, relance, vérification). Gateways : binaire extrait dans `/opt/otelcol-gw/bin-<version>/`, config validée avec, gateways arrêtées (`run-gateway.sh stop`, le binaire en cours d'exécution ne peut pas être remplacé), binaire copié dans `bin/`, `run-gateway.sh 3`.

---

## 7. Configurations complètes

Contenu des fichiers en place, recopié à la génération.

### 7.1 Agent Windows — `windows/configotel-win-modif.yml`

Reconstruite le 04/12 à partir de captures d'écran, puis :
- corrigée : chemins `Program-Inventory` et `SMBClient/Operational`, EventID CAPI2 (11, 70, 90), TPM lu dans System, USBHUB3 désactivé (journal « Analytic »), motifs `[^<]*` des règles 4 et 5 ;
- règles 3 (4648 `taskhost.exe`) et 6 (4657 hors `%%1904/1905/1906`) déplacées de `filter/security` vers des `<Suppress>` de la requête Security ;
- processeur `attributes` supprimé : `tags` et `environment` dans `resource/agent` ; `mosbeatsversion` retiré ;
- `transform/snr` lit le `body` décodé (et non le XML) ; il est sur l'agent depuis le 07/12 ;
- un seul exportateur (gateway A) ; exporters et service repris de l'agent du lab (les captures s'arrêtaient à `exporters:`) ;
- **11/12, après le test des récepteurs (8.9) :**
  - exportateur `otlp_grpc/gw_a` remplacé par **`otlp_http/gw_a`** (`https://192.168.139.138:4318`) : en gRPC, un lot de plus de 4 Mio était refusé et perdu en entier (9.16) ;
  - requête Security : nouveau `<Select>` 4616, 4625, 4699–4701, 4723–4734, 4738, 4907 (117 → 136 EventID) ; requête System : 7045 ;
  - `filter/security` réécrit sur le **body** (`body["event_id"]["id"]`, `body["event_data"][…]`) : les règles XML 4 et 5 ne supprimaient jamais rien et la règle 2 supprimait à tort (9.17) ;
  - `include_log_record_original` **conservé** : le XML n'est plus lu par aucune règle ; il pourra être retiré ou gardé sur la gateway selon la demande du SOC (13) ;
  - exportateur `debug` ajouté aux deux pipelines (temporaire, sortie dans `agent-gw.log`) ;
- **11/12, format Snare (champs `N/A`) :**
  - `resolve_sids: { enabled: true }` sur les 32 récepteurs ;
  - `transform/snr` remplit la date (champ 6), l'utilisateur (9), le type de SID (10) et la catégorie (13) ; valeurs par défaut `N/A` (`None` pour la catégorie) ; détail en 3.6 ;
  - adresse de l'exportateur inchangée (`192.168.139.138:4318`) : c'est désormais HAProxy qui écoute.
- **18/12, d'après les captures d'écran de la config de référence** (chemins adaptés à la VM : `C:\otelcol-contrib\…` au lieu de `D:\otel165\…`) :
  - `file_storage/bookmarks` (`C:\otelcol-contrib\data\queue`, compaction au démarrage et `on_rebound`) remplace `file_storage/agent` : **curseur de lecture persistant** (`storage` sur les 32 récepteurs) et file d'envoi. C'est la correction de la perte au plantage (8.11), à revérifier par `agent-crash-admin.ps1` après application ;
  - **ajustement du 18/12** : bookmark **seulement sur les journaux critiques** (Security, System, Windows PowerShell, PowerShell/Operational) ; les 28 autres récepteurs repartent de la fin du journal après une relance. **Plus de stockage disque pour l'exportateur** : `sending_queue` en mémoire. Conséquence : le curseur avance dès que les événements sont confiés au pipeline ; ce qui est encore dans `batch` ou dans la file en mémoire au moment d'un plantage (ou d'un arrêt pendant une panne de la gateway) est perdu, même pour les journaux critiques ;
  - récepteurs : `event_data_format: map`, `max_reads: 100`, `poll_interval` 5 s (Security) / 15 s (autres), `resolve_sids` avec cache (2 000, 15 min), `retry_on_failure` (lecture en pause si la file d'envoi est pleine) ;
  - `batch` 500 / 1 000 / 5 s ; `memory_limiter` 384 Mio (rejet dès 320) ; `resource_detection` (`system`, `env` ; placé avant `resource/agent`, qui garde `host.name` = COMPUTERNAME : `event_uid` et hôte Splunk inchangés) ;
  - `transform/snr` remplacé par **`transform/snare`** : date `%a %b %e…` (heure du log, sinon de lecture, puis `system_time` en `%d`), valeurs absentes `-`, utilisateur **`TargetUserName` sinon `SubjectUserName`** au format `DOMAINE\utilisateur` (champ 9), `N/A` au champ 10, catégorie = `rendering_info.task` ; `user.name`, `user.domain`, `keywords` écrits dans le body ; attributs `date2` et **`event_fingerprint`** (même formule que l'`event_uid` de la gateway, vérifié : valeurs identiques) ; les attributs `host.name`, `log.channel`, `event.*` lus par la gateway sont gardés ;
  - télémétrie interne : lecteur `periodic` vers le récepteur local `otlp/internal` (127.0.0.1:4319), pipeline `metrics/internal` vers la gateway par l'exportateur des logs (plus de jeton dans la télémétrie) ;
  - **non repris des captures** (choix du 18/12) : les règles XML de `filter/security` (les règles sur le body sont gardées, 9.17) ;
  - corrigés au passage : clé `extensions:` vide en double en tête de fichier, définition de `attributes/elasticsearch` disparue (rétablie) ;
  - vérifié sur un collecteur de test (binaire 0.166 Linux) avec de vrais événements 4624 et 4104 : 15 champs, `NT AUTHORITY\SYSTEM` / `-\-`, catégorie `Logon` / `Executing Pipeline`. Appliqué dans la VM le 18/12.
- **13/12, télémétrie interne :** `service.telemetry.metrics.level` `basic` → `normal` ; ressource `data_stream.dataset=collectortelemetry`, `host.name` = `${env:COMPUTERNAME}` ; lecteur `periodic` OTLP toutes les 60 s vers HAProxy (`certificate` = CA, en-tête `Authorization: Bearer ${file:C:\otelcol-contrib\gw.token}`) ; lecteur Prometheus 127.0.0.1:8899 gardé ; connecteur `count/flow` (événements envoyés par journal) et pipeline `metrics/flow` vers la gateway (dataset `otelflow`).
- **18/12 (soir), fiabilité de l'envoi** (choix : écrire le moins possible sur le disque du poste) :
  - **un seul exportateur** `otlp_http/gw_a` pour tous les journaux ; **processeur `batch` retiré** (il confirmait la réception avant l'envoi : bookmark avancé, lot perdu au plantage) ; lots faits **dans la file** (`sending_queue.batch` : 500 à 1 000 événements, au plus tard 1 s) ;
  - `sending_queue` **en mémoire uniquement**, `sizer: bytes`, `queue_size` 100 Mio, `num_consumers` 4, **`wait_for_result: true`** (le récepteur attend que son lot soit confirmé par la gateway avant de lire la suite) et **`block_on_overflow: true`** (file pleine : attente d'une place au lieu d'un refus) ; `retry_on_failure` sans limite sur l'exportateur et sur tous les récepteurs ;
  - bookmark étendu à TaskScheduler, TerminalServices-RemoteConnectionManager (RDP) et Defender : **7 journaux critiques** ; le bookmark est la seule écriture disque de l'agent ;
  - essais du jour non retenus : file sur disque de 250 Mo pour les journaux critiques (trop d'écritures : tous les événements critiques recopiés sur le disque, 1 à 10 Go/jour), puis deux exportateurs (critiques synchrones sans file, autres avec file en mémoire) : remplacés par l'exportateur unique avec `wait_for_result` ;
  - **limite mesurée** (8.13, 9.27) : si l'agent s'arrête pendant une panne de la gateway, la lecture en attente (≤ `max_reads` par journal) est perdue ;
  - exportateur **`debug` retiré** (`agent-gw.log` à 803 Mo) ; **0.167.0** (`agent.version`), mise à jour par `contrib-gw-upgrade-admin.ps1`.

```yaml
receivers:
  # 2026-12-18 (captures) : récepteur dédié à la télémétrie interne de l'agent (service.telemetry ci-dessous),
  #   transmise à la gateway par l'exportateur des logs (pipeline metrics/internal) : plus de jeton dans la télémétrie
  otlp/internal:
    protocols:
      http:
        endpoint: 127.0.0.1:4319
  windows_event_log/security:
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 5s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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

          <!-- 2026-12-11 : EventID absents de la liste, constatés par le test des récepteurs
               (windows/agent-test) : 4616 heure système modifiée, 4625 échec d'ouverture de session,
               4699-4701 tâche planifiée supprimée / activée / désactivée, 4723-4734 gestion des comptes et
               groupes locaux (mot de passe changé / réinitialisé, compte désactivé / supprimé, membre
               ajouté / retiré d'un groupe, groupe créé / supprimé), 4738 compte modifié, 4907 audit (SACL)
               d'un objet modifié. -->
          <Select Path="Security">
            *[System[(
              EventID=4616 or EventID=4625 or
              (EventID &gt;= 4699 and EventID &lt;= 4701) or
              (EventID &gt;= 4723 and EventID &lt;= 4734) or
              EventID=4738 or EventID=4907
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
              (EventID &gt;= 7022 and EventID &lt;= 7024) or
              EventID=7045
            )]]
            <!-- 2026-12-11 : 7045 (nouveau service installé) ajouté, constaté absent par le test des récepteurs. -->
          </Select>
        </Query>
      </QueryList>

  windows_event_log/windows_powershell:
    channel: Windows PowerShell
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/program_inventory:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/protected_user_dc:
    channel: Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/bits:
    channel: Microsoft-Windows-Bits-Client/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/capi2:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/kernel_pnp:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/powershell_operational:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/dsc:
    channel: Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_audit:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbclient_operational:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_security:
    channel: Microsoft-Windows-SMBServer/Security
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/taskscheduler:
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/tpm:
    # CORRIGÉ : Microsoft-Windows-TPM-WMI est un fournisseur (pas un journal) qui écrit dans System :
    #   on lit System filtré sur ce fournisseur.
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/firewall:
    channel: Microsoft-Windows-Windows Firewall With Advanced Security/Firewall
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/printservice:
    channel: Microsoft-Windows-PrintService/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/defender:
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
  # 2026-12-13 : ressource des métriques de flux (connecteur count/flow) : dataset otelflow (dashboard Grafana
  #   « Chaîne Windows : agent → Splunk »), envoyées à la gateway par l'exportateur des logs
  transform/flow:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["data_stream.dataset"], "otelflow")
          - delete_key(attributes, "tags")
  # 2026-12-04 : processeur « attributes » supprimé. Ses valeurs sont fixes pour le poste : elles décrivent
  #   l'émetteur, pas l'événement. tags et environment sont passés dans resource/agent (une fois
  #   par lot au lieu d'une fois par événement) ; host.name et agent.type y étaient déjà (doublons retirés).
  #   Dans Elasticsearch (relais) : resource.attributes.tags… au lieu de attributes.tags…


  # 2026-12-18 : processeur attributes/elasticsearch RETIRÉ (data_stream.*, event.dataset) : la destination
  #   Elasticsearch est décidée par Logstash (pool1-gw_kafka_in), plus par l'agent ni par la gateway.

  # Émetteur (attributs de RESSOURCE, communs à tous les événements du poste) : identité du poste et de l'agent,
  #   classification. La gateway lit host.name et agent.* ici.
  resource/agent:
    attributes:
      - { key: host.name,       value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.type,      value: otelcol-contrib,                      action: upsert }
      - { key: agent.name,      value: "${env:COMPUTERNAME}",               action: upsert }
      # 2026-12-18 : agent.id propre au poste = host.id (MachineGuid, posé par resource_detection) ; avant : valeur fixe
      - { key: agent.id,        from_attribute: host.id,                     action: upsert }
      - { key: agent.version,   value: 0.167.0,                              action: upsert }
      - { key: tags,            value: "GDPR,GDPR_DP0",                      action: insert }   # ⚠ « DP0 » (zéro) ou « DPO » (lettre) ?
      - { key: environment,     value: "DEV",                                action: insert }
      # 2026-12-18 : localisation (collecte multi-régions). Valeurs par variables d'environnement du poste (GPO / MSI) :
      #   OTEL_REGION (code région, ex. eu-west), OTEL_COUNTRY (code pays ISO, ex. FR) ; lab par défaut : lab / FR.
      - { key: host.region,     value: "${env:OTEL_REGION:-lab}",            action: upsert }
      - { key: host.country,    value: "${env:OTEL_COUNTRY:-FR}",            action: upsert }
      - { key: agent.region,    value: "${env:OTEL_REGION:-lab}",            action: upsert }

  # 2026-12-18 : processeur batch RETIRÉ : il confirmait la réception avant l'envoi (bookmark avancé, lot perdu au
  #   plantage). Les lots sont faits dans la file de l'exportateur otlp_http/gw_a (sending_queue.batch).

  # 2026-12-18 (captures) : limite mémoire stricte pour ne jamais impacter le poste
  memory_limiter:
    check_interval: 1s
    limit_mib: 384                # plafond dur pour tout le processus otelcol
    spike_limit_mib: 64           # rejet temporaire (backpressure) dès 320 Mio (384 - 64)

  # 2026-12-18 (captures) : détection de l'OS et du nom DNS/NetBIOS du poste. Placé AVANT resource/agent, qui
  #   impose ensuite host.name = COMPUTERNAME (même nom qu'avant : event_uid et host Splunk inchangés).
  resource_detection:            # nom actuel (« resourcedetection » : ancien nom, déprécié en 0.166)
    detectors: [system, env]
    # 2026-12-18 : host.id = identifiant unique de la machine (MachineGuid sous Windows) : distingue deux postes de
    #   même nom (plusieurs régions) ; repris dans agent.id par resource/agent
    system:
      resource_attributes:
        host.id: { enabled: true }

  filter/security:
    error_mode: ignore

    logs:
      log_record:

        # 2026-12-11 : règles réécrites sur le body (champs décodés par le récepteur) au lieu du XML
        #   (attributes["log.record.original"]). Test windows/agent-test/filter-compare : les règles XML
        #   - 4 et 5 ne supprimaient JAMAIS rien : Windows écrit <Data Name='TargetUserName'> (guillemets simples) ;
        #   - 2 supprimait aussi un 4688 dont seule la LIGNE DE COMMANDE cite brkrprcs64.exe, et laissait passer
        #     le chemin en majuscules ; un <EventID Qualifiers='0'> ou l'absence de XML les rendaient inopérantes.
        #   Sur le body : 10 cas pièges sur 10 corrects, coût CPU négligeable (XML : +5,5 µs par événement).
        #   « \\z » = fin du texte (« $$ » serait réduit à « $ » par le collecteur).

        # 2 - DROP 4688 + SYMANTEC : nom du NOUVEAU processus, fin du chemin, sans distinction de casse.
        #   Reste ici : le chemin contient le numéro de version de Symantec, une requête Windows ne compare
        #   que des valeurs exactes (ni regex, ni « contient »).
        - body["event_id"]["id"] == 4688 and IsMatch(body["event_data"]["NewProcessName"], "(?i)\\\\brkrprcs64\\.exe$")

        # 3 - DROP 4648 + TASKHOST : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur ProcessName).

        # 4 - DROP 4624 MACHINE ACCOUNT : TargetUserName finit par $ (impossible dans une requête Windows).
        - body["event_id"]["id"] == 4624 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

        # 5 - DROP 4799 MACHINE ACCOUNT
        - body["event_id"]["id"] == 4799 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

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

  # 2026-12-07 : transform/snr de retour sur l'AGENT (la gateway ne fait plus que relayer, otel-gateway/gateway.yaml).
  #   Ligne au format Snare MSWinEventLog (15 champs séparés par des tabulations) + host.name, log.channel, event.code,
  #   event.provider, event.record_id, event.keywords. Lit le body décodé par le récepteur (pas le XML brut).
  #   Seulement pour les événements Windows (conditions). Valeurs de secours en cascade : chaque « set … where X == nil »
  #   ne s'applique que si les précédents n'ont rien trouvé ; cache = mémoire de travail, non exportée.
  # 2026-12-18 : transform/snr remplacé par transform/snare (captures d'écran). Ligne Snare (15 champs, tabulation) :
  #   1 poste, 2 MSWinEventLog, 3 criticité, 4 journal, 5 n° d'enregistrement, 6 date, 7 EventID, 8 source,
  #   9 DOMAINE\utilisateur (TargetUserName, sinon SubjectUserName), 10 N/A, 11 type d'événement (keywords),
  #   12 ordinateur, 13 catégorie (tâche), 14 (vide), 15 message. Valeur absente : « - ».
  transform/snare:
    error_mode: ignore
    log_statements:
      - context: log
        conditions:
          - IsMap(body) and body["channel"] != nil and body["event_id"] != nil
        statements:
          # Dates dans cache
          - set(cache["date2"], FormatTime(time, "%a %b %e %H:%M:%S %Y")) where time_unix_nano > 0
          - set(cache["date2"], FormatTime(observed_time, "%a %b %e %H:%M:%S %Y")) where cache["date2"] == nil
          - set(cache["date2"], FormatTime(Time(body["system_time"], "%Y-%m-%dT%H:%M:%S.%fZ"), "%a %b %d %H:%M:%S %Y")) where IsMap(body) and IsString(body["system_time"])

          # message : texte rendu, sinon message brut ; tabulations et retours à la ligne -> une espace
          - set(cache["message"], body["rendering_info"]["message"]) where IsString(body["rendering_info"]["message"])
          - set(cache["message"], body["message"]) where cache["message"] == nil and IsString(body["message"])
          - replace_pattern(cache["message"], "[\\r\\n\\t]+", " ") where cache["message"] != nil

          # Extraction et valeurs par défaut dans cache
          - set(cache["computer"], body["computer"])
          - set(cache["computer"], "-") where cache["computer"] == nil
          - set(cache["channel"], body["channel"]) where body["channel"] != nil
          - set(cache["channel"], "-") where cache["channel"] == nil
          - set(cache["recordid"], String(body["record_id"])) where body["record_id"] != nil
          - set(cache["recordid"], "-") where cache["recordid"] == nil
          - set(cache["eventid"], String(body["event_id"]["id"])) where body["event_id"]["id"] != nil
          - set(cache["eventid"], "-") where cache["eventid"] == nil
          - set(cache["provider"], body["provider"]["name"]) where body["provider"]["name"] != nil
          - set(cache["provider"], "-") where cache["provider"] == nil

          # 1. Priorité à rendering_info.keywords (premier élément si liste, sinon valeur directe), puis keywords
          - set(cache["keywords"], body["rendering_info"]["keywords"][0]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
          - set(cache["keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"])
          - set(cache["keywords"], body["keywords"][0]) where cache["keywords"] == nil and IsList(body["keywords"]) and Len(body["keywords"]) > 0
          - set(cache["keywords"], body["keywords"]) where cache["keywords"] == nil and IsString(body["keywords"])
          - set(cache["keywords"], "-") where cache["keywords"] == nil

          # 1. Priorité au texte rendu de la tâche (ex : « Logon ») ; nom de tâche du récepteur parfois faux : 9.23
          - set(cache["task"], body["rendering_info"]["task"]) where IsMap(body["rendering_info"]) and IsString(body["rendering_info"]["task"]) and body["rendering_info"]["task"] != ""
          - set(cache["task"], String(body["task"])) where cache["task"] == nil and body["task"] != nil and String(body["task"]) != "" and String(body["task"]) != "0"
          - set(cache["task"], "-") where cache["task"] == nil

          # Utilisateur : 1. couple Target (utilisateur cible)
          - set(cache["domain"], body["event_data"]["TargetDomainName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          - set(cache["user"], body["event_data"]["TargetUserName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          # 2. Repli sur le couple Subject (utilisateur émetteur) UNIQUEMENT si cache["user"] est encore vide
          - set(cache["domain"], body["event_data"]["SubjectDomainName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          - set(cache["user"], body["event_data"]["SubjectUserName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          # 3. Valeur par défaut « - » si aucun utilisateur valide n'a été trouvé
          - set(cache["domain"], "-") where cache["domain"] == nil or cache["domain"] == ""
          - set(cache["user"], "-") where cache["user"] == nil or cache["user"] == ""

          # 4. Écriture finale dans body
          - set(body["user.domain"], cache["domain"])
          - set(body["user.name"], cache["user"])
          - set(attributes["date2"], cache["date2"])
          - set(body["keywords"], cache["keywords"]) where cache["keywords"] != nil
          # 2026-12-18 : message complet (texte rendu en priorité), sans retours à la ligne ni tabulations, dans le body
          #   (fait jusqu'ici par la gateway ; le body.message du récepteur est coupé pour Security)
          - set(body["message"], cache["message"]) where cache["message"] != nil and cache["message"] != ""

          # Champs de l'événement en attributs (lus par la gateway : event_uid, comptage par journal, Splunk)
          - set(attributes["host.name"],       cache["computer"])
          - set(attributes["event.channel"],     cache["channel"])
          - set(attributes["event.code"],      cache["eventid"])
          - set(attributes["event.provider"],  cache["provider"])
          - set(attributes["event.record_id"], cache["recordid"])
          - set(attributes["event.keywords"],  cache["keywords"])

          # Empreinte de l'événement event.fingerprint (même formule que la gateway, 3.6 ; event_fingerprint avant le 18/12)
          - set(attributes["event.fingerprint"], SHA256(Concat(["|[attributes][event.record_id]|", String(cache["recordid"]), "|[attributes][log.channel]|", String(cache["channel"]), "|[body][structured][system_time]|", String(body["system_time"]), "|[resource][attributes][host.name]|", String(resource.attributes["host.name"]), "|"], ""))) where cache["recordid"] != "-" and cache["channel"] != "-" and IsMap(body) and body["system_time"] != nil and resource.attributes["host.name"] != nil

          # Écriture unique dans attributes["snr"] pour le transport OTLP vers la gateway
          - set(attributes["snr"], Concat([String(cache["computer"]), "MSWinEventLog", "1", String(cache["channel"]), String(cache["recordid"]), String(cache["date2"]), String(cache["eventid"]), String(cache["provider"]), Concat([String(cache["domain"]), "\\", String(cache["user"])], ""), "N/A", String(cache["keywords"]), String(cache["computer"]), String(cache["task"]), "", cache["message"]], "\t"))

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. Exporters, extensions et télémétrie de l'agent du lab.
# 2026-12-07 : une seule gateway (architecture retenue) ; la gateway B (Logstash HTTP) est abandonnée :
#   otlp_http/gw_a -> otel-gateway:4318 (HTTPS) -> Kafka (windows-eventlog) -> Logstash -> logs-windowseventlogreceiver_gw_kafka.otel-default
# TLS côté serveur (CA du lab) + jeton bearer (C:\otelcol-contrib\gw.token), aucun certificat client.
# filter/usbhub3 reste désactivé (sa 1re règle viderait un pipeline commun).
# ============================================================================================================
# 2026-12-13 : événements ENVOYÉS à la gateway, par journal (event.channel, posé par transform/snare) ; les événements
#   LUS par journal viennent de la télémétrie interne (otelcol_receiver_accepted_log_records par récepteur).
connectors:
  count/flow:
    logs:
      otelflow.agent.sent_log_records:
        description: Événements transmis à l'exportateur vers la gateway, par journal
        attributes:
          - key: event.channel            # 2026-12-18 : log.channel renommé event.channel
            default_value: inconnu

extensions:
  # 2026-12-18 (captures) : persistance du curseur de lecture Windows (bookmarks) des 7 journaux critiques, SEULE
  #   écriture disque de l'agent (la file d'envoi est en mémoire). Remplace file_storage/agent. Captures : D:\otel165\data\queue.
  file_storage/bookmarks:
    directory: C:\otelcol-contrib\data\queue
    create_directory: true
    compaction:
      on_start: true
      on_rebound: true            # indispensable sur les portables qui redémarrent rarement
      directory: C:\otelcol-contrib\data\queue\compaction
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

exporters:
  # 2026-12-18 : exportateur debug RETIRÉ (agent-gw.log atteignait 803 Mo). Pour inspecter de nouveau les événements,
  #   le remettre ici et dans les pipelines logs :
  #   debug: { verbosity: detailed, sampling_initial: 20, sampling_thereafter: 100 }
  # 2026-12-11 : OTLP HTTP au lieu de gRPC. En gRPC, la gateway refuse tout message de plus de 4 Mio (ResourceExhausted,
  #   erreur permanente : le lot entier est abandonné sans nouvel essai) ; un lot de ~60 événements 4104 (ScriptBlockText)
  #   suffisait à perdre aussi les autres événements du lot. En HTTP, la limite côté gateway est max_request_body_size.
  otlp_http/gw_a:
    endpoint: https://192.168.139.138:4318          # le chemin /v1/logs est ajouté par l'exportateur
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    # 2026-12-18 : UN SEUL exportateur pour tous les journaux. File en RAM uniquement (aucune écriture disque),
    #   plafonnée à 100 Mio (données en attente, non compressées), lots de 500 à 1 000 événements faits DANS la file.
    #   wait_for_result : chaque récepteur attend que SON lot soit confirmé par la gateway (après écriture dans Kafka)
    #   avant de lire la suite -> le bookmark n'avance qu'une fois l'envoi fait : rien n'est perdu au plantage
    #   (reprise au bookmark, doublons possibles). Les lectures de plusieurs récepteurs sont regroupées dans un même
    #   envoi HTTP. File pleine ou gateway en panne : lecture en pause (retry_on_failure des récepteurs), les événements
    #   restent dans le journal Windows (à agrandir par GPO).
    sending_queue:
      enabled: true
      wait_for_result: true
      block_on_overflow: true      # file pleine : le récepteur attend une place (reprise immédiate) au lieu d'un refus
      sizer: bytes
      queue_size: 104857600        # 100 Mio
      num_consumers: 4
      batch:
        flush_timeout: 1s          # envoi au plus tard 1 s après le premier événement en attente
        min_size: 500
        max_size: 1000
        sizer: items
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/bookmarks, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [memory_limiter, resource_detection, filter/security, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # logs/usbhub3 : désactivé (voir windows_event_log/usbhub3)
    logs/autres:
      receivers:
        - windows_event_log/system                   # critique (bookmark)
        - windows_event_log/windows_powershell       # critique (bookmark)
        - windows_event_log/powershell_operational   # critique (bookmark)
        - windows_event_log/taskscheduler            # critique (bookmark)
        - windows_event_log/ts_remote                # critique (bookmark)
        - windows_event_log/defender                 # critique (bookmark)
        - windows_event_log/setup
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
        - windows_event_log/dsc
        - windows_event_log/smbserver_audit
        - windows_event_log/smartcard
        - windows_event_log/smbclient_operational
        - windows_event_log/smbclient_security
        - windows_event_log/smbserver_security
        - windows_event_log/tpm
        - windows_event_log/windowsupdate
        - windows_event_log/wmi
        - windows_event_log/firewall
        - windows_event_log/printservice
      processors: [memory_limiter, resource_detection, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # 2026-12-13 : comptage du flux (connecteur count/flow) -> gateway (/v1/metrics) -> Elasticsearch (otelflow)
    metrics/flow:
      receivers: [count/flow]
      processors: [transform/flow]
      exporters: [otlp_http/gw_a]
    # 2026-12-18 (captures) : télémétrie interne de l'agent (récepteur local 4319) -> gateway -> Elasticsearch
    metrics/internal:
      receivers: [otlp/internal]
      processors: [memory_limiter]
      exporters: [otlp_http/gw_a]
  telemetry:
    # 2026-12-13 : télémétrie interne envoyée à Elasticsearch par les gateways (intégration Kibana « OpenTelemetry
    #   Collector Internal Telemetry », dataset collectortelemetry) : événements lus, envoyés, en échec, file, mémoire.
    resource:
      attributes:
        - { name: data_stream.dataset, value: collectortelemetry }
        - { name: host.name, value: "${env:COMPUTERNAME}" }
        - { name: service.instance.id, value: "${env:COMPUTERNAME}" }
    logs:
      level: info
    metrics:
      level: normal          # 2026-12-13 : basic -> normal (taille de la file d'envoi, détail par composant)
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
        # 2026-12-18 (captures) : vers le récepteur local otlp/internal (127.0.0.1:4319) ; la gateway la reçoit par
        #   l'exportateur des logs (TLS + jeton), pipeline metrics/internal
        - periodic:
            interval: 60000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: http://127.0.0.1:4319
```

### 7.2 Gateway — `otel-gateway/gateway.yaml`

- 11/12 : récepteur gRPC (4317) retiré ; `max_request_body_size` 64 Mio sur le récepteur HTTP (agents en OTLP HTTP) ; exportateur `debug` (temporaire) à côté de `kafka`.
- 11/12, **plusieurs gateways derrière HAProxy** : un seul fichier, paramétré par variables (`GW_NAME`, `GW_HTTP_PORT`, `GW_HEALTH_PORT`, `GW_METRICS_PORT`, `GW_MEM_LIMIT_MIB`, `GW_MEM_SPIKE_MIB`, `GW_TOKEN`, `GW_DATASET`, `GW_DS_SUFFIX`) lues dans `gateway-<i>.env` ; écoute sur 127.0.0.1 uniquement.
- 13/12, **télémétrie interne vers Elasticsearch** : récepteur local `otlp/telemetry` (127.0.0.1:1432<i>, sans TLS), pipeline `metrics/telemetry` (récepteurs `otlp` — agents via HAProxy — et `otlp/telemetry`) → exportateur `elasticsearch/telemetry` ; `service.telemetry` : ressource `data_stream.dataset=collectortelemetry`, `host.name` / `service.instance.id` = nom de la gateway, lecteur `periodic` OTLP toutes les 30 s (le lecteur Prometheus :888<i> est gardé). En 0.166, l'exportateur `elasticsearch` est en mode OTel et route par `data_stream.*` par défaut (`mapping.mode` et `metrics_dynamic_index` n'existent plus).
- 13/12, **comptage du flux** (dashboard Grafana, 10.2) : connecteur `count/flow` (pipeline `logs/count` branché sur le récepteur `otlp`, sans effet sur Kafka), récepteur `kafkametrics` (topic `windows-eventlog`, groupe `logstash-pool1-gw`), pipeline `metrics/flow` → `metrics-otelflow.otel-default` (clé API étendue à ce data stream).
- 18/12 (soir), **file persistante sur disque devant Kafka** : extension `file_storage/kafka` (`/var/lib/otelcol-gw/queue/${GW_NAME}`, un dossier par gateway : le fichier `bbolt` est verrouillé par un seul processus), `sending_queue` de l'exportateur `kafka` : `storage`, `sizer: bytes`, 2 Gio, 4 consommateurs, `block_on_overflow: false` (file pleine : erreur à l'agent, qui réessaie) ; `retry_on_failure` sans limite (au lieu de 60 s). **Change le choix du 11/12** (réponse seulement après l'écriture dans Kafka) : la gateway répond dès l'écriture sur disque. Gateway tuée : la file est reprise à la relance ; Kafka en panne : les agents ne sont plus bloqués. Perte possible seulement si le disque de la gateway est perdu. Mesuré (8.13) : 0 perte, **0 doublon** (contre 523 à 1 020 doublons en mode synchrone).
- 18/12 (soir), **file non bloquante sur `elasticsearch/telemetry`** (`sending_queue` en mémoire, `wait_for_result: false`, `block_on_overflow: false`, 10 000) : sans elle, le connecteur `count/flow`, branché sur le même récepteur que les logs, faisait attendre chaque requête d'agent jusqu'à l'export des métriques vers Elasticsearch (~10 s par moments ; 487 évts/s par connexion au lieu de 14 240 ; 500 agents : réponse médiane 39 s, 323 délais dépassés). File pleine : seules des métriques de comptage sont perdues (9.29, 8.14).
- 18/12 (soir), **exportateur `debug` retiré** du pipeline `logs` (définition gardée en commentaire pour le remettre au besoin).
- 18/12 (soir), **0.167.0** (`collector.version`) : aucune rupture pour ce montage (TLS serveur sans `ca_file`, ancien format de file persistante, `include`/`exclude` de `filter` : non utilisés). Ancien binaire gardé : `/opt/otelcol-gw/bin/otelcol-contrib-0.166.0`.
- 18/12, **`log.channel` renommé `event.channel`** (agent `transform/snare`, connecteurs `count/flow` de l'agent et de la gateway, `keep_keys`) : `splunk_out` lit `event.channel` (puis `log.channel`, `channel`) ; dashboard Grafana (documents et comptages) et `analyse.py` adaptés. Transition : la gateway a gardé les deux noms le temps d'appliquer l'agent, puis `log.channel` a été retiré. La formule de `event.fingerprint` est inchangée (`[attributes][log.channel]` n'y est qu'un libellé). Vérifié sur 200 vrais événements après application de l'agent (11:52) : `event.channel` 200/200, `log.channel` 0 ; `host.region`, `host.country`, `agent.region`, `agent.id` (MachineGuid) 200/200 ; comptage par journal (`otelflow`) correct ; Splunk 200/200 (source `WinEventLog:<journal>`, `agent.region` présent), 0 doublon.
- 18/12, **`pipeline.in` / `pipeline.out` et `mutate`** : `pipeline.name.in` / `.out` renommés `pipeline.in` / `pipeline.out` ; `pipeline.in`, `pipeline.out`, `logstash.node.in`, `logstash.node.out` posés par **`mutate`** (`replace`, nœud = `${HOSTNAME:inconnu}`, variable du processus Logstash, `inconnu` si absente) au lieu de Ruby. Restent en Ruby : `logstash.time.in` / `.out` (heure courante) et `logstash.version`. Splunk : champs indexés `pipeline.in`, `pipeline.out`, `logstash.node.in`, `logstash.node.out`. Vérifié : test de charge, 0 refus.
- 18/12, **noms des champs de traçabilité Logstash** (version précédente, `pipeline.name.in` / `.out`, Ruby) : `pipeline.name.in` / `.out`, `logstash.node.in` / `.out`, `logstash.time.in` / `.out` (au lieu de `logstash.in.*` / `logstash.out.*`). `pool1-gw_kafka_in` ne pose plus `pipeline.name` comme simple valeur. Comme `pipeline.name` et `logstash.node` étaient déjà des `keyword` dans les index en cours, **rollover** des data streams `logs-windowseventlogreceiver_gw_kafka-default` et `logs-loadtest_gw_kafka-default` (index `…-000002`) juste après le rechargement de Logstash : 0 refus. `elasticsearch_out` ne pose les champs `.out` que si `logstash.node.in` existe (flux Windows) : pour les autres entrées (syslog, winlog…), `pipeline.name` reste une simple valeur. Splunk : champs indexés `pipeline.name.in`, `logstash.node.in`, `pipeline.name.out`, `logstash.node.out`. Vérifié sur un vrai événement (ES et Splunk).
- 18/12, **traçabilité des pipelines Logstash** (premiers noms, remplacés le même jour) : `logstash.in.pipeline` / `.node` / `.received` posés par `pool1-gw_kafka_in` ; `logstash.out.pipeline` / `.node` / `.sent` posés par `<pool>-elasticsearch_out` (pour **tous** les documents écrits par ce pipeline, quelle que soit l'entrée) et `<pool>-splunk_out` (champs indexés Splunk `logstash.in.pipeline`, `logstash.in.node`, `logstash.out.pipeline`, `logstash.out.node`). Chaque sortie reçoit sa copie de l'événement : le document ES porte `elasticsearch_out`, l'événement Splunk `splunk_out`. Remplace `logstash.node` / `logstash.received` (ajoutés le même jour ; `logstash.node.name` est déjà un objet dans `pool2-monitoring_flat`). Le pipeline-to-pipeline restant dans une même instance, `in.node` et `out.node` sont toujours égaux : ils le montrent explicitement.
- 18/12, **collecte multi-régions** (3.7) : `keep_keys` + `host.id`, `host.region`, `host.country`, `agent.id`, `agent.version`, `agent.region`, `event.created`, `collector.received` ; heures de passage `event.created` (agent) et `collector.received` (gateway) ; **`TZ=UTC`** dans `gateway-<i>.env` : `FormatTime` d'OTTL formate dans le fuseau local, une heure suffixée `Z` était donc décalée d'une heure (UTC+1). Logstash (`pool1-gw_kafka_in`) : `logstash.region` (`${LS_REGION:lab}`), `logstash.version` (nœud et heures : voir traçabilité des pipelines) ; Splunk (`splunk_out`) : champ indexé `agent.region`. Agent : `host.id` (`resource_detection`, détecteur `system`), `agent.id` = `host.id` (au lieu d'une valeur fixe), `host.region` / `agent.region` (`OTEL_REGION`), `host.country` (`OTEL_COUNTRY`).
- 18/12, **liste `keep_keys` finale** (3.7) : `log.channel` et `event.keywords` (noms de l'agent) au lieu de `channel` et `keywords` ; retirés car sans champ correspondant : `event`, `user`, `computer_name` ; ligne `delete_matching_keys(attributes, ".*")` retirée (sans effet : l'encodage `raw` n'envoie que le body). Dashboard Grafana : journal = `log.channel`.
- 18/12, **option A : mise à plat faite par l'agent seulement** : la gateway ne calcule plus `event.code`, `record.id`, `provider.name` ni le message complet ; elle garde (`keep_keys`) les attributs de l'agent `event.code`, **`event.record_id`**, **`event.provider`** (au lieu de `record.id`, `provider.name`) et `message`, que l'agent écrit désormais dans le body (`transform/snare` : texte rendu en priorité, sans retours à la ligne ni tabulations). Tant que l'agent n'a pas la nouvelle config, `message` est celui du récepteur.
- 18/12, **`labels.otel_gateway` remplacé par `collector.*`** : processeur `resource/collector` (avant `transform/raw`) : `collector.name` (= `GW_NAME`, ex. `otel-gateway-2`), `collector.type` (`gateway`), `collector.version` (`0.166.0`), `collector.region` (`GW_REGION`, `lab` par défaut) ; mis à plat dans le message et gardés par `keep_keys`. Logstash : message brut = sans `collector.name` ni `labels.otel_gateway` ; champ Splunk `otel_gateway` = `collector.name` (à défaut l'ancien champ).
- 18/12, **`event.fingerprint` calculé par l'agent seulement** (`transform/snare`, attribut `event.fingerprint`) ; la gateway ne le calcule plus : elle le reprend des attributs (`merge_maps`) et le garde dans `keep_keys`. Message sans empreinte (agent pas encore mis à jour) : `splunk_out` la recalcule (même formule) pour Splunk ; le document ES n'en a pas.
- 18/12, **`event_uid` renommé `event.fingerprint`** (gateway, agent : `event_fingerprint` → `event.fingerprint`, Splunk : champ indexé `event.fingerprint`), **gardé par `keep_keys`** ; même formule, mêmes valeurs. `splunk_out` lit `[event.fingerprint]`, puis `[event_uid]` (messages plus anciens), sinon recalcule. Dans Splunk, les événements antérieurs ont `event_uid` : recherche commune `| eval fp=coalesce('event.fingerprint', event_uid)` (utilisée par `analyse.py`).
- 18/12, **`event_data` réduit aux champs du Snare** (`keep_keys(body["event_data"], …)` avant le `keep_keys` général) : `TargetUserName`, `TargetDomainName`, `SubjectUserName`, `SubjectDomainName` (utilisateur de la ligne Snare). Le reste d'`event_data` ne part plus (détail dans `message` et le XML brut).
- 18/12, **plus de `data_stream` dans les messages** : la destination Elasticsearch est décidée par **Logstash** (`pool1-gw_kafka_in`) : message sans `labels.otel_gateway` → brut (`windows.gw_kafka_raw`, daté par `system_time`) ; avec `loadtest.run` → `loadtest_gw_kafka` ; sinon → `windowseventlogreceiver_gw_kafka` (`logs-windowseventlogreceiver_gw_kafka-default`), avec `event.dataset`. Posée seulement si le message n'a pas déjà de `data_stream` (anciens messages). Retirés : processeur `attributes/elasticsearch` de l'agent, instructions `data_stream` de `transform/raw`, variables `GW_DATASET` / `GW_DS_SUFFIX`. **Gardés** : `data_stream.dataset` des métriques (`collectortelemetry`, `otelflow`), écrites directement par l'exportateur `elasticsearch` de la gateway, sans Logstash. Vérifié : Logstash rechargé avant le changement de la gateway ; test de charge 100/100 routé par Logstash.
- 18/12, **`transform/raw` remplace `transform/passthrough`** (captures d'écran de la config de référence) : événement Windows, ressource puis attributs (les **attributs** l'emportent désormais en cas de nom commun) fusionnés à plat ; `event.code`, `record.id`, `provider.name` mis à plat ; `message` = texte rendu complet (`rendering_info.message`), sans retours à la ligne ; puis **`keep_keys`** : seuls partent `@timestamp`, `collector.*`, `log.record.original`, `snr`, `host.name`, `agent.type`, `agent.name`, `tags`, `environment`, `computer_name`, `date2`, `channel`, `event.code`, `record.id`, `provider.name`, `user.name`, `user.domain`, `keywords`, **`event_data`** (de nouveau envoyé, complet), `event`, `user`, `message`. Ajoutés après `keep_keys` (nécessaires à la chaîne, absents des captures) : `event_uid`, `data_stream`, `labels.otel_gateway`, et `loadtest.run` / `loadtest.seq` dans la liste (tests de charge). Ne partent plus : `log.channel`, `event.record_id` (remplacés par `channel`, `record.id`), `system_time`, `computer`, `rendering_info`, `security`, `agent.id`, `agent.version`, `observed_timestamp`, `severity_text`. Adaptés : `splunk_out` (lit `[channel]`, `[record.id]`), dashboard Grafana (journal = `channel`), `analyse.py`. Vérifié : test de charge 100/100, 0 doublon.
- 16/12, **événement Windows à plat** : `body.structured` supprimé, ses champs (réduits aux champs Snare) passent à la racine par `merge_maps` : `computer`, `channel`, `record_id`, `system_time`, `event_id.id`, `provider.name`, `keywords`, `message`, `rendering_info.*`, `security.*` ; un log texte va dans `message`. Ordre de priorité en cas de nom commun : ressource > attributs > événement. `splunk_out` lit `[system_time]` (à défaut `[body][structured][system_time]`) : `event_uid` inchangé (vérifié : record 148614 dans Splunk avec l'`event_uid` attendu). `loadtest.py` adapté (`loadtest.seq` à la racine, data stream `logs-loadtest_gw_kafka-default`) : 300/300 reçus, 0 doublon.
- 16/12, **attributs et ressource à plat** : `merge_maps` range les attributs (sauf `data_stream.*`) puis la ressource (prioritaire en cas de nom commun) **à la racine** du message : `snr`, `host.name`, `log.channel`, `event.code`, `event.record_id`, `log.record.original`, `agent.*`, `tags`, `environment`… ; plus d'objets `attributes` ni `resource`. Le suffixe de destination ne garde plus `.otel` : **`logs-windowseventlogreceiver_gw_kafka-default`** (modèle `logs` standard, mode logsdb, mappings ECS), car le modèle `logs-*.otel-*` refuse un `host.name` ou un `message` à la racine (alias, 9.14). Voir 9.26.
- 16/12, **événement réduit aux champs Snare** (`transform/passthrough`, `keep_keys`) : `body.structured` ne garde que `computer`, `channel`, `record_id`, `event_id`, `provider.name`, `keywords`, `message`, `rendering_info` (`keywords`, `message`, `task`), `security` et `system_time` (`@timestamp`, `event_uid` de Splunk). Retirés : `event_data`, `details`, `level`, `opcode`, `task`, `version`, `execution`, `correlation`, `user_data`… Attributs (dont `snr` et `log.record.original`) et ressource : inchangés, envoyés en entier. Conséquence : les champs `body.structured.event_data.*` n'arrivent plus dans Elasticsearch (vues et recherches qui les utilisent à revoir) ; le détail reste dans `message` et dans le XML brut.
- 11/12, **réponse après écriture dans Kafka** : processeur `batch/kafka` retiré du pipeline, `sending_queue` de l'exportateur `kafka` désactivée, `retry_on_failure` limité à 60 s. L'agent (via HAProxy) ne reçoit 200 qu'une fois les événements écrits dans Kafka ; sinon il reçoit une erreur et réessaie. Avec `batch`, une gateway tuée perdait ce qu'elle avait déjà acquitté (2 715 événements, 9.19).

```yaml
# Gateway OTel Contrib 0.167.0 (0.166.0 jusqu au 2026-12-18) — architecture retenue : agent → gateway → Kafka ← Logstash → Elasticsearch.
# FICHIER UNIQUE (2026-12-07) : réception, mise en forme et envoi vers Kafka. Remplace l'assemblage
# gw-transform-*.yaml + gw-transform-snr.yaml + gw-a-kafka.yaml (+ gw-a-capture.yaml) du test A/B.
# La transformation snr est faite par l'AGENT (windows/configotel-win-modif.yml) ; la gateway ne fait que relayer.
#
# 2026-12-11 : PLUSIEURS gateways derrière HAProxy (otel-gateway/haproxy.cfg). Même fichier pour toutes ; ce qui
#   change d'une gateway à l'autre passe par des variables. Machine OrbStack otel-gateway (192.168.139.138),
#   unités systemd otelcol-gateway-<i>, lancées par otel-gateway/run-gateway.sh [N] :
#   otelcol-contrib --config /etc/otelcol-gw/gateway.yaml
# Variables (/etc/otelcol-gw/gateway-<i>.env, mode 600) : GW_TOKEN (jeton des agents), GW_NAME (otel-gateway-<i>),
#   GW_HTTP_PORT (1431<i>), GW_HEALTH_PORT (1313<i>), GW_METRICS_PORT (888<i>),
#   GW_MEM_LIMIT_MIB, GW_TELEMETRY_PORT (1432<i>), GW_ES_APIKEY (clé API Elasticsearch, écriture de la télémétrie).
#
# 2026-12-13 : TÉLÉMÉTRIE INTERNE vers Elasticsearch (intégration Kibana « OpenTelemetry Collector Internal
#   Telemetry », package otel_collector_internal_telemetry : tableaux de bord sur le dataset collectortelemetry).
#   - chaque gateway envoie ses propres métriques (reçus, refusés, envoyés à Kafka, échecs, mémoire…) en OTLP à son
#     récepteur local otlp/telemetry (127.0.0.1:GW_TELEMETRY_PORT, sans TLS ni jeton, joignable de la machine seule) ;
#   - les agents envoient les leurs par HAProxy (:4318, /v1/metrics), comme leurs logs (TLS + jeton) ;
#   - pipeline metrics -> exportateur elasticsearch/telemetry -> metrics-collectortelemetry.otel-default
#     (data_stream.dataset=collectortelemetry posé par chaque collecteur dans sa ressource de télémétrie).
#   Chemin de supervision à part : les logs Windows passent toujours par Kafka.
# 2026-12-13 : COMPTAGE DU FLUX (dashboard Grafana « Chaîne Windows : agent → Splunk »), dataset otelflow :
#   - connecteur count/flow : nombre d'événements reçus par la gateway, par poste (host.name, ressource de l'agent)
#     et par journal (event.channel) ; pipeline logs/count branché sur le même récepteur otlp que le pipeline logs
#     (le collecteur lui passe les événements d'origine, le pipeline logs garde sa copie : aucun effet sur Kafka) ;
#   - récepteur kafkametrics : offsets du topic windows-eventlog et retard du groupe logstash-pool1-gw (relevé par
#     chaque gateway : valeurs identiques, le dashboard prend le maximum).
#   -> metrics-otelflow.otel-default (même exportateur et même clé API que la télémétrie).
#
# Entrée : OTLP HTTP sur 127.0.0.1:GW_HTTP_PORT, joint seulement par HAProxy (les agents visent HAProxy :4318).
#   TLS côté serveur (certificat signé par la CA du lab, HAProxy rechiffre), AUCUN certificat client : les agents
#   s'authentifient par jeton bearer, vérifié ici (HAProxy transmet l'en-tête Authorization). gRPC désactivé le 11/12.
# Mise en forme (transform/raw depuis le 2026-12-18, avant : transform/passthrough) : tout l'événement OTel est rangé dans le body, car l'exportateur kafka en
#   encodage raw n'envoie que le body : @timestamp, événement Windows réduit aux champs Snare, attributs (dont snr)
#   et ressource (poste, agent), TOUT À PLAT à la racine depuis le 2026-12-16. Pas de data_stream depuis le
#   2026-12-18 : Logstash choisit la destination (logs-windowseventlogreceiver_gw_kafka-default).
# Sortie : topic Kafka windows-eventlog, 1 message JSON = 1 événement ; consultable dans Redpanda Console
#   (http://localhost:8080). Logstash (pool1-gw_kafka_in) le lit en codec json.
extensions:
  bearertokenauth/agents:
    scheme: Bearer
    tokens: ["${env:GW_TOKEN}"]
  # 2026-12-18 : FILE PERSISTANTE sur disque devant Kafka (exportateur kafka). Un dossier par gateway (bbolt verrouille
  #   son fichier : deux processus ne peuvent pas partager le même). Survit à l'arrêt ou au plantage de la gateway :
  #   à la relance, la file est reprise et envoyée à Kafka.
  file_storage/kafka:
    directory: /var/lib/otelcol-gw/queue/${env:GW_NAME}
    create_directory: true
    compaction:
      on_start: true
      on_rebound: true
      directory: /var/lib/otelcol-gw/queue/${env:GW_NAME}
  health_check:
    endpoint: 127.0.0.1:${env:GW_HEALTH_PORT}      # sondé par HAProxy (option httpchk)

receivers:
  otlp:
    protocols:
      # 2026-12-11 : gRPC (4317) désactivé. Les agents envoient en OTLP HTTP : en gRPC, un message de plus de
      #   4 Mio était refusé (ResourceExhausted) et le lot perdu en entier par l'agent.
      http:
        endpoint: 127.0.0.1:${env:GW_HTTP_PORT}
        tls:
          cert_file: /etc/otelcol-gw/certs/otel-gateway.crt
          key_file: /etc/otelcol-gw/certs/otel-gateway.key
        auth: { authenticator: bearertokenauth/agents }
        # 2026-12-11 : les agents win11 envoient en OTLP HTTP. Taille maximale d'une requête (après décompression) ;
        #   20 Mio par défaut, porté à 64 Mio : un lot de gros 4104 PowerShell dépassait les 4 Mio de gRPC.
        max_request_body_size: 67108864
  # 2026-12-13 : offsets du topic et retard de Logstash (dataset otelflow)
  kafkametrics:
    brokers: ["kafka-lab.orb.local:9092"]
    scrapers: [topics, consumers]
    topic_match: ^windows-eventlog$
    group_match: ^logstash-pool1-gw$
    collection_interval: 30s
  # 2026-12-13 : télémétrie interne de CETTE gateway (service.telemetry ci-dessous), en local uniquement
  otlp/telemetry:
    protocols:
      http:
        endpoint: 127.0.0.1:${env:GW_TELEMETRY_PORT}

connectors:
  # 2026-12-13 : événements reçus par poste et par journal (voir l'en-tête). Un lot renvoyé par l'agent (nouvel essai)
  #   est compté à nouveau, comme dans otelcol_receiver_accepted_log_records.
  count/flow:
    logs:
      otelflow.gateway.log_records:
        description: Événements reçus des agents par la gateway, par poste et par journal
        attributes:
          - key: event.channel            # 2026-12-18 : log.channel renommé event.channel (agent)
            default_value: inconnu

processors:
  # 2026-12-18 : identité de la gateway qui a transmis l'événement (attributs de RESSOURCE, mis à plat dans le message
  #   par transform/raw et gardés par keep_keys) ; remplace labels.otel_gateway. Région : variable GW_REGION
  #   (gateway-<i>.env), « lab » par défaut.
  resource/collector:
    attributes:
      - { key: collector.name,    value: "${env:GW_NAME}",        action: upsert }
      - { key: collector.type,    value: gateway,                 action: upsert }
      - { key: collector.version, value: 0.167.0,                 action: upsert }
      - { key: collector.region,  value: "${env:GW_REGION:-lab}", action: upsert }

  # 2026-12-13 : ressource des métriques de flux : dataset otelflow, gateway qui a compté
  transform/flow:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["data_stream.dataset"], "otelflow")
          - set(attributes["otel.gateway"], "${env:GW_NAME}")
          - delete_key(attributes, "tags")

  memory_limiter:
    check_interval: 1s
    limit_mib: ${env:GW_MEM_LIMIT_MIB}   # au-delà : réponse 503, HAProxy essaie une autre gateway, puis l'agent réessaie
    spike_limit_mib: ${env:GW_MEM_SPIKE_MIB}

  # Range l'événement OTel complet dans le body (voir l'en-tête). Ne calcule rien : snr et event.* viennent de l'agent.
  # 2026-12-18 : transform/passthrough remplacé par transform/raw (captures d'écran de la config de référence).
  #   Tout l'événement OTel est rangé À PLAT dans le body (l'exportateur kafka en encodage raw n'envoie que le body) :
  #   événement Windows + ressource + attributs (les attributs l'emportent en cas de nom commun), quelques champs mis à
  #   plat, message complet, puis keep_keys : seuls les champs de la liste partent dans Kafka.
  transform/raw:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(cache["src"], body)
          - set(body, {})

          # heure de l'événement : TimeCreated du récepteur Windows (7 décimales), sinon heure du log, sinon de lecture
          - set(body["@timestamp"], cache["src"]["system_time"]) where IsMap(cache["src"]) and cache["src"]["system_time"] != nil
          - set(body["@timestamp"], FormatTime(time, "%Y-%m-%dT%H:%M:%SZ")) where body["@timestamp"] == nil and time_unix_nano > 0
          - set(body["@timestamp"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ")) where body["@timestamp"] == nil

          - merge_maps(body, cache["src"], "upsert") where IsMap(cache["src"])
          - set(body["message"], cache["src"]) where IsString(cache["src"])
          #- delete_key(attributes, "log.record.original")
          - merge_maps(body, resource.attributes, "upsert")
          - merge_maps(body, attributes, "upsert")

          # 2026-12-18 (option A) : mise à plat event.code / record.id / provider.name et message complet RETIRÉS de la
          #   gateway : faits par l'agent (transform/snare) -> attributs event.code, event.record_id, event.provider et
          #   body.message (texte rendu complet, sans retours à la ligne).

          # 2026-12-18 : event_data réduit aux champs utilisés pour la ligne Snare (utilisateur, transform/snare de l'agent)
          - keep_keys(body["event_data"], ["TargetUserName", "TargetDomainName", "SubjectUserName", "SubjectDomainName"]) where IsMap(body["event_data"])

          # 2. On ne garde que les champs Snare (et ceux de la liste de référence)
          #   + loadtest.run / loadtest.seq : marquage des tests de charge (otel-gateway/loadtest.py), ajouté pour le lab
          #   + event.fingerprint (2026-12-18) : empreinte de l'événement, calculée par l'agent
          # 2026-12-18 : heures de passage (délai par étape et par région) : lecture par l'agent (observed_time),
          #   réception par la gateway ; ensuite logstash.received (Logstash) et event.ingested (Elasticsearch)
          - set(body["event.created"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%S.%LZ")) where observed_time_unix_nano > 0
          - set(body["collector.received"], FormatTime(Now(), "%Y-%m-%dT%H:%M:%S.%LZ"))
          - keep_keys(body, [
            "@timestamp",
            "collector.name",
            "collector.region",
            "collector.type",
            "collector.version",
            "log.record.original",
            "snr",
            "host.name",
            "host.id",
            "host.region",
            "host.country",
            "agent.id",
            "agent.version",
            "agent.region",
            "event.created",
            "collector.received",
            "agent.type",
            "agent.name",
            "tags",
            "environment",
            "date2",
            "event.channel",
            "event.code",
            "event.record_id",
            "event.provider",
            "user.name",
            "user.domain",
            "event.keywords",
            "event_data",
            "message",
            "event.fingerprint",
            "loadtest.run",
            "loadtest.seq"])

          # --- Ajouts nécessaires à la chaîne (non visibles sur les captures), APRÈS keep_keys ---
          # 2026-12-18 : EMPREINTE event.fingerprint calculée par l'AGENT (transform/snare, attribut event.fingerprint),
          #   reprise ici par merge_maps(body, attributes) et gardée par keep_keys : plus de calcul sur la gateway.
          #   Message sans empreinte (agent ancien) : Logstash (splunk_out) la recalcule, même formule (3.6).
          # 2026-12-18 : plus de data_stream dans le message : la destination Elasticsearch est décidée par Logstash
          #   (pool1-gw_kafka_in). Les data_stream.* éventuels d'un agent ancien sont ignorés (absents de keep_keys).
          # 2026-12-18 : trace de la gateway -> collector.* (processeur resource/collector, gardés par keep_keys) ;
          #   remplace labels.otel_gateway

  # 2026-12-11 : batch/kafka RETIRÉ du pipeline. Le processeur batch acquitte la requête de l'agent dès réception et
  #   garde les événements en mémoire jusqu'à l'envoi : au plantage d'une gateway (test loadtest.py --kill), 2 715
  #   événements déjà acquittés ont été perdus. Sans lui (et sans file en mémoire sur l'exportateur kafka), la réponse
  #   à l'agent n'est envoyée qu'une fois le lot écrit dans Kafka (acks=all) : si la gateway tombe, l'agent (ou HAProxy)
  #   renvoie le lot à une autre gateway -> au moins une fois, aucune perte (doublons possibles).
  #   Les lots de l'agent font déjà des centaines d'événements, et le producteur Kafka regroupe lui-même ses envois.
  # batch/kafka:
  #   send_batch_size: 1000
  #   send_batch_max_size: 2000
  #   timeout: 1s

exporters:
  # 2026-12-13 : télémétrie interne des collecteurs (gateways et agents) vers Elasticsearch, en mode OTel natif.
  #   Clé API limitée à l'écriture dans metrics-collectortelemetry.otel-* (OTEL_GW_ES_APIKEY de .env).
  elasticsearch/telemetry:
    endpoints:
      - https://es01.elk-lab.orb.local:9200
      - https://es02.elk-lab.orb.local:9200
      - https://es03.elk-lab.orb.local:9200
    api_key: ${env:GW_ES_APIKEY}
    # 2026-12-18 : file en mémoire NON bloquante. Sans elle, le connecteur count/flow (branché sur le récepteur otlp des
    #   logs) attendait l'export vers Elasticsearch : chaque requête d'agent pouvait attendre ~10 s (test de charge :
    #   487 évts/s par connexion au lieu de 14 240). File pleine : seules des métriques de comptage sont perdues, jamais
    #   de logs.
    sending_queue:
      enabled: true
      wait_for_result: false
      block_on_overflow: false
      queue_size: 10000
    tls:
      ca_file: /etc/otelcol-contrib/certs/ca.crt
    # 0.166 : mode OTel natif et routage par data_stream.* par défaut -> metrics-collectortelemetry.otel-default
    #   (les anciennes options mapping.mode et metrics_dynamic_index n'existent plus)

  kafka:
    brokers: ["kafka-lab.orb.local:9092"]   # lab : PLAINTEXT ; production : SASL_SSL (SCRAM), 1 compte producteur
    logs:
      topic: windows-eventlog
      encoding: raw                         # n'envoie que le body (map -> JSON), 1 message par événement
      # Essais du 2026-12-07 (abandonnés) :
      #   - otlp_json sans transform/passthrough : 1 message = 1 enveloppe OTLP (un lot) -> 1 document Elasticsearch par lot ;
      #   - raw sans transform/passthrough : body seul -> 100 % des documents refusés (alias « message » du modèle .otel).
    producer:
      compression: zstd
      required_acks: -1                     # tous les réplicas
      max_message_bytes: 1000000
    # 2026-12-18 : file PERSISTANTE sur disque (file_storage/kafka) au lieu de l'envoi synchrone du 11/12.
    #   La gateway répond à l'agent dès que le lot est écrit dans la file sur disque (et non plus après Kafka) :
    #   - gateway tuée ou relancée : la file est reprise à la relance, rien de perdu ;
    #   - Kafka en panne : les agents ne sont plus bloqués, la file absorbe (jusqu'à queue_size) ;
    #   - file pleine : refus (block_on_overflow: false) -> erreur à l'agent qui garde ses lots et réessaie.
    #   Perte possible seulement si le disque de la gateway est perdu avant l'envoi (production : disque fiable).
    sending_queue:
      enabled: true
      storage: file_storage/kafka
      sizer: bytes
      queue_size: 2147483648               # 2 Gio par gateway
      num_consumers: 4
      block_on_overflow: false
    retry_on_failure:
      enabled: true
      max_elapsed_time: 0                   # la file est sur disque : nouveaux essais sans limite (Kafka en panne)

  # 2026-12-18 : exportateur debug RETIRÉ (tests terminés). Pour inspecter de nouveau les événements envoyés à Kafka
  #   (journalctl -u otelcol-gateway-<i>), le remettre ici et dans le pipeline logs :
  #   debug: { verbosity: detailed, sampling_initial: 10, sampling_thereafter: 200 }

service:
  extensions: [bearertokenauth/agents, health_check, file_storage/kafka]
  pipelines:
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource/collector, transform/raw]
      exporters: [kafka]
    # 2026-12-13 : comptage du flux par poste et par journal, et état de Kafka -> Elasticsearch (otelflow)
    logs/count:
      receivers: [otlp]
      exporters: [count/flow]
    metrics/flow:
      receivers: [count/flow, kafkametrics]
      processors: [memory_limiter, transform/flow]
      exporters: [elasticsearch/telemetry]
    # 2026-12-13 : télémétrie interne (de cette gateway et des agents) -> Elasticsearch
    metrics/telemetry:
      receivers: [otlp, otlp/telemetry]
      processors: [memory_limiter]
      exporters: [elasticsearch/telemetry]
  telemetry:
    # ressource des métriques internes : dataset attendu par l'intégration Kibana ; nom de la gateway
    resource:
      attributes:
        - { name: data_stream.dataset, value: collectortelemetry }
        - { name: service.instance.id, value: "${env:GW_NAME}" }
        - { name: host.name, value: "${env:GW_NAME}" }
    logs:
      level: info
    metrics:
      level: normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: ${env:GW_METRICS_PORT}
        # 2026-12-13 : envoi OTLP (format attendu par les tableaux de bord : noms sans suffixe Prometheus)
        - periodic:
            interval: 30000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: http://127.0.0.1:${env:GW_TELEMETRY_PORT}
```

### 7.3 Déploiement des gateways et de HAProxy — `otel-gateway/run-gateway.sh`

```bash
#!/bin/bash
# Gateways OTel Contrib derrière HAProxy (architecture retenue : agent → HAProxy → gateways → Kafka ← Logstash),
# sur la machine OrbStack otel-gateway (192.168.139.138).
# Configuration : otel-gateway/gateway.yaml (UN fichier pour toutes les gateways) et otel-gateway/haproxy.cfg.
#
#   ./otel-gateway/run-gateway.sh          # 2 gateways + HAProxy
#   ./otel-gateway/run-gateway.sh 3        # N gateways (1 à 9) + HAProxy
#   ./otel-gateway/run-gateway.sh stop     # arrête HAProxy et toutes les gateways
#   GW_MEM_LIMIT_MIB=200 GW_MEM_SPIKE_MIB=50 ./otel-gateway/run-gateway.sh 3   # memory_limiter (défaut 768 / 192 Mio)
#
# Gateway <i> : unité otelcol-gateway-<i>, /etc/otelcol-gw/gateway-<i>.env (mode 600),
#   OTLP HTTP 127.0.0.1:1431<i>, santé 127.0.0.1:1313<i>, métriques :888<i>,
#   télémétrie interne 127.0.0.1:1432<i> (-> Elasticsearch, clé OTEL_GW_ES_APIKEY de .env, depuis le 2026-12-13).
# HAProxy : :4318 (TLS, adresse des agents, inchangée), statistiques et métriques 127.0.0.1:8404 (/stats, /metrics).
#
# Prérequis (une fois) :
#   - /opt/otelcol-gw/bin/otelcol-contrib (0.166.0, linux arm64) ; paquet haproxy (dnf install haproxy) ;
#   - /etc/otelcol-gw/certs/otel-gateway.{crt,key} : certificat serveur signé par la CA du lab ;
#     /etc/otelcol-contrib/certs/ca.crt : CA du lab (HAProxy vérifie les gateways) ;
#   - OTEL_GW_TOKEN dans .env : jeton bearer des agents (créé une fois, jamais affiché).
# Unités des gateways TRANSITOIRES (systemd-run) et service haproxy non activé : rien ne redémarre avec la machine (lab).
set -euo pipefail
LAB_DIR="$(cd "$(dirname "$0")/.." && pwd)"
ORB="$(command -v orb || echo "$HOME/.orbstack/bin/orb")"
M=otel-gateway
MAX=9
r() { "$ORB" -m "$M" -u root "$@"; }

stop_gateways() {   # toutes les gateways, y compris celles des anciens montages (gateway unique, test A/B)
  r sh -c "systemctl stop otelcol-gateway otelcol-gw-a otelcol-gw-b $(printf 'otelcol-gateway-%s ' $(seq 1 $MAX)) 2>/dev/null; \
           systemctl reset-failed $(printf 'otelcol-gateway-%s ' $(seq 1 $MAX)) 2>/dev/null; true"
}

if [ "${1:-}" = stop ]; then
  r systemctl stop haproxy 2>/dev/null || true
  stop_gateways
  echo "HAProxy et gateways arrêtés"; exit 0
fi
N="${1:-2}"
[[ "$N" =~ ^[1-9]$ ]] || { echo "usage : $0 [1-9] | stop" >&2; exit 1; }

TOKEN=$(grep '^OTEL_GW_TOKEN=' "$LAB_DIR/.env" | cut -d= -f2-)
[ -n "$TOKEN" ] || { echo "OTEL_GW_TOKEN absent de .env" >&2; exit 1; }
# clé API Elasticsearch de la télémétrie interne (2026-12-13), jamais affichée
ESKEY=$(grep '^OTEL_GW_ES_APIKEY=' "$LAB_DIR/.env" | cut -d= -f2-)
[ -n "$ESKEY" ] || { echo "OTEL_GW_ES_APIKEY absent de .env" >&2; exit 1; }
r systemctl is-active -q otelcol-contrib && { echo "La gateway soc-lab (otelcol-contrib) tourne : arrêtez-la." >&2; exit 1; }

echo "==> Configuration des gateways"
r sh -c "cat > /etc/otelcol-gw/gateway.yaml" < "$LAB_DIR/otel-gateway/gateway.yaml"
for i in $(seq 1 "$N"); do
  # Environnement (mode 600) : le jeton passe par l'entrée standard, jamais en argument
  # TZ=UTC (2026-12-18) : FormatTime d'OTTL formate dans le fuseau local ; en UTC, les heures « …Z » sont justes
  printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway-%s\nGW_HTTP_PORT=1431%s\nGW_HEALTH_PORT=1313%s\nGW_METRICS_PORT=888%s\nGW_MEM_LIMIT_MIB=%s\nGW_MEM_SPIKE_MIB=%s\nGW_TELEMETRY_PORT=1432%s\nGW_ES_APIKEY=%s\nGOMAXPROCS=2\nTZ=UTC\n' \
    "$TOKEN" "$i" "$i" "$i" "$i" "${GW_MEM_LIMIT_MIB:-768}" "${GW_MEM_SPIKE_MIB:-192}" "$i" "$ESKEY" | r sh -c "umask 077; cat > /etc/otelcol-gw/gateway-$i.env"
done

echo "==> Validation"
r sh -c "set -a; . /etc/otelcol-gw/gateway-1.env; /opt/otelcol-gw/bin/otelcol-contrib validate --config /etc/otelcol-gw/gateway.yaml" \
  && echo "    gateway.yaml : valide"

echo "==> Configuration de HAProxy"
# 2026-12-18 : HAProxy en passthrough TLS (mode tcp) : il ne présente plus de certificat, le TLS est terminé par les
#   gateways. /etc/haproxy/certs/otel-gateway.pem n'est plus écrit (ni utilisé).
servers=""
for i in $(seq 1 "$N"); do servers+="    server gw$i 127.0.0.1:1431$i check port 1313$i no-check-ssl\n"; done
# awk -v traduit les « \n » de $servers en retours à la ligne
awk -v s="$servers" '/@@SERVERS@@/ { printf "%s", s; next } { print }' "$LAB_DIR/otel-gateway/haproxy.cfg" |
  r sh -c 'cat > /etc/haproxy/haproxy.cfg'
r haproxy -c -q -f /etc/haproxy/haproxy.cfg || { echo "haproxy.cfg invalide (haproxy -c -f /etc/haproxy/haproxy.cfg)" >&2; exit 1; }
echo "    haproxy.cfg : valide ($N serveurs)"

echo "==> Démarrage"
stop_gateways
for i in $(seq 1 "$N"); do
  r systemd-run --unit="otelcol-gateway-$i" --property=EnvironmentFile="/etc/otelcol-gw/gateway-$i.env" --property=MemoryMax=1G \
    /opt/otelcol-gw/bin/otelcol-contrib --config /etc/otelcol-gw/gateway.yaml >/dev/null
done
r systemctl restart haproxy
sleep 6
for i in $(seq 1 "$N"); do printf '    otelcol-gateway-%s : %s\n' "$i" "$(r systemctl is-active "otelcol-gateway-$i")"; done
printf '    haproxy : %s\n' "$(r systemctl is-active haproxy)"
r curl -s 'http://127.0.0.1:8404/stats;csv' | awk -F, '$1=="otel_gateways" && $2!="BACKEND" {print "    HAProxy -> " $2 " : " $18}'
r ss -ltn | awk '$4 ~ /:(4318|1431[0-9]|8404)$/ {print "    écoute " $4}'
```

### 7.4 Logstash — `logstash/pipelines/pool1-gw_kafka_in.conf`

Réglages par défaut (`pipeline.workers` 2, `queue.type` memory). Le bloc `if ![data_stream]` traite les messages bruts (voir 3.4) ; sans effet sur les messages complets, qui portent déjà `data_stream`. Sortie vers `pool1-elasticsearch_out` et `pool1-splunk_out` depuis le 11/12.

```ruby
# Pipeline _IN du pool1 — architecture retenue : agent OTel Contrib → gateway OTel → Kafka ← Logstash → Elasticsearch.
# Topic windows-eventlog (conteneur kafka-lab, consultable dans Redpanda Console http://localhost:8080) :
# 1 message = 1 événement JSON préparé par la gateway (otel-gateway/gateway.yaml, transform/raw), champs à plat :
# @timestamp, snr (calculé par l'agent), host.name, channel, event.code, record.id, message, event_data, event_uid…
# Logstash : lecture (codec json, qui lit aussi @timestamp), DESTINATION (data_stream, depuis le 2026-12-18),
# deux champs de traçabilité, envoi -> logs-windowseventlogreceiver_gw_kafka-default et Splunk.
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
  # 2026-12-18 : la DESTINATION Elasticsearch (data_stream) est décidée ICI, plus par l'agent (processeur
  #   attributes/elasticsearch retiré) ni par la gateway. Le message Kafka ne porte que les données de l'événement.
  #   Posée seulement si le message n'en a pas (messages plus anciens encore dans Kafka : ils gardent la leur).
  if ![data_stream] {
    if ![collector.name] and ![labels][otel_gateway] {   # collector.name : resource/collector de la gateway (18/12)
      # Message BRUT (gateway en encodage raw sans transformation) : l'événement Windows décodé seul, sans @timestamp.
      #   Daté avec system_time (TimeCreated) au lieu de l'heure de lecture.
      date {
        id     => "gw_kafka_raw_date"
        match  => ["system_time", "ISO8601"]
        target => "@timestamp"
      }
      mutate {
        id        => "gw_kafka_ds_raw"
        add_field => {
          "[data_stream][type]"      => "logs"
          "[data_stream][dataset]"   => "windows.gw_kafka_raw"
          "[data_stream][namespace]" => "default"
          "[event][dataset]"         => "windows.gw_kafka_raw"
        }
      }
    } else if [loadtest.run] {
      # tests de charge (otel-gateway/loadtest.py) : à part des vrais journaux
      mutate {
        id        => "gw_kafka_ds_loadtest"
        add_field => {
          "[data_stream][type]"      => "logs"
          "[data_stream][dataset]"   => "loadtest_gw_kafka"
          "[data_stream][namespace]" => "default"
          "[event][dataset]"         => "loadtest_gw_kafka"
        }
      }
    } else {
      # journaux Windows (agent OTel -> gateway -> Kafka) -> logs-windowseventlogreceiver_gw_kafka-default
      mutate {
        id        => "gw_kafka_ds_windows"
        add_field => {
          "[data_stream][type]"      => "logs"
          "[data_stream][dataset]"   => "windowseventlogreceiver_gw_kafka"
          "[data_stream][namespace]" => "default"
          "[event][dataset]"         => "windowseventlogreceiver_gw_kafka"
        }
      }
    }
  }
  mutate {
    remove_field => ["@version", "[event][original]"]
  }
  mutate {
    replace => {
      "[logstash][pool]" => "${LS_POOL}"
      "[logstash][region]" => "${LS_REGION:lab}"   # 2026-12-18 : région du nœud (variable LS_REGION, « lab » par défaut)
      # 2026-12-18 : traçabilité du pipeline d'ENTRÉE (pipeline.in, logstash.node.in ; HOSTNAME du processus Logstash)
      "[pipeline][in]"     => "pool1-gw_kafka_in"
      "[logstash][node][in]" => "${HOSTNAME:inconnu}"
    }
  }
  # 2026-12-18 : heure de lecture dans Kafka (logstash.time.in ; délai par étape : event.created -> collector.received
  #   -> logstash.time.in -> logstash.time.out) et version de Logstash : en Ruby (mutate ne sait pas lire l'heure
  #   courante ni la version). pipeline.in et logstash.node.in : mutate ci-dessus. Les pipelines de sortie ajoutent
  #   pipeline.out, logstash.node.out, logstash.time.out.
  ruby {
    id   => "gw_kafka_trace"
    code => "event.set(%q([logstash][time][in]), Time.now.utc.strftime(%q(%Y-%m-%dT%H:%M:%S.%LZ))); event.set(%q([logstash][version]), LOGSTASH_VERSION)"
  }
}

output {
  pipeline {
    send_to => ["pool1-elasticsearch_out", "pool1-splunk_out"]   # Splunk : ligne Snare par HEC (2026-12-11)
  }
}
```

### 7.5 Sortie Elasticsearch commune — `logstash/pipelines/per-pool/elasticsearch_out.conf`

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

# 2026-12-18 : traçabilité du pipeline de SORTIE : pipeline.out, logstash.node.out (mutate), logstash.time.out (heure
#   d'envoi, Ruby). Seulement pour les événements dont le pipeline d'entrée a posé logstash.node.in (pool1-gw_kafka_in).
filter {
  if [logstash][node][in] {
    mutate {
      id      => "es_out_trace"
      replace => {
        "[pipeline][out]"       => "@POOL@-elasticsearch_out"
        "[logstash][node][out]" => "${HOSTNAME:inconnu}"
      }
    }
    ruby {
      id   => "es_out_time"
      code => "event.set(%q([logstash][time][out]), Time.now.utc.strftime(%q(%Y-%m-%dT%H:%M:%S.%LZ)))"
    }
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

Réglages (`elasticsearch_out.settings.json`, file persistée) :

```json
{
  "pipeline.workers": 2,
  "queue.type": "persisted",
  "queue.max_bytes": "256mb"
}
```

### 7.6 Installation de l'agent — `windows/contrib-gw-setup-admin.ps1`

```powershell
# Test des architectures A / B : agent OTel Collector Contrib sur win11-elk, sous SYSTEM (lecture de Security).
# À lancer UNE FOIS dans la VM, dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-setup-admin.ps1
#
# Prérequis (déposés depuis le Mac par windows/winrun.sh) :
#   C:\elk\configotel-win-modif.yml    configuration de l'agent (windows/configotel-win-modif.yml)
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
foreach ($f in 'C:\elk\configotel-win-modif.yml', 'C:\elk\gw.token', 'C:\elk\proc-sampler.ps1', $exe, "$dir\ca.crt") {
  if (-not (Test-Path $f)) { throw "Fichier absent : $f" } }

"==> 1. Configuration et jeton"
& $exe validate --config 'C:\elk\configotel-win-modif.yml'
if ($LASTEXITCODE -ne 0) { throw "Configuration invalide : rien n'a été modifié." }
Copy-Item 'C:\elk\configotel-win-modif.yml' "$dir\agent-gw.yaml" -Force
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

### 7.7 Changement de configuration de l'agent — `windows/contrib-gw-apply-admin.ps1`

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

### 7.8 Exécution dans la VM — `windows/winrun.sh`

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

### 7.9 Test de charge — `otel-gateway/replay.py`

Rejoue des lots OTLP capturés (`/opt/otelcol-gw/capture/replay-source.jsonl`, 22 884 événements, sans ligne `snr`) ou des événements synthétiques (`--synthetic-kb`, `--synthetic-count`) vers HAProxy, en TLS avec le jeton. Comme l'agent, il réessaie une requête en échec (`--retry-for`, défaut 900 s) ; `--rate` / `--duration` pour un débit constant. Chaque événement est marqué `loadtest.run` / `loadtest.seq`.

```python
#!/usr/bin/env python3
"""Test de charge : envoie des lots OTLP/HTTP JSON (comme l'agent Windows) vers HAProxy :4318, en TLS avec le jeton des
agents. À lancer SUR la machine otel-gateway (root), normalement par otel-gateway/loadtest.py :

  python3 replay.py --run lt-1 --repeat 2 --concurrency 4              # vrais lots win11 rejoués 2 fois
  python3 replay.py --run lt-2 --rate 100 --duration 3600              # endurance : 100 évts/s pendant 1 h
  python3 replay.py --run lt-3 --synthetic-kb 256 --synthetic-count 200 --batch-events 50   # gros événements

Source : vrais lots ExportLogsServiceRequest JSON capturés (une requête par ligne), ou événements synthétiques
(4104 PowerShell dont ScriptBlockText fait --synthetic-kb Kio).
Avec --run, chaque événement est marqué pour être compté de bout en bout (Kafka, Elasticsearch) :
  attributes loadtest.run = <run>, loadtest.seq = <numéro unique dans la passe> ;
  data_stream.dataset = loadtest.otel -> data stream logs-loadtest_gw_kafka-default (à part des vrais journaux ; .otel retiré par la gateway depuis le 16/12).
Un lot refusé (HTTP != 200, connexion coupée) est renvoyé, avec attente croissante, pendant --retry-for secondes au
plus (comme retry_on_failure de l'agent). Affiche (JSON) : événements acceptés et abandonnés, durée, débit, nouveaux
essais par cause, et temps de réponse.
"""
import argparse
import http.client
import json
import ssl
import threading
import time

ap = argparse.ArgumentParser()
ap.add_argument("--host", default="otel-gateway.orb.local")
ap.add_argument("--port", type=int, default=4318)
ap.add_argument("--file", default="/opt/otelcol-gw/capture/replay-source.jsonl")
ap.add_argument("--repeat", type=int, default=1)
ap.add_argument("--concurrency", type=int, default=4)
ap.add_argument("--rate", type=float, default=0, help="événements par seconde au plus (0 = sans limite)")
ap.add_argument("--duration", type=float, default=0, help="durée (s) : répète la source jusqu'à la fin (remplace --repeat)")
ap.add_argument("--synthetic-kb", type=int, default=0, help="événements synthétiques de N Kio (au lieu des vrais lots)")
ap.add_argument("--synthetic-count", type=int, default=1000)
ap.add_argument("--batch-events", type=int, default=100, help="événements par lot (synthétique)")
ap.add_argument("--retry-for", type=float, default=900, help="durée maximale des nouveaux essais d'un lot (s)")
ap.add_argument("--run", default=None, help="identifiant de la passe (marquage des événements)")
ap.add_argument("--env", default="/etc/otelcol-gw/gateway-1.env", help="fichier contenant GW_TOKEN=")
ap.add_argument("--ca", default="/etc/otelcol-contrib/certs/ca.crt")
a = ap.parse_args()

token = next(l.split("=", 1)[1].strip() for l in open(a.env) if l.startswith("GW_TOKEN="))


def attr(k, v):
    return {"key": k, "value": {"stringValue": v}}


if a.synthetic_kb:
    pad = ("# elk-otel-loadtest " + "x" * 100 + "\n") * (a.synthetic_kb * 1024 // 120 + 1)
    pad = pad[: a.synthetic_kb * 1024]

    def synth(n):
        body = {"kvlistValue": {"values": [
            {"key": "channel", "value": {"stringValue": "Microsoft-Windows-PowerShell/Operational"}},
            {"key": "computer", "value": {"stringValue": "LOADTEST"}},
            {"key": "event_id", "value": {"kvlistValue": {"values": [{"key": "id", "value": {"intValue": "4104"}}]}}},
            {"key": "event_data", "value": {"kvlistValue": {"values": [
                {"key": "ScriptBlockText", "value": {"stringValue": pad}}]}}}]}}
        return {"resourceLogs": [{"resource": {"attributes": [attr("host.name", "LOADTEST")]}, "scopeLogs": [
            {"logRecords": [{"timeUnixNano": str(time.time_ns()), "body": body, "attributes": []} for _ in range(n)]}]}]}

    src, left = [], a.synthetic_count
    while left > 0:
        src.append(synth(min(a.batch_events, left)))
        left -= a.batch_events
else:
    src = [json.loads(l) for l in open(a.file, "rb").read().splitlines()]
counts = [sum(len(s["logRecords"]) for r in b["resourceLogs"] for s in r["scopeLogs"]) for b in src]


def payload(i, seq0):
    """Lot i de la source, marqué ; seq0 = numéro du premier événement du lot dans la passe."""
    if not a.run:
        return json.dumps(src[i]).encode()
    seq = seq0
    out = {"resourceLogs": []}
    for r in src[i]["resourceLogs"]:
        sl = []
        for s in r["scopeLogs"]:
            recs = []
            for lr in s["logRecords"]:
                lr = dict(lr)
                keep = [x for x in lr.get("attributes", []) if not x["key"].startswith(("data_stream.", "loadtest."))]
                lr["attributes"] = keep + [attr("data_stream.type", "logs"), attr("data_stream.dataset", "loadtest.otel"),
                                           attr("data_stream.namespace", "default"), attr("loadtest.run", a.run),
                                           attr("loadtest.seq", str(seq))]
                seq += 1
                recs.append(lr)
            sl.append({**s, "logRecords": recs})
        out["resourceLogs"].append({**r, "scopeLogs": sl})
    return json.dumps(out).encode()


# ------------------------------------------------------------------ distribution du travail (+ cadence)
lock = threading.Lock()
state = {"rep": 0, "i": 0, "seq": 0, "next_slot": time.time()}
t0 = time.time()


def next_work():
    with lock:
        if a.duration:
            if time.time() - t0 >= a.duration:
                return None
        elif state["rep"] >= a.repeat:
            return None
        i, seq0 = state["i"], state["seq"]
        state["seq"] += counts[i]
        state["i"] += 1
        if state["i"] == len(src):
            state["i"], state["rep"] = 0, state["rep"] + 1
        slot = 0
        if a.rate:
            slot = state["next_slot"]
            state["next_slot"] = max(slot, time.time()) + counts[i] / a.rate
    if slot:
        time.sleep(max(0, slot - time.time()))
    return i, seq0


ctx = ssl.create_default_context(cafile=a.ca)
stats = {"accepted": 0, "abandoned": 0, "errors": {}, "lat": []}


def conn():
    return http.client.HTTPSConnection(a.host, a.port, context=ctx, timeout=180)


def worker():
    c = conn()
    while True:
        w = next_work()
        if w is None:
            return
        i, seq0 = w
        body = payload(i, seq0)
        first, attempt = time.time(), 0
        while True:
            t = time.time()
            try:
                c.request("POST", "/v1/logs", body=body, headers={
                    "Content-Type": "application/json", "Authorization": "Bearer " + token})
                r = c.getresponse()
                r.read()
                code = r.status
            except Exception as e:                         # connexion coupée ou refusée : on rouvre et on réessaie
                c = conn()
                code = type(e).__name__
            if code == 200:
                with lock:
                    stats["accepted"] += counts[i]
                    stats["lat"].append(time.time() - t)
                break
            with lock:
                stats["errors"][str(code)] = stats["errors"].get(str(code), 0) + 1
            if time.time() - first > a.retry_for or code in (400, 401, 413):    # erreurs définitives
                with lock:
                    stats["abandoned"] += counts[i]
                    stats["errors"]["abandon_" + str(code)] = stats["errors"].get("abandon_" + str(code), 0) + 1
                break
            time.sleep(min(2 ** attempt, 10))
            attempt += 1


th = [threading.Thread(target=worker) for _ in range(a.concurrency)]
for t in th:
    t.start()
for t in th:
    t.join()
dt = time.time() - t0
lat = sorted(stats["lat"]) or [0]
print(json.dumps({"run": a.run, "target": f"{a.host}:{a.port}", "records_total": state["seq"],
                  "records_accepted": stats["accepted"], "records_abandoned": stats["abandoned"],
                  "seconds": round(dt, 1), "records_per_sec": round(stats["accepted"] / dt),
                  "requests": len(stats["lat"]), "latency_p50_s": round(lat[len(lat) // 2], 3),
                  "latency_p99_s": round(lat[int(len(lat) * 0.99)], 3), "latency_max_s": round(lat[-1], 3),
                  "retries": stats["errors"]}))
```

### 7.10 Génération de cette doc — `docs/render-otel-gateway-doc.py`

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

### 7.11 Vues de données Kibana

| Vue | Motif | Contenu |
|---|---|---|
| Windows – agent OTel via gateway A (Kafka) | `logs-windowseventlogreceiver_gw_kafka.otel-*` | chemin en place (messages complets) |
| Windows – gateway A (Kafka) brut, sans transform/passthrough | `logs-windows.gw_kafka_raw-*` | messages bruts (voir 3.4) : événement Windows au premier niveau |

Dans `alerting/data-views.json` (recréées par `./alerting/deploy.sh`). Champs : `body.structured.*` (événement), `attributes.*` (dont `snr`), `resource.attributes.*` (poste, agent). Documents refusés : `logs-windowseventlogreceiver_gw_kafka.otel-default::failures` (ES|QL `FROM …::failures`).

### 7.12 HAProxy — `otel-gateway/haproxy.cfg`

Modèle : `run-gateway.sh` remplace la ligne du marqueur par une ligne `server gw<i> 127.0.0.1:1431<i> check port 1313<i> no-check-ssl` par gateway. Depuis le 18/12, **passthrough TLS** (mode tcp). Points clés :
- HAProxy ne déchiffre rien : la connexion TLS de l'agent va telle quelle à une gateway, qui termine le TLS et vérifie le jeton ;
- répartition **par connexion** (`balance leastconn`) : un agent reste sur la même gateway tant que sa connexion (keep-alive) vit ; après une relance de gateway, les connexions déjà reportées ailleurs y restent (8.13 : la gateway relancée n'a rien reçu pendant le test) ;
- santé : `GET /` en clair sur l'extension `health_check` de chaque gateway, toutes les 2 s, retrait après 2 échecs ; `on-marked-down shutdown-sessions` coupe les connexions d'une gateway déclarée en panne (les agents se reconnectent ailleurs) ;
- plus de nouvel essai HTTP par HAProxy (503, réponse vide) : c'est l'agent qui réessaie ; `retries 3` + `option redispatch` pour une connexion refusée ;
- `timeout client/server 120s` : gros lots ;
- `maxconn 100000` (global et frontend, 18/12) : en passthrough, chaque agent garde sa connexion ; 65 000 agents ≈ 65 000 connexions. Avec 4 096 (avant), les agents au-delà étaient refusés. HAProxy fixe lui-même ses descripteurs (200 059) ;
- avant le 18/12 : mode http (TLS terminé et rechiffré, répartition par requête, `retry-on … 503`).

```haproxy
# HAProxy 3.0 — répartiteur entre les agents OTel et les gateways (collecteurs) OTel Contrib.
#   agent (OTLP HTTP, TLS + jeton) -> HAProxy :4318 (TCP, passthrough) -> gateway-1..N (127.0.0.1:1431<i>, TLS) -> Kafka
# Machine OrbStack otel-gateway (192.168.139.138). Déployé par otel-gateway/run-gateway.sh, qui remplace la ligne
# marqueur de la section backend par une ligne « server » par gateway lancée.
#
# 2026-12-18 : PASSTHROUGH TLS (mode tcp). HAProxy ne déchiffre plus rien : la connexion TLS de l'agent est transmise
#   telle quelle à une gateway, qui termine le TLS (certificat otel-gateway.orb.local, même nom et même IP pour l'agent)
#   et vérifie le jeton. Aucune donnée en clair sur HAProxy, plus de certificat ni de clé à y déposer.
#   Conséquences par rapport au mode http (avant le 18/12) :
#   - répartition PAR CONNEXION (et non plus par requête) : un agent reste sur la même gateway tant que sa connexion
#     vit (keep-alive) ; sur un parc de milliers d'agents, la charge reste répartie ;
#   - plus de nouvel essai HTTP par HAProxy (503, réponse vide) : c'est l'agent qui réessaie (retry_on_failure) ;
#     HAProxy redistribue seulement si la connexion à une gateway échoue (option redispatch) ;
#   - santé inchangée : extension health_check de chaque gateway (HTTP en clair, 1313<i>), une gateway arrêtée ou
#     saturée sort du lot ; ses connexions en cours sont coupées (on-marked-down) et les agents se reconnectent ailleurs.
global
    log stdout format short local0 info
    # 2026-12-18 : en passthrough, chaque agent garde sa connexion ouverte : 65 000 agents = ~65 000 connexions
    #   (+ reconnexions). 4096 refusait les agents au-delà. HAProxy calcule lui-même le nombre de descripteurs
    #   (~2 par connexion) ; LimitNOFILE du service : 1 048 576.
    maxconn 100000

defaults
    mode tcp
    log global
    option tcplog
    option dontlognull
    timeout connect 5s
    timeout client 120s
    timeout server 120s                      # gros lots (jusqu'à 64 Mio) et contre-pression Kafka
    retries 3
    option redispatch                        # connexion refusée : nouvel essai sur une AUTRE gateway

frontend otlp_tls
    bind :4318                               # pas de « ssl » : le TLS est transmis tel quel à la gateway
    maxconn 100000
    default_backend otel_gateways

backend otel_gateways
    balance leastconn                        # connexions longues (keep-alive) : la gateway la moins chargée
    option httpchk GET /
    http-check expect status 200
    default-server check inter 2s fall 2 rise 2 on-marked-down shutdown-sessions
    @@SERVERS@@ (remplacé au déploiement)

# Statistiques et métriques de HAProxy (lab : sans authentification, écoute locale)
frontend stats
    mode http
    bind 127.0.0.1:8404
    http-request use-service prometheus-exporter if { path /metrics }
    stats enable
    stats uri /stats
    stats refresh 5s
```

### 7.13 Sortie Splunk — `logstash/pipelines/per-pool/splunk_out.conf`

Ne transmet que les événements qui ont une ligne `snr` (les autres sont comptés par le filtre `splunk_drop_no_snr`). Construit l'événement HEC en JSON (3.6) et l'envoie à `/services/collector/event`. Nouvel essai sur 429, 5xx et erreur réseau ; **un 400 n'est pas réessayé** (événement perdu pour Splunk, visible dans le journal de Logstash).

```ruby
# MODÈLE par pool : déployé en "<pool>-splunk_out" pour chaque pool de LS_POOLS (@POOL@ remplacé par le nom du pool).
#
# Pipeline _OUT vers Splunk (destination finale réelle ; le SOC attend le format Snare), par le HTTP Event Collector
# (HEC, /services/collector/event). Alimenté par pool1-gw_kafka_in (pipeline-to-pipeline), en plus de
# <pool>-elasticsearch_out.
#
# Un événement Splunk par événement Windows :
#   event      = ligne Snare calculée par l'agent (snr, 15 champs séparés par des tabulations) ;
#   time       = heure de l'événement Windows (@timestamp = system_time), en secondes epoch ;
#   host       = poste (host.name) ; source = WinEventLog:<journal> ;
#   (2026-12-16 : message à plat, champs à la racine ; l'ancien format attributes / resource.attributes est encore lu)
#   sourcetype = snare ; index = windows_snare ;
#   fields     = champs indexés : event.fingerprint (event_uid avant le 18/12 ; empreinte SHA-256 de poste|journal|record_id|heure : identifiant stable
#                d'un événement Windows, pour repérer et écarter les doublons), event_code, record_id, channel,
#                otel_gateway (gateway : collector.name, labels.otel_gateway avant le 18/12).
# Événements sans ligne snr (messages bruts, tests de charge synthétiques) : non envoyés à Splunk ; leur nombre est
#   celui du filtre « splunk_drop_no_snr » dans les statistiques du pipeline (API :9600, _node/stats/pipelines).
#
# Fiabilité :
#   - file persistée (splunk_out.settings.json) : un Splunk indisponible ne bloque pas Elasticsearch tant que la file
#     n'est pas pleine, et un arrêt de Logstash ne perd pas ce qui y est ;
#   - nouvel essai sur 429 / 5xx / erreur réseau (retry_failed) ; un 400 (format refusé) n'est pas réessayé ;
#   - accusé de réception HEC (useACK) NON géré par la sortie http : HEC répond 200 quand il a reçu l'événement, pas
#     quand il est indexé. Un arrêt brutal de Splunk juste après peut perdre des événements. Pour « aucune perte »
#     de bout en bout : Splunk Connect for Kafka ou collecteur OTel (exportateur splunk_hec) avec accusé.
# TLS : lab = certificat auto-signé de Splunk, vérification désactivée. Production : certificat de la PKI
#   d'entreprise sur HEC, ssl_verification_mode => "full" et ssl_certificate_authorities.
input {
  pipeline {
    address => "@POOL@-splunk_out"
  }
}
filter {
  # 2026-12-16 : deux formats de message acceptés.
  #   - à plat (gateway depuis le 16/12) : champs à la racine, noms avec un point : [snr], [host.name], [log.channel]…
  #   - ancien (attributes / resource.attributes) : messages encore dans Kafka au moment du changement, republication.
  if ![snr] and ![attributes][snr] {
    drop { id => "splunk_drop_no_snr" }
  }
  # 2026-12-18 : traçabilité du pipeline de SORTIE : pipeline.out, logstash.node.out (mutate), logstash.time.out (Ruby)
  mutate {
    id      => "splunk_out_trace"
    replace => {
      "[pipeline][out]"       => "@POOL@-splunk_out"
      "[logstash][node][out]" => "${HOSTNAME:inconnu}"
    }
  }
  ruby {
    id   => "splunk_out_time"
    code => "event.set(%q([logstash][time][out]), Time.now.utc.strftime(%q(%Y-%m-%dT%H:%M:%S.%LZ)))"
  }
  # Événement HEC construit en JSON (la sortie http l'envoie tel quel) : seuls les champs voulus, échappement correct
  ruby {
    id   => "splunk_hec_event"
    code => '
      require "json"
      require "openssl"
      g    = lambda { |*refs| refs.each { |r| v = event.get(r); return v unless v.nil? }; nil }
      host = g.call("[host.name]", "[resource][attributes][host.name]", "[attributes][host.name]")
      ch   = g.call("[event.channel]", "[log.channel]", "[channel]", "[attributes][log.channel]")   # event.channel depuis le 18/12   # [channel] : transform/raw (18/12)
      rid  = g.call("[event.record_id]", "[record.id]", "[attributes][event.record_id]")
      # event_uid : MÊME calcul qu à l origine (filtre fingerprint, concatenate_sources, SHA-256) avec les noms de
      #   champs de l ancien format comme libellés : un événement garde le même event_uid avant et après le passage
      #   à plat (repérage des doublons dans Splunk). Même formule que windows/agent-test/analyse.py.
      src  = { "[resource][attributes][host.name]" => host, "[attributes][log.channel]" => ch,
               "[attributes][event.record_id]" => rid,
               "[body][structured][system_time]" => g.call("[system_time]", "[body][structured][system_time]") }
      # 2026-12-16 : empreinte calculée par la gateway (champ event_uid, même formule) ; recalculée ici seulement
      #   pour les messages qui ne l ont pas (ancien format, republication)
      # 2026-12-18 : renommé event.fingerprint (ancien nom event_uid encore lu pour les messages déjà dans Kafka)
      uid  = event.get("[event.fingerprint]") || event.get("[event_uid]") ||
             OpenSSL::Digest::SHA256.hexdigest(src.keys.sort.map { |k| "|#{k}|#{src[k]}" }.join + "|")
      hec  = {
        # en chaîne : JRuby écrirait un grand nombre décimal en notation scientifique (1.797E9), que HEC refuse
        #   (« Error in handling indexed fields », code 15)
        "time"       => format("%.3f", event.get("@timestamp").to_f),
        "host"       => host,
        "source"     => "WinEventLog:#{ch}",
        "sourcetype" => "snare",
        "index"      => "windows_snare",
        "event"      => g.call("[snr]", "[attributes][snr]"),
        "fields"     => {
          "event.fingerprint" => uid,
          "event_code"   => g.call("[event.code]", "[attributes][event.code]"),
          "record_id"    => rid,
          "channel"      => ch,
          "otel_gateway" => g.call("[collector.name]", "[labels][otel_gateway]"),   # collector.name depuis le 18/12
          "agent.region" => event.get("[agent.region]"),                            # 2026-12-18 : collecte multi-régions
          "pipeline.in"       => event.get("[pipeline][in]"),                       # 2026-12-18 : pipelines et nœuds Logstash
          "logstash.node.in"  => event.get("[logstash][node][in]"),
          "pipeline.out"      => event.get("[pipeline][out]"),
          "logstash.node.out" => event.get("[logstash][node][out]")
        }.compact
      }.compact
      event.set("[@metadata][event_uid]", uid)
      event.set("[@metadata][hec]", hec.to_json)
    '
  }
}
output {
  http {
    id                    => "splunk_hec"
    url                   => "https://splunk-lab.orb.local:8088/services/collector/event"
    http_method           => "post"
    headers               => { "Authorization" => "Splunk ${SPLUNK_HEC_TOKEN}" }
    content_type          => "application/json"
    format                => "message"
    message               => "%{[@metadata][hec]}"
    ssl_verification_mode => "none"
    retry_failed          => true
    retryable_codes       => [429, 500, 502, 503, 504]
    pool_max              => 50
    pool_max_per_route    => 25
  }
}
```

Réglages (`splunk_out.settings.json`, file persistée : Splunk indisponible ne bloque pas Elasticsearch tant que la file n'est pas pleine) :

```json
{
  "pipeline.workers": 2,
  "queue.type": "persisted",
  "queue.max_bytes": "512mb"
}
```

### 7.14 Splunk — `splunk/run-splunk.sh`

```bash
#!/bin/bash
# Splunk Enterprise du lab (destination finale réelle : Splunk ; le SOC attend le format Snare).
# Conteneur Docker splunk-lab (image amd64, émulée par Rosetta sur le Mac ARM), comme kafka-lab.
#
#   ./splunk/run-splunk.sh           # crée ou démarre le conteneur, puis configure index et HEC
#   ./splunk/run-splunk.sh stop      # arrête le conteneur (données conservées dans le volume splunk-lab-var)
#
# Accès : Splunk Web http://localhost:8000 (admin / SPLUNK_PASSWORD de .env), HEC https://splunk-lab.orb.local:8088,
#   API de gestion https://localhost:8089.
# Secrets dans .env (créés une fois, jamais affichés) : SPLUNK_PASSWORD, SPLUNK_HEC_TOKEN, SPLUNK_GRAFANA_PASSWORD.
# Configuration posée par l'API (idempotent) :
#   - index windows_snare (événements Windows au format Snare) ;
#   - jeton HEC « logstash » : index par défaut windows_snare, index autorisés windows_snare, sourcetype snare,
#     accusé de réception (useACK) DÉSACTIVÉ : la sortie http de Logstash ne sait pas le gérer (voir la doc).
set -euo pipefail
LAB_DIR="$(cd "$(dirname "$0")/.." && pwd)"
NAME=splunk-lab
IMAGE=splunk/splunk:9.4.4
INDEX=windows_snare

if [ "${1:-}" = stop ]; then docker stop "$NAME" >/dev/null && echo "Splunk arrêté"; exit 0; fi

SPLUNK_PASSWORD=$(grep '^SPLUNK_PASSWORD=' "$LAB_DIR/.env" | cut -d= -f2-)
SPLUNK_HEC_TOKEN=$(grep '^SPLUNK_HEC_TOKEN=' "$LAB_DIR/.env" | cut -d= -f2-)
SPLUNK_GRAFANA_PASSWORD=$(grep '^SPLUNK_GRAFANA_PASSWORD=' "$LAB_DIR/.env" | cut -d= -f2-)   # compte grafana (lecture seule)
[ -n "$SPLUNK_PASSWORD" ] && [ -n "$SPLUNK_HEC_TOKEN" ] || { echo "SPLUNK_PASSWORD / SPLUNK_HEC_TOKEN absents de .env" >&2; exit 1; }
export SPLUNK_PASSWORD SPLUNK_HEC_TOKEN

echo "==> Conteneur $NAME ($IMAGE)"
if docker inspect "$NAME" >/dev/null 2>&1; then
  docker start "$NAME" >/dev/null
else
  # secrets passés par l'environnement du client docker (-e NOM sans valeur) : jamais sur la ligne de commande
  docker run -d --name "$NAME" --hostname "$NAME" --platform linux/amd64 --restart unless-stopped \
    --memory 3g -p 8000:8000 -p 8088:8088 -p 8089:8089 -v splunk-lab-var:/opt/splunk/var \
    -e SPLUNK_START_ARGS=--accept-license -e SPLUNK_PASSWORD \
    "$IMAGE" >/dev/null
fi

echo "==> Attente de Splunk (premier démarrage : plusieurs minutes sous émulation)"
for i in $(seq 1 120); do
  s=$(docker inspect -f '{{.State.Health.Status}}' "$NAME" 2>/dev/null || true)
  [ "$s" = healthy ] && break
  sleep 10
done
[ "$s" = healthy ] || { echo "Splunk n'est pas prêt (état : $s) : docker logs $NAME" >&2; exit 1; }
echo "    prêt"

api() {   # api <méthode> <chemin> [données…] : API de gestion, mot de passe lu par curl dans un fichier temporaire
  local m=$1 p=$2; shift 2
  curl -sk -K <(printf 'user = "admin:%s"\n' "$SPLUNK_PASSWORD") -X "$m" "https://localhost:8089$p" "$@"
}

echo "==> Index $INDEX"
if api GET "/services/data/indexes/$INDEX?output_mode=json" -o /dev/null -w '%{http_code}' | grep -q 200; then
  echo "    existe"
else
  api POST /services/data/indexes -d name="$INDEX" -d datatype=event -o /dev/null -w '    créé (%{http_code})\n'
fi

echo "==> Jeton HEC « logstash »"
H=/servicesNS/nobody/splunk_httpinput/data/inputs/http
api POST "$H/http" -d disabled=0 -d enableSSL=1 -o /dev/null -w '    HEC activé (%{http_code})\n'
if api GET "$H/logstash?output_mode=json" -o /dev/null -w '%{http_code}' | grep -q 200; then
  api POST "$H/logstash" -d index="$INDEX" -d indexes="$INDEX" -d sourcetype=snare -d useACK=0 -d disabled=0 \
    -o /dev/null -w '    mis à jour (%{http_code})\n'
else
  api POST "$H" -d name=logstash -d token="$SPLUNK_HEC_TOKEN" -d index="$INDEX" -d indexes="$INDEX" \
    -d sourcetype=snare -d useACK=0 -o /dev/null -w '    créé (%{http_code})\n'
fi

echo "==> Compte « grafana » (lecture seule de $INDEX, datasource Infinity de Grafana)"
api POST /services/authorization/roles/grafana_reader -d capabilities=search -d srchIndexesAllowed="$INDEX" \
  -d srchIndexesDefault="$INDEX" -o /dev/null -w '%{http_code}' | grep -q 200 ||
  api POST /services/authorization/roles -d name=grafana_reader -d capabilities=search -d srchIndexesAllowed="$INDEX" \
    -d srchIndexesDefault="$INDEX" -o /dev/null -w '    rôle grafana_reader créé (%{http_code})\n'
# mot de passe passé par l'entrée standard de curl (--data-urlencode password@-), jamais en argument
if api GET "/services/authentication/users/grafana?output_mode=json" -o /dev/null -w '%{http_code}' | grep -q 200; then
  printf '%s' "$SPLUNK_GRAFANA_PASSWORD" | api POST /services/authentication/users/grafana --data-urlencode password@- \
    -d roles=grafana_reader -o /dev/null -w '    utilisateur grafana mis à jour (%{http_code})\n'
else
  printf '%s' "$SPLUNK_GRAFANA_PASSWORD" | api POST /services/authentication/users -d name=grafana --data-urlencode password@- \
    -d roles=grafana_reader -o /dev/null -w '    utilisateur grafana créé (%{http_code})\n'
fi

echo "==> Contrôle HEC (événement de test)"
curl -sk -K <(printf 'header = "Authorization: Splunk %s"\n' "$SPLUNK_HEC_TOKEN") \
  "https://localhost:8088/services/collector/event" \
  -d '{"event":"elk-lab : test HEC","sourcetype":"snare","host":"run-splunk"}'; echo
```

### 7.15 Test de charge et de pannes — `otel-gateway/loadtest.py`

Lancé depuis le Mac. `replay.py` (7.9) joue l'agent sur la machine `otel-gateway` et envoie à HAProxy (:4318) ; chaque événement porte `loadtest.run` et `loadtest.seq` et va dans le data stream à part `logs-loadtest_gw_kafka.otel-default`. `loadtest.py` provoque une panne (`--fault gw|kafka|kafka-slow|haproxy|logstash|es`), puis compte les numéros présents, manquants et en double dans Kafka et dans Elasticsearch, avec la répartition HAProxy et la mémoire des gateways.

```python
#!/usr/bin/env python3
"""Test de charge de bout en bout : agent simulé (replay.py) -> HAProxy :4318 -> gateways -> Kafka -> Logstash -> ES.
Lancé depuis elk-lab/ sur le Mac. Chaque événement envoyé porte loadtest.run / loadtest.seq (voir replay.py) : on
vérifie qu'il arrive UNE fois dans Kafka et dans Elasticsearch (logs-loadtest_gw_kafka.otel-default).

  python3 otel-gateway/loadtest.py --repeat 2 --concurrency 6
  python3 otel-gateway/loadtest.py --repeat 3 --fault gw --target 2 --fault-at 6 --down 12
  python3 otel-gateway/loadtest.py --repeat 3 --fault kafka --fault-at 5 --down 45
  python3 otel-gateway/loadtest.py --rate 100 --duration 3600                         # endurance
  python3 otel-gateway/loadtest.py --synthetic-kb 900 --synthetic-count 40 --batch-events 10   # gros événements

Pannes (--fault, à --fault-at s du début, réparées --down s plus tard) :
  gw          gateway --target tuée (SIGKILL), puis relancée
  kafka       conteneur kafka-lab arrêté, puis redémarré
  kafka-slow  quota producteur Kafka à --target Kio/s (défaut 512) pendant --down s
  haproxy     service haproxy arrêté, puis redémarré
  logstash    Logstash de logstash-<target> tué (SIGKILL), puis relancé (startlogstash start)
  es          nœuds Elasticsearch es02 et es03 arrêtés (cluster sans quorum), puis redémarrés
Affiche : bilan de l'envoi, répartition HAProxy, compteurs et mémoire maximale des gateways, comptage Kafka et
Elasticsearch (manquants, doublons). --no-es : vérification jusqu'à Kafka seulement.
"""
import argparse, base64, json, re, ssl, subprocess, threading, time, urllib.request
from pathlib import Path

LAB = Path(__file__).resolve().parents[1]
ORB = str(Path.home() / ".orbstack/bin/orb")
DS = "logs-loadtest_gw_kafka-default"   # 2026-12-16 : champs à plat (avant : logs-loadtest_gw_kafka.otel-default)
TOPIC = "windows-eventlog"
KBIN = "/opt/kafka/bin"

ap = argparse.ArgumentParser()
ap.add_argument("--run", default="lt-" + time.strftime("%H%M%S"))
ap.add_argument("--repeat", type=int, default=1)
ap.add_argument("--concurrency", type=int, default=4)
ap.add_argument("--rate", type=float, default=0)
ap.add_argument("--duration", type=float, default=0)
ap.add_argument("--synthetic-kb", type=int, default=0)
ap.add_argument("--synthetic-count", type=int, default=1000)
ap.add_argument("--batch-events", type=int, default=100)
ap.add_argument("--retry-for", type=float, default=900)
ap.add_argument("--fault", choices=["gw", "kafka", "kafka-slow", "haproxy", "logstash", "es"], default=None)
ap.add_argument("--target", type=int, default=0)
ap.add_argument("--fault-at", type=float, default=10)
ap.add_argument("--down", type=float, default=30)
ap.add_argument("--no-es", action="store_true")
ap.add_argument("--wait-es", type=int, default=900, help="attente maximale de l'indexation (s)")
# compatibilité : --kill i = --fault gw --target i
ap.add_argument("--kill", type=int, default=0)
ap.add_argument("--kill-after", type=float, default=None)
a = ap.parse_args()
if a.kill:
    a.fault, a.target = "gw", a.kill
    if a.kill_after is not None:
        a.fault_at = a.kill_after


def sh(machine, cmd, **kw):
    return subprocess.run([ORB, "-m", machine, "-u", "root", "sh", "-c", cmd], capture_output=True, text=True, **kw)


def gw(cmd, **kw):
    return sh("otel-gateway", cmd, **kw)


def kafka(*args, **kw):
    return subprocess.run(["docker", "exec", "kafka-lab", *args], capture_output=True, text=True, **kw)


def n_gateways():
    out = gw("systemctl list-units --plain --no-legend 'otelcol-gateway-*' | awk '{print $1}'").stdout
    return sorted(int(m) for m in re.findall(r"otelcol-gateway-(\d+)\.service", out))


def gw_metrics(i):
    txt = gw(f"curl -s localhost:888{i}/metrics").stdout
    m = {}
    for l in txt.splitlines():
        for k in ("otelcol_receiver_accepted_log_records", "otelcol_receiver_refused_log_records"):
            if l.startswith(k + "{"):
                m[k] = m.get(k, 0) + float(l.split()[-1])
        if l.startswith("otelcol_exporter_sent_log_records{") and 'exporter="kafka"' in l:
            m["kafka_sent"] = float(l.split()[-1])
        if l.startswith("otelcol_exporter_send_failed_log_records{") and 'exporter="kafka"' in l:
            m["kafka_failed"] = float(l.split()[-1])
    return m


def haproxy():
    rows = gw("curl -s 'http://127.0.0.1:8404/stats;csv'").stdout.splitlines()
    if not rows:
        return {}
    head = rows[0].lstrip("# ").split(",")
    out = {}
    for r in rows[1:]:
        d = dict(zip(head, r.split(",")))
        if d.get("pxname") == "otel_gateways":
            out[d["svname"]] = {k: int(d.get(k) or 0) for k in ("stot", "hrsp_2xx", "hrsp_5xx", "wretr", "wredis")} | {"status": d["status"]}
    return out


def kafka_offsets():
    for _ in range(60):
        out = kafka(f"{KBIN}/kafka-get-offsets.sh", "--bootstrap-server", "localhost:9092", "--topic", TOPIC, "--time", "-1").stdout
        try:
            d = {int(p): int(o) for _, p, o in (l.split(":") for l in out.split())}
            if d:
                return d
        except ValueError:
            pass
        time.sleep(2)
    raise SystemExit("Kafka injoignable")


pw = next(l.split("=", 1)[1].strip() for l in open(LAB / ".env") if l.startswith("ELASTIC_PASSWORD="))
ctx = ssl.create_default_context(cafile=str(LAB / "certs/ca.crt"))


def es(path, body=None, method=None):
    r = urllib.request.Request("https://localhost:9200" + path, data=json.dumps(body).encode() if body is not None else None,
                               method=method or ("POST" if body is not None else "GET"),
                               headers={"Authorization": "Basic " + base64.b64encode(f"elastic:{pw}".encode()).decode(),
                                        "Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(r, context=ctx, timeout=120))


# ------------------------------------------------------------------------------------------------ pannes
def gw_start(i):
    gw(f"systemctl reset-failed otelcol-gateway-{i} 2>/dev/null; systemd-run --unit=otelcol-gateway-{i} "
       f"--property=EnvironmentFile=/etc/otelcol-gw/gateway-{i}.env --property=MemoryMax=1G "
       f"/opt/otelcol-gw/bin/otelcol-contrib --config /etc/otelcol-gw/gateway.yaml")


def ls_pid(n):
    return sh(f"logstash-{n}", "cat /DATA/logstash/run/logstash.pid 2>/dev/null").stdout.strip()


FAULTS = {
    "gw": (lambda: gw(f"systemctl kill -s KILL otelcol-gateway-{a.target}"), lambda: gw_start(a.target),
           lambda: f"gateway {a.target} tuée (SIGKILL)", lambda: f"gateway {a.target} relancée"),
    "kafka": (lambda: subprocess.run(["docker", "stop", "-t", "5", "kafka-lab"], capture_output=True),
              lambda: subprocess.run(["docker", "start", "kafka-lab"], capture_output=True),
              lambda: "Kafka arrêté", lambda: "Kafka redémarré"),
    "kafka-slow": (lambda: kafka(f"{KBIN}/kafka-configs.sh", "--bootstrap-server", "localhost:9092", "--alter", "--entity-type",
                                "clients", "--entity-default", "--add-config", f"producer_byte_rate={(a.target or 512) * 1024}"),
                   lambda: kafka(f"{KBIN}/kafka-configs.sh", "--bootstrap-server", "localhost:9092", "--alter", "--entity-type",
                                 "clients", "--entity-default", "--delete-config", "producer_byte_rate"),
                   lambda: f"quota producteur Kafka {a.target or 512} Kio/s", lambda: "quota Kafka retiré"),
    "haproxy": (lambda: gw("systemctl stop haproxy"), lambda: gw("systemctl start haproxy"),
                lambda: "HAProxy arrêté", lambda: "HAProxy redémarré"),
    "logstash": (lambda: sh(f"logstash-{a.target or 1}", f"kill -9 {ls_pid(a.target or 1)}"),
                 lambda: sh(f"logstash-{a.target or 1}", "/usr/local/bin/startlogstash start"),
                 lambda: f"Logstash de logstash-{a.target or 1} tué (SIGKILL)", lambda: f"Logstash de logstash-{a.target or 1} relancé"),
    "es": (lambda: subprocess.run(["docker", "compose", "stop", "es02", "es03"], cwd=LAB, capture_output=True),
           lambda: subprocess.run(["docker", "compose", "start", "es02", "es03"], cwd=LAB, capture_output=True),
           lambda: "Elasticsearch : es02 et es03 arrêtés", lambda: "Elasticsearch : es02 et es03 redémarrés"),
}

# ------------------------------------------------------------------------------------------------ avant
ids = n_gateways()
desc = (f"{a.synthetic_count} événements synthétiques de {a.synthetic_kb} Kio, lots de {a.batch_events}" if a.synthetic_kb else
        f"{a.rate:g} évts/s pendant {a.duration:g} s" if a.duration else f"rejeu ×{a.repeat}")
print(f"passe {a.run} : {len(ids)} gateways {ids}, {desc}, {a.concurrency} connexions"
      + (f", panne « {a.fault} » à +{a.fault_at:.0f} s pendant {a.down:.0f} s" if a.fault else ""), flush=True)
m0 = {i: gw_metrics(i) for i in ids}
h0 = haproxy()
k0 = kafka_offsets()
gw("cat > /opt/otelcol-gw/replay.py", input=(LAB / "otel-gateway/replay.py").read_text())

# ------------------------------------------------------------------------------------------------ envoi (+ panne, + mémoire)
res, mem, done = {}, {}, threading.Event()


def run_replay():
    opts = (f"--run {a.run} --concurrency {a.concurrency} --repeat {a.repeat} --retry-for {a.retry_for:g}"
            + (f" --rate {a.rate:g}" if a.rate else "") + (f" --duration {a.duration:g}" if a.duration else "")
            + (f" --synthetic-kb {a.synthetic_kb} --synthetic-count {a.synthetic_count} --batch-events {a.batch_events}"
               if a.synthetic_kb else ""))
    p = gw(f"python3 /opt/otelcol-gw/replay.py {opts}")
    res["out"], res["err"] = p.stdout, p.stderr
    done.set()


def sample_mem():
    """Mémoire (RSS, Mio) des gateways et de HAProxy toutes les 10 s : maximum et dernière valeur."""
    while not done.wait(10):
        out = gw("for u in $(systemctl list-units --plain --no-legend 'otelcol-gateway-*' haproxy.service | awk '{print $1}'); do "
                 "p=$(systemctl show -p MainPID --value $u); [ \"$p\" != 0 ] && echo \"$u $(ps -o rss= -p $p)\"; done").stdout
        for l in out.splitlines():
            try:
                u, rss = l.split()
            except ValueError:
                continue
            v = int(rss) // 1024
            first, mx, _ = mem.get(u, (v, 0, 0))
            mem[u] = (first, max(mx, v), v)


t0 = time.time()
th = threading.Thread(target=run_replay)
th.start()
threading.Thread(target=sample_mem, daemon=True).start()
if a.fault:
    brk, fix, d_brk, d_fix = FAULTS[a.fault]
    time.sleep(a.fault_at)
    brk()
    print(f"  +{time.time() - t0:6.1f} s {d_brk()}", flush=True)
    time.sleep(a.down)
    fix()
    print(f"  +{time.time() - t0:6.1f} s {d_fix()}", flush=True)
th.join()
try:
    rep = json.loads(res["out"].strip().splitlines()[-1])
except Exception:
    raise SystemExit("envoi en échec :\n" + res.get("out", "") + res.get("err", ""))
total = rep["records_total"]
print(f"\nENVOI    {rep['records_accepted']}/{total} acceptés, {rep['records_abandoned']} abandonnés, {rep['seconds']} s, "
      f"{rep['records_per_sec']} évts/s, {rep['requests']} requêtes, réponse p50 {rep['latency_p50_s']} s / p99 "
      f"{rep['latency_p99_s']} s / max {rep['latency_max_s']} s, nouveaux essais : {rep['retries'] or 'aucun'}")

time.sleep(5)
h1 = haproxy()
print("HAPROXY  " + " | ".join(f"{s} : {h1[s]['stot'] - h0.get(s, {}).get('stot', 0)} req, "
                               f"2xx {h1[s]['hrsp_2xx'] - h0.get(s, {}).get('hrsp_2xx', 0)}, 5xx {h1[s]['hrsp_5xx'] - h0.get(s, {}).get('hrsp_5xx', 0)}, "
                               f"redistrib. {h1[s]['wredis'] - h0.get(s, {}).get('wredis', 0)}, {h1[s]['status']}" for s in h1)
      if h1 else "HAPROXY  (relancé : compteurs remis à zéro)")
for i in ids:
    m1 = gw_metrics(i)
    restarted = a.fault == "gw" and a.target == i
    d = {k: int(m1.get(k, 0) - (0 if restarted else m0[i].get(k, 0))) for k in m1}
    u = f"otelcol-gateway-{i}.service"
    mm = f", mémoire {mem[u][0]} -> max {mem[u][1]} -> {mem[u][2]} Mio" if u in mem else ""
    print(f"GATEWAY {i} reçus {d.get('otelcol_receiver_accepted_log_records', 0)}, refusés {d.get('otelcol_receiver_refused_log_records', 0)}, "
          f"envoyés à Kafka {d.get('kafka_sent', 0)}, échecs Kafka {d.get('kafka_failed', 0)}{mm}"
          + ("  (relancée : compteurs depuis la relance)" if restarted else ""))
if "haproxy.service" in mem:
    print(f"HAPROXY  mémoire {mem['haproxy.service'][0]} -> max {mem['haproxy.service'][1]} Mio")

# ------------------------------------------------------------------------------------------------ Kafka
k1 = kafka_offsets()
seen = {}
for p, end in k1.items():
    start = k0.get(p, 0)
    if end <= start:
        continue
    out = kafka(f"{KBIN}/kafka-console-consumer.sh", "--bootstrap-server", "localhost:9092", "--topic", TOPIC, "--partition",
                str(p), "--offset", str(start), "--max-messages", str(end - start), "--timeout-ms", "30000",
                "--consumer-property", "max.partition.fetch.bytes=10485760").stdout
    for l in out.splitlines():
        if a.run not in l:
            continue
        m = json.loads(l)   # à plat depuis le 16/12 ; ancien format : sous attributes
        s = m.get("loadtest.seq") or m.get("attributes", {}).get("loadtest.seq")
        seen[s] = seen.get(s, 0) + 1
dup_k = sum(v - 1 for v in seen.values() if v > 1)
print(f"KAFKA    {len(seen)}/{total} événements distincts, {total - len(seen)} manquants, {dup_k} doublons "
      f"({sum(seen.values())} messages)")
if a.no_es:
    print("\nRÉSULTAT (jusqu'à Kafka) : " + ("TOUT REÇU, une fois" if len(seen) == total and dup_k == 0 else
                                         "TOUT REÇU (avec doublons)" if len(seen) == total else "PERTES"))
    raise SystemExit(0)

# ------------------------------------------------------------------------------------------------ Elasticsearch
q = {"term": {"loadtest.run": a.run}}
last, stable, t1, n = -1, 0, time.time(), 0
while time.time() - t1 < a.wait_es:
    try:
        es(f"/{DS}/_refresh", method="POST")
        n = es(f"/{DS}/_count", {"query": q})["count"]
    except Exception:
        n = -1                                             # cluster indisponible : on attend
    if n >= len(seen) + dup_k and n > 0:
        break
    if n == last and n > 0:
        stable += 1
        if stable >= 12:                                   # une minute sans progression
            break
    else:
        stable = 0
    last = n
    time.sleep(5)
n = es(f"/{DS}/_count", {"query": q})["count"]
dups = es(f"/{DS}/_search", {"size": 0, "query": q, "aggs": {"d": {"terms": {"field": "loadtest.seq",
                                                                             "min_doc_count": 2, "size": 10000}}}})
extra = sum(b["doc_count"] - 1 for b in dups["aggregations"]["d"]["buckets"])
uniq = n - extra
try:
    fs = es(f"/{DS}::failures/_count", {"query": {"match_all": {}}}).get("count", 0)
except Exception:
    fs = 0
print(f"ES       {uniq}/{total} événements distincts, {total - uniq} manquants, {extra} doublons ({n} documents), "
      f"{fs} refus (failure store, data stream entier), indexation {time.time() - t1:.0f} s après la fin de l'envoi")
print("\nRÉSULTAT : " + ("TOUT REÇU, une fois" if uniq == total and extra == 0 else
                         "TOUT REÇU (avec doublons)" if uniq == total else "PERTES"))
```

### 7.16 Plantage de l'agent — `windows/agent-test/agent-crash-admin.ps1`

```powershell
# Test 1.5 : agent OTel tué (comme un plantage) pendant une rafale d'événements, puis relancé.
# À lancer dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\agent-crash-admin.ps1
#
# 1. relève le dernier RecordId de Microsoft-Windows-PowerShell/Operational ;
# 2. lance en arrière-plan un script PowerShell de ~3,4 Mo (Windows l'écrit en ~300 événements 4104) ;
# 3. 1,5 s après le début, tue le collecteur (Stop-Process -Force), attend 10 s, relance la tâche otelcol-contrib-gw ;
# 4. après la rafale, refait une petite série d'événements (contrôle : l'agent relancé envoie bien) ;
# 5. écrit C:\elk\agent-crash-report.json : plages de RecordId produites avant et après la relance, heures.
# L'analyse (présence dans Elasticsearch) se fait depuis le Mac.
$ErrorActionPreference = 'Stop'
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')) {
  throw "Lancer ce script dans un PowerShell « Exécuter en tant qu'administrateur »." }
$log = 'Microsoft-Windows-PowerShell/Operational'
function Last { (Get-WinEvent -LogName $log -MaxEvents 1).RecordId }
$r = [ordered]@{}
$r.first_before = (Last) + 1
$r.start = (Get-Date).ToUniversalTime().ToString('o')

"==> rafale (script de ~3,4 Mo) en arrière-plan"
$job = Start-Job {
  $pad = ('# elk-otel-crash-test ' + ('c' * 100) + "`n") * 28000
  Invoke-Expression ("`$s = 'VirtualAlloc GetDelegateForFunctionPointer' `n" + $pad + "`$done = 1") }
Start-Sleep -Milliseconds 1500

"==> agent tué"
$p = Get-Process otelcol-contrib -ErrorAction SilentlyContinue
$r.killed_pids = @($p | ForEach-Object Id)
$p | Stop-Process -Force
$r.killed_at = (Get-Date).ToUniversalTime().ToString('o')
$r.last_at_kill = Last
Wait-Job $job -Timeout 120 | Out-Null; Remove-Job $job -Force
$r.last_after_burst = Last
"    RecordId au moment de l'arrêt : $($r.last_at_kill) ; fin de la rafale : $($r.last_after_burst)"

Start-Sleep 10
"==> agent relancé"
Start-ScheduledTask -TaskName otelcol-contrib-gw
$r.restarted_at = (Get-Date).ToUniversalTime().ToString('o')
Start-Sleep 20
$r.first_after_restart = (Last) + 1
1..5 | ForEach-Object { powershell -NoProfile -Command "Write-Output 'elk-otel-after-restart-$_'" | Out-Null }
Start-Sleep 5
$r.last_after_restart = Last
$r | ConvertTo-Json | Set-Content C:\elk\agent-crash-report.json -Encoding UTF8
"==> rapport : C:\elk\agent-crash-report.json"
$r | Format-List
```

### 7.17 Panne de la gateway et plantage de l'agent — `windows/agent-test/agent-outage-crash-admin.ps1`

HAProxy arrêté depuis le Mac avant le lancement ; comparaison ensuite (journaux Windows ↔ Elasticsearch / Splunk par journal et `event.record_id`). Résultats en 8.13.

```powershell
# Test : gateway INJOIGNABLE + agent tué pendant l'attente, puis relancé (perte entre bookmark et confirmation ?).
# Prérequis : HAProxy arrêté sur otel-gateway (fait depuis le Mac) : l'agent ne peut plus rien envoyer.
# À lancer dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\agent-outage-crash-admin.ps1
#
# 1. vérifie que la gateway est injoignable (sinon : arrêt, le test n'aurait pas de sens) ;
# 2. relève le dernier RecordId des journaux Windows PowerShell et PowerShell/Operational (journaux critiques, bookmark) ;
# 3. écrit des événements (20 lancements de PowerShell : 400/403/600, 4104, 40961/40962, 53504…) ;
# 4. attend 40 s : l'agent les lit et reste bloqué (gateway injoignable) ;
# 5. tue l'agent (Stop-Process -Force), attend 10 s, relance la tâche otelcol-contrib-gw ;
# 6. écrit 5 événements de contrôle ;
# 7. écrit C:\elk\agent-outage-crash-report.json (plages de RecordId, heures).
# Ensuite (depuis le Mac) : HAProxy relancé, puis comparaison Windows <-> Elasticsearch / Splunk.
$ErrorActionPreference = 'Continue'   # 2026-12-18 : le rapport doit être écrit même si une étape échoue
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')) {
  throw "Lancer ce script dans un PowerShell « Exécuter en tant qu'administrateur »." }
$logs = 'Windows PowerShell', 'Microsoft-Windows-PowerShell/Operational'
function Last($l) { try { (Get-WinEvent -LogName $l -MaxEvents 1 -ErrorAction Stop).RecordId } catch { -1 } }
function Save { $r | ConvertTo-Json -Depth 4 | Set-Content C:\elk\agent-outage-crash-report.json -Encoding UTF8 }
function Burst($n, $tag) { 1..$n | ForEach-Object { powershell -NoProfile -Command "Write-Output '$tag-$_'" | Out-Null } }

"==> 1. gateway"
if ((Test-NetConnection 192.168.139.138 -Port 4318 -WarningAction SilentlyContinue).TcpTestSucceeded) {
  throw "La gateway (HAProxy :4318) répond encore : l'arrêter d'abord depuis le Mac." }
"    injoignable : OK"
$r = [ordered]@{ start = (Get-Date).ToUniversalTime().ToString('o'); logs = [ordered]@{} }
foreach ($l in $logs) { $r.logs[$l] = [ordered]@{ first = (Last $l) + 1 } }

"==> 2. événements pendant la panne (20 lancements de PowerShell)"
Burst 20 'elk-outage-test'
foreach ($l in $logs) { $r.logs[$l].last_burst = Last $l }
"    attente 40 s (lecture par l'agent, envoi bloqué)"
Start-Sleep 40

"==> 3. agent tué"
$p = Get-Process otelcol-contrib -ErrorAction SilentlyContinue
$r.killed_pids = @($p | ForEach-Object Id)
$p | Stop-Process -Force
$r.killed_at = (Get-Date).ToUniversalTime().ToString('o'); Save
foreach ($l in $logs) { $r.logs[$l].last_at_kill = Last $l }
Start-Sleep 10
"==> 4. agent relancé"
Start-ScheduledTask -TaskName otelcol-contrib-gw
$r.restarted_at = (Get-Date).ToUniversalTime().ToString('o'); Save
Start-Sleep 30
"==> 5. événements de contrôle"
Burst 5 'elk-outage-after'
foreach ($l in $logs) { $r.logs[$l].last = Last $l }
$r.end = (Get-Date).ToUniversalTime().ToString('o')
Save
"==> rapport : C:\elk\agent-outage-crash-report.json"
$r.logs.GetEnumerator() | ForEach-Object { "    $($_.Key) : RecordId $($_.Value.first) -> $($_.Value.last)" }
"Prévenir Claude : relancer HAProxy, puis comparer."
```

### 7.18 Mise à jour du binaire de l'agent — `windows/contrib-gw-upgrade-admin.ps1`

```powershell
# Mise à jour du BINAIRE de l'agent OTel Contrib de win11-elk (tâche SYSTEM « otelcol-contrib-gw »), avec sa config.
# À lancer dans un PowerShell « Exécuter en tant qu'administrateur » :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-upgrade-admin.ps1
#   powershell -ExecutionPolicy Bypass -File C:\elk\contrib-gw-upgrade-admin.ps1 -NewExe C:\elk\otelcol-contrib-0.167.0.exe
#
# 1. valide la config C:\elk\configotel-win-modif.yml AVEC le nouveau binaire (rien n'est modifié si elle est invalide) ;
# 2. arrête la tâche et le collecteur ;
# 3. garde l'ancien binaire (otelcol-contrib-<ancienne version>.exe) et l'ancienne config (agent-gw.yaml.bak-<date>) ;
# 4. installe le nouveau binaire et la config, relance la tâche ;
# 5. vérification après 45 s (version, processus, compteurs, erreurs depuis le démarrage).
# Retour arrière : copier otelcol-contrib-<ancienne version>.exe sur otelcol-contrib.exe (tâche arrêtée) et relancer.
param([string]$NewExe = 'C:\elk\otelcol-contrib-0.167.0.exe', [string]$Config = 'C:\elk\configotel-win-modif.yml')
$ErrorActionPreference = 'Stop'
$dir = 'C:\otelcol-contrib'
$exe = "$dir\otelcol-contrib.exe"
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')) {
  throw "Lancer ce script dans un PowerShell « Exécuter en tant qu'administrateur »." }
foreach ($f in $NewExe, $Config, $exe) { if (-not (Test-Path $f)) { throw "Fichier absent : $f" } }

$old = ((& $exe --version) -split ' ')[-1]
$new = ((& $NewExe --version) -split ' ')[-1]
"==> version en place : $old ; nouvelle : $new"

"==> 1. Validation de $Config avec $new"
& $NewExe validate --config $Config
if ($LASTEXITCODE -ne 0) { throw "Configuration invalide avec $new : rien n'a été modifié." }

"==> 2. Arrêt"
Stop-ScheduledTask -TaskName otelcol-contrib-gw -ErrorAction SilentlyContinue
Get-Process otelcol-contrib -ErrorAction SilentlyContinue | Stop-Process -Force
Start-Sleep 3

"==> 3. Sauvegardes et installation"
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'
if (-not (Test-Path "$dir\otelcol-contrib-$old.exe")) { Copy-Item $exe "$dir\otelcol-contrib-$old.exe" }
Copy-Item "$dir\agent-gw.yaml" "$dir\agent-gw.yaml.bak-$stamp" -Force
Copy-Item $NewExe $exe -Force
Copy-Item $Config "$dir\agent-gw.yaml" -Force
"    ancien binaire : otelcol-contrib-$old.exe ; ancienne config : agent-gw.yaml.bak-$stamp"

"==> 4. Démarrage"
Start-ScheduledTask -TaskName otelcol-contrib-gw
Start-Sleep 45
"    version : $(& $exe --version)"
$proc = Get-Process otelcol-contrib -ErrorAction SilentlyContinue
"    processus : $(if ($proc) { 'pid ' + ($proc.Id -join ',') } else { 'ABSENT' })"
try {
  $m = (Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics -TimeoutSec 5).Content -split "`n"
  $m | Where-Object { $_ -match '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records' } | ForEach-Object { "    $_" }
} catch { "    métriques indisponibles : $($_.Exception.Message)" }
$log = @(Get-Content "$dir\agent-gw.log" -Tail 3000 -ErrorAction SilentlyContinue)
$ready = @(0..([Math]::Max(0, $log.Count - 1)) | Where-Object { $log[$_] -match 'Everything is ready' })
if ($ready.Count -eq 0) { "    collecteur pas (encore) prêt" } else {
  $from = $ready[-1]
  "    démarré : $($log[$from].Substring(0, [Math]::Min(29, $log[$from].Length)))"
  $err = @(($from + 1)..([Math]::Max($from + 1, $log.Count - 1)) | Where-Object { $_ -lt $log.Count -and $log[$_] -match '\terror\t' })
  "    erreurs depuis ce démarrage : $($err.Count)"
  $err | Select-Object -Last 3 | ForEach-Object { "      $($log[$_].Substring(0, [Math]::Min(220, $log[$_].Length)))" }
}
"Terminé."
```

### 7.19 Abonnements WEC nettoyés et leur traduction OTel — `windows/wec/`

Les 3 abonnements WEC du SOC (`Custom-SG-01`, `Custom-02`, `Custom-03`, qui alimentent les journaux WEC-01 à WEC-03) ont été transcrits le 24/12 depuis des photos de l'éditeur, puis nettoyés. Les numéros de requête (`Query Id`) d'origine sont conservés.

| Fichier | Rôle |
|---|---|
| `WEC-01-Custom-SG-01.xml`, `WEC-02-Custom-02.xml`, `WEC-03-Custom-03.xml` | Abonnements nettoyés : 22, 31 et 2 requêtes ; 48, 44 et 2 `Select` |
| `README.md` | Liste des corrections, points à vérifier, comparaison avec l'agent |
| `gen_wec_receivers.py` | Traduction en 24 récepteurs `windows_event_log` → `otel-receivers-wec.yml` |
| `build_agent_variants.py` | Construction des 3 variantes de config de l'agent (7.20) |
| `fmt_queries.py` | Mise en forme des filtres XML (modèle ci-dessous) |

Corrections apportées aux abonnements (le détail des erreurs est en 9.30) :
- **Filtre de 30 jours `TimeCreated[timediff(@SystemTime) <= 2628000000]`** placé à l'intérieur de `System[...]` sur tous les `Select`. Il manquait sur les requêtes les plus volumineuses, notamment WEC-03 (4624, 4625, 4634, 4688), PowerShell, WMI et RDP.
- **WEC-02 requête 9 (4648) corrigée** : le filtre de date était hors de `System[...]`, donc 4648 n'était jamais collecté ; l'exclusion ne visait que `taskhost.exe`, elle couvre maintenant aussi `taskhostw.exe`.
- **WEC-02 requête 28** : 4621 est désormais cherché dans Security, son vrai journal.
- **4720 (création de compte) ajouté** dans WEC-03 requête 0 : aucun abonnement ne le collectait.
- **Doublons retirés** : 4776, 4778 et 4779 ne sont plus collectés que par WEC-01 ; 4817 n'est plus collecté que par WEC-02 requête 25.
- **Commentaires corrigés** : WEC-01 requête 6 (le filtre s'arrête à 4701 ; 4702 est dans WEC-03) et requête 16 (4689, pas 4699).

Ce qui n'a pas changé : réglages d'envoi (`Delivery`, lots de 5 000 événements, 5 min d'attente maximum), transport, format, `LogFile` et `AllowedSource*`.

Traduction en récepteurs OTel :
- **un récepteur par journal**, avec le nom déjà utilisé par l'agent quand le journal y existe ;
- **pas de filtre de 30 jours** : il ne servait qu'au premier envoi WEC (`ReadExistingEvents`) ; l'agent démarre en fin de journal (`start_at: end`) puis reprend là où il s'était arrêté ;
- **Security découpé en plusieurs `<Query>`**, pour que le `Suppress` du compte SYSTEM (WEC-02 requête 8) ne s'applique qu'à ses propres EventID (9.30) ;
- **au plus 20 conditions par `Select`**.

### 7.20 Variantes de config de l'agent — `windows/agent-variantes/`

Générées par `windows/wec/build_agent_variants.py`. Les processeurs, l'exportateur, les extensions et la télémétrie sont **identiques** dans les trois : seuls les récepteurs `windows_event_log` et la liste du pipeline `logs/autres` changent.

| Fichier | Récepteurs | Contenu |
|---|---|---|
| `configotel-agent-winlogbeat.yml` | 32 | La config actuelle (`windows/configotel-win-modif.yml`, issue de Winlogbeat) ; seule la présentation des filtres change |
| `configotel-agent-wec.yml` | 24 | Traduction des 3 abonnements WEC nettoyés |
| `configotel-agent-fusion.yml` | 35 | Union des deux ; **installée sur win11-elk depuis le 24/12** |

Comparaison entre Winlogbeat et WEC :

| | Récepteurs |
|---|---|
| Communs (21) | security, system, setup, windows_powershell, powershell_operational, dsc, taskscheduler, wmi, windowsupdate, forwarding, smartcard, program_inventory, auth_policy_dc, protected_user_dc, ntlm, driverframework, firewall, bits, codeintegrity, dhcp, kernel_pnp |
| WEC seulement (3) | **application** (installations MSI, plantages d'applications, Audit-CVE, profils temporaires, Duo) · **ts_lsm** (sessions RDP) · **rdpclient** (connexions RDP sortantes, 1024) |
| Winlogbeat seulement (11) | capi2, lsa, networkprofile, printservice, smbclient_operational, smbclient_security, smbserver_audit, smbserver_security, ts_remote, defender, tpm |

Principaux écarts dans les récepteurs communs :
- **security** : WEC collecte en plus 4621, 4741–4766, 4775–4778, 4780, 4781, 4801–4803, 4817, 4956, 4957, 5025, 5028, 5029, 5033, 5034, 5038, 5137, 5142 et 6420–6423 ; Winlogbeat collecte en plus 4616, 4907 et 5178, ainsi que 12 et 13, qui n'existent pas dans Security.
- **system** : WEC collecte en plus 12, 13, 219, 1126, 7026, 7031, 7032, 7034, 7040, 16962–16969 et tout le fournisseur Eventlog ; Winlogbeat cherche 4621 dans System, la même erreur que WEC.
- **taskscheduler** : WEC ajoute 102.
- **firewall** : Winlogbeat prend tout le journal ; WEC ne garde que 2004–2006, 2009 et 2033.

Règles de la fusion :
- **Security** :
  - union des EventID des deux sources ;
  - 12 et 13 retirés ;
  - le `Suppress` du compte SYSTEM de WEC n'est pas repris, car Winlogbeat collectait déjà ces événements en entier ;
  - 4662 collecté en entier ;
  - 4648 exclut `taskhost.exe` et `taskhostw.exe` ;
  - 4657 limité aux opérations 1904, 1905 et 1906.
- **System** : les filtres WEC et Winlogbeat sont combinés ; 4621 passe dans Security.
- **taskscheduler** : version WEC.
- **Autres journaux communs** : bloc Winlogbeat, dont le filtre contient déjà celui de WEC.
- **Nouveaux récepteurs** : `application`, `ts_lsm` et `rdpclient`, venus de WEC.
- **Récepteurs propres à Winlogbeat** : les 11 sont gardés.
- **Reprise de lecture (bookmark)** : mêmes 7 journaux critiques qu'avant.

**Présentation des filtres XML (règle du lab, 24/12).** Tous les `<Select>` des configs OTel suivent ce modèle, produit et vérifié par `fmt_queries.py` :

```xml
          <Select Path="Security">
            *[System[Provider[@Name='X'] and Level=2 and (
              EventID=1 or EventID=2 or EventID=3 or EventID=4 or
              EventID=5 or
              (EventID &gt;= 10 and EventID &lt;= 20)
            )]]
            and *[EventData[...]]
          </Select>
```

- 4 EventID simples par ligne ; chaque plage seule sur sa ligne ;
- `)]]` sur sa propre ligne ;
- les conditions sur la source ou le niveau sur la ligne d'ouverture `*[System[` ;
- une condition hors de `System` (`EventData`, `UserData`) après `)]]`, sur sa propre ligne.

La mise en forme ne change que la présentation : le générateur vérifie que les filtres sont identiques avant et après chaque écriture.

Pour installer une variante : la copier dans `C:\elk\`, puis lancer en administrateur `contrib-gw-apply-admin.ps1 -Config C:\elk\<variante>.yml`. Pour vérifier chaque filtre sur le poste : `windows/agent-test/replay-queries-admin.ps1 -Json C:\elk\<variante>-queries.json`, en administrateur, car Security, CAPI2 et les journaux SMB ne sont pas lisibles autrement.

Les trois variantes sont recopiées en entier ci-dessous. Seuls les récepteurs et la liste du pipeline `logs/autres` diffèrent ; le reste est identique à 7.1.

**Variante 1 : Winlogbeat** (`configotel-agent-winlogbeat.yml`, 32 récepteurs ; même contenu que 7.1, filtres au nouveau format) :

```yaml
# VARIANTE 1 : WINLOGBEAT (config actuelle, 32 récepteurs ; filtres XML mis en forme, contenu inchangé) — généré le 2026-12-24 par windows/wec/build_agent_variants.py à partir de windows/configotel-win-modif.yml.
# Processeurs, exportateur, extensions et télémétrie identiques à la config actuelle ; seuls les récepteurs changent.
receivers:
  # 2026-12-18 (captures) : récepteur dédié à la télémétrie interne de l'agent (service.telemetry ci-dessous),
  #   transmise à la gateway par l'exportateur des logs (pipeline metrics/internal) : plus de jeton dans la télémétrie
  otlp/internal:
    protocols:
      http:
        endpoint: 127.0.0.1:4319
  windows_event_log/security:
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 5s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
              EventID=4722 or EventID=4735 or EventID=4737 or EventID=4739 or
              EventID=4740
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
              EventID=4902 or
              (EventID &gt;= 4904 and EventID &lt;= 4906) or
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
              EventID=6281 or EventID=6410 or EventID=6416 or EventID=6419 or
              EventID=6424
            )]]
          </Select>

          <!-- 2026-12-11 : EventID absents de la liste, constatés par le test des récepteurs
               (windows/agent-test) : 4616 heure système modifiée, 4625 échec d'ouverture de session,
               4699-4701 tâche planifiée supprimée / activée / désactivée, 4723-4734 gestion des comptes et
               groupes locaux (mot de passe changé / réinitialisé, compte désactivé / supprimé, membre
               ajouté / retiré d'un groupe, groupe créé / supprimé), 4738 compte modifié, 4907 audit (SACL)
               d'un objet modifié. -->
          <Select Path="Security">
            *[System[(
              EventID=4616 or EventID=4625 or
              (EventID &gt;= 4699 and EventID &lt;= 4701) or
              (EventID &gt;= 4723 and EventID &lt;= 4734) or
              EventID=4738 or EventID=4907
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
              (EventID &gt;= 7022 and EventID &lt;= 7024) or
              EventID=7045
            )]]
            <!-- 2026-12-11 : 7045 (nouveau service installé) ajouté, constaté absent par le test des récepteurs. -->
          </Select>
        </Query>
      </QueryList>

  windows_event_log/windows_powershell:
    channel: Windows PowerShell
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/program_inventory:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/protected_user_dc:
    channel: Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/bits:
    channel: Microsoft-Windows-Bits-Client/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/capi2:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/kernel_pnp:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/powershell_operational:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/dsc:
    channel: Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_audit:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbclient_operational:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_security:
    channel: Microsoft-Windows-SMBServer/Security
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/taskscheduler:
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TaskScheduler/Operational">
          <Select Path="Microsoft-Windows-TaskScheduler/Operational">
            *[System[(
              EventID=106 or EventID=129 or EventID=141 or EventID=142 or
              EventID=200 or EventID=201
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ts_remote:
    channel: Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/tpm:
    # CORRIGÉ : Microsoft-Windows-TPM-WMI est un fournisseur (pas un journal) qui écrit dans System :
    #   on lit System filtré sur ce fournisseur.
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/firewall:
    channel: Microsoft-Windows-Windows Firewall With Advanced Security/Firewall
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/printservice:
    channel: Microsoft-Windows-PrintService/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/defender:
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
  # 2026-12-13 : ressource des métriques de flux (connecteur count/flow) : dataset otelflow (dashboard Grafana
  #   « Chaîne Windows : agent → Splunk »), envoyées à la gateway par l'exportateur des logs
  transform/flow:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["data_stream.dataset"], "otelflow")
          - delete_key(attributes, "tags")
  # 2026-12-04 : processeur « attributes » supprimé. Ses valeurs sont fixes pour le poste : elles décrivent
  #   l'émetteur, pas l'événement. tags et environment sont passés dans resource/agent (une fois
  #   par lot au lieu d'une fois par événement) ; host.name et agent.type y étaient déjà (doublons retirés).
  #   Dans Elasticsearch (relais) : resource.attributes.tags… au lieu de attributes.tags…


  # 2026-12-18 : processeur attributes/elasticsearch RETIRÉ (data_stream.*, event.dataset) : la destination
  #   Elasticsearch est décidée par Logstash (pool1-gw_kafka_in), plus par l'agent ni par la gateway.

  # Émetteur (attributs de RESSOURCE, communs à tous les événements du poste) : identité du poste et de l'agent,
  #   classification. La gateway lit host.name et agent.* ici.
  resource/agent:
    attributes:
      - { key: host.name,       value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.type,      value: otelcol-contrib,                      action: upsert }
      - { key: agent.name,      value: "${env:COMPUTERNAME}",               action: upsert }
      # 2026-12-18 : agent.id propre au poste = host.id (MachineGuid, posé par resource_detection) ; avant : valeur fixe
      - { key: agent.id,        from_attribute: host.id,                     action: upsert }
      - { key: agent.version,   value: 0.167.0,                              action: upsert }
      - { key: tags,            value: "GDPR,GDPR_DP0",                      action: insert }   # ⚠ « DP0 » (zéro) ou « DPO » (lettre) ?
      - { key: environment,     value: "DEV",                                action: insert }
      # 2026-12-18 : localisation (collecte multi-régions). Valeurs par variables d'environnement du poste (GPO / MSI) :
      #   OTEL_REGION (code région, ex. eu-west), OTEL_COUNTRY (code pays ISO, ex. FR) ; lab par défaut : lab / FR.
      - { key: host.region,     value: "${env:OTEL_REGION:-lab}",            action: upsert }
      - { key: host.country,    value: "${env:OTEL_COUNTRY:-FR}",            action: upsert }
      - { key: agent.region,    value: "${env:OTEL_REGION:-lab}",            action: upsert }

  # 2026-12-18 : processeur batch RETIRÉ : il confirmait la réception avant l'envoi (bookmark avancé, lot perdu au
  #   plantage). Les lots sont faits dans la file de l'exportateur otlp_http/gw_a (sending_queue.batch).

  # 2026-12-18 (captures) : limite mémoire stricte pour ne jamais impacter le poste
  memory_limiter:
    check_interval: 1s
    limit_mib: 384                # plafond dur pour tout le processus otelcol
    spike_limit_mib: 64           # rejet temporaire (backpressure) dès 320 Mio (384 - 64)

  # 2026-12-18 (captures) : détection de l'OS et du nom DNS/NetBIOS du poste. Placé AVANT resource/agent, qui
  #   impose ensuite host.name = COMPUTERNAME (même nom qu'avant : event_uid et host Splunk inchangés).
  resource_detection:            # nom actuel (« resourcedetection » : ancien nom, déprécié en 0.166)
    detectors: [system, env]
    # 2026-12-18 : host.id = identifiant unique de la machine (MachineGuid sous Windows) : distingue deux postes de
    #   même nom (plusieurs régions) ; repris dans agent.id par resource/agent
    system:
      resource_attributes:
        host.id: { enabled: true }

  filter/security:
    error_mode: ignore

    logs:
      log_record:

        # 2026-12-11 : règles réécrites sur le body (champs décodés par le récepteur) au lieu du XML
        #   (attributes["log.record.original"]). Test windows/agent-test/filter-compare : les règles XML
        #   - 4 et 5 ne supprimaient JAMAIS rien : Windows écrit <Data Name='TargetUserName'> (guillemets simples) ;
        #   - 2 supprimait aussi un 4688 dont seule la LIGNE DE COMMANDE cite brkrprcs64.exe, et laissait passer
        #     le chemin en majuscules ; un <EventID Qualifiers='0'> ou l'absence de XML les rendaient inopérantes.
        #   Sur le body : 10 cas pièges sur 10 corrects, coût CPU négligeable (XML : +5,5 µs par événement).
        #   « \\z » = fin du texte (« $$ » serait réduit à « $ » par le collecteur).

        # 2 - DROP 4688 + SYMANTEC : nom du NOUVEAU processus, fin du chemin, sans distinction de casse.
        #   Reste ici : le chemin contient le numéro de version de Symantec, une requête Windows ne compare
        #   que des valeurs exactes (ni regex, ni « contient »).
        - body["event_id"]["id"] == 4688 and IsMatch(body["event_data"]["NewProcessName"], "(?i)\\\\brkrprcs64\\.exe$")

        # 3 - DROP 4648 + TASKHOST : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur ProcessName).

        # 4 - DROP 4624 MACHINE ACCOUNT : TargetUserName finit par $ (impossible dans une requête Windows).
        - body["event_id"]["id"] == 4624 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

        # 5 - DROP 4799 MACHINE ACCOUNT
        - body["event_id"]["id"] == 4799 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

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

  # 2026-12-07 : transform/snr de retour sur l'AGENT (la gateway ne fait plus que relayer, otel-gateway/gateway.yaml).
  #   Ligne au format Snare MSWinEventLog (15 champs séparés par des tabulations) + host.name, log.channel, event.code,
  #   event.provider, event.record_id, event.keywords. Lit le body décodé par le récepteur (pas le XML brut).
  #   Seulement pour les événements Windows (conditions). Valeurs de secours en cascade : chaque « set … where X == nil »
  #   ne s'applique que si les précédents n'ont rien trouvé ; cache = mémoire de travail, non exportée.
  # 2026-12-18 : transform/snr remplacé par transform/snare (captures d'écran). Ligne Snare (15 champs, tabulation) :
  #   1 poste, 2 MSWinEventLog, 3 criticité, 4 journal, 5 n° d'enregistrement, 6 date, 7 EventID, 8 source,
  #   9 DOMAINE\utilisateur (TargetUserName, sinon SubjectUserName), 10 N/A, 11 type d'événement (keywords),
  #   12 ordinateur, 13 catégorie (tâche), 14 (vide), 15 message. Valeur absente : « - ».
  transform/snare:
    error_mode: ignore
    log_statements:
      - context: log
        conditions:
          - IsMap(body) and body["channel"] != nil and body["event_id"] != nil
        statements:
          # Dates dans cache
          - set(cache["date2"], FormatTime(time, "%a %b %e %H:%M:%S %Y")) where time_unix_nano > 0
          - set(cache["date2"], FormatTime(observed_time, "%a %b %e %H:%M:%S %Y")) where cache["date2"] == nil
          - set(cache["date2"], FormatTime(Time(body["system_time"], "%Y-%m-%dT%H:%M:%S.%fZ"), "%a %b %d %H:%M:%S %Y")) where IsMap(body) and IsString(body["system_time"])

          # message : texte rendu, sinon message brut ; tabulations et retours à la ligne -> une espace
          - set(cache["message"], body["rendering_info"]["message"]) where IsString(body["rendering_info"]["message"])
          - set(cache["message"], body["message"]) where cache["message"] == nil and IsString(body["message"])
          - replace_pattern(cache["message"], "[\\r\\n\\t]+", " ") where cache["message"] != nil

          # Extraction et valeurs par défaut dans cache
          - set(cache["computer"], body["computer"])
          - set(cache["computer"], "-") where cache["computer"] == nil
          - set(cache["channel"], body["channel"]) where body["channel"] != nil
          - set(cache["channel"], "-") where cache["channel"] == nil
          - set(cache["recordid"], String(body["record_id"])) where body["record_id"] != nil
          - set(cache["recordid"], "-") where cache["recordid"] == nil
          - set(cache["eventid"], String(body["event_id"]["id"])) where body["event_id"]["id"] != nil
          - set(cache["eventid"], "-") where cache["eventid"] == nil
          - set(cache["provider"], body["provider"]["name"]) where body["provider"]["name"] != nil
          - set(cache["provider"], "-") where cache["provider"] == nil

          # 1. Priorité à rendering_info.keywords (premier élément si liste, sinon valeur directe), puis keywords
          - set(cache["keywords"], body["rendering_info"]["keywords"][0]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
          - set(cache["keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"])
          - set(cache["keywords"], body["keywords"][0]) where cache["keywords"] == nil and IsList(body["keywords"]) and Len(body["keywords"]) > 0
          - set(cache["keywords"], body["keywords"]) where cache["keywords"] == nil and IsString(body["keywords"])
          - set(cache["keywords"], "-") where cache["keywords"] == nil

          # 1. Priorité au texte rendu de la tâche (ex : « Logon ») ; nom de tâche du récepteur parfois faux : 9.23
          - set(cache["task"], body["rendering_info"]["task"]) where IsMap(body["rendering_info"]) and IsString(body["rendering_info"]["task"]) and body["rendering_info"]["task"] != ""
          - set(cache["task"], String(body["task"])) where cache["task"] == nil and body["task"] != nil and String(body["task"]) != "" and String(body["task"]) != "0"
          - set(cache["task"], "-") where cache["task"] == nil

          # Utilisateur : 1. couple Target (utilisateur cible)
          - set(cache["domain"], body["event_data"]["TargetDomainName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          - set(cache["user"], body["event_data"]["TargetUserName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          # 2. Repli sur le couple Subject (utilisateur émetteur) UNIQUEMENT si cache["user"] est encore vide
          - set(cache["domain"], body["event_data"]["SubjectDomainName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          - set(cache["user"], body["event_data"]["SubjectUserName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          # 3. Valeur par défaut « - » si aucun utilisateur valide n'a été trouvé
          - set(cache["domain"], "-") where cache["domain"] == nil or cache["domain"] == ""
          - set(cache["user"], "-") where cache["user"] == nil or cache["user"] == ""

          # 4. Écriture finale dans body
          - set(body["user.domain"], cache["domain"])
          - set(body["user.name"], cache["user"])
          - set(attributes["date2"], cache["date2"])
          - set(body["keywords"], cache["keywords"]) where cache["keywords"] != nil
          # 2026-12-18 : message complet (texte rendu en priorité), sans retours à la ligne ni tabulations, dans le body
          #   (fait jusqu'ici par la gateway ; le body.message du récepteur est coupé pour Security)
          - set(body["message"], cache["message"]) where cache["message"] != nil and cache["message"] != ""

          # Champs de l'événement en attributs (lus par la gateway : event_uid, comptage par journal, Splunk)
          - set(attributes["host.name"],       cache["computer"])
          - set(attributes["event.channel"],     cache["channel"])
          - set(attributes["event.code"],      cache["eventid"])
          - set(attributes["event.provider"],  cache["provider"])
          - set(attributes["event.record_id"], cache["recordid"])
          - set(attributes["event.keywords"],  cache["keywords"])

          # Empreinte de l'événement event.fingerprint (même formule que la gateway, 3.6 ; event_fingerprint avant le 18/12)
          - set(attributes["event.fingerprint"], SHA256(Concat(["|[attributes][event.record_id]|", String(cache["recordid"]), "|[attributes][log.channel]|", String(cache["channel"]), "|[body][structured][system_time]|", String(body["system_time"]), "|[resource][attributes][host.name]|", String(resource.attributes["host.name"]), "|"], ""))) where cache["recordid"] != "-" and cache["channel"] != "-" and IsMap(body) and body["system_time"] != nil and resource.attributes["host.name"] != nil

          # Écriture unique dans attributes["snr"] pour le transport OTLP vers la gateway
          - set(attributes["snr"], Concat([String(cache["computer"]), "MSWinEventLog", "1", String(cache["channel"]), String(cache["recordid"]), String(cache["date2"]), String(cache["eventid"]), String(cache["provider"]), Concat([String(cache["domain"]), "\\", String(cache["user"])], ""), "N/A", String(cache["keywords"]), String(cache["computer"]), String(cache["task"]), "", cache["message"]], "\t"))

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. Exporters, extensions et télémétrie de l'agent du lab.
# 2026-12-07 : une seule gateway (architecture retenue) ; la gateway B (Logstash HTTP) est abandonnée :
#   otlp_http/gw_a -> otel-gateway:4318 (HTTPS) -> Kafka (windows-eventlog) -> Logstash -> logs-windowseventlogreceiver_gw_kafka.otel-default
# TLS côté serveur (CA du lab) + jeton bearer (C:\otelcol-contrib\gw.token), aucun certificat client.
# filter/usbhub3 reste désactivé (sa 1re règle viderait un pipeline commun).
# ============================================================================================================
# 2026-12-13 : événements ENVOYÉS à la gateway, par journal (event.channel, posé par transform/snare) ; les événements
#   LUS par journal viennent de la télémétrie interne (otelcol_receiver_accepted_log_records par récepteur).
connectors:
  count/flow:
    logs:
      otelflow.agent.sent_log_records:
        description: Événements transmis à l'exportateur vers la gateway, par journal
        attributes:
          - key: event.channel            # 2026-12-18 : log.channel renommé event.channel
            default_value: inconnu

extensions:
  # 2026-12-18 (captures) : persistance du curseur de lecture Windows (bookmarks) des 7 journaux critiques, SEULE
  #   écriture disque de l'agent (la file d'envoi est en mémoire). Remplace file_storage/agent. Captures : D:\otel165\data\queue.
  file_storage/bookmarks:
    directory: C:\otelcol-contrib\data\queue
    create_directory: true
    compaction:
      on_start: true
      on_rebound: true            # indispensable sur les portables qui redémarrent rarement
      directory: C:\otelcol-contrib\data\queue\compaction
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

exporters:
  # 2026-12-18 : exportateur debug RETIRÉ (agent-gw.log atteignait 803 Mo). Pour inspecter de nouveau les événements,
  #   le remettre ici et dans les pipelines logs :
  #   debug: { verbosity: detailed, sampling_initial: 20, sampling_thereafter: 100 }
  # 2026-12-11 : OTLP HTTP au lieu de gRPC. En gRPC, la gateway refuse tout message de plus de 4 Mio (ResourceExhausted,
  #   erreur permanente : le lot entier est abandonné sans nouvel essai) ; un lot de ~60 événements 4104 (ScriptBlockText)
  #   suffisait à perdre aussi les autres événements du lot. En HTTP, la limite côté gateway est max_request_body_size.
  otlp_http/gw_a:
    endpoint: https://192.168.139.138:4318          # le chemin /v1/logs est ajouté par l'exportateur
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    # 2026-12-18 : UN SEUL exportateur pour tous les journaux. File en RAM uniquement (aucune écriture disque),
    #   plafonnée à 100 Mio (données en attente, non compressées), lots de 500 à 1 000 événements faits DANS la file.
    #   wait_for_result : chaque récepteur attend que SON lot soit confirmé par la gateway (après écriture dans Kafka)
    #   avant de lire la suite -> le bookmark n'avance qu'une fois l'envoi fait : rien n'est perdu au plantage
    #   (reprise au bookmark, doublons possibles). Les lectures de plusieurs récepteurs sont regroupées dans un même
    #   envoi HTTP. File pleine ou gateway en panne : lecture en pause (retry_on_failure des récepteurs), les événements
    #   restent dans le journal Windows (à agrandir par GPO).
    sending_queue:
      enabled: true
      wait_for_result: true
      block_on_overflow: true      # file pleine : le récepteur attend une place (reprise immédiate) au lieu d'un refus
      sizer: bytes
      queue_size: 104857600        # 100 Mio
      num_consumers: 4
      batch:
        flush_timeout: 1s          # envoi au plus tard 1 s après le premier événement en attente
        min_size: 500
        max_size: 1000
        sizer: items
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/bookmarks, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [memory_limiter, resource_detection, filter/security, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # logs/usbhub3 : désactivé (voir windows_event_log/usbhub3)
    logs/autres:
      receivers:
        - windows_event_log/system                   # critique (bookmark)
        - windows_event_log/windows_powershell       # critique (bookmark)
        - windows_event_log/powershell_operational   # critique (bookmark)
        - windows_event_log/taskscheduler            # critique (bookmark)
        - windows_event_log/ts_remote                # critique (bookmark)
        - windows_event_log/defender                 # critique (bookmark)
        - windows_event_log/setup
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
        - windows_event_log/dsc
        - windows_event_log/smbserver_audit
        - windows_event_log/smartcard
        - windows_event_log/smbclient_operational
        - windows_event_log/smbclient_security
        - windows_event_log/smbserver_security
        - windows_event_log/tpm
        - windows_event_log/windowsupdate
        - windows_event_log/wmi
        - windows_event_log/firewall
        - windows_event_log/printservice
      processors: [memory_limiter, resource_detection, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # 2026-12-13 : comptage du flux (connecteur count/flow) -> gateway (/v1/metrics) -> Elasticsearch (otelflow)
    metrics/flow:
      receivers: [count/flow]
      processors: [transform/flow]
      exporters: [otlp_http/gw_a]
    # 2026-12-18 (captures) : télémétrie interne de l'agent (récepteur local 4319) -> gateway -> Elasticsearch
    metrics/internal:
      receivers: [otlp/internal]
      processors: [memory_limiter]
      exporters: [otlp_http/gw_a]
  telemetry:
    # 2026-12-13 : télémétrie interne envoyée à Elasticsearch par les gateways (intégration Kibana « OpenTelemetry
    #   Collector Internal Telemetry », dataset collectortelemetry) : événements lus, envoyés, en échec, file, mémoire.
    resource:
      attributes:
        - { name: data_stream.dataset, value: collectortelemetry }
        - { name: host.name, value: "${env:COMPUTERNAME}" }
        - { name: service.instance.id, value: "${env:COMPUTERNAME}" }
    logs:
      level: info
    metrics:
      level: normal          # 2026-12-13 : basic -> normal (taille de la file d'envoi, détail par composant)
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
        # 2026-12-18 (captures) : vers le récepteur local otlp/internal (127.0.0.1:4319) ; la gateway la reçoit par
        #   l'exportateur des logs (TLS + jeton), pipeline metrics/internal
        - periodic:
            interval: 60000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: http://127.0.0.1:4319
```

**Variante 2 : WEC** (`configotel-agent-wec.yml`, 24 récepteurs) :

```yaml
# VARIANTE 2 : WEC (transposition des abonnements WEC-01/02/03 nettoyés, windows/wec/*.xml) — généré le 2026-12-24 par windows/wec/build_agent_variants.py à partir de windows/configotel-win-modif.yml.
# Processeurs, exportateur, extensions et télémétrie identiques à la config actuelle ; seuls les récepteurs changent.
receivers:
  # 2026-12-18 (captures) : récepteur dédié à la télémétrie interne de l'agent (service.telemetry ci-dessous),
  #   transmise à la gateway par l'exportateur des logs (pipeline metrics/internal) : plus de jeton dans la télémétrie
  otlp/internal:
    protocols:
      http:
        endpoint: 127.0.0.1:4319
  windows_event_log/security:
    # WEC : WEC-01/02/03 (Security)
    # Les règles de filter/security (pipeline logs/security) s'appliquent toujours après la lecture :
    # 4688 brkrprcs64.exe, 4624 et 4799 des comptes machine (…$).
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 5s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Security">
          <!-- WEC-01 q2,6,8,16,17,19,20,23,25 / WEC-02 q3,4,6,7,10,13-15,20,23,25,28-30,32 / WEC-03 q0,2 -->
          <Select Path="Security">
            *[System[(
              EventID=1100 or EventID=1102 or EventID=4608 or EventID=4610 or
              EventID=4611 or EventID=4614 or EventID=4621 or EventID=4622 or
              EventID=4624 or EventID=4625 or EventID=4627 or EventID=4634 or
              EventID=4656 or EventID=4658 or EventID=4660 or EventID=4663 or
              EventID=4670 or EventID=4673 or EventID=4674
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              EventID=4688 or EventID=4689 or
              (EventID &gt;= 4697 and EventID &lt;= 4707) or
              (EventID &gt;= 4713 and EventID &lt;= 4720) or
              (EventID &gt;= 4722 and EventID &lt;= 4735) or
              (EventID &gt;= 4737 and EventID &lt;= 4773) or
              EventID=4776 or
              (EventID &gt;= 4778 and EventID &lt;= 4782) or
              EventID=4793 or EventID=4794 or EventID=4798 or EventID=4799 or
              EventID=4817 or EventID=4826
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4864 and EventID &lt;= 4867) or
              EventID=4902 or
              (EventID &gt;= 4904 and EventID &lt;= 4906) or
              EventID=4908 or EventID=4912 or
              (EventID &gt;= 4944 and EventID &lt;= 4954) or
              (EventID &gt;= 4956 and EventID &lt;= 4958) or
              EventID=4985 or EventID=5024 or EventID=5025 or
              (EventID &gt;= 5027 and EventID &lt;= 5030) or
              (EventID &gt;= 5032 and EventID &lt;= 5035) or
              EventID=5037 or EventID=5038
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              (EventID &gt;= 5136 and EventID &lt;= 5142) or
              EventID=5144 or EventID=5145 or EventID=5168 or EventID=5376 or
              EventID=5377 or EventID=5632 or EventID=5633 or EventID=6144 or
              EventID=6145 or EventID=6281 or EventID=6410 or EventID=6416 or
              (EventID &gt;= 6419 and EventID &lt;= 6424)
            )]]
          </Select>
        </Query>
        <Query Id="1" Path="Security">
          <!-- WEC-02 q8 : sans les événements du compte SYSTEM (le Suppress ne vaut que pour cette requête) -->
          <Select Path="Security">
            *[System[(
              EventID=4626 or EventID=4647 or EventID=4649 or EventID=4672 or
              EventID=4675 or EventID=4774 or EventID=4775 or EventID=4777 or
              (EventID &gt;= 4800 and EventID &lt;= 4803) or
              EventID=4964 or EventID=5378
            )]]
          </Select>
          <Suppress Path="Security">*[EventData[Data[1]='S-1-5-18']]</Suppress>
        </Query>
        <Query Id="2" Path="Security">
          <!-- WEC-02 q9 (corrigée) : 4648 sauf taskhost.exe / taskhostw.exe -->
          <Select Path="Security">
            *[System[(
              EventID=4648
            )]]
          </Select>
          <Suppress Path="Security">
            *[System[EventID=4648]] and
            *[EventData[Data[@Name='ProcessName']='C:\Windows\System32\taskhost.exe' or
                        Data[@Name='ProcessName']='C:\Windows\System32\taskhostw.exe' or
                        Data[@Name='ProcessName']='C:\Windows\SysWOW64\taskhost.exe']]
          </Suppress>
        </Query>
        <Query Id="3" Path="Security">
          <!-- WEC-01 q13 : 4657 seulement pour valeur créée / modifiée / supprimée -->
          <Select Path="Security">
            *[System[(
              EventID=4657
            )]]
          </Select>
          <Suppress Path="Security">
            *[System[EventID=4657]] and
            *[EventData[Data[@Name='OperationType']!='%%1904' and
                        Data[@Name='OperationType']!='%%1905' and
                        Data[@Name='OperationType']!='%%1906']]
          </Suppress>
        </Query>
        <Query Id="4" Path="Security">
          <!-- WEC-02 q12 : 4662 accès à un objet AD (contrôleurs de domaine) -->
          <Select Path="Security">
            *[System[(
              EventID=4662
            ) and Task=14080]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/system:
    # WEC : WEC-01 q12 / WEC-02 q0,5,17,23,24,26,28
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="System">
          <Select Path="System">
            *[System[Provider[@Name='Service Control Manager'] and (
              EventID=7022 or EventID=7023 or EventID=7024 or EventID=7026 or
              EventID=7031 or EventID=7032 or EventID=7034 or EventID=7040 or
              EventID=7045
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Kernel-PnP'] and Level=3 and (
              EventID=219
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-GroupPolicy'] and Level=2 and (
              EventID=1085 or EventID=1125 or EventID=1126 or EventID=1127 or
              EventID=1129
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Eventlog']]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Kernel-General'] and (
              EventID=12 or EventID=13
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='USER32'] and (
              EventID=1074
            )]]
          </Select>
          <Select Path="System">
            *[System[(
              EventID=16962 or EventID=16965 or EventID=16968 or EventID=16969
            )]]
          </Select>
          <Select Path="System">
            *[System[(
              EventID=41 or EventID=1001 or EventID=6008
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/application:
    # WEC : WEC-01 q14,21,22 / WEC-02 q11
    # NOUVEAU : aucun récepteur Application aujourd'hui
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Application">
          <Select Path="Application">
            *[System[Provider[@Name='MsiInstaller'] and (
              EventID=1022 or EventID=1033
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Application Error' or @Name='Application Hang'] and Level=2 and (
              EventID=1000 or EventID=1002
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Windows Error Reporting'] and Level=4 and (
              EventID=1001
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Audit-CVE'] and (
              EventID=1
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Microsoft-Windows-User Profiles Service'] and (
              EventID=1511 or EventID=1518
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Duo Security']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/setup:
    # WEC : WEC-01 q3,14
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Setup">
          <Select Path="Setup">
            *[System[Provider[@Name='Microsoft-Windows-Servicing'] and Level=0 and (
              EventID=1009
            )]]
          </Select>
          <Select Path="Setup">
            *[System[Provider[@Name='Microsoft-Windows-Servicing'] and Level=0 and (
              EventID=2
            )]]
            and *[UserData[CbsPackageChangeState[IntendedPackageState='Installed']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/windows_powershell:
    # WEC : WEC-02 q21
    channel: Windows PowerShell
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/powershell_operational:
    # WEC : WEC-02 q21
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/dsc:
    # WEC : WEC-02 q21
    channel: Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/taskscheduler:
    # WEC : WEC-01 q5
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TaskScheduler/Operational">
          <Select Path="Microsoft-Windows-TaskScheduler/Operational">
            *[System[Provider[@Name='Microsoft-Windows-TaskScheduler'] and (
              EventID=102 or EventID=106 or EventID=129 or EventID=141 or
              EventID=142 or EventID=200 or EventID=201
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ts_lsm:
    # WEC : WEC-01 q26
    # NOUVEAU : ouvertures / fermetures de session RDP (21, 23, 24, 25…)
    channel: Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/rdpclient:
    # WEC : WEC-01 q24
    # NOUVEAU : connexions RDP sortantes
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TerminalServices-RDPClient/Operational">
          <Select Path="Microsoft-Windows-TerminalServices-RDPClient/Operational">
            *[System[(
              EventID=1024
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/wmi:
    # WEC : WEC-01 q0
    channel: Microsoft-Windows-WMI-Activity/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/windowsupdate:
    # WEC : WEC-01 q3
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-WindowsUpdateClient/Operational">
          <Select Path="Microsoft-Windows-WindowsUpdateClient/Operational">
            *[System[Provider[@Name='Microsoft-Windows-WindowsUpdateClient'] and Level=2 and (
              EventID=19 or EventID=20 or EventID=24 or EventID=25 or
              EventID=31 or EventID=34 or EventID=35
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/forwarding:
    # WEC : WEC-01 q4
    channel: Microsoft-Windows-Forwarding/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smartcard:
    # WEC : WEC-01 q7
    channel: Microsoft-Windows-SmartCard-Audit/Authentication
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/program_inventory:
    # WEC : WEC-01 q14
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Application-Experience/Program-Inventory">
          <Select Path="Microsoft-Windows-Application-Experience/Program-Inventory">
            *[System[Provider[@Name='Microsoft-Windows-Application-Experience'] and (
              EventID=800 or
              (EventID &gt;= 903 and EventID &lt;= 908)
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/auth_policy_dc:
    # WEC : WEC-01 q15
    # contrôleurs de domaine uniquement
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Authentication/AuthenticationPolicyFailures-DomainController">
          <Select Path="Microsoft-Windows-Authentication/AuthenticationPolicyFailures-DomainController">
            *[System[Provider[@Name='Microsoft-Windows-NTLM']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/protected_user_dc:
    # WEC : WEC-01 q15
    # contrôleurs de domaine uniquement
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController">
          <Select Path="Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController">
            *[System[Provider[@Name='Microsoft-Windows-NTLM']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ntlm:
    # WEC : WEC-01 q15
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-NTLM/Operational">
          <Select Path="Microsoft-Windows-NTLM/Operational">
            *[System[Provider[@Name='Microsoft-Windows-NTLM']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/driverframework:
    # WEC : WEC-02 q1
    # journal désactivé par défaut : l'activer par GPO
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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

  windows_event_log/firewall:
    # WEC : WEC-02 q2
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Windows Firewall With Advanced Security/Firewall">
          <Select Path="Microsoft-Windows-Windows Firewall With Advanced Security/Firewall">
            *[System[Provider[@Name='Microsoft-Windows-Windows Firewall With Advanced Security'] and (Level=0 or Level=2 or Level=4) and (
              EventID=2004 or EventID=2005 or EventID=2006 or EventID=2009 or
              EventID=2033
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/bits:
    # WEC : WEC-02 q16
    channel: Microsoft-Windows-Bits-Client/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/codeintegrity:
    # WEC : WEC-02 q19
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-CodeIntegrity/Operational">
          <Select Path="Microsoft-Windows-CodeIntegrity/Operational">
            *[System[Provider[@Name='Microsoft-Windows-CodeIntegrity'] and (Level=2 or Level=3) and (
              (EventID &gt;= 3001 and EventID &lt;= 3004) or
              EventID=3010 or EventID=3023
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/dhcp:
    # WEC : WEC-02 q22
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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

  windows_event_log/kernel_pnp:
    # WEC : WEC-02 q31
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-Kernel-PnP/Configuration">
          <Select Path="Microsoft-Windows-Kernel-PnP/Configuration">
            *[System[Provider[@Name='Microsoft-Windows-Kernel-PnP'] and Level=4 and (
              EventID=400 or EventID=410
            )]]
            and *[EventData[Data[@Name='DriverName']='usbstor.inf']]
          </Select>
        </Query>
      </QueryList>

processors:
  # 2026-12-13 : ressource des métriques de flux (connecteur count/flow) : dataset otelflow (dashboard Grafana
  #   « Chaîne Windows : agent → Splunk »), envoyées à la gateway par l'exportateur des logs
  transform/flow:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["data_stream.dataset"], "otelflow")
          - delete_key(attributes, "tags")
  # 2026-12-04 : processeur « attributes » supprimé. Ses valeurs sont fixes pour le poste : elles décrivent
  #   l'émetteur, pas l'événement. tags et environment sont passés dans resource/agent (une fois
  #   par lot au lieu d'une fois par événement) ; host.name et agent.type y étaient déjà (doublons retirés).
  #   Dans Elasticsearch (relais) : resource.attributes.tags… au lieu de attributes.tags…


  # 2026-12-18 : processeur attributes/elasticsearch RETIRÉ (data_stream.*, event.dataset) : la destination
  #   Elasticsearch est décidée par Logstash (pool1-gw_kafka_in), plus par l'agent ni par la gateway.

  # Émetteur (attributs de RESSOURCE, communs à tous les événements du poste) : identité du poste et de l'agent,
  #   classification. La gateway lit host.name et agent.* ici.
  resource/agent:
    attributes:
      - { key: host.name,       value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.type,      value: otelcol-contrib,                      action: upsert }
      - { key: agent.name,      value: "${env:COMPUTERNAME}",               action: upsert }
      # 2026-12-18 : agent.id propre au poste = host.id (MachineGuid, posé par resource_detection) ; avant : valeur fixe
      - { key: agent.id,        from_attribute: host.id,                     action: upsert }
      - { key: agent.version,   value: 0.167.0,                              action: upsert }
      - { key: tags,            value: "GDPR,GDPR_DP0",                      action: insert }   # ⚠ « DP0 » (zéro) ou « DPO » (lettre) ?
      - { key: environment,     value: "DEV",                                action: insert }
      # 2026-12-18 : localisation (collecte multi-régions). Valeurs par variables d'environnement du poste (GPO / MSI) :
      #   OTEL_REGION (code région, ex. eu-west), OTEL_COUNTRY (code pays ISO, ex. FR) ; lab par défaut : lab / FR.
      - { key: host.region,     value: "${env:OTEL_REGION:-lab}",            action: upsert }
      - { key: host.country,    value: "${env:OTEL_COUNTRY:-FR}",            action: upsert }
      - { key: agent.region,    value: "${env:OTEL_REGION:-lab}",            action: upsert }

  # 2026-12-18 : processeur batch RETIRÉ : il confirmait la réception avant l'envoi (bookmark avancé, lot perdu au
  #   plantage). Les lots sont faits dans la file de l'exportateur otlp_http/gw_a (sending_queue.batch).

  # 2026-12-18 (captures) : limite mémoire stricte pour ne jamais impacter le poste
  memory_limiter:
    check_interval: 1s
    limit_mib: 384                # plafond dur pour tout le processus otelcol
    spike_limit_mib: 64           # rejet temporaire (backpressure) dès 320 Mio (384 - 64)

  # 2026-12-18 (captures) : détection de l'OS et du nom DNS/NetBIOS du poste. Placé AVANT resource/agent, qui
  #   impose ensuite host.name = COMPUTERNAME (même nom qu'avant : event_uid et host Splunk inchangés).
  resource_detection:            # nom actuel (« resourcedetection » : ancien nom, déprécié en 0.166)
    detectors: [system, env]
    # 2026-12-18 : host.id = identifiant unique de la machine (MachineGuid sous Windows) : distingue deux postes de
    #   même nom (plusieurs régions) ; repris dans agent.id par resource/agent
    system:
      resource_attributes:
        host.id: { enabled: true }

  filter/security:
    error_mode: ignore

    logs:
      log_record:

        # 2026-12-11 : règles réécrites sur le body (champs décodés par le récepteur) au lieu du XML
        #   (attributes["log.record.original"]). Test windows/agent-test/filter-compare : les règles XML
        #   - 4 et 5 ne supprimaient JAMAIS rien : Windows écrit <Data Name='TargetUserName'> (guillemets simples) ;
        #   - 2 supprimait aussi un 4688 dont seule la LIGNE DE COMMANDE cite brkrprcs64.exe, et laissait passer
        #     le chemin en majuscules ; un <EventID Qualifiers='0'> ou l'absence de XML les rendaient inopérantes.
        #   Sur le body : 10 cas pièges sur 10 corrects, coût CPU négligeable (XML : +5,5 µs par événement).
        #   « \\z » = fin du texte (« $$ » serait réduit à « $ » par le collecteur).

        # 2 - DROP 4688 + SYMANTEC : nom du NOUVEAU processus, fin du chemin, sans distinction de casse.
        #   Reste ici : le chemin contient le numéro de version de Symantec, une requête Windows ne compare
        #   que des valeurs exactes (ni regex, ni « contient »).
        - body["event_id"]["id"] == 4688 and IsMatch(body["event_data"]["NewProcessName"], "(?i)\\\\brkrprcs64\\.exe$")

        # 3 - DROP 4648 + TASKHOST : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur ProcessName).

        # 4 - DROP 4624 MACHINE ACCOUNT : TargetUserName finit par $ (impossible dans une requête Windows).
        - body["event_id"]["id"] == 4624 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

        # 5 - DROP 4799 MACHINE ACCOUNT
        - body["event_id"]["id"] == 4799 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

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

  # 2026-12-07 : transform/snr de retour sur l'AGENT (la gateway ne fait plus que relayer, otel-gateway/gateway.yaml).
  #   Ligne au format Snare MSWinEventLog (15 champs séparés par des tabulations) + host.name, log.channel, event.code,
  #   event.provider, event.record_id, event.keywords. Lit le body décodé par le récepteur (pas le XML brut).
  #   Seulement pour les événements Windows (conditions). Valeurs de secours en cascade : chaque « set … where X == nil »
  #   ne s'applique que si les précédents n'ont rien trouvé ; cache = mémoire de travail, non exportée.
  # 2026-12-18 : transform/snr remplacé par transform/snare (captures d'écran). Ligne Snare (15 champs, tabulation) :
  #   1 poste, 2 MSWinEventLog, 3 criticité, 4 journal, 5 n° d'enregistrement, 6 date, 7 EventID, 8 source,
  #   9 DOMAINE\utilisateur (TargetUserName, sinon SubjectUserName), 10 N/A, 11 type d'événement (keywords),
  #   12 ordinateur, 13 catégorie (tâche), 14 (vide), 15 message. Valeur absente : « - ».
  transform/snare:
    error_mode: ignore
    log_statements:
      - context: log
        conditions:
          - IsMap(body) and body["channel"] != nil and body["event_id"] != nil
        statements:
          # Dates dans cache
          - set(cache["date2"], FormatTime(time, "%a %b %e %H:%M:%S %Y")) where time_unix_nano > 0
          - set(cache["date2"], FormatTime(observed_time, "%a %b %e %H:%M:%S %Y")) where cache["date2"] == nil
          - set(cache["date2"], FormatTime(Time(body["system_time"], "%Y-%m-%dT%H:%M:%S.%fZ"), "%a %b %d %H:%M:%S %Y")) where IsMap(body) and IsString(body["system_time"])

          # message : texte rendu, sinon message brut ; tabulations et retours à la ligne -> une espace
          - set(cache["message"], body["rendering_info"]["message"]) where IsString(body["rendering_info"]["message"])
          - set(cache["message"], body["message"]) where cache["message"] == nil and IsString(body["message"])
          - replace_pattern(cache["message"], "[\\r\\n\\t]+", " ") where cache["message"] != nil

          # Extraction et valeurs par défaut dans cache
          - set(cache["computer"], body["computer"])
          - set(cache["computer"], "-") where cache["computer"] == nil
          - set(cache["channel"], body["channel"]) where body["channel"] != nil
          - set(cache["channel"], "-") where cache["channel"] == nil
          - set(cache["recordid"], String(body["record_id"])) where body["record_id"] != nil
          - set(cache["recordid"], "-") where cache["recordid"] == nil
          - set(cache["eventid"], String(body["event_id"]["id"])) where body["event_id"]["id"] != nil
          - set(cache["eventid"], "-") where cache["eventid"] == nil
          - set(cache["provider"], body["provider"]["name"]) where body["provider"]["name"] != nil
          - set(cache["provider"], "-") where cache["provider"] == nil

          # 1. Priorité à rendering_info.keywords (premier élément si liste, sinon valeur directe), puis keywords
          - set(cache["keywords"], body["rendering_info"]["keywords"][0]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
          - set(cache["keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"])
          - set(cache["keywords"], body["keywords"][0]) where cache["keywords"] == nil and IsList(body["keywords"]) and Len(body["keywords"]) > 0
          - set(cache["keywords"], body["keywords"]) where cache["keywords"] == nil and IsString(body["keywords"])
          - set(cache["keywords"], "-") where cache["keywords"] == nil

          # 1. Priorité au texte rendu de la tâche (ex : « Logon ») ; nom de tâche du récepteur parfois faux : 9.23
          - set(cache["task"], body["rendering_info"]["task"]) where IsMap(body["rendering_info"]) and IsString(body["rendering_info"]["task"]) and body["rendering_info"]["task"] != ""
          - set(cache["task"], String(body["task"])) where cache["task"] == nil and body["task"] != nil and String(body["task"]) != "" and String(body["task"]) != "0"
          - set(cache["task"], "-") where cache["task"] == nil

          # Utilisateur : 1. couple Target (utilisateur cible)
          - set(cache["domain"], body["event_data"]["TargetDomainName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          - set(cache["user"], body["event_data"]["TargetUserName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          # 2. Repli sur le couple Subject (utilisateur émetteur) UNIQUEMENT si cache["user"] est encore vide
          - set(cache["domain"], body["event_data"]["SubjectDomainName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          - set(cache["user"], body["event_data"]["SubjectUserName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          # 3. Valeur par défaut « - » si aucun utilisateur valide n'a été trouvé
          - set(cache["domain"], "-") where cache["domain"] == nil or cache["domain"] == ""
          - set(cache["user"], "-") where cache["user"] == nil or cache["user"] == ""

          # 4. Écriture finale dans body
          - set(body["user.domain"], cache["domain"])
          - set(body["user.name"], cache["user"])
          - set(attributes["date2"], cache["date2"])
          - set(body["keywords"], cache["keywords"]) where cache["keywords"] != nil
          # 2026-12-18 : message complet (texte rendu en priorité), sans retours à la ligne ni tabulations, dans le body
          #   (fait jusqu'ici par la gateway ; le body.message du récepteur est coupé pour Security)
          - set(body["message"], cache["message"]) where cache["message"] != nil and cache["message"] != ""

          # Champs de l'événement en attributs (lus par la gateway : event_uid, comptage par journal, Splunk)
          - set(attributes["host.name"],       cache["computer"])
          - set(attributes["event.channel"],     cache["channel"])
          - set(attributes["event.code"],      cache["eventid"])
          - set(attributes["event.provider"],  cache["provider"])
          - set(attributes["event.record_id"], cache["recordid"])
          - set(attributes["event.keywords"],  cache["keywords"])

          # Empreinte de l'événement event.fingerprint (même formule que la gateway, 3.6 ; event_fingerprint avant le 18/12)
          - set(attributes["event.fingerprint"], SHA256(Concat(["|[attributes][event.record_id]|", String(cache["recordid"]), "|[attributes][log.channel]|", String(cache["channel"]), "|[body][structured][system_time]|", String(body["system_time"]), "|[resource][attributes][host.name]|", String(resource.attributes["host.name"]), "|"], ""))) where cache["recordid"] != "-" and cache["channel"] != "-" and IsMap(body) and body["system_time"] != nil and resource.attributes["host.name"] != nil

          # Écriture unique dans attributes["snr"] pour le transport OTLP vers la gateway
          - set(attributes["snr"], Concat([String(cache["computer"]), "MSWinEventLog", "1", String(cache["channel"]), String(cache["recordid"]), String(cache["date2"]), String(cache["eventid"]), String(cache["provider"]), Concat([String(cache["domain"]), "\\", String(cache["user"])], ""), "N/A", String(cache["keywords"]), String(cache["computer"]), String(cache["task"]), "", cache["message"]], "\t"))

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. Exporters, extensions et télémétrie de l'agent du lab.
# 2026-12-07 : une seule gateway (architecture retenue) ; la gateway B (Logstash HTTP) est abandonnée :
#   otlp_http/gw_a -> otel-gateway:4318 (HTTPS) -> Kafka (windows-eventlog) -> Logstash -> logs-windowseventlogreceiver_gw_kafka.otel-default
# TLS côté serveur (CA du lab) + jeton bearer (C:\otelcol-contrib\gw.token), aucun certificat client.
# filter/usbhub3 reste désactivé (sa 1re règle viderait un pipeline commun).
# ============================================================================================================
# 2026-12-13 : événements ENVOYÉS à la gateway, par journal (event.channel, posé par transform/snare) ; les événements
#   LUS par journal viennent de la télémétrie interne (otelcol_receiver_accepted_log_records par récepteur).
connectors:
  count/flow:
    logs:
      otelflow.agent.sent_log_records:
        description: Événements transmis à l'exportateur vers la gateway, par journal
        attributes:
          - key: event.channel            # 2026-12-18 : log.channel renommé event.channel
            default_value: inconnu

extensions:
  # 2026-12-18 (captures) : persistance du curseur de lecture Windows (bookmarks) des 7 journaux critiques, SEULE
  #   écriture disque de l'agent (la file d'envoi est en mémoire). Remplace file_storage/agent. Captures : D:\otel165\data\queue.
  file_storage/bookmarks:
    directory: C:\otelcol-contrib\data\queue
    create_directory: true
    compaction:
      on_start: true
      on_rebound: true            # indispensable sur les portables qui redémarrent rarement
      directory: C:\otelcol-contrib\data\queue\compaction
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

exporters:
  # 2026-12-18 : exportateur debug RETIRÉ (agent-gw.log atteignait 803 Mo). Pour inspecter de nouveau les événements,
  #   le remettre ici et dans les pipelines logs :
  #   debug: { verbosity: detailed, sampling_initial: 20, sampling_thereafter: 100 }
  # 2026-12-11 : OTLP HTTP au lieu de gRPC. En gRPC, la gateway refuse tout message de plus de 4 Mio (ResourceExhausted,
  #   erreur permanente : le lot entier est abandonné sans nouvel essai) ; un lot de ~60 événements 4104 (ScriptBlockText)
  #   suffisait à perdre aussi les autres événements du lot. En HTTP, la limite côté gateway est max_request_body_size.
  otlp_http/gw_a:
    endpoint: https://192.168.139.138:4318          # le chemin /v1/logs est ajouté par l'exportateur
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    # 2026-12-18 : UN SEUL exportateur pour tous les journaux. File en RAM uniquement (aucune écriture disque),
    #   plafonnée à 100 Mio (données en attente, non compressées), lots de 500 à 1 000 événements faits DANS la file.
    #   wait_for_result : chaque récepteur attend que SON lot soit confirmé par la gateway (après écriture dans Kafka)
    #   avant de lire la suite -> le bookmark n'avance qu'une fois l'envoi fait : rien n'est perdu au plantage
    #   (reprise au bookmark, doublons possibles). Les lectures de plusieurs récepteurs sont regroupées dans un même
    #   envoi HTTP. File pleine ou gateway en panne : lecture en pause (retry_on_failure des récepteurs), les événements
    #   restent dans le journal Windows (à agrandir par GPO).
    sending_queue:
      enabled: true
      wait_for_result: true
      block_on_overflow: true      # file pleine : le récepteur attend une place (reprise immédiate) au lieu d'un refus
      sizer: bytes
      queue_size: 104857600        # 100 Mio
      num_consumers: 4
      batch:
        flush_timeout: 1s          # envoi au plus tard 1 s après le premier événement en attente
        min_size: 500
        max_size: 1000
        sizer: items
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/bookmarks, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [memory_limiter, resource_detection, filter/security, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # logs/usbhub3 : désactivé (voir windows_event_log/usbhub3)
    logs/autres:
      receivers:
        - windows_event_log/system   # critique (bookmark)
        - windows_event_log/windows_powershell   # critique (bookmark)
        - windows_event_log/powershell_operational   # critique (bookmark)
        - windows_event_log/taskscheduler   # critique (bookmark)
        - windows_event_log/application
        - windows_event_log/setup
        - windows_event_log/dsc
        - windows_event_log/ts_lsm
        - windows_event_log/rdpclient
        - windows_event_log/wmi
        - windows_event_log/windowsupdate
        - windows_event_log/forwarding
        - windows_event_log/smartcard
        - windows_event_log/program_inventory
        - windows_event_log/auth_policy_dc
        - windows_event_log/protected_user_dc
        - windows_event_log/ntlm
        - windows_event_log/driverframework
        - windows_event_log/firewall
        - windows_event_log/bits
        - windows_event_log/codeintegrity
        - windows_event_log/dhcp
        - windows_event_log/kernel_pnp
      processors: [memory_limiter, resource_detection, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # 2026-12-13 : comptage du flux (connecteur count/flow) -> gateway (/v1/metrics) -> Elasticsearch (otelflow)
    metrics/flow:
      receivers: [count/flow]
      processors: [transform/flow]
      exporters: [otlp_http/gw_a]
    # 2026-12-18 (captures) : télémétrie interne de l'agent (récepteur local 4319) -> gateway -> Elasticsearch
    metrics/internal:
      receivers: [otlp/internal]
      processors: [memory_limiter]
      exporters: [otlp_http/gw_a]
  telemetry:
    # 2026-12-13 : télémétrie interne envoyée à Elasticsearch par les gateways (intégration Kibana « OpenTelemetry
    #   Collector Internal Telemetry », dataset collectortelemetry) : événements lus, envoyés, en échec, file, mémoire.
    resource:
      attributes:
        - { name: data_stream.dataset, value: collectortelemetry }
        - { name: host.name, value: "${env:COMPUTERNAME}" }
        - { name: service.instance.id, value: "${env:COMPUTERNAME}" }
    logs:
      level: info
    metrics:
      level: normal          # 2026-12-13 : basic -> normal (taille de la file d'envoi, détail par composant)
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
        # 2026-12-18 (captures) : vers le récepteur local otlp/internal (127.0.0.1:4319) ; la gateway la reçoit par
        #   l'exportateur des logs (TLS + jeton), pipeline metrics/internal
        - periodic:
            interval: 60000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: http://127.0.0.1:4319
```

**Variante 3 : fusion** (`configotel-agent-fusion.yml`, 35 récepteurs), **installée sur win11-elk depuis le 24/12** :

```yaml
# VARIANTE 3 : FUSION (union Winlogbeat + WEC ; 12/13 retirés de Security, 4621 déplacé dans Security) — généré le 2026-12-24 par windows/wec/build_agent_variants.py à partir de windows/configotel-win-modif.yml.
# Processeurs, exportateur, extensions et télémétrie identiques à la config actuelle ; seuls les récepteurs changent.
receivers:
  # 2026-12-18 (captures) : récepteur dédié à la télémétrie interne de l'agent (service.telemetry ci-dessous),
  #   transmise à la gateway par l'exportateur des logs (pipeline metrics/internal) : plus de jeton dans la télémétrie
  otlp/internal:
    protocols:
      http:
        endpoint: 127.0.0.1:4319
  windows_event_log/security:
    # WEC : fusion Winlogbeat + WEC-01/02/03
    # filter/security (pipeline logs/security) s'applique toujours après la lecture
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 5s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Security">
          <!-- Union Winlogbeat + WEC. Plus de Suppress du compte SYSTEM (WEC-02 q8) : l'agent les collectait déjà. 4662 complet (l'agent le collectait sans filtre de Task). 12 et 13 retirés (ils sont dans System). -->
          <Select Path="Security">
            *[System[(
              EventID=1100 or EventID=1102 or EventID=4608 or EventID=4610 or
              EventID=4611 or EventID=4614 or EventID=4616 or EventID=4621 or
              EventID=4622 or
              (EventID &gt;= 4624 and EventID &lt;= 4627) or
              EventID=4634 or EventID=4647 or EventID=4649 or EventID=4656 or
              EventID=4658 or EventID=4660 or EventID=4662 or EventID=4663 or
              EventID=4670
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              (EventID &gt;= 4672 and EventID &lt;= 4675) or
              EventID=4688 or EventID=4689 or
              (EventID &gt;= 4697 and EventID &lt;= 4707) or
              (EventID &gt;= 4713 and EventID &lt;= 4720) or
              (EventID &gt;= 4722 and EventID &lt;= 4735) or
              (EventID &gt;= 4737 and EventID &lt;= 4782) or
              EventID=4793 or EventID=4794 or
              (EventID &gt;= 4798 and EventID &lt;= 4803) or
              EventID=4817 or EventID=4826 or
              (EventID &gt;= 4864 and EventID &lt;= 4867)
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              EventID=4902 or
              (EventID &gt;= 4904 and EventID &lt;= 4908) or
              EventID=4912 or
              (EventID &gt;= 4944 and EventID &lt;= 4954) or
              (EventID &gt;= 4956 and EventID &lt;= 4958) or
              EventID=4964 or EventID=4985 or EventID=5024 or EventID=5025 or
              (EventID &gt;= 5027 and EventID &lt;= 5030) or
              (EventID &gt;= 5032 and EventID &lt;= 5035) or
              EventID=5037 or EventID=5038 or
              (EventID &gt;= 5136 and EventID &lt;= 5142)
            )]]
          </Select>
          <Select Path="Security">
            *[System[(
              EventID=5144 or EventID=5145 or EventID=5168 or EventID=5178 or
              (EventID &gt;= 5376 and EventID &lt;= 5378) or
              EventID=5632 or EventID=5633 or EventID=6144 or EventID=6145 or
              EventID=6281 or EventID=6410 or EventID=6416 or
              (EventID &gt;= 6419 and EventID &lt;= 6424)
            )]]
          </Select>
        </Query>
        <Query Id="2" Path="Security">
          <!-- 4648 sauf taskhost.exe (agent) et taskhostw.exe (WEC-02 q9 corrigée) -->
          <Select Path="Security">
            *[System[(
              EventID=4648
            )]]
          </Select>
          <Suppress Path="Security">
            *[System[EventID=4648]] and
            *[EventData[Data[@Name='ProcessName']='C:\Windows\System32\taskhost.exe' or
                        Data[@Name='ProcessName']='C:\Windows\System32\taskhostw.exe' or
                        Data[@Name='ProcessName']='C:\Windows\SysWOW64\taskhost.exe']]
          </Suppress>
        </Query>
        <Query Id="3" Path="Security">
          <!-- 4657 seulement pour valeur créée / modifiée / supprimée (agent et WEC-01 q13) -->
          <Select Path="Security">
            *[System[(
              EventID=4657
            )]]
          </Select>
          <Suppress Path="Security">
            *[System[EventID=4657]] and
            *[EventData[Data[@Name='OperationType']!='%%1904' and
                        Data[@Name='OperationType']!='%%1905' and
                        Data[@Name='OperationType']!='%%1906']]
          </Suppress>
        </Query>
      </QueryList>

  windows_event_log/setup:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    # WEC : fusion Winlogbeat + WEC-01 q12 / WEC-02 q0,5,17,23,24,26,28
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="System">
          <Select Path="System">
            *[System[Provider[@Name='Service Control Manager'] and (
              EventID=7022 or EventID=7023 or EventID=7024 or EventID=7026 or
              EventID=7031 or EventID=7032 or EventID=7034 or EventID=7040 or
              EventID=7045
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Kernel-PnP'] and Level=3 and (
              EventID=219
            )]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Eventlog']]]
          </Select>
          <Select Path="System">
            *[System[Provider[@Name='Microsoft-Windows-Kernel-General'] and (
              EventID=12 or EventID=13
            )]]
          </Select>
          <Select Path="System">
            *[System[(
              EventID=16962 or EventID=16965 or EventID=16968 or EventID=16969
            )]]
          </Select>
          <!-- Winlogbeat (agent actuel), sans 4621 (journal Security) ; couvre aussi GroupPolicy et USER32 de WEC -->
          <Select Path="System">
            *[System[(
              EventID=41 or EventID=104 or EventID=1001 or EventID=1074 or
              EventID=1085 or EventID=1125 or EventID=1126 or EventID=1127 or
              EventID=1129 or EventID=6008 or
              (EventID &gt;= 7022 and EventID &lt;= 7024) or
              EventID=7045
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/windows_powershell:
    channel: Windows PowerShell
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/program_inventory:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/protected_user_dc:
    channel: Microsoft-Windows-Authentication/ProtectedUserFailures-DomainController
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/bits:
    channel: Microsoft-Windows-Bits-Client/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/capi2:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/kernel_pnp:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/powershell_operational:
    channel: Microsoft-Windows-PowerShell/Operational
    start_at: end
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark) : à la relance, reprise au
    #   dernier événement lu au lieu de la fin du journal (perte au plantage, 8.11)
    storage: file_storage/bookmarks
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/dsc:
    channel: Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_audit:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbclient_operational:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/smbserver_security:
    channel: Microsoft-Windows-SMBServer/Security
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/taskscheduler:
    # WEC : WEC-01 q5
    start_at: end
    storage: file_storage/bookmarks          # critique : curseur de lecture persistant
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TaskScheduler/Operational">
          <Select Path="Microsoft-Windows-TaskScheduler/Operational">
            *[System[Provider[@Name='Microsoft-Windows-TaskScheduler'] and (
              EventID=102 or EventID=106 or EventID=129 or EventID=141 or
              EventID=142 or EventID=200 or EventID=201
            )]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ts_remote:
    channel: Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/tpm:
    # CORRIGÉ : Microsoft-Windows-TPM-WMI est un fournisseur (pas un journal) qui écrit dans System :
    #   on lit System filtré sur ce fournisseur.
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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

  windows_event_log/windowsupdate:
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/firewall:
    channel: Microsoft-Windows-Windows Firewall With Advanced Security/Firewall
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/printservice:
    channel: Microsoft-Windows-PrintService/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/defender:
    # 2026-12-18 : journal CRITIQUE -> curseur de lecture persistant (bookmark), envoi synchrone (logs/critiques)
    storage: file_storage/bookmarks
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }   # résolution des SID depuis le poste
    # met en pause la lecture Windows si la file d'envoi (sending_queue) est pleine
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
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

  windows_event_log/application:
    # WEC : WEC-01 q14,21,22 / WEC-02 q11
    # NOUVEAU : aucun récepteur Application aujourd'hui
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Application">
          <Select Path="Application">
            *[System[Provider[@Name='MsiInstaller'] and (
              EventID=1022 or EventID=1033
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Application Error' or @Name='Application Hang'] and Level=2 and (
              EventID=1000 or EventID=1002
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Windows Error Reporting'] and Level=4 and (
              EventID=1001
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Audit-CVE'] and (
              EventID=1
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Microsoft-Windows-User Profiles Service'] and (
              EventID=1511 or EventID=1518
            )]]
          </Select>
          <Select Path="Application">
            *[System[Provider[@Name='Duo Security']]]
          </Select>
        </Query>
      </QueryList>

  windows_event_log/ts_lsm:
    # WEC : WEC-01 q26
    # NOUVEAU : ouvertures / fermetures de session RDP (21, 23, 24, 25…)
    channel: Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true

  windows_event_log/rdpclient:
    # WEC : WEC-01 q24
    # NOUVEAU : connexions RDP sortantes
    start_at: end
    event_data_format: map
    max_reads: 100
    poll_interval: 15s
    resolve_sids: { enabled: true, cache_size: 2000, cache_ttl: 15m }
    retry_on_failure: { enabled: true, initial_interval: 5s, max_interval: 60s, max_elapsed_time: 0 }
    include_log_record_original: true
    ignore_channel_errors: true
    query: |
      <QueryList>
        <Query Id="0" Path="Microsoft-Windows-TerminalServices-RDPClient/Operational">
          <Select Path="Microsoft-Windows-TerminalServices-RDPClient/Operational">
            *[System[(
              EventID=1024
            )]]
          </Select>
        </Query>
      </QueryList>

processors:
  # 2026-12-13 : ressource des métriques de flux (connecteur count/flow) : dataset otelflow (dashboard Grafana
  #   « Chaîne Windows : agent → Splunk »), envoyées à la gateway par l'exportateur des logs
  transform/flow:
    error_mode: ignore
    metric_statements:
      - context: resource
        statements:
          - set(attributes["data_stream.dataset"], "otelflow")
          - delete_key(attributes, "tags")
  # 2026-12-04 : processeur « attributes » supprimé. Ses valeurs sont fixes pour le poste : elles décrivent
  #   l'émetteur, pas l'événement. tags et environment sont passés dans resource/agent (une fois
  #   par lot au lieu d'une fois par événement) ; host.name et agent.type y étaient déjà (doublons retirés).
  #   Dans Elasticsearch (relais) : resource.attributes.tags… au lieu de attributes.tags…


  # 2026-12-18 : processeur attributes/elasticsearch RETIRÉ (data_stream.*, event.dataset) : la destination
  #   Elasticsearch est décidée par Logstash (pool1-gw_kafka_in), plus par l'agent ni par la gateway.

  # Émetteur (attributs de RESSOURCE, communs à tous les événements du poste) : identité du poste et de l'agent,
  #   classification. La gateway lit host.name et agent.* ici.
  resource/agent:
    attributes:
      - { key: host.name,       value: "${env:COMPUTERNAME}",               action: upsert }
      - { key: agent.type,      value: otelcol-contrib,                      action: upsert }
      - { key: agent.name,      value: "${env:COMPUTERNAME}",               action: upsert }
      # 2026-12-18 : agent.id propre au poste = host.id (MachineGuid, posé par resource_detection) ; avant : valeur fixe
      - { key: agent.id,        from_attribute: host.id,                     action: upsert }
      - { key: agent.version,   value: 0.167.0,                              action: upsert }
      - { key: tags,            value: "GDPR,GDPR_DP0",                      action: insert }   # ⚠ « DP0 » (zéro) ou « DPO » (lettre) ?
      - { key: environment,     value: "DEV",                                action: insert }
      # 2026-12-18 : localisation (collecte multi-régions). Valeurs par variables d'environnement du poste (GPO / MSI) :
      #   OTEL_REGION (code région, ex. eu-west), OTEL_COUNTRY (code pays ISO, ex. FR) ; lab par défaut : lab / FR.
      - { key: host.region,     value: "${env:OTEL_REGION:-lab}",            action: upsert }
      - { key: host.country,    value: "${env:OTEL_COUNTRY:-FR}",            action: upsert }
      - { key: agent.region,    value: "${env:OTEL_REGION:-lab}",            action: upsert }

  # 2026-12-18 : processeur batch RETIRÉ : il confirmait la réception avant l'envoi (bookmark avancé, lot perdu au
  #   plantage). Les lots sont faits dans la file de l'exportateur otlp_http/gw_a (sending_queue.batch).

  # 2026-12-18 (captures) : limite mémoire stricte pour ne jamais impacter le poste
  memory_limiter:
    check_interval: 1s
    limit_mib: 384                # plafond dur pour tout le processus otelcol
    spike_limit_mib: 64           # rejet temporaire (backpressure) dès 320 Mio (384 - 64)

  # 2026-12-18 (captures) : détection de l'OS et du nom DNS/NetBIOS du poste. Placé AVANT resource/agent, qui
  #   impose ensuite host.name = COMPUTERNAME (même nom qu'avant : event_uid et host Splunk inchangés).
  resource_detection:            # nom actuel (« resourcedetection » : ancien nom, déprécié en 0.166)
    detectors: [system, env]
    # 2026-12-18 : host.id = identifiant unique de la machine (MachineGuid sous Windows) : distingue deux postes de
    #   même nom (plusieurs régions) ; repris dans agent.id par resource/agent
    system:
      resource_attributes:
        host.id: { enabled: true }

  filter/security:
    error_mode: ignore

    logs:
      log_record:

        # 2026-12-11 : règles réécrites sur le body (champs décodés par le récepteur) au lieu du XML
        #   (attributes["log.record.original"]). Test windows/agent-test/filter-compare : les règles XML
        #   - 4 et 5 ne supprimaient JAMAIS rien : Windows écrit <Data Name='TargetUserName'> (guillemets simples) ;
        #   - 2 supprimait aussi un 4688 dont seule la LIGNE DE COMMANDE cite brkrprcs64.exe, et laissait passer
        #     le chemin en majuscules ; un <EventID Qualifiers='0'> ou l'absence de XML les rendaient inopérantes.
        #   Sur le body : 10 cas pièges sur 10 corrects, coût CPU négligeable (XML : +5,5 µs par événement).
        #   « \\z » = fin du texte (« $$ » serait réduit à « $ » par le collecteur).

        # 2 - DROP 4688 + SYMANTEC : nom du NOUVEAU processus, fin du chemin, sans distinction de casse.
        #   Reste ici : le chemin contient le numéro de version de Symantec, une requête Windows ne compare
        #   que des valeurs exactes (ni regex, ni « contient »).
        - body["event_id"]["id"] == 4688 and IsMatch(body["event_data"]["NewProcessName"], "(?i)\\\\brkrprcs64\\.exe$")

        # 3 - DROP 4648 + TASKHOST : déplacée le 2026-12-04 dans la requête du récepteur windows_event_log/security
        #   (<Suppress> sur ProcessName).

        # 4 - DROP 4624 MACHINE ACCOUNT : TargetUserName finit par $ (impossible dans une requête Windows).
        - body["event_id"]["id"] == 4624 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

        # 5 - DROP 4799 MACHINE ACCOUNT
        - body["event_id"]["id"] == 4799 and IsMatch(body["event_data"]["TargetUserName"], "\\$\\z")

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

  # 2026-12-07 : transform/snr de retour sur l'AGENT (la gateway ne fait plus que relayer, otel-gateway/gateway.yaml).
  #   Ligne au format Snare MSWinEventLog (15 champs séparés par des tabulations) + host.name, log.channel, event.code,
  #   event.provider, event.record_id, event.keywords. Lit le body décodé par le récepteur (pas le XML brut).
  #   Seulement pour les événements Windows (conditions). Valeurs de secours en cascade : chaque « set … where X == nil »
  #   ne s'applique que si les précédents n'ont rien trouvé ; cache = mémoire de travail, non exportée.
  # 2026-12-18 : transform/snr remplacé par transform/snare (captures d'écran). Ligne Snare (15 champs, tabulation) :
  #   1 poste, 2 MSWinEventLog, 3 criticité, 4 journal, 5 n° d'enregistrement, 6 date, 7 EventID, 8 source,
  #   9 DOMAINE\utilisateur (TargetUserName, sinon SubjectUserName), 10 N/A, 11 type d'événement (keywords),
  #   12 ordinateur, 13 catégorie (tâche), 14 (vide), 15 message. Valeur absente : « - ».
  transform/snare:
    error_mode: ignore
    log_statements:
      - context: log
        conditions:
          - IsMap(body) and body["channel"] != nil and body["event_id"] != nil
        statements:
          # Dates dans cache
          - set(cache["date2"], FormatTime(time, "%a %b %e %H:%M:%S %Y")) where time_unix_nano > 0
          - set(cache["date2"], FormatTime(observed_time, "%a %b %e %H:%M:%S %Y")) where cache["date2"] == nil
          - set(cache["date2"], FormatTime(Time(body["system_time"], "%Y-%m-%dT%H:%M:%S.%fZ"), "%a %b %d %H:%M:%S %Y")) where IsMap(body) and IsString(body["system_time"])

          # message : texte rendu, sinon message brut ; tabulations et retours à la ligne -> une espace
          - set(cache["message"], body["rendering_info"]["message"]) where IsString(body["rendering_info"]["message"])
          - set(cache["message"], body["message"]) where cache["message"] == nil and IsString(body["message"])
          - replace_pattern(cache["message"], "[\\r\\n\\t]+", " ") where cache["message"] != nil

          # Extraction et valeurs par défaut dans cache
          - set(cache["computer"], body["computer"])
          - set(cache["computer"], "-") where cache["computer"] == nil
          - set(cache["channel"], body["channel"]) where body["channel"] != nil
          - set(cache["channel"], "-") where cache["channel"] == nil
          - set(cache["recordid"], String(body["record_id"])) where body["record_id"] != nil
          - set(cache["recordid"], "-") where cache["recordid"] == nil
          - set(cache["eventid"], String(body["event_id"]["id"])) where body["event_id"]["id"] != nil
          - set(cache["eventid"], "-") where cache["eventid"] == nil
          - set(cache["provider"], body["provider"]["name"]) where body["provider"]["name"] != nil
          - set(cache["provider"], "-") where cache["provider"] == nil

          # 1. Priorité à rendering_info.keywords (premier élément si liste, sinon valeur directe), puis keywords
          - set(cache["keywords"], body["rendering_info"]["keywords"][0]) where IsList(body["rendering_info"]["keywords"]) and Len(body["rendering_info"]["keywords"]) > 0
          - set(cache["keywords"], body["rendering_info"]["keywords"]) where IsString(body["rendering_info"]["keywords"])
          - set(cache["keywords"], body["keywords"][0]) where cache["keywords"] == nil and IsList(body["keywords"]) and Len(body["keywords"]) > 0
          - set(cache["keywords"], body["keywords"]) where cache["keywords"] == nil and IsString(body["keywords"])
          - set(cache["keywords"], "-") where cache["keywords"] == nil

          # 1. Priorité au texte rendu de la tâche (ex : « Logon ») ; nom de tâche du récepteur parfois faux : 9.23
          - set(cache["task"], body["rendering_info"]["task"]) where IsMap(body["rendering_info"]) and IsString(body["rendering_info"]["task"]) and body["rendering_info"]["task"] != ""
          - set(cache["task"], String(body["task"])) where cache["task"] == nil and body["task"] != nil and String(body["task"]) != "" and String(body["task"]) != "0"
          - set(cache["task"], "-") where cache["task"] == nil

          # Utilisateur : 1. couple Target (utilisateur cible)
          - set(cache["domain"], body["event_data"]["TargetDomainName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          - set(cache["user"], body["event_data"]["TargetUserName"]) where IsMap(body) and IsMap(body["event_data"]) and IsString(body["event_data"]["TargetUserName"]) 
            and body["event_data"]["TargetUserName"] != "-" and body["event_data"]["TargetUserName"] != ""
          # 2. Repli sur le couple Subject (utilisateur émetteur) UNIQUEMENT si cache["user"] est encore vide
          - set(cache["domain"], body["event_data"]["SubjectDomainName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          - set(cache["user"], body["event_data"]["SubjectUserName"]) where cache["user"] == nil and IsMap(body) and IsMap(body["event_data"]) 
            and IsString(body["event_data"]["SubjectUserName"]) and body["event_data"]["SubjectUserName"] != "-" and body["event_data"]["SubjectUserName"] != ""
          # 3. Valeur par défaut « - » si aucun utilisateur valide n'a été trouvé
          - set(cache["domain"], "-") where cache["domain"] == nil or cache["domain"] == ""
          - set(cache["user"], "-") where cache["user"] == nil or cache["user"] == ""

          # 4. Écriture finale dans body
          - set(body["user.domain"], cache["domain"])
          - set(body["user.name"], cache["user"])
          - set(attributes["date2"], cache["date2"])
          - set(body["keywords"], cache["keywords"]) where cache["keywords"] != nil
          # 2026-12-18 : message complet (texte rendu en priorité), sans retours à la ligne ni tabulations, dans le body
          #   (fait jusqu'ici par la gateway ; le body.message du récepteur est coupé pour Security)
          - set(body["message"], cache["message"]) where cache["message"] != nil and cache["message"] != ""

          # Champs de l'événement en attributs (lus par la gateway : event_uid, comptage par journal, Splunk)
          - set(attributes["host.name"],       cache["computer"])
          - set(attributes["event.channel"],     cache["channel"])
          - set(attributes["event.code"],      cache["eventid"])
          - set(attributes["event.provider"],  cache["provider"])
          - set(attributes["event.record_id"], cache["recordid"])
          - set(attributes["event.keywords"],  cache["keywords"])

          # Empreinte de l'événement event.fingerprint (même formule que la gateway, 3.6 ; event_fingerprint avant le 18/12)
          - set(attributes["event.fingerprint"], SHA256(Concat(["|[attributes][event.record_id]|", String(cache["recordid"]), "|[attributes][log.channel]|", String(cache["channel"]), "|[body][structured][system_time]|", String(body["system_time"]), "|[resource][attributes][host.name]|", String(resource.attributes["host.name"]), "|"], ""))) where cache["recordid"] != "-" and cache["channel"] != "-" and IsMap(body) and body["system_time"] != nil and resource.attributes["host.name"] != nil

          # Écriture unique dans attributes["snr"] pour le transport OTLP vers la gateway
          - set(attributes["snr"], Concat([String(cache["computer"]), "MSWinEventLog", "1", String(cache["channel"]), String(cache["recordid"]), String(cache["date2"]), String(cache["eventid"]), String(cache["provider"]), Concat([String(cache["domain"]), "\\", String(cache["user"])], ""), "N/A", String(cache["keywords"]), String(cache["computer"]), String(cache["task"]), "", cache["message"]], "\t"))

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. Exporters, extensions et télémétrie de l'agent du lab.
# 2026-12-07 : une seule gateway (architecture retenue) ; la gateway B (Logstash HTTP) est abandonnée :
#   otlp_http/gw_a -> otel-gateway:4318 (HTTPS) -> Kafka (windows-eventlog) -> Logstash -> logs-windowseventlogreceiver_gw_kafka.otel-default
# TLS côté serveur (CA du lab) + jeton bearer (C:\otelcol-contrib\gw.token), aucun certificat client.
# filter/usbhub3 reste désactivé (sa 1re règle viderait un pipeline commun).
# ============================================================================================================
# 2026-12-13 : événements ENVOYÉS à la gateway, par journal (event.channel, posé par transform/snare) ; les événements
#   LUS par journal viennent de la télémétrie interne (otelcol_receiver_accepted_log_records par récepteur).
connectors:
  count/flow:
    logs:
      otelflow.agent.sent_log_records:
        description: Événements transmis à l'exportateur vers la gateway, par journal
        attributes:
          - key: event.channel            # 2026-12-18 : log.channel renommé event.channel
            default_value: inconnu

extensions:
  # 2026-12-18 (captures) : persistance du curseur de lecture Windows (bookmarks) des 7 journaux critiques, SEULE
  #   écriture disque de l'agent (la file d'envoi est en mémoire). Remplace file_storage/agent. Captures : D:\otel165\data\queue.
  file_storage/bookmarks:
    directory: C:\otelcol-contrib\data\queue
    create_directory: true
    compaction:
      on_start: true
      on_rebound: true            # indispensable sur les portables qui redémarrent rarement
      directory: C:\otelcol-contrib\data\queue\compaction
  bearertokenauth/gw:
    scheme: Bearer
    filename: C:\otelcol-contrib\gw.token

exporters:
  # 2026-12-18 : exportateur debug RETIRÉ (agent-gw.log atteignait 803 Mo). Pour inspecter de nouveau les événements,
  #   le remettre ici et dans les pipelines logs :
  #   debug: { verbosity: detailed, sampling_initial: 20, sampling_thereafter: 100 }
  # 2026-12-11 : OTLP HTTP au lieu de gRPC. En gRPC, la gateway refuse tout message de plus de 4 Mio (ResourceExhausted,
  #   erreur permanente : le lot entier est abandonné sans nouvel essai) ; un lot de ~60 événements 4104 (ScriptBlockText)
  #   suffisait à perdre aussi les autres événements du lot. En HTTP, la limite côté gateway est max_request_body_size.
  otlp_http/gw_a:
    endpoint: https://192.168.139.138:4318          # le chemin /v1/logs est ajouté par l'exportateur
    tls: &tls
      ca_file: C:\otelcol-contrib\ca.crt
      server_name_override: otel-gateway.orb.local
    auth: { authenticator: bearertokenauth/gw }
    compression: zstd
    # 2026-12-18 : UN SEUL exportateur pour tous les journaux. File en RAM uniquement (aucune écriture disque),
    #   plafonnée à 100 Mio (données en attente, non compressées), lots de 500 à 1 000 événements faits DANS la file.
    #   wait_for_result : chaque récepteur attend que SON lot soit confirmé par la gateway (après écriture dans Kafka)
    #   avant de lire la suite -> le bookmark n'avance qu'une fois l'envoi fait : rien n'est perdu au plantage
    #   (reprise au bookmark, doublons possibles). Les lectures de plusieurs récepteurs sont regroupées dans un même
    #   envoi HTTP. File pleine ou gateway en panne : lecture en pause (retry_on_failure des récepteurs), les événements
    #   restent dans le journal Windows (à agrandir par GPO).
    sending_queue:
      enabled: true
      wait_for_result: true
      block_on_overflow: true      # file pleine : le récepteur attend une place (reprise immédiate) au lieu d'un refus
      sizer: bytes
      queue_size: 104857600        # 100 Mio
      num_consumers: 4
      batch:
        flush_timeout: 1s          # envoi au plus tard 1 s après le premier événement en attente
        min_size: 500
        max_size: 1000
        sizer: items
    retry_on_failure: { enabled: true, max_elapsed_time: 0 }

service:
  extensions: [file_storage/bookmarks, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [memory_limiter, resource_detection, filter/security, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # logs/usbhub3 : désactivé (voir windows_event_log/usbhub3)
    logs/autres:
      receivers:
        - windows_event_log/system   # critique (bookmark)
        - windows_event_log/windows_powershell   # critique (bookmark)
        - windows_event_log/powershell_operational   # critique (bookmark)
        - windows_event_log/taskscheduler   # critique (bookmark)
        - windows_event_log/ts_remote   # critique (bookmark)
        - windows_event_log/defender   # critique (bookmark)
        - windows_event_log/setup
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
        - windows_event_log/dsc
        - windows_event_log/smbserver_audit
        - windows_event_log/smartcard
        - windows_event_log/smbclient_operational
        - windows_event_log/smbclient_security
        - windows_event_log/smbserver_security
        - windows_event_log/tpm
        - windows_event_log/windowsupdate
        - windows_event_log/wmi
        - windows_event_log/firewall
        - windows_event_log/printservice
        - windows_event_log/application
        - windows_event_log/ts_lsm
        - windows_event_log/rdpclient
      processors: [memory_limiter, resource_detection, resource/agent, transform/snare]   # lots : file de l'exportateur
      exporters: [otlp_http/gw_a, count/flow]
    # 2026-12-13 : comptage du flux (connecteur count/flow) -> gateway (/v1/metrics) -> Elasticsearch (otelflow)
    metrics/flow:
      receivers: [count/flow]
      processors: [transform/flow]
      exporters: [otlp_http/gw_a]
    # 2026-12-18 (captures) : télémétrie interne de l'agent (récepteur local 4319) -> gateway -> Elasticsearch
    metrics/internal:
      receivers: [otlp/internal]
      processors: [memory_limiter]
      exporters: [otlp_http/gw_a]
  telemetry:
    # 2026-12-13 : télémétrie interne envoyée à Elasticsearch par les gateways (intégration Kibana « OpenTelemetry
    #   Collector Internal Telemetry », dataset collectortelemetry) : événements lus, envoyés, en échec, file, mémoire.
    resource:
      attributes:
        - { name: data_stream.dataset, value: collectortelemetry }
        - { name: host.name, value: "${env:COMPUTERNAME}" }
        - { name: service.instance.id, value: "${env:COMPUTERNAME}" }
    logs:
      level: info
    metrics:
      level: normal          # 2026-12-13 : basic -> normal (taille de la file d'envoi, détail par composant)
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8899
        # 2026-12-18 (captures) : vers le récepteur local otlp/internal (127.0.0.1:4319) ; la gateway la reçoit par
        #   l'exportateur des logs (TLS + jeton), pipeline metrics/internal
        - periodic:
            interval: 60000
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: http://127.0.0.1:4319
```

### 7.21 Rejeu des filtres sur le poste — `windows/agent-test/replay-queries-admin.ps1`

```powershell
# Rejoue avec Get-WinEvent -FilterXml les requêtes des récepteurs windows_event_log d'une variante de l'agent
# (C:\elk\<variante>-queries.json, généré sur le Mac) : la requête est-elle acceptée par Windows ? trouve-t-elle des événements ?
# Pour Security, la 1re requête de l'agent est aussi rejouée Query par Query (Suppress compris).
# À lancer dans un PowerShell « Exécuter en tant qu'administrateur » (Security, CAPI2, SMB ne sont pas lisibles sinon) :
#
#   powershell -ExecutionPolicy Bypass -File C:\elk\replay-queries-admin.ps1 -Json C:\elk\fusion-queries.json
#
# Résultat affiché et écrit dans C:\elk\replay-queries-report.txt
param([string]$Json = 'C:\elk\fusion-queries.json')
$ErrorActionPreference = 'Continue'
$qs = Get-Content $Json -Raw -Encoding UTF8 | ConvertFrom-Json
$out = New-Object System.Collections.Generic.List[string]
$out.Add("variante : $Json  ($(Get-Date -Format s))")
function Test-Q($name, [xml]$x) {
  try {
    $e = @(Get-WinEvent -FilterXml $x -MaxEvents 200 -ErrorAction Stop)
    $ids = ($e | Group-Object Id | Sort-Object Count -Descending | Select-Object -First 8 | ForEach-Object { "$($_.Name)x$($_.Count)" }) -join ' '
    "{0,-30} OK      {1,3} evt (sur 200 max) : {2}" -f $name, $e.Count, $ids
  } catch {
    $m = $_.Exception.Message
    if ($m -match 'No events were found') { "{0,-30} OK      aucun événement correspondant" -f $name }
    else { "{0,-30} ERREUR  {1}" -f $name, $m }
  }
}
foreach ($q in $qs) {
  $x = [xml]$q.q
  $out.Add((Test-Q $q.r $x))
  # requêtes à plusieurs <Query> (security) : chacune séparément
  $sub = @($x.QueryList.Query)
  if ($sub.Count -gt 1) {
    foreach ($s in $sub) {
      $one = [xml]"<QueryList>$($s.OuterXml)</QueryList>"
      $out.Add((Test-Q ("  $($q.r) Query $($s.Id)") $one))
    }
  }
}
$out | Tee-Object -Variable shown | Out-Null
$shown
Set-Content C:\elk\replay-queries-report.txt $out -Encoding UTF8
"(rapport : C:\elk\replay-queries-report.txt)"
```

---

## 8. Tests et résultats

Les sections 8.1 à 8.5 viennent du **test A/B du 01/12** (gateway A par Kafka, gateway B par Logstash HTTP, gateway en mode Winlogbeat). Elles ont conduit à retenir A ; la gateway B a été abandonnée le 07/12.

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

### 8.7 Architecture retenue sur le cluster recréé (07/12)

| Vérification | Résultat |
|---|---|
| Agent (un exportateur, `snr` sur l'agent) | 98 événements lus, 98 envoyés, aucun échec |
| Gateway (fichier unique) | relais, `labels.otel_gateway: otel-gateway` |
| Kafka | messages visibles dans Redpanda Console |
| Elasticsearch (cluster neuf) | documents indexés, ligne `snr` de 15 champs, **0 refusé**, retard Kafka nul |

### 8.8 Essais d'encodage et messages bruts (07/12)

| Étape | Résultat |
|---|---|
| Gateway en `otlp_json` sans passthrough | 1 message Kafka = 1 lot (41 événements) ; 24 documents « lot » dans le data stream `.otel` |
| Gateway en `raw` sans passthrough | 444 documents refusés (alias `message`), interruption du flux win11 |
| Retour à `raw` + passthrough | 242 documents en quelques minutes, 0 refus |
| Traitement Logstash des messages bruts, puis republication des 462 événements de l'essai | 462 indexés dans `logs-windows.gw_kafka_raw-default`, 0 refus, `@timestamp` = heure de l'événement |

### 8.9 Test des récepteurs et du filtre (11/12)

**Méthode.** `windows/agent-test/` :
1. `gen-spec.py` lit la config de l'agent : pour chaque récepteur, canaux, requête, EventID autorisés (plages développées), `<Suppress>` ;
2. `test-receivers-admin.ps1` (VM, administrateur) applique la config, active TaskScheduler **avant** la relance de l'agent, puis :
   - contrôles statiques : journal présent et actif, requête acceptée par Windows et rejouée sur l'historique, EventID présents dans le journal mais écartés par la requête ;
   - actions qui provoquent les événements : politique d'audit, compte local créé / modifié / ajouté à un groupe / supprimé, connexions (bonne et mauvaise), processus ordinaire, faux `brkrprcs64.exe`, `cmd.exe` dont la ligne de commande cite `brkrprcs64.exe`, valeur de registre auditée créée / modifiée / supprimée, service, tâche planifiée, règle de pare-feu, PowerShell, **script de 3,4 Mo** (~300 événements 4104) ;
   - relevé de tous les événements écrits depuis le début, nettoyage, restauration de l'audit et de TaskScheduler ;
3. `analyse.py` calcule pour chaque événement le sort attendu (requête, `<Suppress>`, `filter/security`) et le compare à sa présence dans Elasticsearch (`attributes.log.channel` + `attributes.event.record_id`).

**1er passage (config d'origine, gRPC) : 266 conformes, 135 écarts.**

| Écart | Nombre | Cause |
|---|---|---|
| PowerShell 4104 / 4100 / 600…, WMI, Firewall absents | 127 | 2 lots de 58 et 69 événements refusés par la gateway : `ResourceExhausted … larger than max 4194304` (gRPC), erreur permanente, lot abandonné par l'agent (9.16) |
| TaskScheduler absent | 8 | journal activé pendant le test, après le démarrage de l'agent (9.18) |
| Security 4625, 4699, 4724, 4726, 4728, 4729, 4732, 4733, 4738, 4907 ; System 7045 | – | non pris par les requêtes (conforme à la config, mais attendus par le SOC) |
| Règle 2 | – | 4688 de `cmd.exe` supprimé parce que sa ligne de commande cite `brkrprcs64.exe` |

**Filtre sur le XML ou sur le body** (`filter-compare/`, deux pipelines alimentés par les mêmes enregistrements) :

| Cas | XML (`log.record.original`) | body |
|---|---|---|
| 10 cas pièges (guillemets simples, `Qualifiers`, majuscules, ligne de commande, autre champ finissant par `$`, sans XML) | 5 erreurs | **10 corrects** |
| 973 vrais événements win11 | mêmes décisions | mêmes décisions |
| Coût CPU (3 × 48 650 événements, 1 cœur) | +5,5 µs par événement | ≈ 0 |
| Volume | le XML fait 31 % de chaque message Kafka (814 messages mesurés) | – |

**2e passage (config corrigée, OTLP HTTP) : 413 conformes sur 413, 0 écart.**

| Vérification | Résultat |
|---|---|
| Security 4625, 4699, 4724, 4726, 4728, 4729, 4732, 4733, 4738, 4907 ; System 7045 | présents |
| TaskScheduler 106, 129, 141, 200, 201 | présents ; 100, 102, 110, 140, 325 écartés par la requête |
| Script de 3,4 Mo : 282 événements 4104 | tous présents ; gateway : 0 refus HTTP |
| Règle 2 : faux `brkrprcs64.exe` / `cmd.exe` qui le cite | supprimé / **gardé** |
| `<Suppress>` 4648 `taskhost.exe` et 4657 hors `%%1904/1905/1906` | conformes |
| Requête Security (136 EventID) | acceptée par Windows ; 4616 désormais pris |

**`<Suppress>` 4657 vérifié par des événements écrits (11/12).** Faute de vraie écriture de registre auditée à la demande, 6 événements ont été écrits avec `New-WinEvent` (copie de 4104 portant le texte `elk-suppress-test-142001`) et passés dans la même structure de requête XPath : 6/6 décisions conformes. Le test valide la structure `<Suppress>` (opérateurs, `%%1904/1905/1906`), pas des événements 4657 réels de Security (que `New-WinEvent` ne peut pas écrire).

**Restent écartés par les requêtes (choix de la config d'origine) :** Security 5379/5382 (lecture du gestionnaire d'identifiants, bruyant), et des EventID de CodeIntegrity, Defender, NetworkProfile, Kernel-PnP, WindowsUpdate, SMBClient. **Journaux désactivés sur la VM :** CAPI2, Dhcp, DriverFrameworks, LSA, PrintService, ProtectedUser-DC, TaskScheduler : à activer par GPO, avant le démarrage de l'agent.

### 8.10 HAProxy et gateways : charge et pannes (11/12)

`loadtest.py` (7.15) : lots réels rejoués vers HAProxy, chaque événement numéroté ; on compte dans Kafka et dans Elasticsearch les événements **manquants** et **en double**. Une passe = 22 884 événements × `--repeat`.

**Gateway tuée (SIGKILL) en pleine charge, 2 gateways :**

| Gateway | Envoyés | Kafka / ES | Manquants | Doublons |
|---|---|---|---|---|
| avec `batch` + `sending_queue` (montage d'avant) | 68 652 | 65 937 | **2 715** | 0 |
| **réponse après écriture Kafka** (en place) | 68 652 | 68 652 | **0** | 1 020 |

Avec `batch`, la gateway répondait 200 dès la mise en lot : tout ce qui était en mémoire au moment du SIGKILL était perdu, sans que l'agent le sache. Sans `batch` ni file, l'agent n'a de réponse qu'après l'écriture dans Kafka ; une requête interrompue est rejouée (par HAProxy ou par l'agent) : **pas de perte, mais des doublons** (événements écrits dans Kafka dont la réponse n'est pas arrivée).

**Pannes, 3 gateways, montage en place :**

| Panne | Durée | Envoyés | Manquants | Doublons Kafka / ES | Observations |
|---|---|---|---|---|---|
| gateway 1 tuée, 8 connexions | 10 s | 91 536 | **0** | 523 / 523 | 15 requêtes redistribuées par HAProxy, 3 réponses 502 réessayées ; gw2 et gw3 ont pris la charge |
| Kafka arrêté | 90 s | 45 768 | **0** | 309 / 520 | les gateways répondent en erreur, l'agent réessaie ; reprise automatique |
| HAProxy arrêté | 60 s | 22 884 | **0** | 1 064 / 1 064 | agent : 32 connexions refusées, réessayées ; envoi étalé sur 72 s |
| Logstash de logstash-1 tué | 60 s | 45 768 | **0** | 0 / **1 624** | relecture Kafka des offsets non validés (file mémoire de `pool1-gw_kafka_in`) |
| `memory_limiter` à 120 Mio, 12 connexions | – | 45 768 | **0** | 0 / 0 | 9 715 événements refusés (503) puis réessayés ; mémoire max 207 Mio par gateway |
| Elasticsearch : es02 et es03 arrêtés | 120 s | 22 884 | **375 (ES)** | 0 / 0 | Kafka complet ; **500 documents au failure store** (`security_exception`), voir 9.22 |
| quota producteur Kafka (`kafka-slow`) | – | – | – | – | **non concluant** (le quota n'a pas freiné les gateways) ; quota retiré |

**Débit et ressources :** 3 500 à 5 000 événements/s acceptés par HAProxy et les gateways sur le lab ; HAProxy 8 à 11 Mio ; chaque gateway 130 à 210 Mio en charge.

**Bilan :** de l'agent à Kafka, et de Kafka à Elasticsearch, la chaîne est **« au moins une fois »** : aucune perte sur panne d'un composant intermédiaire, des doublons à chaque reprise. Elasticsearch : les doublons disparaissent avec un `_id` déterministe (`document_id`, 13). Splunk n'a pas d'équivalent (pas d'écriture idempotente) : dédoublonner avant Splunk ou à la recherche (`dedup event_uid`).

### 8.11 Plantage de l'agent pendant une rafale (11/12)

`agent-crash-admin.ps1` (7.16) : script PowerShell de 3,4 Mo (~300 événements 4104), agent tué 1,5 s après le début, relancé 10 s après la fin, puis 15 événements de contrôle.

| Période | Événements | Dans Elasticsearch |
|---|---|---|
| rafale, avant et pendant l'arrêt (RecordId 3894–4246) | 353 | **0** |
| agent arrêté (4247–4267) | 21 | **0** |
| après la relance (contrôle) | 15 | 15 |
| **Total** | **389** | **15 (374 perdus)** |

**Causes :**
1. le processeur `batch` de l'agent garde en mémoire des événements déjà lus : perdus au plantage ;
2. `start_at: end` **sans signet** : à la relance, le récepteur repart de la fin du journal et ne relit pas ce qui a été écrit pendant l'arrêt. La file sur disque (`sending_queue` + `file_storage`) ne protège que ce qui a déjà quitté le `batch`.

**Correction préparée, non appliquée** (config candidate validée) : `storage: file_storage/agent` sur chaque récepteur (signet : à la relance, reprise au dernier événement lu), processeur `batch` retiré au profit de `sending_queue.batch` de l'exportateur (lot constitué dans la file persistée). Le test est à refaire après application. **18/12 :** remplacé par bookmark + file en mémoire avec `wait_for_result` ; résultat en 8.13.

### 8.12 Chaîne complète jusqu'à Splunk (11/12)

Événements Splunk du test supprimés, puis test des récepteurs (8.9) relancé : win11 → HAProxy → gateways → Kafka → Logstash → **Splunk**. `analyse.py` calcule l'`event_uid` de chaque événement attendu (même empreinte que Logstash) et cherche dans Splunk `index=windows_snare | stats count by event_uid`.

| Vérification | Résultat |
|---|---|
| Événements du test (18 actions) | 651 |
| Elasticsearch | 651 conformes, 0 écart |
| **Splunk** | **651 conformes (gardé = 1 exemplaire, écarté = absent), 0 écart, 0 doublon** |
| Premier passage | événements PowerShell 4104 absents de Splunk : HEC répondait 400 (9.21) ; corrigé, puis republiés depuis Elasticsearch |

**Champs Snare après le passage aux vraies valeurs :** date, utilisateur et type de SID corrects (par exemple `SYSTEM` / `Well Known Group`, `elk` / `User`, `N/A` pour les événements d'audit Security). **Catégorie fausse** pour une partie des événements (un 4624 en « Process Creation », un 600 en « Engine Lifecycle » au lieu de « Provider Lifecycle ») : défaut du récepteur, 9.23.

### 8.13 Fiabilité de l'agent et des gateways, 0.167 et passthrough (18/12, soir)

Méthode côté agent : liste des événements écrits par Windows dans les 7 journaux critiques (journal, `RecordId`, EventID), comparée à Elasticsearch (`event.channel`, `event.record_id`) et à Splunk (`channel`, `record_id`). Les événements que les requêtes XPath écartent volontairement (System, Defender) sont retirés des attendus.

| Test (agent) | Version | Attendus | ES / Splunk | Perdus | Doublons |
|---|---|---|---|---|---|
| Vraie coupure réseau de la VM (DHCP VMware bloqué, ~20 min), puis redémarrage de la VM | 0.166 | 573 | 498 / 498 | **75** (PowerShell, écrits au début de la coupure) | 0 |
| HAProxy arrêté, agent relancé (application de la config) puis tué (`agent-outage-crash-admin.ps1`) | 0.166 | 656 | 480 / 480 | **176** (une lecture par journal à chacun des 2 arrêts) | 0 |
| HAProxy arrêté, agent tué puis relancé | **0.167** | 696 | 628 / 628 | **61** (première lecture après le début de la panne) | 0 |

Dans les trois cas, les événements écrits **après** la première lecture bloquée (dont les 160 de la rafale de test) sont tous arrivés : non lus, ils ont été relus après la relance. Ce qui est perdu, c'est la lecture que le récepteur tenait au moment de l'arrêt, son bookmark ayant déjà avancé (9.27). Sans arrêt de l'agent, la panne seule n'a rien coûté : la file s'est vidée au retour de la gateway (1,9 puis 9,3 Mo en attente pendant la coupure).

| Test (gateways, `loadtest.py`, 2 × 22 884 événements) | Envoyés | Kafka / ES | Manquants | Doublons | Observations |
|---|---|---|---|---|---|
| Gateway 2 tuée (SIGKILL), file persistante, 0.167 | 45 768 | 45 768 / 45 768 | 0 | **0** | 3 requêtes redistribuées ; mode synchrone (11/12) : 523 à 1 020 doublons |
| Kafka arrêté 90 s, file persistante, 0.167 | 45 768 | 45 768 dans ES | 0 | **0** | agents jamais bloqués (0 nouvel essai, réponse p50 0,59 s) ; files de 40 à 55 Mo par gateway, vidées au retour de Kafka |
| Gateway 2 tuée, **HAProxy en passthrough** | 45 768 | 45 768 / 45 768 | 0 | **0** | 2 reconnexions de l'agent ; la gateway relancée ne reçoit rien (répartition par connexion) |

Sur le test « Kafka arrêté », `loadtest.py` a d'abord affiché « PERTES » (13 836 absents de Kafka, 3 681 de l'index) : il compte une minute après la dernière progression, pendant que les files des gateways se vidaient encore (attente des nouveaux essais). Recompté quelques minutes plus tard : 45 768 / 45 768, 0 doublon.

Pendant ces tests, Logstash (logstash-1) a planté (`OutOfMemoryError`, tas de 512 Mo, à partir de l'entrée Beats `pool1-winlog_in`) : rien de perdu, les événements attendaient dans Kafka et ont été lus après la relance.

### 8.14 Test de charge et dimensionnement pour 65 000 postes (18/12)

**Outils** (scripts du jour, hors dépôt) : générateur parallèle sur le Mac (vrais lots OTLP JSON marqués `loadtest.run`, plusieurs processus, connexions TLS persistantes vers HAProxy) ; test de connexions (K agents simulés, connexion TLS persistante chacun, un petit lot toutes les 10 s) ; CPU de chaque service mesuré par systemd (`CPUUsageNSec`), mémoire par `ps`. `replay.py` seul (un processus Python sur la machine des gateways) plafonnait à ~1 100 évts/s : il mesurait le client, pas les gateways.

**Défaut trouvé et corrigé** (9.29) : l'exportateur `elasticsearch/telemetry` (comptage `count/flow`) bloquait les requêtes des agents.

| Mesure | Avant correction | Après |
|---|---|---|
| Une connexion, lots réels, une gateway (sans HAProxy) | 487 évts/s, pauses de ~9 s | 14 240 évts/s, 0,07 s au plus |
| 500 agents connectés, un lot toutes les 10 s | réponse p50 39 s, 323 délais dépassés | p50 1 ms, p99 14 ms, 0 erreur |
| `replay.py` vers HAProxy (3 gateways) | 1 114 évts/s | 7 401 évts/s |

**Résultats après correction (0.167, HAProxy en passthrough, 3 gateways à 2 cœurs) :**

| Test | Résultat |
|---|---|
| 3 500 agents simultanés | 3 500 connexions ouvertes en 7 s, 24 966 requêtes, **0 erreur**, réponse p99 27 ms |
| 10 000 agents simultanés | 9 917 ouvertes (83 échecs côté Mac : ~16 000 ports locaux vers une adresse, ports d'un test précédent encore en fermeture ; HAProxy et la machine des gateways n'ont rien refusé), 81 773 requêtes, **0 erreur**, p99 0,6 s |
| Débit vers HAProxy, gros lots | 7 366 évts/s (client saturé), gateways à 1,6 cœur en tout |
| Gateway tuée en pleine charge (après correction) | 45 768 / 45 768 dans Kafka et ES, 0 doublon |

**Coûts mesurés :**

| Élément | Coût |
|---|---|
| Gateway, par événement (gros lots : décodage JSON, `transform/raw`, file disque, Kafka) | ~0,15 ms de CPU (6 500 à 8 200 évts par s de CPU) |
| Gateway, **par requête** (petit lot, TLS, HTTP, pipelines, comptage) | **~1,1 ms de CPU** |
| Gateway, par connexion ouverte | ~11 à 30 Ko de mémoire |
| HAProxy (passthrough), par requête | ~0,17 ms de CPU ; mémoire stable (5 à 10 Mo pour 10 000 connexions) ; poignées de main TLS faites par les gateways (p50 3 à 9 ms) |

Le coût par requête domine pour des postes peu actifs : un agent qui envoie un petit lot par seconde coûte surtout en requêtes. Le nombre de requêtes dépend du délai d'envoi des lots de l'agent (`sending_queue.batch.flush_timeout`, 1 s aujourd'hui).

**Dimensionnement, 65 000 postes** (hypothèses : pointe = 3 × la moyenne ; gateways à 4 vCPU chargées à 60 % ; N+1) :

| Délai d'envoi de l'agent | Débit moyen par poste | Requêtes/s | **Gateways 4 vCPU** | HAProxy (cœurs) |
|---|---|---|---|---|
| 1 s (actuel) | 0,5 / 1 / 2 évts/s | 32 500 / 65 000 / 65 000 | 23 / 45 / 58 | 6 / 11 / 11 |
| **5 s** | 0,5 / 1 / 2 évts/s | 13 000 | **14 / 20 / 33** | 2 |
| 10 s | 0,5 / 1 / 2 évts/s | 6 500 | 11 / 17 / 30 | 1 |

**Recommandation :** délai d'envoi de 5 s sur l'agent avec `batch.min_size` = `max_reads` (100), pour qu'une lecture pleine (rafale) parte tout de suite et que seuls les petits lots attendent ; alors, pour **1 évt/s par poste : ~20 gateways à 4 vCPU / 8 Go** et **2 HAProxy** (actif/passif, 4 vCPU, 4 Go, `maxconn 100000`). Le débit réel par poste est à mesurer sur un pilote de 50 à 100 postes (dashboard `otelflow`) ; contrôleurs de domaine et serveurs chargés à compter à part. Estimations prudentes : le générateur envoie du JSON (les agents : protobuf + zstd) ; mesures sur les cœurs ARM du lab. Kafka et Logstash sont à dimensionner à part (le Logstash du lab, 512 Mo, ne tiendrait pas).

### 8.15 Variante fusion (WEC + Winlogbeat) sur win11-elk (24/12)

**Application.**
- La variante Winlogbeat a d'abord été appliquée pour servir de référence ; elle a démarré sans erreur.
- La variante fusion a ensuite été appliquée le 24/12, avec lancement à 11 h 09 : 35 récepteurs, aucune erreur ni aucun avertissement au démarrage.
- `otelcol-contrib validate` est passé sous Windows pour les trois variantes.

**Filtres rejoués sur le poste** (`replay-queries-admin.ps1`, en administrateur) : les 35 sont acceptés par Windows.

| Résultat | Récepteurs |
|---|---|
| Trouvent des événements (17) | security, system, setup, windows_powershell, powershell_operational, taskscheduler (dont 102, ajouté par WEC), wmi, firewall, bits, kernel_pnp, networkprofile, tpm, windowsupdate, **application** (1000, 1001, 1033), **ts_lsm** (21, 22, 23, 32, 34…) |
| Filtre accepté, aucun événement sur la VM (18) | capi2 (journal désactivé), les 4 journaux SMB, lsa, ntlm, codeintegrity, dhcp, driverframework, forwarding, smartcard, program_inventory, printservice, defender, ts_remote, rdpclient, et les 2 journaux des contrôleurs de domaine |

Requêtes Security rejouées une par une :
- **requête 0** (liste principale) : 4624, 4634, 4672, 4798, 4688, 4799 ;
- **requête 2** (4648 sans les taskhost) : OK ;
- **requête 3** (4657) : aucun événement, car aucune clé de registre n'est auditée sur la VM.

**Chaîne complète** : depuis le lancement de 11 h 09, 725 événements de WIN11-ELK sont arrivés dans Elasticsearch et 725 dans Splunk (index `windows_snare`), sans perte ni doublon :

| Journal | Événements | EventID |
|---|---|---|
| Security | 659 | 4624, 4634, 4672, 4648, 4798, 4688, 4799 |
| PowerShell/Operational | 32 | 4100, 40961, 40962, 53504 |
| Windows PowerShell | 32 | 400, 403, 600 |
| System | 2 | 7040 |

**Observations.**
- Les 107 événements 4648 viennent tous de `vmtoolsd.exe`, c'est-à-dire des commandes lancées sur la VM depuis le Mac (`winrun.sh`) : c'est du bruit propre au lab.
- `event_data.ProcessName` est absent des documents 4648 dans Elasticsearch, alors qu'il est présent dans le XML d'origine (13).
- System est bavard sur 7040 (« type de démarrage d'un service modifié ») : 191 des 200 derniers événements retenus par le filtre.
- Le journal du pare-feu est pris en entier (2097, 2052, 2010…), comme le faisait Winlogbeat.

**Pas encore testé** : les événements que la VM ne produit pas d'elle-même (4720, connexion RDP entrante et sortante, plantage d'application provoqué, `runas`, clé de registre auditée), et la variante WEC seule (13).

---

## 9. Problèmes rencontrés et enseignements

9.1 concerne la gateway B, abandonnée ; il reste utile pour qui voudrait relier OTel à Logstash sans Kafka.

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
- `resolve_sids` existe en 0.166 : il ajoute `<Champ>Sid_Resolved` / `_Account` / `_Domain` / `_Type` dans `event_data`, et `account`, `account_type`, `user_name`, `domain` dans `body.security` (utilisateur de l'événement). Activé sur tous les récepteurs depuis le 11/12 (ligne Snare).
- Les GUID sont rendus en minuscules, et les codes `%%` ne sont pas traduits.

### 9.5 Environnement du lab

- **Les IP des conteneurs Elasticsearch ont changé** au redémarrage (es01 : 192.168.138.15 → **192.168.97.7**).
  - `proc-sampler` (VM) n'envoie plus rien : il vise encore .15.
  - La télémétrie de l'EDOT de la VM est cassée pour la même raison.
  - Les deux sont à corriger, ce qui demande un passage administrateur pour `proc-sampler`.
- **Le redémarrage de la machine `otel-gateway` relance la gateway soc-lab** (service activé), qui occupe le port 4317.
- **Unités systemd transitoires :** les gateways ne survivent pas à un redémarrage de la machine. Il faut relancer `run-gateway.sh`.
- **Outil de sécurité de Claude Code :** il refuse un `rm` dans un `orb … sh -c`. Les scripts écrivent donc dans de nouveaux fichiers plutôt que de supprimer.

### 9.6 Failure store : refus silencieux

Sans `transform/passthrough`, tous les documents A étaient refusés (`Cannot write to a field alias [message]`) et rangés dans le failure store ; Logstash comptait des succès (réponse 200). À surveiller en permanence : `GET <data stream>::failures/_search` ou la vue « documents REFUSÉS ».

### 9.7 Récepteur : formes variables de `keywords`

`rendering_info.keywords` est une liste, un texte ou une liste vide ; `body.keywords` (hexadécimal) est un texte ou une liste. Lire `[0]` d'une liste vide échoue (`index 0 out of bounds`) : toujours garder par `IsList(…) and Len(…) > 0`.

### 9.8 Chemin B : enveloppes

L'exportateur `otlp_http` envoie toujours des lots. Sans le Ruby, Logstash indexe un document par lot (tableaux imbriqués, recherche par événement impossible). Contrib n'a pas d'exportateur HTTP « un JSON par événement » : c'est Kafka `raw` qui l'offre.

### 9.9 Journal de l'agent

`agent-gw.log` n'est jamais vidé : après un redémarrage, ses dernières lignes contiennent encore les erreurs de l'ancien processus. `contrib-gw-apply-admin.ps1` ne montre que les lignes après le dernier « Everything is ready ».

### 9.10 Licence d'essai expirée

Le 05/12, la licence d'essai a expiré : Kibana refuse toute modification des pipelines Logstash (403), et la gestion centralisée ne transmet plus les changements aux Logstash (ils gardent la dernière liste). Un nouvel essai n'est possible que sur un **nouveau cluster** (`eligible_to_start_trial: false`). Le cluster a été recréé le 07/12 : volumes de données et d'état des agents supprimés, CA et certificats conservés, puis redéploiement (`logstash/deploy.sh security pipelines`, `fleet/deploy.sh all`, `grafana/deploy.sh security`, `beats/deploy.sh security`, `alerting/deploy.sh`, `synthetics/deploy.sh`). Alternative durable : licence Basic et pipelines Logstash en fichiers locaux.

### 9.11 Recréation : pièges rencontrés

- **Jetons d'inscription périmés dans les conteneurs d'agents :** `fleet/deploy.sh` charge `.env` au début puis y écrit les nouveaux jetons ; `docker compose` reprend les anciennes valeurs de l'environnement du script. Correction : `docker compose --profile agents up -d --force-recreate …` depuis un shell neuf.
- **Agents des machines OrbStack :** le script saute les machines où Elastic Agent est installé ; désinstaller d'abord (`elastic-agent uninstall --force`).
- **Logstash ne se resynchronise pas** après la recréation : redémarrage nécessaire pour reprendre la liste de pipelines du nouveau cluster.

### 9.12 Secret en ligne de commande

`proc-sampler` lance `curl.exe` avec `-H "Authorization: ApiKey …"` : la clé apparaît en clair dans les événements 4688 (`CommandLine`), donc dans `snr`, `details` et le XML brut. Passer les secrets par fichier (`curl -H @fichier`), jamais en argument.

### 9.13 Un message `otlp_json` = un lot

En production, un message `otlp_json` (ou une requête OTLP/HTTP) porte tout un lot de l'agent : Logstash devrait le découper. Avec `raw`, Kafka porte un événement par message.

### 9.14 Modèle d'index `.otel` et documents bruts

Un data stream `logs-*.otel-*` attend la structure OTel (`body.text`, `body.structured`, `attributes`, `resource.attributes`) : `message` y est un alias de `body.text`. Un document « plat » contenant `message` y est refusé en totalité, sans erreur côté Logstash. Un document qui n'a pas la structure OTel doit aller dans un data stream sans `.otel`.

### 9.15 Relire et republier depuis Kafka

Avec 24 h de rétention, Kafka permet de rattraper des événements refusés : retrouver les offsets d'une période (`kafka-get-offsets.sh --time <ms>`), relire les messages (`kafka-console-consumer.sh --partition … --offset …`), les republier (`kafka-console-producer.sh`) une fois la cause corrigée. Les doublons éventuels (documents déjà indexés) sont à écarter avant republication.

### 9.16 gRPC : lot de plus de 4 Mio perdu en entier

Le récepteur OTLP gRPC refuse tout message de plus de 4 Mio après décompression (`ResourceExhausted`). L'exportateur de l'agent la traite comme une **erreur permanente** : pas de nouvel essai, le lot entier est abandonné (`Exporting failed. Dropping data.` dans `agent-gw.log`), y compris les événements Security du même lot. Un 4104 PowerShell porte le texte du script (jusqu'à ~125 Ko par message avec le XML et le rendu) : ~60 suffisent. La file sur disque ne protège pas de ce cas. Correction : agents en **OTLP HTTP**, `max_request_body_size` de 64 Mio sur la gateway. À surveiller : `otelcol_receiver_refused_log_records` (gateway) et `Dropping data` (agent).

### 9.17 Filtrer sur le XML brut : pièges

- Windows écrit les attributs du XML entre **guillemets simples** (`<Data Name='TargetUserName'>`) : un motif avec guillemets doubles ne correspond jamais.
- `<EventID Qualifiers='0'>4624</EventID>` ne correspond pas à `<EventID>4624</EventID>`.
- Chercher un nom n'importe où dans le XML touche aussi la ligne de commande, le processus parent… : faux positifs.
- Sans `include_log_record_original`, les règles ne voient plus rien.

Sur le body : `body["event_id"]["id"]` est un entier, `body["event_data"]["Champ"]` la valeur exacte du champ. En OTTL, « finit par `$` » s'écrit `IsMatch(…, "\\$\\z")` : `$$` serait réduit à `$` par le collecteur et `\$` seul est une séquence invalide.

### 9.18 Journal désactivé au démarrage de l'agent

Un récepteur `windows_event_log` sur un journal désactivé démarre sans erreur (`ignore_channel_errors`), mais son abonnement **ne voit pas** les événements écrits après l'activation du journal. Activer les journaux (GPO) avant le démarrage de l'agent, ou relancer l'agent après.

### 9.19 Gateway : `batch` = réponse avant écriture

Le processeur `batch` (et la `sending_queue` en mémoire) font répondre 200 à l'agent dès la mise en lot. Une gateway tuée perd tout ce qu'elle tenait (2 715 événements, 8.10), et l'agent ne réessaie pas. Pour ne rien perdre : pas de `batch` ni de file sur la gateway, l'exportateur `kafka` écrit dans la requête, la réponse attend l'écriture. Les lots restent ceux de l'agent. Contrepartie : des doublons quand la réponse se perd après l'écriture.

### 9.20 Agent : `batch` et `start_at: end` sans signet

Voir 8.11 : 374 événements perdus sur 389 au plantage de l'agent. La file persistée de l'exportateur ne suffit pas : il faut aussi un **signet** par récepteur (`storage`) et pas de `batch` en mémoire avant la file.

### 9.21 Splunk HEC : `time` en notation scientifique refusé

Dans le Ruby de Logstash (JRuby), `@timestamp.to_f` sérialisé en JSON donne `1.797E9` ; HEC refuse l'événement avec un message trompeur : **`Error in handling indexed fields` (code 15)**, HTTP 400. Le 400 n'est pas réessayé : événement perdu pour Splunk. Correction : `time` envoyé en chaîne (`format("%.3f", …)`). HEC refuse aussi une valeur objet (map) dans `fields` : seuls des textes ou nombres simples. Les événements refusés ont été republiés depuis Elasticsearch (attention : `event_uid` doit être recalculé avec les champs **dans le même ordre** que le filtre `fingerprint`, sinon il diffère).

### 9.22 Elasticsearch sans quorum : rôle `logstash_writer` introuvable

es02 et es03 arrêtés : l'index système `.security` n'a plus de copie disponible. Les utilisateurs du fichier `users` s'authentifient encore, mais leur rôle `logstash_writer`, défini dans `.security`, est **introuvable** : 403 `security_exception`, documents rangés dans le failure store (500) ou non indexés (375). Correction proposée (non appliquée) : définir `logstash_writer` dans `roles.yml` de chaque nœud, lisible sans `.security`.

### 9.23 Catégorie Snare fausse : défaut du nom de tâche

**Le problème.** Le champ 13 de la ligne Snare est la **catégorie** de l'événement (« Logon » pour un 4624, « Process Creation » pour un 4688…). Il est pris dans `rendering_info.task`, le nom de tâche fourni par le récepteur `windows_event_log`. Or, pour un même fournisseur (par exemple Microsoft-Windows-Security-Auditing), le récepteur réutilise parfois le nom de tâche d'un événement lu juste avant : un 4624 (connexion) peut sortir en « Process Creation ». C'est faux pour 21 % des événements Security et 65 % des événements System (8.4).

Le **numéro** de tâche, lui, est juste. Il est dans le XML brut (`log.record.original`, conservé) ; seule sa **traduction** en nom est fausse :

```xml
<System> … <EventID>4624</EventID> … <Task>12544</Task> … </System>
```

**Option 1 (recommandée) : traduire le numéro nous-mêmes, sur l'agent.** Dans `transform/snr`, lire `<Task>…</Task>` dans le XML et le traduire par une table fixe écrite dans la config :

| Numéro | Catégorie |
|---|---|
| 12544 | Logon |
| 12545 | Logoff |
| 12548 | Special Logon |
| 13312 | Process Creation |
| 13824 | User Account Management |
| 13826 | Security Group Management |
| 12801 | Registry |
| 13056 | Sensitive Privilege Use |
| 13568 | Audit Policy Change |
| 12288 | Security State Change |
| … | … |

Pour le journal **Security**, ces numéros sont fixés par Microsoft et identiques sur tous les Windows : une soixantaine de lignes, qui ne changent pas. Pour les **autres journaux** (System, PowerShell…) : `None`, valeur que Snare met souvent quand il n'y a pas de catégorie.
- Avantages : juste à 100 % pour Security (le journal important pour le SOC), faisable tout de suite dans la config de l'agent, indépendant du défaut.
- Inconvénient : les autres journaux perdent leur catégorie.

**Option 2 : table dans Logstash pour tous les journaux.** Dictionnaire `translate` (fournisseur | numéro de tâche → nom) ; la VM compte 590 tâches pour 262 fournisseurs. Utile seulement si le SOC a besoin de la catégorie des journaux autres que Security.

**Option 3 : signaler le défaut aux développeurs du récepteur.** Le récepteur fait partie d'OpenTelemetry Collector **Contrib**, projet open source sur GitHub (`open-telemetry/opentelemetry-collector-contrib`). Il s'agit d'y ouvrir un **ticket (issue)** décrivant le défaut (nom de tâche réutilisé pour le même fournisseur, version 0.166, exemples comme un 4624 en « Process Creation »). Les mainteneurs le corrigeraient dans une version future ; il suffirait alors de mettre l'agent à jour.
- Avantages : vraie correction, à la source ; elle règle aussi `winlog.task` dans Elasticsearch.
- Inconvénient : délai non maîtrisé (quelques semaines, plusieurs mois, voire jamais) : pas une solution pour maintenant.

**Recommandation :** ce n'est pas l'un ou l'autre. **Option 1 maintenant**, pour que le SOC ait une catégorie juste pour Security ; **option 3 en parallèle**, pour retirer à terme notre table une fois le récepteur corrigé. Option 2 seulement si le SOC demande la catégorie des autres journaux. Choix en attente.

### 9.24 Exportateur `loadbalancing` ou HAProxy

L'exportateur `loadbalancing` d'OTel répartit par clé (trace, service…) pour garder ensemble les données liées : utile pour l'échantillonnage de traces, pas pour des journaux indépendants. Il demande une couche de collecteurs supplémentaire et la liste des gateways (DNS ou statique). HAProxy, devant les gateways : adresse unique pour les agents, santé, redistribution et nouvel essai, statistiques, **sans changer la config des agents**. Retenu : HAProxy (en production, une VIP L4 ou une paire HAProxy en keepalived).

### 9.26 Champs à plat : changement de data stream (16/12)

Depuis le 16/12, **tout le document est à plat** : attributs, ressource et champs de l'événement Windows (plus de `body.structured`). Dans le modèle `logs-*.otel-*`, `attributes` et `resource.attributes` sont de type `passthrough` : `attributes.snr` est **aussi** visible sous `snr` (alias, une seule copie stockée). Pour n'avoir que les noms courts, la gateway range désormais attributs et ressource à la racine du message. Un tel document est refusé par le modèle `.otel` (`host.name`, `message` y sont des alias), d'où le nouveau data stream sans `.otel`, sur le modèle `logs` standard.

| Élément | Adaptation |
|---|---|
| Sortie Splunk (`splunk_out.conf`) | lit `[snr]`, `[host.name]`, `[log.channel]`… et, à défaut, l'ancien format (`[attributes][…]`, `[resource][attributes][…]`) ; `event_uid` calculé en Ruby **avec la même formule et les mêmes libellés qu'avant** : un événement garde le même `event_uid` (vérifié sur les deux formats et sur le premier événement réel : record 148600, présent dans Splunk avec l'`event_uid` attendu) |
| Grafana | datasource `es-win-otel-kafka` sur les deux data streams ; requêtes sur `host.name` / `log.channel` (champs réels dans le nouveau, alias dans l'ancien) |
| Kibana | nouvelle vue « Windows – agent OTel via Kafka (champs à plat, depuis le 16/12) » (`alerting/data-views.json`) |
| `analyse.py` | interroge les deux data streams sur `log.channel` / `event.record_id` |

**Vérifié :** 20 vrais documents convertis à plat indexés sans erreur dans un data stream jetable (supprimé) ; premier document réel dans `logs-windowseventlogreceiver_gw_kafka-default` à 19:54 UTC, puis suite continue des `record_id` (148599 dans l'ancien, 148600 dans le nouveau).

**Limite :** dans le modèle `logs`, les textes sont des `keyword` avec `ignore_above: 1024`. Une ligne `snr` ou un XML de plus de 1 024 caractères est conservé dans le document mais **n'est pas interrogeable** (recherche, agrégation). À corriger si besoin par un modèle propre au data stream (`snr` en `wildcard` ou `match_only_text`).

### 9.25 Environnement : mémoire du Mac saturée

Pendant les tests, Docker et `docker exec` se sont bloqués faute de mémoire. Libéré en arrêtant Grafana, fleet-server, kibana-agent, synthetics-agent et une application tierce. Splunk (3 Go, émulé) s'ajoute à la charge : surveiller la mémoire avant un test de charge.


### 9.27 Agent : le bookmark avance avant la confirmation de l'envoi

Le récepteur `windows_event_log` (0.166 et 0.167) avance le bookmark dès qu'il passe une lecture (jusqu'à `max_reads` événements) au pipeline, sans attendre le résultat de l'export, même avec `wait_for_result`. Tant que cette lecture est bloquée (gateway en panne), elle n'existe qu'en mémoire : si l'agent s'arrête (plantage, relance, redémarrage du poste), elle est perdue. Les lectures suivantes ne sont pas faites (le récepteur attend), donc pas perdues. Coût mesuré : au plus `max_reads` événements par journal critique et par arrêt pendant une panne (8.13). Aucune option de 0.167 ne le corrige (notes de version lues le 18/12).

| Parade | Perte par arrêt pendant une panne | Coût |
|---|---|---|
| aucune (`max_reads: 100`) | ≤ 100 par journal critique | – |
| `max_reads` plus petit sur les journaux critiques (ex. 20) | ≤ 20 par journal | débit maximal ~20 événements/s par journal (trop peu pour Security sur un serveur) |
| file sur disque pour les journaux critiques | quasi nulle | écritures disque de tous les événements critiques |

Pas d'option à la fois sans perte et sans écriture disque. Le journal Windows est le tampon pendant une panne : l'agrandir par GPO (Security 512 Mo à 1 Go) pour qu'il ne tourne pas.

### 9.28 HAProxy en passthrough : répartition par connexion

En mode tcp, HAProxy ne voit pas les requêtes HTTP : il répartit les connexions. Une connexion gardée ouverte (keep-alive) reste sur sa gateway ; une gateway relancée ne reçoit que les nouvelles connexions. Sur un parc de milliers d'agents, la charge se répartit ; sur le lab (un agent, un `replay.py`), elle peut rester déséquilibrée. Les nouveaux essais sur 503 (`memory_limiter`) ne sont plus faits par HAProxy mais par l'agent, sur la même connexion.

### 9.29 Connecteur `count` : il bloque le pipeline de logs si son exportateur est lent

Un connecteur (`count/flow`) passe les données au pipeline suivant dans le même appel. Sans file d'envoi non bloquante, l'exportateur au bout (`elasticsearch/telemetry`) fait attendre le récepteur `otlp`, donc la réponse à l'agent : ~10 s par moments, débit divisé par 30 (8.14). Correction : `sending_queue` en mémoire avec `wait_for_result: false` et `block_on_overflow: false` sur l'exportateur des métriques. Règle : tout exportateur alimenté par un connecteur branché sur le flux principal doit avoir une file qui ne bloque pas.

### 9.30 Filtres XPath des abonnements WEC : pièges trouvés

- **Filtre de date hors de `System[...]`** (WEC-02 requête 9, 4648) : `*[System[... EventID=4648]] and ... and (TimeCreated[...])` vise un `TimeCreated` placé à la racine de l'événement, qui n'existe pas. La requête est alors refusée ou ne renvoie jamais rien. `TimeCreated` doit être **dans** `System[...]`.
- **EventID cherché dans le mauvais journal** : 4621 est écrit dans Security, mais WEC-02 (requête 28) et la config Winlogbeat le cherchaient dans System ; de même, 12 et 13 (Kernel-General) étaient cherchés dans Security par la config Winlogbeat. Un tel filtre est accepté par Windows mais ne trouve jamais rien.
- **Commentaire qui ne correspond pas au filtre** : WEC-01 requête 6 annonce 4698 à 4702, mais le filtre s'arrête à 4701. Il faut lire le filtre, pas le commentaire.
- **`Suppress` valable pour toute sa `<Query>`** : `*[EventData[Data[1]='S-1-5-18']]` (compte SYSTEM) écarte les événements de toutes les `Select` de la même requête. Si on le fusionne dans une requête Security commune, il supprime aussi la plupart des 4624 ; il faut le garder dans une `<Query>` séparée.
- **`taskhost.exe` remplacé par `taskhostw.exe`** depuis Windows 8 : une exclusion sur l'ancien nom ne filtre plus rien.
- **Longueur des filtres** : Windows refuse un `Select` qui a trop de conditions (une vingtaine). Au-delà, découper en plusieurs `Select` dans la même requête.
- **Rejouer les filtres avec un compte non administrateur** : Security, CAPI2 et les journaux SMB répondent « accès refusé » (`Attempted to perform an unauthorized operation`), ce qui n'indique pas un filtre invalide. L'agent, qui tourne en SYSTEM, les lit normalement.
- **`otelcol-contrib validate` ne teste pas les filtres XPath** : Windows ne les vérifie qu'au moment de l'abonnement, au démarrage de l'agent. Les rejouer avec `Get-WinEvent -FilterXml` (7.21).

### 9.31 Redémarrage de la machine `otel-gateway` : HAProxy et les gateways ne repartent pas

La machine OrbStack `otel-gateway` a redémarré le 23/12 à 20 h 42. HAProxy et les gateways ne sont pas relancés, car ce sont des unités temporaires (`systemd-run`) et HAProxy n'est pas activé au démarrage. En revanche, le service `otelcol-contrib` (ancienne gateway soc-lab, **activé au démarrage**) redémarre, et `run-gateway.sh` refuse alors de se lancer.

Conséquences :
- l'agent n'a pas pu envoyer de la soirée du 23/12 au lendemain matin ;
- les journaux en bookmark reprennent là où ils s'étaient arrêtés ; les autres reprennent à partir du redémarrage de l'agent.

Remise en route du 24/12 :
1. `systemctl stop otelcol-contrib`, sans le désactiver au démarrage ;
2. `./otel-gateway/run-gateway.sh 3`.

Les files persistantes des gateways (jusqu'à 9,6 Mo) ont ensuite été vidées vers Kafka. Remède durable : 13.

**Logstash sur logstash-1** tourne en processus lancé à la main (`/DATA/logstash`), pas en service systemd : `systemctl is-active logstash` répond `inactive` même quand il tourne. Pour vérifier, utiliser l'API `curl 127.0.0.1:9600/_node/stats/pipelines`.

---

## 10. Exploitation : vérifier, mesurer, dépanner

### 10.1 Télémétrie interne dans Kibana (13/12)

Intégration **« OpenTelemetry Collector Internal Telemetry »** (package `otel_collector_internal_telemetry` 1.2.3, Kibana → *Integrations* → *Browse*) : tableaux de bord et modèles d'alertes sur le dataset `collectortelemetry`. Le package ne s'installe pas « sur » un collecteur : il lit les données que chaque collecteur envoie.

```
collecteur (gateway <i>)  ── OTLP http://127.0.0.1:1432<i> ──► gateway <i> ─┐
agent Windows             ── OTLP https://…:4318 (jeton) ──► HAProxy ──► gateway ─┴─► elasticsearch/telemetry
                                                                                       └─► metrics-collectortelemetry.otel-default
```

Métriques utiles (noms OTLP, sans suffixe) : `otelcol_receiver_accepted_log_records`, `otelcol_receiver_refused_log_records`, `otelcol_exporter_sent_log_records`, `otelcol_exporter_send_failed_log_records`, `otelcol_exporter_queue_size`, `otelcol_process_memory_rss`. Ventilation par `resource.attributes.host.name` (gateway ou poste). Ce sont des compteurs cumulés depuis le démarrage du collecteur : raisonner en écart sur une période.

Pour **comparer** reçus (gateways) et indexés (Elasticsearch, Splunk), ces totaux ne suffisent pas (doublons, filtre `snr`, base de temps) : voir 13 (connecteur `count` par poste et journal, réconciliation par `event_uid`).

Vérification rapide :

```bash
curl -s --cacert certs/ca.crt -u "elastic:$P" -H 'Content-Type: application/json' \
  "https://localhost:9200/metrics-collectortelemetry.otel-*/_search" -d '{"size":0,"query":{"range":{"@timestamp":{"gte":"now-5m"}}},
  "aggs":{"h":{"terms":{"field":"resource.attributes.host.name"}}}}'
```

À l'arrêt d'une gateway, son dernier envoi de télémétrie échoue (`failed to upload metrics … connection refused` : le récepteur local s'arrête avant) : sans conséquence.

### 10.2 Dashboard Grafana « Chaîne Windows : agent → Splunk » (13/12)

http://grafana.orb.local:3000/d/elk-lab-windows-flow (dossier `elk-lab`). Généré par `grafana/build-windows-flow.py` → `grafana/dashboards/windows-flow.json`, déployé par `./grafana/deploy.sh install`.

| Zone | Contenu |
|---|---|
| Ligne du haut (boîtes et flèches) | totaux sur la période : agent lus → agent envoyés → gateways reçus → Kafka écrits → Logstash lus → Elasticsearch / Splunk indexés |
| Ligne en dessous | pertes et attentes : échecs d'envoi et file disque de l'agent, refus des gateways, retard Kafka, événements écartés par `splunk_out` (sans `snr`) |
| Débit par étape | une courbe par étape, qui doivent se suivre |
| Kafka / Logstash | retard du groupe `logstash-pool1-gw` ; entrés / sortis par pipeline Logstash |
| Par journal | envoyés (agent), reçus (gateways), indexés (ES, Splunk), par `event.channel` |

**Sources :**

| Étape | Donnée | Datasource Grafana |
|---|---|---|
| Agent : lus | `otelcol_receiver_accepted_log_records` par récepteur (télémétrie interne, cumulé : max − min) | `es-collectortelemetry` |
| Agent : envoyés | connecteur `count/flow` de l'agent (`otelflow.agent.sent_log_records`, delta) | `es-otelflow` |
| Gateways : reçus | connecteur `count/flow` des gateways (`otelflow.gateway.log_records`, par poste et journal) | `es-otelflow` |
| Kafka | récepteur `kafkametrics` des gateways : offsets des partitions, offsets et retard du groupe | `es-otelflow` |
| Logstash | intégration Logstash (`metrics-logstash.pipeline`) | `es-logstash` |
| Elasticsearch | documents de `logs-windowseventlogreceiver_gw_kafka-*` (à plat, depuis le 16/12) et `…_gw_kafka.otel-*` (avant), requêtes sur `host.name` / `log.channel` | `es-win-otel-kafka` |
| Splunk | API de recherche (`tstats`), compte Splunk `grafana` en lecture seule de `windows_snare` | `splunk-rest` (plugin Infinity 4.1.8) |

**Limites :** Kafka et Logstash ne sont pas filtrables par poste (un topic, un pipeline) ; les tests de charge y apparaissent, pas dans Elasticsearch (data stream `loadtest`). Comptes à la réception (agent, gateway, Kafka, Logstash) contre heure de l'événement (ES, Splunk) : comparer des périodes fermées. Les métriques Logstash et Splunk dépendent de Logstash (arrêté sur logstash-1 au 13/12) et de l'agent Elastic de chaque nœud Logstash. Le failure store d'Elasticsearch n'est pas affiché (`grafana_reader` n'a pas le privilège `read_failure_store`).

### 10.3 Commandes

```bash
orb() { ~/.orbstack/bin/orb "$@"; }
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)

# Gateways : état, journal, métriques (gateway <i> : métriques sur :888<i>)
orb -m otel-gateway -u root systemctl status 'otelcol-gateway-*' haproxy --no-pager | grep -E '●|Active'
orb -m otel-gateway -u root journalctl -u 'otelcol-gateway-*' -o cat --no-pager | tail -20
for i in 1 2 3; do orb -m otel-gateway curl -s http://127.0.0.1:888$i/metrics |
  grep -E '^otelcol_(receiver_accepted|receiver_refused|exporter_sent|exporter_send_failed)_log_records'; done

# HAProxy : état des gateways (UP/DOWN), requêtes, 5xx, redistributions ; page web : http://127.0.0.1:8404/stats (dans la machine)
orb -m otel-gateway curl -s 'http://127.0.0.1:8404/stats;csv' | cut -d, -f1,2,8,18 | column -ts,   # proxy, serveur, requêtes, état

# Kafka : messages (Redpanda Console http://localhost:8080) et retard du groupe Logstash
docker exec kafka-lab /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group logstash-pool1-gw

# Logstash
orb -m logstash-1 curl -s 'http://127.0.0.1:9600/_node/stats/pipelines/pool1-gw_kafka_in?pretty' | grep -A4 '"events"'

# Elasticsearch : volume et refus
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/logs-windowseventlogreceiver_gw_kafka.otel-default/_count"
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/logs-windowseventlogreceiver_gw_kafka.otel-default::failures/_count"

# Splunk : sortie HEC de Logstash (envoyés, échecs ; événements sans snr écartés)
orb -m logstash-1 curl -s 'http://127.0.0.1:9600/_node/stats/pipelines/pool1-splunk_out?pretty' | grep -E -A3 '"splunk_hec"|"splunk_drop_no_snr"'
# refus HEC 400 (définitifs, 9.21) : « Encountered non-2xx HTTP code » dans le journal de Logstash
```

**Splunk** (http://localhost:8000, recherche) :

```
index=windows_snare earliest=-1h | stats count by source
index=windows_snare | stats count by event_uid | where count > 1          (doublons)
index=windows_snare | stats count by punct                                (lignes Snare mal formées)
index=_internal sourcetype=splunkd component=HttpInputDataHandler          (refus HEC)
```

**Agent Windows** (dans la VM) :

```powershell
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics).Content -split "`n" |
  Select-String '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records'
Get-Content C:\otelcol-contrib\agent-gw.log -Tail 50          # administrateur
Select-String C:\otelcol-contrib\agent-gw.log -Pattern 'Dropping data' | Select-Object -Last 5   # lots perdus (9.16)
Get-Counter '\Process(otelcol-contrib)\% Processor Time','\Process(otelcol-contrib)\Working Set - Private' -SampleInterval 5 -MaxSamples 12
```

---

## 11. Retour arrière

```bash
./otel-gateway/run-gateway.sh stop                    # HAProxy et toutes les gateways
./splunk/run-splunk.sh stop                           # Splunk (données gardées dans le volume splunk-lab-var)
~/.orbstack/bin/orb -m otel-gateway -u root systemctl start otelcol-contrib     # gateway soc-lab, si voulu
docker rm -f redpanda-console kafka-lab
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -X DELETE http://localhost:5601/api/logstash/pipeline/pool1-gw_kafka_in -w "%{http_code}\n"
curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -X DELETE http://localhost:5601/api/logstash/pipeline/pool1-splunk_out -w "%{http_code}\n"
curl -s --cacert certs/ca.crt -u "elastic:$P" -X DELETE "https://localhost:9200/_data_stream/logs-windowseventlogreceiver_gw_kafka.otel-default"
```

Version 0.166 : gateways arrêtées, `cp /opt/otelcol-gw/bin/otelcol-contrib-0.166.0 /opt/otelcol-gw/bin/otelcol-contrib`, `run-gateway.sh 3` ; agent : tâche arrêtée, `C:\otelcol-contrib\otelcol-contrib-0.166.0.exe` copié sur `otelcol-contrib.exe`, tâche relancée. HAProxy en mode http (TLS terminé) : version précédente de `otel-gateway/haproxy.cfg` et ligne du certificat dans `run-gateway.sh`.

Sortie Splunk seule : retirer `"pool1-splunk_out"` de `send_to` dans `pool1-gw_kafka_in.conf` et republier. Une seule gateway : `run-gateway.sh 1` (HAProxy reste devant, l'adresse des agents ne change pas).

Agent, dans la VM, en administrateur : revenir à une config précédente avec `contrib-gw-apply-admin.ps1 -Config C:\otelcol-contrib\agent-gw.yaml.bak-<date>`, ou désinstaller :

```powershell
Stop-ScheduledTask otelcol-contrib-gw; Unregister-ScheduledTask otelcol-contrib-gw -Confirm:$false
Get-Process otelcol-contrib -ErrorAction SilentlyContinue | Stop-Process
```

---

## 12. Écarts entre le lab et la production

| Sujet | Lab | Production |
|---|---|---|
| Kafka | 1 nœud, PLAINTEXT, réplication 1 | ≥ 3 brokers, SASL_SSL (SCRAM), `replication.factor` 3, `min.insync.replicas` 2 |
| Gateways | 3 processus sur 1 machine, unités transitoires, derrière 1 HAProxy | pool de N VM (≥ 2 par site), services systemd permanents ; répartiteur redondant (VIP L4 ou paire HAProxy + keepalived) |
| Acquittement de la gateway | après écriture dans la file persistante sur disque (2 Gio par gateway), puis Kafka `acks=all` | idem, sur un disque fiable (une VM détruite emporte sa file) ; Kafka `min.insync.replicas` 2 |
| Répartiteur | 1 HAProxy en passthrough TLS (mode tcp) | VIP L4 ou paire HAProxy en passthrough (keepalived) ; certificat porté par les gateways |
| Certificat gateway | CA du lab, IP dans le certificat | CA d'entreprise, nom de la VIP ; agents avec `include_system_ca_certs_pool: true` |
| Jeton | un seul | un par site ou par OU, liste `tokens` sur la gateway, rotation |
| Agent | 1 exportateur (file en mémoire, `wait_for_result`), 33 récepteurs filtrés par XPath, `start_at: end`, `agent.id` = MachineGuid | 1 exportateur vers la VIP, requêtes XPath par rôle (`query`), `agent.id` lu sur le poste, déploiement MSI + configuration par GPO/SCCM/Intune |
| Logstash | tas de 512 Mo, file mémoire sur `*_in`, file persistée sur `splunk_out` | tas dimensionné, file persistée et DLQ, `document_id` déterministe contre les doublons |
| Splunk | 1 instance, HEC sans accusé (useACK), certificat auto-signé non vérifié | indexeurs Splunk de production, HEC derrière répartiteur, certificat PKI vérifié ; pour « aucune perte » : HEC avec accusé (Splunk Connect for Kafka ou collecteur OTel `splunk_hec`) et dédoublonnage avant Splunk |
| Agent : reprise après plantage | bookmark sur 7 journaux critiques, pas de processeur `batch` ; perte d'une lecture par journal si arrêt pendant une panne (9.27) | idem + journaux Windows agrandis par GPO ; selon l'exigence : `max_reads` réduit ou file sur disque pour les journaux critiques |
| Champs | événement OTel tel quel (`body.structured`, `attributes`, `resource`) + ligne `snr` | idem ; ou format Winlogbeat + `pipeline => "winlogbeat-<version>-routing"` si les règles et tableaux de bord l'exigent |

---

## 13. Suite proposée

**Objectif : ni perte ni doublon jusqu'à Splunk.**

1. **Fenêtre de perte de l'agent (9.27, choix en attente)** : l'accepter, réduire `max_reads` sur les journaux critiques, ou file sur disque pour les seuls journaux critiques. (La file d'envoi de l'agent, rappel du 18/12, est traitée : file en mémoire avec `wait_for_result`, 7.1.)
2. **Journaux Windows agrandis par GPO** (Security 512 Mo à 1 Go, PowerShell/Operational 256 Mo) : c'est le tampon de l'agent pendant une panne de la gateway.
3. **Exportateurs `debug`** : retirés de l'agent et des gateways le 18/12 ; `agent-gw.log` garde ses 803 Mo, à archiver ou supprimer.
4. **Winlogbeat (sans lien avec la chaîne OTel)** : `logs-windows.winlogbeat-default` refuse des documents, le pipeline d'ingestion `winlogbeat-9.5.4-routing` n'existe pas (40 676 refus au 18/12) : le recréer ou retirer `pipeline =>` de la sortie.
5. **Catégorie Snare** : option 1 (table des sous-catégories Security sur le numéro de tâche du XML, 9.23).
6. **Supervision :** télémétrie de l'agent en place (18/12) ; connecteur `count` par `host.name` / `event.channel` sur les gateways (même chemin vers Elasticsearch) ; règles d'alerte à partir des modèles de l'intégration ; script de réconciliation ES ↔ Splunk par `event_uid`.
7. **Doublons avant Splunk :** Splunk n'a pas d'écriture idempotente. Retirer les doublons par `event.fingerprint` avant HEC : étape de dédoublonnage sur Kafka (Kafka Streams / ksqlDB, fenêtre de quelques heures) ou Cribl ; à défaut, `dedup event_uid` dans les recherches du SOC.
8. **Accusé HEC :** la sortie `http` de Logstash ne gère pas `useACK` (200 = reçu, pas indexé). Pour une garantie complète : Splunk Connect for Kafka ou collecteur OTel (`splunk_hec`) avec accusé.
9. **Logstash :** file persistée et DLQ sur `pool1-gw_kafka_in` ; `document_id` = `event.fingerprint` dans `elasticsearch_out` (doublons Elasticsearch supprimés, y compris à la republication depuis Kafka).
10. **Elasticsearch :** rôle `logstash_writer` dans `roles.yml` (9.22).
11. **Format Snare (questions au SOC) :** choix pour la catégorie (9.23) ; date en UTC ou en heure locale ; utilisateur `elk` ou `WIN11-ELK\elk` ; valeurs attendues du champ 11 (`Success Audit`, `Information`…) ; lignes Snare de référence à comparer.
12. **Tests restants :** arrêt brutal de la VM hors panne (redémarrage pendant une panne : 8.13) ; nouvel essai Logstash → Splunk (HEC indisponible) ; montée en charge (nombre de gateways) ; endurance (`--rate 100 --duration 3600`) ; gros événements (limite Kafka de 1 Mo, `--synthetic-kb 900`).
13. **Nettoyage des tests du 11/12 :** data stream `logs-loadtest_gw_kafka.otel-default` ; 6 événements `New-WinEvent` (`elk-suppress-test-142001`) dans Elasticsearch  (exportateurs `debug` : retirés le 18/12).
14. **Nettoyage des essais du 07/12 :** supprimer les 24 documents « lot » `otlp_json` du data stream `.otel` et les refus du failure store (désormais indexés dans le data stream brut).
15. **Identifiant machine dans l'empreinte :** `host.id` (MachineGuid, par `resourcedetection`) dans `event_uid`, et `document_id` = `event.fingerprint` dans `elasticsearch_out` (doublons ES supprimés).
16. **Agent sans valeurs propres au poste :** `agent.id` = `host.id` (MachineGuid) **fait le 18/12** ; reste `agent.version`, valeur fixe (0.167.0) à changer à chaque mise à jour.
17. **XML brut selon la demande du SOC :** `filter/security` lit le body depuis le 11/12 ; `include_log_record_original` reste sur l'agent. Si le SOC n'en veut pas (ou seulement pour certains journaux), le retirer sur la gateway, avant `transform/passthrough` (−31 % de volume) :
   ```yaml
   transform/xml:
     error_mode: ignore
     log_statements:
       - delete_key(log.attributes, "log.record.original")
       # ou seulement hors Security :
       # - delete_key(log.attributes, "log.record.original") where log.attributes["event.channel"] != "Security"
   ```
18. **Sécurité de Kafka :** SASL_SSL (SCRAM) côté gateway et côté Logstash : seul tronçon en clair de la chaîne (5).
19. **Gateways et HAProxy permanents :** unités systemd définitives, service haproxy activé ; en production, répartiteur redondant.
20. **VM Windows sur le cluster recréé :** réinscrire l'agent Fleet, recréer la clé de `proc-sampler` (passée par fichier, voir 9.12).
21. **Journaux désactivés :** les activer par GPO avant le démarrage de l'agent (9.18).
22. **Licence :** prévoir la licence Basic et des pipelines Logstash en fichiers locaux, ou une licence payante, avant l'expiration du 06/01/2027.
23. **`loadtest.py`** : attendre la vidange des files des gateways avant de compter (faux « PERTES » sur panne de Kafka, 8.13).
24. **Certificat de HAProxy** : supprimer `/etc/haproxy/certs/otel-gateway.pem` (clé privée de la gateway, inutile en passthrough).
25. **Chiffrement au repos et HEC** : disques des gateways (file persistante en clair), de Kafka, de Logstash, d'Elasticsearch, de Splunk ; HEC avec certificat vérifié (`ssl_verification_mode => "full"`).
26. **Logstash** : tas de 512 Mo insuffisant (plantage `OutOfMemoryError` le 18/12, entrée Beats `pool1-winlog_in`) : agrandir le tas ou séparer les pipelines.
27. **Délai d'envoi de l'agent** : passer `sending_queue.batch.flush_timeout` à 5 s et `min_size` à 100 (= `max_reads`), pour diviser par 5 le nombre de requêtes sans ralentir les rafales (8.14).
28. **Pilote de 50 à 100 postes** : mesurer le débit réel par poste et par journal (`otelflow`) et recalculer le nombre de gateways (8.14).
29. **Kafka et Logstash pour 65 000 postes** : partitions, brokers, nombre de Logstash et tas, à dimensionner sur le débit du pilote.
30. **Choix de la config de l'agent (7.20)** entre Winlogbeat, WEC et fusion. La fusion est installée sur la VM pour les tests.
    - Si le volume compte, reprendre les filtres WEC, plus restrictifs : pare-feu limité à 5 EventID, 4662 limité à la Task 14080, compte SYSTEM exclu de 4672 et des autres EventID de WEC-02 requête 8.
    - Vérifier 5178 dans Security.
31. **Tests de la migration WEC (8.15)** :
    - provoquer 4720, une connexion RDP entrante et sortante, un plantage d'application, un `runas` (4648) et une clé de registre auditée (4657), puis vérifier leur arrivée dans Elasticsearch et Splunk ; la campagne `test-receivers-admin.ps1` peut être adaptée pour prendre une variante en paramètre ;
    - faire passer la variante WEC seule par le même test.
32. **`event_data.ProcessName` absent dans Elasticsearch** pour 4648, alors qu'il est présent dans le XML d'origine : vérifier le `keep_keys` de la gateway et le mapping.
33. **Abonnements WEC (7.19) à vérifier avant tout déploiement** : en-tête de WEC-01 reconstitué ; `AllowedSourceDomainComputers = (A;;GA;;;NS)` (NETWORK SERVICE ; la valeur habituelle est `(A;;GA;;;DC)`, ordinateurs du domaine).
34. **Présentation des filtres** : appliquer `fmt_queries.py` à la config de référence `windows/configotel-win-modif.yml`, ou adopter la variante retenue comme nouvelle référence.
35. **Machine `otel-gateway` au redémarrage (9.31)** : désactiver `otelcol-contrib` (soc-lab) au démarrage, et lancer HAProxy et les gateways en unités systemd permanentes (point 19).
