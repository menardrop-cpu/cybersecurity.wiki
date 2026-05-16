# OSINT — Open Source Intelligence

---

## Table des matières

1. [Qu'est-ce que l'OSINT?](#quest-ce-que-losint)
2. [Outils pour la Threat Intelligence](#outils-pour-la-threat-intelligence)
3. [Rechercher efficacement sur Google](#rechercher-efficacement-sur-google)
4. [Autres outils OSINT](#autres-outils-osint)
5. [Les autres types d'intelligence (-INT)](#les-autres-types-dintelligence--int)

---

## Qu'est-ce que l'OSINT?

OSINT signifie **Open Source Intelligence**. C'est le renseignement collecté à partir de sources publiquement accessibles: internet, réseaux sociaux, bases de données publiques, presse, forums, etc.

C'est devenu un domaine extrêmement important. Selon la **Defense Intelligence Agency (DIA)**, environ **80% de son renseignement provient aujourd'hui de sources ouvertes**. Et si cette abondance d'information est une opportunité, elle rend aussi la recherche de données précises bien plus difficile.

### Pourquoi je dois maîtriser l'OSINT?

En cybersécurité, l'OSINT m'est utile dans plusieurs situations:
- Reconnaître une infrastructure adverse avant une investigation
- Identifier des IoCs (Indicators of Compromise) sur des plateformes publiques
- Rechercher des TTPs associées à un groupe APT
- Enquêter sur un domaine, une IP, un email ou un username suspect
- Alimenter des rapports de Threat Intelligence

---

## Outils pour la Threat Intelligence

Ce sont les outils que j'utilise le plus fréquemment dans un contexte de Threat Intelligence. Je n'ai pas besoin de tous les mémoriser immédiatement: l'objectif est de savoir qu'ils existent et où chercher quand j'en ai besoin.

---

### VirusTotal

**C'est ma bible pour analyser des malwares.**

Je copie-colle le hash d'un fichier (son identifiant unique), et VirusTotal m'indique tout ce qu'on sait sur lui: est-il malveillant? Quels antivirus le détectent? Est-il associé à des campagnes connues?

**Usages:**
- Analyser un hash de fichier suspect
- Analyser une URL ou un domaine
- Analyser une adresse IP
- Voir les relations entre fichiers, domaines et IPs

**URL:** [https://www.virustotal.com](https://www.virustotal.com)

---

### Any.run

**Un sandbox pour exécuter des malwares en toute sécurité.**

Plutôt que de risquer d'infecter ma machine, j'exécute le malware dans un environnement isolé (sandbox) et j'observe son comportement en temps réel: connexions réseau, fichiers créés, clés de registre modifiées, etc.

**Usages:**
- Analyser dynamiquement un fichier suspect
- Observer le comportement d'un malware
- Identifier les IoCs générés par l'exécution

**URL:** [https://any.run](https://any.run)

---

### Shodan

**Un moteur de recherche pour les adresses IP et les services exposés.**

Contrairement à Google qui indexe des pages web, Shodan indexe des appareils connectés à internet: serveurs, caméras, routeurs, systèmes industriels, etc. J'entre une IP et j'obtiens les services ouverts, les ports, les bannières et bien plus.

**Usages:**
- Identifier les services exposés d'une IP
- Rechercher des systèmes vulnérables exposés publiquement
- Cartographier l'infrastructure d'une organisation

**URL:** [https://www.shodan.io](https://www.shodan.io)

---

### crt.sh

**Un outil pour lister les certificats SSL et les sous-domaines d'un domaine.**

crt.sh interroge les journaux de transparence des certificats SSL/TLS. Cela me permet de découvrir tous les sous-domaines enregistrés pour un domaine donné, même ceux qui ne sont pas publiquement référencés.

**Usages:**
- Énumérer les sous-domaines d'une cible
- Identifier des serveurs de staging ou de dev exposés
- Cartographier l'infrastructure web d'une organisation

**URL:** [https://crt.sh](https://crt.sh)

---

## Rechercher efficacement sur Google

### Qu'est-ce que le Google Dorking?

Le **Google Dorking** (aussi appelé Google Hacking) est une technique qui consiste à utiliser des opérateurs de recherche avancés pour trouver des informations spécifiques sur internet. Ces opérateurs affinent les résultats et permettent de récupérer des données qui ne sont pas facilement accessibles via une recherche standard.

Internet est un océan d'informations. Trouver des données précises sans ces outils, c'est chercher une aiguille dans une botte de foin. Le Google Dorking me permet de:
- Trouver des informations sensibles exposées accidentellement
- Identifier des vulnérabilités sur des sites web
- Collecter des données pour des investigations de sécurité

---

### Les opérateurs de recherche Google

#### `site:` — Rechercher sur un site spécifique

Limite la recherche à un domaine particulier.

```
site:example.com confidential
```

Retourne toutes les pages d'`example.com` contenant le mot "confidential".

---

#### `filetype:` — Rechercher un type de fichier spécifique

Filtre les résultats par extension de fichier.

```
filetype:pdf confidential
```

Retourne tous les fichiers PDF contenant le mot "confidential".

Autres extensions utiles: `xls`, `xlsx`, `doc`, `docx`, `txt`, `csv`, `xml`, `json`, `sql`

---

#### `inurl:` — Rechercher dans l'URL

Cherche un mot ou une phrase dans l'URL d'une page web.

```
inurl:confidential
```

Retourne toutes les pages ayant le mot "confidential" dans leur URL.

---

#### `intitle:` — Rechercher dans le titre d'une page

Cherche un mot ou une phrase dans le titre HTML d'une page web.

```
intitle:confidential
```

Retourne toutes les pages ayant le mot "confidential" dans leur balise `<title>`.

---

#### `cache:` — Voir la version en cache d'une page

Récupère la version en cache d'une page web indexée par Google.

```
cache:example.com
```

Utile quand une page a été modifiée ou supprimée récemment.

---

### Combiner les opérateurs

Les opérateurs se combinent pour créer des requêtes plus précises.

**Exemple: Trouver des fichiers PDF contenant "confidential" sur un site spécifique**

```
site:example.com filetype:pdf confidential
```

**Exemple: Trouver des pages privées indexées par erreur**

```
site:example.com inurl:private
```

**Exemple: Trouver des fichiers texte contenant des mots de passe**

```
filetype:txt "passwords" site:example.com
```

---

### Exemples de Google Dorks

**Trouver des serveurs hébergeant des films:**

```
Joker -inurl:(htm|html|php|pls|txt) intitle:index.of "last modified" (mp4|wma|aac|avi)
```

**Trouver des pages de login exposées:**

```
intitle:"Login" inurl:admin
```

**Trouver des fichiers de configuration exposés:**

```
filetype:env "DB_PASSWORD"
```

**Trouver des listes d'emails:**

```
filetype:xls inurl:"email" site:example.com
```

> **Important:** Le Google Dorking est un outil puissant. Je l'utilise uniquement dans un cadre légal et éthique: tests de sécurité autorisés, bug bounties, ou recherche sur mes propres systèmes.

---

## Autres outils OSINT

### Ghunt

**Outil d'investigation sur les comptes Google.**

Développé par le chercheur en sécurité Mxrch, Ghunt permet d'investiguer sur des comptes Google à partir d'une adresse email ou d'un lien vers un document Google. Il collecte des informations laissées publiquement par un utilisateur.

**Supporte:** Gmail, Google Docs/Slides, YouTube, et d'autres services Google.

**Exemple — Investiguer sur un email:**

```bash
python3 ghunt.py email larry@google.com
```

**Exemple — Investiguer sur un document Google:**

```bash
python3 ghunt.py doc https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms
```

**URL:** [https://github.com/mxrch/GHunt](https://github.com/mxrch/GHunt)

---

### theHarvester

**Outil de reconnaissance externe d'un domaine.**

theHarvester est conçu pour la phase de reconnaissance d'un pentest ou red team assessment. Il collecte du renseignement open source pour cartographier la surface d'attaque externe d'un domaine: noms, emails, adresses IP, sous-domaines, URLs.

**Sources utilisées:** Google, Bing, LinkedIn, Shodan, et bien d'autres.

**Exemple — Scanner le domaine target.com:**

```bash
theHarvester -d target.com -b all
```

**Ce que je récupère:**
- Sous-domaines du domaine cible
- Employés LinkedIn associés à l'organisation
- Emails des employés
- IPs correspondant au domaine

**URL:** [https://github.com/laramies/theHarvester](https://github.com/laramies/theHarvester)

---

### Holehe

**Vérifier si un email est enregistré sur plus de 120 sites.**

Holehe permet de savoir si une adresse email est associée à un compte sur des sites variés: réseaux sociaux, e-commerce, forums, et des sites plus sensibles (forums de hacking, sites adultes, etc.) utiles en investigation.

**Exemple:**

```bash
holehe <email-address>
```

**URL:** [https://github.com/megadose/holehe](https://github.com/megadose/holehe)

---

### Ignorant

**Équivalent de Holehe, mais pour les numéros de téléphone.**

Ignorant vérifie si un numéro de téléphone est enregistré sur une liste de sites connus (Amazon, Instagram, etc.).

**Exemple — Chercher le numéro 0601010101 (France, indicatif 33):**

```bash
ignorant 33 601010101
```

**URL:** [https://github.com/megadose/ignorant](https://github.com/megadose/ignorant)

---

### Maltego

**Outil de visualisation de données et de cartographie de relations.**

Maltego est particulièrement populaire en cybersécurité pour la forensique digitale et la collecte de renseignement. Il permet de mapper l'empreinte digitale d'un individu, de visualiser des réseaux complexes et de découvrir des patterns cachés dans des datasets.

**Usages:**
- Cartographier l'empreinte en ligne d'une personne ou organisation
- Visualiser des relations entre entités (domaines, IPs, emails, personnes)
- Identifier des connexions cachées dans de larges datasets

**URL:** [https://www.maltego.com](https://www.maltego.com)

---

### Sherlock

**Rechercher un username sur des centaines de plateformes.**

Sherlock cherche si un nom d'utilisateur existe sur de nombreux réseaux sociaux et sites web. C'est utile pour cartographier l'empreinte digitale d'un username spécifique.

**Exemple:**

```bash
python3 sherlock.py username123
```

Cette commande vérifie si `username123` existe sur diverses plateformes (Twitter, Instagram, GitHub, Reddit, etc.).

**URL:** [https://github.com/sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)

---

### Nslookup

**Résolution DNS en ligne de commande.**

Nslookup (Name Server Lookup) est un outil de ligne de commande pour interroger des serveurs DNS. Il me permet de trouver l'adresse IP associée à un domaine, ou l'inverse.

**Exemple — Trouver l'IP de example.com:**

```bash
nslookup example.com
```

**Usages:**
- Résolution domaine → IP
- Résolution IP → domaine (reverse DNS)
- Vérifier les enregistrements DNS (MX, NS, etc.)

---

### Whois

**Informations sur le propriétaire d'un domaine ou d'une IP.**

Whois est un protocole qui interroge des bases de données listant les utilisateurs enregistrés d'une ressource internet (nom de domaine, bloc IP). Il me donne des informations comme le propriétaire, les contacts techniques, et les dates d'enregistrement.

**Exemple:**

```bash
whois example.com
```

**Ce que je récupère:**
- Propriétaire du domaine
- Registrar (bureau d'enregistrement)
- Dates de création et d'expiration
- Serveurs DNS associés
- Contacts administratifs et techniques

---

### Tableau récapitulatif des outils

| Outil | Cible | Usage principal |
|-------|-------|----------------|
| VirusTotal | Hash, URL, IP, domaine | Analyser des fichiers et IoCs malveillants |
| Any.run | Fichier suspect | Sandbox dynamique pour malwares |
| Shodan | IP, port, service | Cartographier les services exposés |
| crt.sh | Domaine | Énumérer les sous-domaines via SSL |
| Ghunt | Compte Google, email | Investigation sur comptes Google |
| theHarvester | Domaine | Reconnaissance externe complète |
| Holehe | Email | Trouver les sites associés à un email |
| Ignorant | Numéro de téléphone | Trouver les sites associés à un numéro |
| Maltego | Entité (personne, domaine) | Visualiser des relations et patterns |
| Sherlock | Username | Trouver un username sur les plateformes |
| Nslookup | Domaine, IP | Résolution DNS |
| Whois | Domaine, IP | Informations de propriété |

---

## Les autres types d'intelligence (-INT)

L'OSINT n'est pas le seul type de renseignement. Dans le monde du renseignement (militaire, gouvernemental et cyber), il existe d'autres disciplines. Les connaître me donne une vision plus complète de l'écosystème.

| Type | Nom complet | Description |
|------|-------------|-------------|
| **OSINT** | Open Source Intelligence | Collecté depuis des sources publiquement disponibles: réseaux sociaux, actualités, sites web, rapports publics |
| **HUMINT** | Human Intelligence | Collecté via des sources humaines: espionnage, interrogatoires, informateurs |
| **SIGINT** | Signals Intelligence | Interception de signaux électroniques, incluant les communications (COMINT) et autres signaux (ELINT) |
| **COMINT** | Communications Intelligence | Sous-ensemble du SIGINT, focalisé sur les communications interceptées: voix, texte, digital |
| **ELINT** | Electronic Intelligence | Renseignement issu de signaux électroniques non-communicants, comme les émissions radar |
| **MASINT** | Measurement and Signature Intelligence | Données issues de capteurs mesurant des propriétés physiques: radiation, produits chimiques, activité sismique |
| **GEOINT** | Geospatial Intelligence | Dérivé d'imagerie satellite, de cartes et d'analyse géospatiale |
| **TECHINT** | Technical Intelligence | Renseignement lié aux armes, équipements ou capacités techniques des adversaires |
| **FININT** | Financial Intelligence | Analyse de transactions financières pour tracker le blanchiment d'argent, le financement du terrorisme, la fraude |
| **SOCMINT** | Social Media Intelligence | Sous-ensemble d'OSINT, focalisé sur l'analyse des activités sur les réseaux sociaux |
| **DARKINT** | Dark Web Intelligence | Renseignement collecté sur les marketplaces du dark web, forums et canaux chiffrés |

### Ce que je retiens

En cybersécurité, je vais principalement utiliser:
- **OSINT** au quotidien (recherches publiques, outils, Google Dorking)
- **SOCMINT** pour les investigations sur des individus ou groupes via les réseaux sociaux
- **DARKINT** pour la Threat Intelligence avancée (forums underground, leak de données, vente de credentials)
- **FININT** dans un contexte GRC ou investigations sur des groupes cybercriminels

---

## Ressources complémentaires

| Ressource | Description |
|-----------|-------------|
| [Google Search Operators: The Complete List](https://ahrefs.com/blog/google-advanced-search-operators/) | Liste complète des opérateurs Google |
| [Top 15 OSINT Tools for Expert Intelligence Gathering](https://www.varonis.com/blog/osint-tools) | Sélection d'outils OSINT de référence |
| [Awesome OSINT](https://github.com/jivoi/awesome-osint) | Liste exhaustive de ressources OSINT sur GitHub |
| [OSINT Framework](https://osintframework.com/) | Framework visuel classifiant tous les outils OSINT par catégorie |

---

*Cours basé sur le module Jedha — OSINT (Introduction to Threat Intelligence)*
