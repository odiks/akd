# Journaux Windows avec OpenTelemetry Collector Contrib : agent → gateway → Kafka ← Logstash → Elasticsearch

*Lab elk-lab. Test des architectures le 2026-12-01 ; architecture retenue et configuration actuelle au 2026-12-07.*

**Architecture retenue :** agent OTel Contrib (Windows) → gateway OTel Contrib → **Kafka** ← Logstash → Elasticsearch.
Destination : `logs-windowseventlogreceiver_gw_kafka.otel-default` (vue Kibana « Windows – agent OTel via gateway A (Kafka) »).
Messages Kafka consultables dans **Redpanda Console** : http://localhost:8080.

**État au 2026-12-07 :**
- **agent** (win11-elk) : un fichier, [windows/configotel-win-modif.yml](../windows/configotel-win-modif.yml) — 33 récepteurs filtrés par XPath, `filter/security`, identité et classification du poste en ressource, **`transform/snr`** (ligne Snare), envoi à la gateway ;
- **gateway** : un fichier, [otel-gateway/gateway.yaml](../otel-gateway/gateway.yaml) — réception TLS + jeton, `transform/passthrough` (tout l'événement dans le body), Kafka en encodage `raw` ;
- **Kafka** : conteneur `kafka-lab`, topic `windows-eventlog` ; **Redpanda Console** : conteneur `redpanda-console` ;
- **Logstash** : pipeline `pool1-gw_kafka_in` (logstash-1 et logstash-2), lecture en `codec => json`, aucune transformation des messages complets ; un message **brut** (sans `data_stream`) est daté avec `system_time` et envoyé dans `logs-windows.gw_kafka_raw-default` ;
- **Elasticsearch** : cluster recréé le 07/12 (fin de la licence d'essai), nouvelle licence d'essai jusqu'au 06/01/2027.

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

**Objectif.** Collecter les journaux d'événements Windows sur chaque host avec OpenTelemetry Collector **Contrib** (distribution communautaire, sans composant Elastic), les envoyer à une gateway OTel, puis à Logstash par Kafka. Logstash doit avoir le moins de travail possible.

**Répartition du travail :**

| Niveau | Rôle | Pourquoi |
|---|---|---|
| **Agent** (chaque host) | lire et filtrer les journaux (requêtes XPath, `filter/security`), poser l'identité et la classification du poste (ressource), calculer la ligne `snr` et les champs `event.*`, garder file d'envoi et jeton, envoyer | accès local nécessaire ; données métier produites à la source |
| **Gateway** | authentifier les agents, **adapter au transport** : ranger tout l'événement OTel dans le body (Kafka `raw` n'envoie que le body), choisir la destination, envoyer à Kafka | le format de transport est une contrainte de la sortie : il se change sur N gateways, pas sur tout le parc |
| **Kafka** | tampon, rejeu, répartition entre Logstash | Logstash reçoit un document par événement, sans découpage |
| **Logstash** | lire Kafka en `codec => json`, transmettre à Elasticsearch | le document arrive prêt |

**Pourquoi Kafka :** Contrib n'a pas d'exportateur `logstash` (protocole Beats) et Logstash n'a pas d'entrée OTLP. Kafka en encodage `raw` est le seul lien propre : un message JSON par événement. La voie HTTP (gateway B) envoie des lots OTLP que Logstash doit découper en Ruby, avec un risque mémoire (voir 9.1).

---

## 2. Architecture

```
            win11-elk (Windows 11 ARM64)
 ┌───────────────────────────────────────────────────────────────┐
 │ otelcol-contrib 0.166.0 — tâche planifiée SYSTEM               │
 │ config windows/configotel-win-modif.yml                        │
 │   33 récepteurs windows_event_log (requêtes XPath, Suppress)    │
 │   filter/security → resource/agent → attributes/elasticsearch  │
 │   → transform/snr → batch                                      │
 └──────────────────────────────┬────────────────────────────────┘
                                │ OTLP gRPC 4317 — TLS serveur + jeton bearer
                                ▼
 ┌──────────── machine OrbStack otel-gateway (192.168.139.138) ────────────┐
 │ otelcol-gateway — config otel-gateway/gateway.yaml                       │
 │ memory_limiter → transform/passthrough → batch → kafka (encoding raw)    │
 └──────────────────────────────┬──────────────────────────────────────────┘
                                │ 1 message JSON = 1 événement
                                ▼
 ┌──────────────────────────────┐        ┌──────────────────────────────┐
 │ Kafka 3.9.1 (kafka-lab)      │◄───────│ Redpanda Console (:8080)      │
 │ topic windows-eventlog (×6)  │        │ lecture des messages          │
 └──────────────┬───────────────┘        └──────────────────────────────┘
                │ groupe logstash-pool1-gw
                ▼
 ┌──────────────────────────────────┐
 │ logstash-1 + logstash-2          │
 │ pool1-gw_kafka_in (codec json)   │ → pool1-elasticsearch_out (data_stream_auto_routing)
 └──────────────┬───────────────────┘
                ▼
     logs-windowseventlogreceiver_gw_kafka.otel-default
```

En production : un agent par host, un pool de gateways derrière une VIP, Kafka à 3 brokers ou plus (voir 12).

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
| `attributes` | `data_stream.*`, `event.dataset` | `attributes/elasticsearch` |
| `attributes` | `log.record.original` (XML brut) | récepteur (`include_log_record_original`) |
| `attributes` | `snr`, `host.name`, `log.channel`, `event.code`, `event.provider`, `event.record_id`, `event.keywords` | `transform/snr` |

Règle de rangement : une valeur **fixe pour le poste** va dans la ressource (une fois par lot) ; une valeur **propre à l'événement** va dans les attributs.

### 3.2 Enveloppe OTLP et encodage de l'exportateur Kafka

Entre l'agent et la gateway, OTLP transporte des **lots** : `resourceLogs[].scopeLogs[].logRecords[]`, chaque valeur typée.

| Encodage de l'exportateur `kafka` | Un message Kafka contient | Côté Logstash |
|---|---|---|
| **`raw`** (retenu) | **un événement** : uniquement son `body`, en JSON (attributs et ressource ignorés) | `codec => json` suffit |
| `otlp_json` | une enveloppe OTLP (un lot) | découpage nécessaire (Ruby) |
| `otlp_proto` (défaut) | une enveloppe OTLP binaire | illisible par `codec => json` |

### 3.3 `transform/passthrough` : pourquoi sur la gateway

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

---

## 4. Composants et emplacements

| Composant | Emplacement | Détail |
|---|---|---|
| Agent | VM `win11-elk`, `C:\otelcol-contrib\` (`otelcol-contrib.exe`, `agent-gw.yaml` = copie de `windows/configotel-win-modif.yml`, `gw.token`, `ca.crt`, `storage-gw\`, `agent-gw.log`) | Contrib 0.166.0, tâche `otelcol-contrib-gw` (SYSTEM, au démarrage) |
| Gateway | machine OrbStack `otel-gateway` : binaire `/opt/otelcol-gw/bin/otelcol-contrib`, `/etc/otelcol-gw/gateway.yaml` et `gateway.env` (mode 600) | Contrib 0.166.0 linux arm64, unité systemd **transitoire** `otelcol-gateway` |
| Certificat de la gateway | `/etc/otelcol-gw/certs/otel-gateway.{crt,key}` | CA du lab, DNS `otel-gateway.orb.local`, IP 192.168.139.138 |
| Kafka | conteneur Docker `kafka-lab` (`kafka-lab.orb.local:9092`) | apache/kafka:3.9.1, un nœud KRaft, PLAINTEXT, topic `windows-eventlog` (6 partitions, 24 h) |
| Redpanda Console | conteneur Docker `redpanda-console`, http://localhost:8080 | redpandadata/console:v2.8.5 |
| Logstash | `logstash-1`, `logstash-2` (pool1, gestion centralisée) | pipeline `pool1-gw_kafka_in` |

**Ports :**

| Port | Où | Usage |
|---|---|---|
| 4317 / 4318 | otel-gateway | OTLP gRPC / HTTP (TLS + jeton) |
| 8888 | otel-gateway | métriques Prometheus de la gateway |
| 13133 | otel-gateway | `health_check` |
| 9092 | kafka-lab | broker Kafka |
| 8080 | Mac (localhost) | Redpanda Console |
| 8899 | win11-elk (127.0.0.1) | métriques de l'agent |

**Fichiers du dépôt :**

| Fichier | Rôle |
|---|---|
| `windows/configotel-win-modif.yml` | **configuration de l'agent** (un fichier) |
| `otel-gateway/gateway.yaml` | **configuration de la gateway** (un fichier) |
| `otel-gateway/run-gateway.sh` | déploie, valide et (re)lance la gateway |
| `otel-gateway/exemples/*.json` | exemples de messages Kafka (3 encodages) |
| `otel-gateway/replay.py` | test de charge : rejoue des lots OTLP capturés vers la gateway |
| `otel-gateway/compare-fields.py` | comparaison de champs entre data streams (format Winlogbeat `winlog.*`, test A/B) |
| `logstash/pipelines/pool1-gw_kafka_in.conf` | Logstash : lecture de Kafka |
| `windows/contrib-gw-setup-admin.ps1` | première installation de l'agent sous SYSTEM (administrateur) |
| `windows/contrib-gw-apply-admin.ps1` | changement de configuration de l'agent et relance (administrateur) |
| `windows/winrun.sh` | exécution de scripts dans la VM depuis le Mac (sans droits d'administrateur) |
| `alerting/data-views.json` | vues de données Kibana, dont celle du chemin Kafka |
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
  curl -sSfL -o contrib.tgz https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol-contrib_0.166.0_linux_arm64.tar.gz &&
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

### 6.6 Gateway

```bash
./otel-gateway/run-gateway.sh          # copie gateway.yaml, écrit gateway.env, valide, relance otelcol-gateway
./otel-gateway/run-gateway.sh stop
```

Unité systemd transitoire : à relancer après un redémarrage de la machine `otel-gateway`.

### 6.7 Pipeline Logstash

Publié par la gestion centralisée : `./logstash/deploy.sh pipelines` (tous les fichiers de `logstash/pipelines/`), ou seul :

```bash
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
python3 -c 'import json; c="logstash/pipelines/pool1-gw_kafka_in.conf"; print(json.dumps({"description":"Géré par elk-lab/"+c,"pipeline":open(c).read(),"settings":{"pipeline.workers":2,"queue.type":"memory"}}))' |
  curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -H 'Content-Type: application/json' -X PUT http://localhost:5601/api/logstash/pipeline/pool1-gw_kafka_in -d @- -w "%{http_code}\n"
```

La gestion centralisée exige une licence payante ou d'essai (voir 9.10).

### 6.8 Agent Windows

Première installation (dépôt des fichiers dans `C:\elk\`, jeton sans retour à la ligne, jamais affiché) :

```bash
umask 077; printf '%s' "$(grep '^OTEL_GW_TOKEN=' .env | cut -d= -f2-)" > /tmp/gw.token
./windows/winrun.sh - windows/configotel-win-modif.yml /tmp/gw.token windows/proc-sampler.ps1 windows/contrib-gw-setup-admin.ps1 <<'EOF'
(Test-NetConnection 192.168.139.138 -Port 4317 -WarningAction SilentlyContinue).TcpTestSucceeded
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

---

## 7. Configurations complètes

Contenu des fichiers en place, recopié à la génération.

### 7.1 Agent Windows — `windows/configotel-win-modif.yml`

Reconstruite le 04/12 à partir de captures d'écran, puis :
- corrigée : chemins `Program-Inventory` et `SMBClient/Operational`, EventID CAPI2 (11, 70, 90), TPM lu dans System, USBHUB3 désactivé (journal « Analytic »), motifs `[^<]*` des règles 4 et 5 ;
- règles 3 (4648 `taskhost.exe`) et 6 (4657 hors `%%1904/1905/1906`) déplacées de `filter/security` vers des `<Suppress>` de la requête Security ;
- processeur `attributes` supprimé : `tags` et `environment` dans `resource/agent` ; `mosbeatsversion` retiré ;
- `transform/snr` lit le `body` décodé (et non le XML) ; il est sur l'agent depuis le 07/12 ;
- un seul exportateur (gateway A) ; exporters et service repris de l'agent du lab (les captures s'arrêtaient à `exporters:`).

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

  # 2026-12-07 : transform/snr de retour sur l'AGENT (la gateway ne fait plus que relayer, otel-gateway/gateway.yaml).
  #   Ligne au format Snare MSWinEventLog (15 champs séparés par des tabulations) + host.name, log.channel, event.code,
  #   event.provider, event.record_id, event.keywords. Lit le body décodé par le récepteur (pas le XML brut).
  #   Seulement pour les événements Windows (conditions). Valeurs de secours en cascade : chaque « set … where X == nil »
  #   ne s'applique que si les précédents n'ont rien trouvé ; cache = mémoire de travail, non exportée.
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

  # 2026-12-04 : transform/clean_message supprimé (le message est nettoyé dans transform/snr, avant la ligne snr).


# ============================================================================================================
# À PARTIR D'ICI : NON VISIBLE SUR LES CAPTURES. Exporters, extensions et télémétrie de l'agent du lab.
# 2026-12-07 : une seule gateway (architecture retenue) ; la gateway B (Logstash HTTP) est abandonnée :
#   otlp_grpc/gw_a -> otel-gateway:4317 -> Kafka (windows-eventlog) -> Logstash -> logs-windowseventlogreceiver_gw_kafka.otel-default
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

service:
  extensions: [file_storage/agent, bearertokenauth/gw]
  pipelines:
    logs/security:
      receivers: [windows_event_log/security]
      processors: [filter/security, resource/agent, attributes/elasticsearch, transform/snr, batch]
      exporters: [otlp_grpc/gw_a]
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
      processors: [resource/agent, attributes/elasticsearch, transform/snr, batch]
      exporters: [otlp_grpc/gw_a]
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

### 7.2 Gateway — `otel-gateway/gateway.yaml`

```yaml
# Gateway OTel Contrib 0.166.0 — architecture retenue : agent → gateway → Kafka ← Logstash → Elasticsearch.
# FICHIER UNIQUE (2026-12-07) : réception, mise en forme et envoi vers Kafka. Remplace l'assemblage
# gw-transform-*.yaml + gw-transform-snr.yaml + gw-a-kafka.yaml (+ gw-a-capture.yaml) du test A/B.
# La transformation snr est faite par l'AGENT (windows/configotel-win-modif.yml) ; la gateway ne fait que relayer.
#
# Machine OrbStack otel-gateway (192.168.139.138), unité systemd otelcol-gateway, lancée par otel-gateway/run-gateway.sh :
#   otelcol-contrib --config /etc/otelcol-gw/gateway.yaml
# Variables (/etc/otelcol-gw/gateway.env, mode 600) : GW_TOKEN (jeton des agents), GW_NAME, GW_DATASET, GW_DS_SUFFIX.
#
# Entrée : OTLP gRPC 4317 / HTTP 4318, TLS côté serveur (certificat signé par la CA du lab), AUCUN certificat client :
#   les agents s'authentifient par jeton bearer.
# Mise en forme (transform/passthrough) : tout l'événement OTel est rangé dans le body, car l'exportateur kafka en
#   encodage raw n'envoie que le body : @timestamp, body.structured (événement Windows), attributes (dont snr),
#   resource.attributes (poste, agent), data_stream (de l'agent, + suffixe GW_DS_SUFFIX avant « .otel »).
# Sortie : topic Kafka windows-eventlog, 1 message JSON = 1 événement ; consultable dans Redpanda Console
#   (http://localhost:8080). Logstash (pool1-gw_kafka_in) le lit en codec json.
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

  # Range l'événement OTel complet dans le body (voir l'en-tête). Ne calcule rien : snr et event.* viennent de l'agent.
  transform/passthrough:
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
          - set(body["observed_timestamp"], FormatTime(observed_time, "%Y-%m-%dT%H:%M:%SZ"))
          - set(body["severity_text"], severity_text) where severity_text != ""
          # contenu d'origine (body.structured / body.text : noms attendus par le modèle d'index logs-*.otel-*)
          - set(body["body"]["structured"], cache["src"]) where IsMap(cache["src"])
          - set(body["body"]["text"], cache["src"]) where IsString(cache["src"])
          - set(body["attributes"], attributes)
          - set(body["resource"]["attributes"], resource.attributes)
          # destination : data_stream.* de l'agent, valeurs par défaut sinon
          - set(body["data_stream"]["type"], attributes["data_stream.type"]) where attributes["data_stream.type"] != nil
          - set(body["data_stream"]["type"], "logs") where body["data_stream"]["type"] == nil
          - set(body["data_stream"]["dataset"], attributes["data_stream.dataset"]) where attributes["data_stream.dataset"] != nil
          # suffixe de la gateway inséré avant « .otel » : windowseventlogreceiver.otel -> windowseventlogreceiver_gw_kafka.otel
          #   ($$ : « $ » littéral pour OTTL ; ${env:…} est remplacé par le collecteur au démarrage)
          - replace_pattern(body["data_stream"]["dataset"], "^(.*?)(\\.otel)?$", "$${1}${env:GW_DS_SUFFIX}$${2}") where attributes["data_stream.dataset"] != nil
          - set(body["dataf_stream"]["dataset"], "${env:GW_DATASET}") where body["data_stream"]["dataset"] == nil
          - set(body["data_stream"]["namespace"], attributes["data_stream.namespace"]) where attributes["data_stream.namespace"] != nil
          - set(body["data_stream"]["namespace"], "default") where body["data_stream"]["namespace"] == nil
          - delete_matching_keys(body["attributes"], "^data_stream\\.")
          # trace de la gateway qui a transmis
          - set(body["labels"]["otel_gateway"], "${env:GW_NAME}")
          # tout est dans le body : attributs OTel vidés
          - delete_matching_keys(attributes, ".*")

  batch/kafka:
    send_batch_size: 1000
    send_batch_max_size: 2000
    timeout: 1s

exporters:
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
      processors: [memory_limiter, transform/passthrough, batch/kafka]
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

### 7.3 Déploiement de la gateway — `otel-gateway/run-gateway.sh`

```bash
#!/bin/bash
# Gateway OTel Contrib (architecture retenue : agent → gateway → Kafka ← Logstash) sur la machine OrbStack otel-gateway.
# Configuration en UN fichier : otel-gateway/gateway.yaml.
#
#   ./otel-gateway/run-gateway.sh          # copie la configuration, valide, (re)lance l'unité otelcol-gateway
#   ./otel-gateway/run-gateway.sh stop     # arrête la gateway
#
# Prérequis (une fois) :
#   - /opt/otelcol-gw/bin/otelcol-contrib (0.166.0, linux arm64) ;
#   - /etc/otelcol-gw/certs/otel-gateway.{crt,key} : certificat serveur signé par la CA du lab ;
#   - OTEL_GW_TOKEN dans .env : jeton bearer des agents (créé une fois, jamais affiché).
# Unité systemd TRANSITOIRE (systemd-run) : elle ne survit pas à un redémarrage de la machine (lab).
# Remplace run-gateways.sh (test A/B) : arrête aussi les anciennes unités otelcol-gw-a et otelcol-gw-b.
# La gateway soc-lab (service otelcol-contrib, port 4317) doit être arrêtée : même port.
set -euo pipefail
LAB_DIR="$(cd "$(dirname "$0")/.." && pwd)"
ORB="$(command -v orb || echo "$HOME/.orbstack/bin/orb")"
M=otel-gateway
U=otelcol-gateway
r() { "$ORB" -m "$M" -u root "$@"; }

r systemctl stop otelcol-gw-a otelcol-gw-b 2>/dev/null || true     # anciennes gateways du test A/B
if [ "${1:-}" = stop ]; then
  r systemctl stop "$U" 2>/dev/null || true
  echo "gateway arrêtée"; exit 0
fi

TOKEN=$(grep '^OTEL_GW_TOKEN=' "$LAB_DIR/.env" | cut -d= -f2-)
[ -n "$TOKEN" ] || { echo "OTEL_GW_TOKEN absent de .env" >&2; exit 1; }
r systemctl is-active -q otelcol-contrib && { echo "La gateway soc-lab (otelcol-contrib) tourne : port 4317 pris." >&2; exit 1; }

echo "==> Configuration"
r sh -c "cat > /etc/otelcol-gw/gateway.yaml" < "$LAB_DIR/otel-gateway/gateway.yaml"
# Environnement (mode 600) : le jeton passe par l'entrée standard, jamais en argument
printf 'GW_TOKEN=%s\nGW_NAME=otel-gateway\nGW_DATASET=windows.gw_kafka\nGW_DS_SUFFIX=_gw_kafka\nGOMAXPROCS=2\n' "$TOKEN" |
  r sh -c 'umask 077; cat > /etc/otelcol-gw/gateway.env'

echo "==> Validation"
r sh -c "set -a; . /etc/otelcol-gw/gateway.env; /opt/otelcol-gw/bin/otelcol-contrib validate --config /etc/otelcol-gw/gateway.yaml" \
  && echo "    gateway.yaml : valide"

echo "==> Démarrage"
r systemctl stop "$U" 2>/dev/null || true
r systemctl reset-failed "$U" 2>/dev/null || true
r systemd-run --unit="$U" --property=EnvironmentFile=/etc/otelcol-gw/gateway.env --property=MemoryMax=2G \
  /opt/otelcol-gw/bin/otelcol-contrib --config /etc/otelcol-gw/gateway.yaml >/dev/null
sleep 5
printf '    %s : %s\n' "$U" "$(r systemctl is-active "$U")"
for u in otelcol-gw-a otelcol-gw-b; do printf '    %s : %s\n' "$u" "$(r systemctl is-active "$u" 2>/dev/null || true)"; done
r ss -ltn | awk '$4 ~ /:(4317|4318|5317|5318|8888)$/ {print "    écoute " $4}'
```

### 7.4 Logstash — `logstash/pipelines/pool1-gw_kafka_in.conf`

Réglages par défaut (`pipeline.workers` 2, `queue.type` memory). Le bloc `if ![data_stream]` traite les messages bruts (voir 3.4) ; sans effet sur les messages complets, qui portent déjà `data_stream`.

```ruby
# Pipeline _IN du pool1 — architecture retenue : agent OTel Contrib → gateway OTel → Kafka ← Logstash → Elasticsearch.
# Topic windows-eventlog (conteneur kafka-lab, consultable dans Redpanda Console http://localhost:8080) :
# 1 message = 1 événement JSON préparé par la gateway (otel-gateway/gateway.yaml, transform/passthrough) :
# @timestamp, body.structured, attributes (dont snr, calculé par l'agent), resource.attributes, data_stream.*
# -> logs-windowseventlogreceiver_gw_kafka.otel-default.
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
  # Message BRUT (gateway en encodage raw SANS transform/passthrough) : le message n'est que l'événement Windows décodé
  # par le récepteur (channel, computer, event_data, message, system_time…), sans data_stream ni @timestamp.
  # Il ne peut pas aller dans le data stream .otel : son modèle d'index fait de « message » un alias de body.text, et
  # Elasticsearch refuse alors 100 % des documents (« Cannot write to a field alias [message] », failure store).
  # -> data stream SANS .otel (modèle logs-*-* standard) et date de l'événement (TimeCreated) au lieu de l'heure de lecture.
  # Sans effet sur les messages complets (transform/passthrough), qui portent déjà data_stream et @timestamp.
  if ![data_stream] {
    date {
      id     => "gw_kafka_raw_date"
      match  => ["system_time", "ISO8601"]
      target => "@timestamp"
    }
    mutate {
      add_field => {
        "[data_stream][type]"      => "logs"
        "[data_stream][dataset]"   => "windows.gw_kafka_raw"
        "[data_stream][namespace]" => "default"
        "[event][dataset]"         => "windows.gw_kafka_raw"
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

Rejoue des lots OTLP capturés (`/opt/otelcol-gw/capture/replay-source.jsonl`, 22 879 événements du 01/12) vers la gateway, en TLS avec le jeton.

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
- `resolve_sids` existe en 0.166 : il ajoute `<Champ>Sid_Resolved` / `_Account` / `_Domain` / `_Type` dans `event_data`.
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


---

## 10. Exploitation : vérifier, mesurer, dépanner

```bash
orb() { ~/.orbstack/bin/orb "$@"; }
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)

# Gateway : état, journal, métriques
orb -m otel-gateway -u root systemctl status otelcol-gateway --no-pager
orb -m otel-gateway -u root journalctl -u otelcol-gateway -o cat --no-pager | tail -20
orb -m otel-gateway curl -s http://127.0.0.1:8888/metrics |
  grep -E '^otelcol_(receiver_accepted|receiver_refused|exporter_sent|exporter_send_failed)_log_records|^otelcol_exporter_queue_size'

# Kafka : messages (Redpanda Console http://localhost:8080) et retard du groupe Logstash
docker exec kafka-lab /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group logstash-pool1-gw

# Logstash
orb -m logstash-1 curl -s 'http://127.0.0.1:9600/_node/stats/pipelines/pool1-gw_kafka_in?pretty' | grep -A4 '"events"'

# Elasticsearch : volume et refus
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/logs-windowseventlogreceiver_gw_kafka.otel-default/_count"
curl -s --cacert certs/ca.crt -u "elastic:$P" "https://localhost:9200/logs-windowseventlogreceiver_gw_kafka.otel-default::failures/_count"
```

**Agent Windows** (dans la VM) :

```powershell
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8899/metrics).Content -split "`n" |
  Select-String '^otelcol_(receiver_accepted|exporter_sent|exporter_send_failed)_log_records'
Get-Content C:\otelcol-contrib\agent-gw.log -Tail 50          # administrateur
Get-Counter '\Process(otelcol-contrib)\% Processor Time','\Process(otelcol-contrib)\Working Set - Private' -SampleInterval 5 -MaxSamples 12
```

---

## 11. Retour arrière

```bash
./otel-gateway/run-gateway.sh stop
~/.orbstack/bin/orb -m otel-gateway -u root systemctl start otelcol-contrib     # gateway soc-lab, si voulu
docker rm -f redpanda-console kafka-lab
P=$(grep '^ELASTIC_PASSWORD=' .env | cut -d= -f2-)
curl -s -u "elastic:$P" -H 'kbn-xsrf: true' -X DELETE http://localhost:5601/api/logstash/pipeline/pool1-gw_kafka_in -w "%{http_code}\n"
curl -s --cacert certs/ca.crt -u "elastic:$P" -X DELETE "https://localhost:9200/_data_stream/logs-windowseventlogreceiver_gw_kafka.otel-default"
```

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
| Gateways | 1 processus sur 1 machine, unité transitoire | pool de N VM (≥ 2 par site) derrière une VIP L4, service systemd permanent |
| Certificat gateway | CA du lab, IP dans le certificat | CA d'entreprise, nom de la VIP ; agents avec `include_system_ca_certs_pool: true` |
| Jeton | un seul | un par site ou par OU, liste `tokens` sur la gateway, rotation |
| Agent | 1 exportateur, 33 récepteurs filtrés par XPath, `start_at: end`, `agent.id` fixe | 1 exportateur vers la VIP, requêtes XPath par rôle (`query`), `agent.id` lu sur le poste, déploiement MSI + configuration par GPO/SCCM/Intune |
| Logstash | tas de 512 Mo, file mémoire sur `*_in` | tas dimensionné, file persistée, `document_id` déterministe contre les doublons |
| Champs | événement OTel tel quel (`body.structured`, `attributes`, `resource`) + ligne `snr` | idem ; ou format Winlogbeat + `pipeline => "winlogbeat-<version>-routing"` si les règles et tableaux de bord l'exigent |

---

## 13. Suite proposée

1. **Logstash :** file persistée et `document_id` déterministe (empreinte de `computer` + `channel` + `record_id`) contre les doublons, y compris lors d'une republication depuis Kafka.
2. **Nettoyage des essais du 07/12 :** supprimer les 24 documents « lot » `otlp_json` du data stream `.otel` et les refus du failure store (désormais indexés dans le data stream brut).
3. **Agent sans valeurs propres au poste :** `agent.id` depuis `resourcedetection` (`host.id` = MachineGuid), `agent.version` par une variable posée au lancement.
4. **Alléger les documents :** passer `filter/security` sur le `body` (règles 2, 4, 5), puis retirer `include_log_record_original` (~moitié du volume).
5. **Sécurité de Kafka :** SASL_SSL (SCRAM) côté gateway et côté Logstash.
6. **Gateway permanente :** unité systemd définitive ; plusieurs gateways derrière une VIP en production.
7. **VM Windows sur le cluster recréé :** réinscrire l'agent Fleet, recréer la clé de `proc-sampler` (passée par fichier, voir 9.12).
8. **Licence :** prévoir la licence Basic et des pipelines Logstash en fichiers locaux, ou une licence payante, avant l'expiration du 06/01/2027.
