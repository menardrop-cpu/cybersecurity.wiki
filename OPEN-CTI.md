# OpenCTI wiki — plateforme de threat intelligence

**Plateforme**: Open Cyber Threat Intelligence (OpenCTI)  
**Version**: 6.5.3  
**Type**: Threat Intelligence Platform (TIP) open-source  
**Durée d'apprentissage**: ~85 minutes  
**Objectif**: Structurer, stocker et visualiser la cyber threat intelligence

---

## Qu'est-ce qu'OpenCTI?

OpenCTI est une plateforme gratuite et open-source conçue pour centraliser la threat intelligence au sein d'une organisation. Elle permet de:
- Structurer les données de sécurité (STIX 2.1)
- Stocker les indicateurs de compromission (IoCs)
- Visualiser les relations entre les menaces
- Collaborer avec d'autres organisations
- Automatiser l'importation de threat feeds externes
- Créer une knowledge base d'intelligence cyber

C'est une alternative open-source aux plateformes payantes comme Recorded Future, ThreatConnect, Anomali ThreatStream ou FireEye Mandiant Advantage.

---

# Plateformes de threat intelligence

Avant de s'immerger dans OpenCTI, il faut comprendre le contexte des TIPs (Threat Intelligence Platforms).

## Plateforme open-source disponibles

### MISP (Malware Information Sharing Platform)

L'une des plateformes open-source les plus populaires pour le threat intelligence. Permet le partage, le stockage et la corrélation des indicateurs de compromission (IoCs). Supporte l'automatisation et l'intégration avec d'autres outils de sécurité.

### OpenCTI (Open Cyber Threat Intelligence)

Conçue pour structurer, stocker et visualiser la cyber threat intelligence. Supporte STIX 2.1 et s'intègre avec d'autres outils de sécurité. Utile pour gérer le threat intelligence tactique, opérationnel et stratégique.

### CRITS (Collaborative Research Into Threats)

Un dépôt de threat intelligence qui aide à corréler les événements de sécurité. Fournit un framework pour la collaboration entre analystes. Focalisé sur le stockage structuré des données de menace.

### Yeti (Your Everyday Threat Intelligence)

Aide à organiser et lier la threat intelligence. Permet l'ingestion de feeds et l'enrichissement des indicateurs. Utile pour le suivi des acteurs de menace, malwares et TTPs.

## Plateformes payantes

### Recorded Future

Intelligence IA et analytics en temps réel pour la threat intelligence. Couvre les menaces cyber, les risques géopolitiques et le monitoring du dark web. S'intègre avec SIEM, SOAR et outils de sécurité. Offre l'intelligence prédictive sur des ensembles de données massifs.

### ThreatConnect

Plateforme TIP + SOAR complète (Security Orchestration, Automation, and Response). Automatise l'analyse et la corrélation de threat intelligence. Inclut un SOC (Security Operations Center) piloté par l'intelligence. Supporte les intégrations avec les outils majeurs de cybersécurité.

### Anomali ThreatStream

Agrège et enrichit les threat feeds. Utilise le machine learning pour analyser et prioriser les menaces. Fournit une visibilité profonde dans les menaces cyber et les patterns d'attaque. S'intègre avec SIEMs et autres outils pour la réponse d'incident.

### FireEye (Mandiant Advantage Threat Intelligence)

Intelligence de niveau nation-state. Intelligence en temps réel sur les APTs (Advanced Persistent Threats). S'intègre avec les produits FireEye/Mandiant et outils tiers. Couvre les TTPs (tactics, techniques, procedures) des acteurs de menace.

---

# Installation d'OpenCTI

## Pré-requis

**Matériel minimum**:
- Architecture CPU: AMD (pas ARM comme Apple M1/M2/M3)
- RAM: 16 Go disponibles
- Stockage: 40 Go
- Système d'exploitation: Linux (Kali Linux recommandé)

**Outils requis**:
- Docker: pour containeriser l'environnement
- Git: pour cloner le code source
- VSCode: optionnel mais recommandé

## Installation étape par étape

### Étape 1: Cloner le dépôt

Créer un dossier OpenCTI:
```bash
mkdir -p /home/<USERNAME>/Desktop/opencti
```

Cloner le code source depuis GitHub:
```bash
git clone https://github.com/OpenCTI-Platform/docker.git /home/<USERNAME>/Desktop/opencti
```

### Étape 2: Créer le fichier .env

Naviguer vers le dossier:
```bash
cd /home/<USERNAME>/Desktop/opencti
```

Créer le fichier .env:
```bash
touch .env
```

Ajouter la configuration:
```
OPENCTI_ADMIN_EMAIL=student@jedha.education
OPENCTI_ADMIN_PASSWORD=STM01D02
OPENCTI_ADMIN_TOKEN=fbefa357-3255-4d64-bcd7-e8836d03add7
OPENCTI_BASE_URL=http://localhost:8080
OPENCTI_HEALTHCHECK_ACCESS_KEY=49b5bfea-e090-4f51-94e7-130c1939ff8b
MINIO_ROOT_USER=9106fc5e-1a08-4780-987c-209fd817aec6
MINIO_ROOT_PASSWORD=63770956-76ed-4089-9984-b37169e8a370
RABBITMQ_DEFAULT_USER=guest
RABBITMQ_DEFAULT_PASS=guest
ELASTIC_MEMORY_SIZE=4G
CONNECTOR_HISTORY_ID=61193bb4-b07f-41c6-aa17-ef73a59562ec
CONNECTOR_EXPORT_FILE_STIX_ID=5dc742e5-5b14-4f55-a853-e54faad7d35e
CONNECTOR_EXPORT_FILE_CSV_ID=b5419ae2-6584-457a-9077-cc5fb7c5d0de
CONNECTOR_IMPORT_FILE_STIX_ID=7ab0fae2-c0b1-4a39-b266-ae72f8d5b42f
CONNECTOR_EXPORT_FILE_TXT_ID=e143a133-06a9-4e5e-997d-adcba0e81b3d
CONNECTOR_IMPORT_DOCUMENT_ID=cd968e0e-7314-4b7e-985f-a76f47b57d9f
CONNECTOR_ANALYSIS_ID=1557c0c0-3b69-4176-a530-acfb06620a57
SMTP_HOSTNAME=localhost
```

### Étape 3: Lancer OpenCTI

Depuis le dossier opencti:
```bash
sudo docker compose up
```

Accéder à http://localhost:8080 avec:
- Email: student@jedha.education
- Mot de passe: STM01D02

---

# Structure d'OpenCTI

OpenCTI organise les données en trois catégories principales. Cette structure est fondamentale pour construire une knowledge base cohérente.

## 1. Hot Knowledge (Données chaudes) 🔥

Les données analysées et mises à jour quotidiennement. Ce sont les découvertes actuelles et les incidents en cours.

### Analysis (Analyse)

**Reports**: Représentent une analyse d'intelligence d'un incident, d'une vulnérabilité ou d'une menace. Contient des propriétés comme le nom, les auteurs, les fichiers attachés.

**Grouping**: Objets liés partageant le même contexte mais sans rapport d'analyse formel. Par exemple, des IoCs rassemblés sans incident confirmé.

**Malware Analysis**: Données détaillées sur un malware spécifique. Utile pour documenter les comportements et les signatures.

**Notes**: Texte libre pour documenter des observations, des hypothèses ou des résultats d'analyse.

**External References**: Sources externes (blogs, papiers, documentations) qui ont permis de créer les objets.

### Cases (Cas)

**Incident Response**: Gestion complète d'un incident. Suivi de toutes les étapes: détection, réponse, mitigation, post-mortem.

**Request for Information**: Demandes additionnelles de contexte sur une menace émergente ou une tendance.

**Request for Takedown**: Infrastructure à arrêter dans le cadre d'une réponse d'incident.

**Tasks**: Liste des actions à accomplir. Utile pour assigner du travail aux équipes.

**Feedbacks**: Retours d'autres analystes ou d'organisations sur une connaissance donnée.

### Events (Événements)

**Incidents**: Événements négatifs survenus sur l'infrastructure. Généralement flaggés par un SIEM ou EDR.

**Sightings**: Observations d'éléments qui ne sont pas encore confirmés comme incidents.

**Observed Data**: Données brutes rarement utilisées directement.

### Observations

**Observables**: Objets qui n'ont pas nécessairement été flaggés comme malveillants. Peuvent être des IPs, des domaines, des fichiers.

**Artefacts**: Objets spécifiques comme des fichiers ou des hashes.

**Indicators**: Observables avec une intention malveillante confirmée et un contexte de sécurité.

**Infrastructures**: Outils et systèmes utilisés par les attaquants pour mener leurs opérations.

---

## 2. Cold Knowledge (Données froides) 🧊

Contexte qui enrichit les données chaudes. Représente les acteurs, les méthodes et les armes des attaquants.

### Threats (Menaces)

**Threat Actors (Groupes)**: APTs (Advanced Persistent Threat groups). Organisations d'attaquants.

**Threat Actors (Individus)**: Attributs représentant un attaquant individuel.

**Intrusion Sets**: Ensemble d'éléments techniques (TTPs, outils, malware) utilisés par des groupes d'attaquants.

**Campaigns**: Séquences d'événements malveillants planifiés et coordonnés.

### Arsenal (Armes)

**Malware**: Code malveillant utilisé pour causer du tort à un système.

**Channels**: Canaux de distribution d'information utilisés par les attaquants (réseaux sociaux, forums sombres).

**Tools**: Logiciels ou matériels légitimes pouvant être abusés par les adversaires.

**Vulnerabilities**: Faiblesses pouvant être exploitées. Liens vers les CVEs.

### Techniques

**Attack Patterns**: Correspondent aux techniques du framework MITRE ATT&CK.

**Narratives**: Suivi des récits utilisés par les attaquants dans les campagnes de désinformation.

**Courses of Action**: Actions prises pour prévenir ou répondre à une attaque.

**Data Sources**: Informations qui peuvent être collectées depuis les logs pour détecter des menaces.

**Data Components**: Utilisés pour détecter les techniques et sous-techniques MITRE ATT&CK.

### Entities (Entités)

**Sectors**: Finance, marketing, pharmaceutique, énergie, etc.

**Events**: Coupe du monde, Jeux Olympiques, conférences de sécurité.

**Organizations**: Microsoft, GitHub, LVMH, organisations de sécurité.

**Systems**: Plateformes technologiques, logiciels spécifiques.

**Individuals**: Personnes réelles (chercheurs, pentesters, attaquants).

### Locations (Localisation)

**Regions**: Amérique du Nord, Europe, Asie.

**Countries**: États-Unis, France, Russie.

**Areas**: Zones géographiques spécifiques comme la Forêt Amazonienne ou la Crimée.

**Cities**: Villes spécifiques Paris, Moscou, Kyiv.

**Positions**: Emplacements précis comme le siège de la CIA.

---

## 3. External Knowledge, Settings & Misc 📚

Gestion de l'infrastructure, des paramètres et des importations externes.

### Connectors (Connecteurs)

Permettent d'importer automatiquement des données de sources externes comme AlienVault OTX, CISA Known Exploited Vulnerabilities, OpenCTI Datasets ou connecteurs personnalisés.

### Settings (Paramètres)

Configuration de l'instance OpenCTI, gestion des utilisateurs, permissions.

### Investigations

Création de dossiers d'investigation pour organiser le travail par sujet.

---

# Protocoles de partage d'intelligence

## Traffic Light Protocol (TLP)

Standard inventé par le UK National Infrastructure Security Coordination Centre pour classifier le partage d'information.

**TLP:CLEAR** (⚪️): Peut être partagé publiquement. Données ouvertes sans restriction.

**TLP:GREEN** (🟢): Partage limité à des communautés spécifiées (ISAC spécialisés par industrie).

**TLP:AMBER** (🟠): Usage interne ou clients spécifiques. Pas de partage public.

**TLP:AMBER+STRICT**: Accès limité au sein de l'organisation. Pas de partage inter-départements.

**TLP:RED** (🔴): Seulement personnes autorisées. Accès très restreint.

## Permissible Action Protocol (PAP)

Classifie ce que le destinataire peut faire avec l'information.

**PAP:CLEAR** (⚪️): Usage libre et partage autorisé. Données open-source.

**PAP:GREEN** (🟢): Usage libre mais pas de partage public. Comme ISAC vers autres industries.

**PAP:AMBER** (🟠): Usage seulement au sein de l'organisation qui reçoit.

**PAP:RED** (🔴): Pas d'action possible sans autorisation explicite.

---

# Créer de la connaissance dans OpenCTI

## Créer un Report (Rapport)

Un report est le point de départ de la plupart des analyses quotidiennes.

**Étapes**:
1. Aller à "Hot Knowledge" → "Analysis" → "Reports"
2. Créer un nouveau report avec nom, auteurs, source
3. Ajouter les TLP et PAP appropriés
4. Ajouter une description détaillée
5. Lier aux observables, malwares et threat actors

Un report contient des références à d'autres objets et crée des relationships.

## Créer des Observables

Les observables représentent les indicateurs techniques (IPs, domaines, hashes).

**Points importants**:
- Créer un observable (ex: adresse IP)
- Attribuer un score de confiance (0-100%)
- Ajouter des métadonnées (source, date, contexte)
- Les observables ne sont pas automatiquement malveillants

## Créer des Indicators

Un indicator est un observable qui a été confirmé comme malveillant.

**Différence observable/indicator**:
- Observable: Donnée brute (peut être bénigne ou malveillante)
- Indicator: Observable avec contexte malveillant confirmé

C'est une duplication intentionnelle permettant de garder la distinction entre données brutes et données enrichies.

## Créer du Malware

Dans "Cold Knowledge" → "Arsenal" → "Malware":
1. Créer une entrée malware
2. Ajouter le nom, la famille, le type
3. Lier aux samples/hashes connus
4. Documenter les comportements
5. Créer des relationships avec les threat actors

## Créer Threat Actors

Dans "Cold Knowledge" → "Threats" → "Threat Actors":
1. Créer une entrée pour le groupe APT
2. Ajouter les noms alternatifs (CrowdStrike, FireEye, Microsoft)
3. Ajouter les pays d'origine
4. Lier aux intrusion sets, malwares et techniques MITRE ATT&CK

## Créer des Relationships

Les relationships lient les objets ensemble et racontent une histoire d'attaque.

**Exemples de relationships**:
- Threat Actor **uses** Malware
- Campaign **targets** Organization
- Malware **exploits** Vulnerability
- Indicator **indicates** Attack Pattern
- Threat Actor **originates-from** Location

Les relationships sont essentielles pour construire la connaissance interconnectée dans OpenCTI.

---

# Importer des données externes avec les connecteurs

## Pourquoi utiliser les connecteurs?

Les connecteurs automatisent l'importation de threat feeds externes (AlienVault, CISA, etc.). Cela permet de:
- Enrichir automatiquement la plateforme
- Rester à jour sur les menaces émergentes
- Éviter la saisie manuelle
- Réduire les faux positifs

## Connecteurs disponibles

**OpenCTI Datasets**: Secteurs, géographie, entreprises.

**CISA Known Exploited Vulnerabilities**: CVEs réellement exploitées en pratique.

**AlienVault OTX**: Pulses et indicators de la communauté AlienVault.

**Connecteurs personnalisés**: Créer des connecteurs pour des sources spécifiques.

## Installation du connecteur AlienVault

### Étape 1: Obtenir une API Key AlienVault

1. Aller à https://otx.alienvault.com/
2. Créer un compte
3. Aller à Settings > OTX Key
4. Copier la clé API

### Étape 2: Mettre à jour docker-compose.yml

Ajouter ce service du connecteur AlienVault:

```yaml
connector-alienvault:
  image: opencti/connector-alienvault:6.5.3
  environment:
    - OPENCTI_URL=http://opencti:8080
    - OPENCTI_TOKEN=${OPENCTI_ADMIN_TOKEN}
    - CONNECTOR_ID=143be47c-7719-4bb6-93b6-aeb136809cd6
    - CONNECTOR_NAME=AlienVault
    - CONNECTOR_SCOPE=alienvault
    - CONNECTOR_LOG_LEVEL=error
    - CONNECTOR_DURATION_PERIOD=PT30M
    - ALIENVAULT_BASE_URL=https://otx.alienvault.com
    - ALIENVAULT_API_KEY=VOTRE_CLE_API_ICI
    - ALIENVAULT_TLP=White
    - ALIENVAULT_CREATE_OBSERVABLES=true
    - ALIENVAULT_CREATE_INDICATORS=true
    - ALIENVAULT_GUESS_MALWARE=true
    - ALIENVAULT_GUESS_CVE=true
    - ALIENVAULT_ENABLE_RELATIONSHIPS=true
    - ALIENVAULT_INTERVAL_SEC=1800
  restart: always
  depends_on:
    opencti:
      condition: service_healthy
```

Remplacer `VOTRE_CLE_API_ICI` par la clé API AlienVault réelle.

### Étape 3: Redémarrer OpenCTI

```bash
sudo docker compose restart
```

Le connecteur commencera à importer automatiquement les données d'AlienVault toutes les 30 minutes.

---

# Points clés à retenir

## Pas de vérité absolue

La façon de créer les objets et les relationships dans OpenCTI dépend entièrement des besoins organisationnels. Il n'y a pas une seule "bonne façon".

L'important est de construire une plateforme robuste, cohérente et utile à long terme pour l'organisation.

## Hot vs Cold Knowledge

**Hot**: Analyse quotidienne, incidents, rapports d'analyse, événements détectés.
**Cold**: Contexte qui enrichit (acteurs, malwares, techniques, organisations).

## La puissance des relationships

Les relationships transforment OpenCTI d'une simple base de données en un système de connaissance interconnecté.

Par exemple: Threat Actor → uses → Malware → exploits → Vulnerability → affects → Organization

Cette chaîne raconte toute l'histoire de la menace et permet une compréhension complète.

## Collaboration et partage

OpenCTI brille dans la collaboration:
- Partage de rapports avec d'autres organisations
- Enrichissement par d'autres analystes
- Automatisation avec les connecteurs externes
- Standards de partage (TLP, PAP)

## Qualité vs Quantité

Un nombre limité d'objets bien structurés vaut mieux qu'une plateforme remplie de données incohérentes. La qualité de la connaissance est plus importante que la quantité.

---

# Ressources supplémentaires

**Documentation officielle**: https://docs.opencti.io/

**GitHub OpenCTI**: https://github.com/OpenCTI-Platform/

**Connecteurs OpenCTI**: https://github.com/OpenCTI-Platform/connectors/

**Télécharger OpenCTI**: https://github.com/OpenCTI-Platform/docker

---


OpenCTI est une plateforme puissante pour centraliser et organiser la threat intelligence au sein d'une organisation. Elle offre une alternative open-source viable aux plateformes payantes tout en restant flexible et intégrable.
