# Introduction to Threat Intelligence: Advanced Persistent Threats (APT)

---

## Table des matières

1. [Qu'est-ce qu'une APT?](#quest-ce-quune-apt)
2. [Caractéristiques clés des APT](#caractéristiques-clés-des-apt)
3. [Le cycle de vie d'une APT](#le-cycle-de-vie-dune-apt)
4. [Conventions de nommage](#conventions-de-nommage)
5. [Catégories de menaces cyber](#catégories-de-menaces-cyber)
6. [Motivations des APT](#motivations-des-apt)

---

## Qu'est-ce qu'une APT?

Une **Advanced Persistent Threat (APT)** est une campagne d'attaque cyberattaque sophistiquée et continue, orchestrée par des acteurs menaces hautement compétents, souvent soutenus par des états ou des organisations criminelles bien financées.

### Décomposition du terme

- **Advanced** = Techniques sophistiquées (exploits zero-day, malware personnalisé, ingénierie sociale)
- **Persistent** = L'attaquant maintient un accès long terme et discret
- **Threat** = C'est une véritable menace pour les organisations

### Qui crée les APT?

- **États-nations** (Russie, Chine, Iran, Corée du Nord, etc.)
- **Organisations criminelles bien financées** (syndicats cybercrimines)
- **Groupes de hackers mercenaires** (hackers à louer)

### Est-ce que mon organisation est menacée?

Pas toutes les organisations sont menacées par les APT au même niveau.

**Organisations hautement ciblées:**
- Agences gouvernementales
- Infrastructure critique (énergie, transports, santé)
- Grandes entreprises (défense, tech, finance)
- Institutions de recherche

**Organisations moins ciblées directement, mais à risque via supply chain:**
- PME et startups
- Fournisseurs et sous-traitants
- Services de support tiers

### Autres menaces cyber (non-APT)

Même si mon organisation n'est pas ciblée par une APT, je dois connaître ces autres menaces:

**Cybercriminels**
Groupes plus petits cherchant un profit financier via ransomware, fraude bancaire, vol de données, vol de crypto-monnaies.
> Exemple: REvil, Conti Group

**Hacktivistes**
Groupes idéologiques conduisant des attaques pour activism social ou politique, exposer la corruption, raisons de principe.
> Exemple: Anonymous, Syrian Electronic Army

**Menaces internes (Insider Threats)**
Employés, contractants, freelancers avec accès interne qui fuient des données, abusent de leurs privilèges, sabotent l'infrastructure.
> Exemple célèbre: Edward Snowden (fuite NSA)

**Script Kiddies**
Hackers moins compétents qui utilisent des exploits basiques, cherchent la reconnaissance, causent du chaos.
> Exemple: "PlugwalkJoe" (hackant Twitter pour scams Bitcoin)

---

## Caractéristiques clés des APT

### 1. Techniques Avancées

Les APT utilisent des méthodes sophistiquées qui vont bien au-delà des attaques de masse:

- **Exploits zero-day**: Vulnérabilités non découvertes utilisées avant que personne les connaisse
- **Malware custom**: Code malveillant conçu spécifiquement pour l'attaque
- **Social Engineering raffiné**: Phishing hyper-ciblé avec recherche OSINT approfondie
- **Supply chain attacks**: Compromission des fournisseurs pour accéder à la cible

> Exemple: SolarWinds (APT29) a injecté du code malveillant dans les mises à jour officielles du logiciel.

### 2. Persistance

Une APT ne disparaît pas après une première intrusion:

- **Backdoors**: Accès "portes dérobées" installées pour un retour facile
- **Multiple implants**: Plusieurs malwares pour redondance si l'un est découvert
- **Dormant periods**: L'attaquant reste silencieux pendant des mois, puis se réactive
- **Credential harvesting**: Vol de credentials pour accès légitimes

> Durée typique: 6 mois à plusieurs années avant découverte

### 3. Ciblage Précis

Les APT ne lancent pas des filets larges. Elles visent:

- Une industrie spécifique (secteur aérien, énergie, santé)
- Un gouvernement particulier
- Une grande entreprise avec données précieuses
- Un projet de recherche sensible

Contrairement aux ransomware de masse qui attaquent n'importe quelle entreprise.

### 4. Discrétion et Évasion

L'APT veut rester invisible longtemps. Techniques utilisées:

- **Encryption**: Trafic réseau chiffré pour éviter la détection
- **Polymorphic malware**: Le malware change sa signature constamment
- **Fileless attacks**: Exploitation de tools légitimes (PowerShell, cmd.exe) sans fichiers malveillants
- **Log deletion**: Suppression des traces dans les event logs
- **Living-off-the-land**: Utilisation de outils système légitimes pour opérations malveillantes

### 5. Approche Multi-étapes

Une APT suit un processus structuré et patient (détaillé dans la section "Cycle de vie"):

1. Reconnaissance préalable
2. Accès initial discret
3. Escalade de privilèges
4. Mouvement latéral dans le réseau
5. Exfiltration des données ciblées
6. Couverture des traces

### Pourquoi les APT sont-elles si efficaces?

1. **Ressources abondantes**: Financement d'état ou criminel
2. **Expertise élevée**: Équipes de spécialistes en sécurité
3. **Temps illimité**: Pas de pression pour agir rapidement
4. **Patience**: Peuvent attendre des mois avant de passer à l'action
5. **Objectif clair**: Savent exactement ce qu'elles cherchent

### Indicateurs d'une APT (IOCs - Indicators of Compromise)

Quand je chasse une APT, je regarde:

- **Fichiers mal à propos**: Exécutables bizarres, scripts dans des dossiers système
- **Connexions réseau suspectes**: IP/domaines inconnus, ports non-standards
- **Activité de compte suspecte**: Logins en heures bizarres, escalade de privilèges
- **Comportement anormal**: Volumes de données énormes transférées
- **Tools de reconnaissance**: Présence de Mimikatz, PsExec sur les systèmes

---

## Le cycle de vie d'une APT

Une APT suit un processus structuré en 6 phases principales. Comprendre ce cycle me permet d'identifier où une attaque se situe et comment réagir.

```
Reconnaissance → Initial Compromise → Privilege Escalation → Lateral Movement → Data Exfiltration → Cover Tracks
```

---

### Phase 1: Reconnaissance

**Qu'est-ce que c'est?**

L'attaquant rassemble des informations sur la cible avant toute intrusion réelle.

**Tactiques utilisées:**

*OSINT (Open Source Intelligence)*
- Recherche Google, Shodan, LinkedIn
- Analyse des sites web publics
- Recherche DNS, WHOIS
- Archivage de pages (Wayback Machine)

*Social Engineering reconnaissance*
- Appels prétexting
- Connexion avec des employés sur LinkedIn
- Recherche des points faibles des personnes clés

*Technical scanning*
- Port scanning (Nmap)
- Vulnerability scanning
- Recherche de services exposés

**Ce que j'identifie:**
- Architecture réseau et systèmes
- Employés clés (IT, managers, execs)
- Niveau de sécurité existant
- Services exposés à internet
- Dépendances et fournisseurs

> Durée typique: Plusieurs semaines

---

### Phase 2: Initial Compromise

**Qu'est-ce que c'est?**

L'attaquant gagne son premier accès au réseau de la cible.

**Vecteurs d'attaque courants:**

*Phishing*
- Email malveillant contenant lien ou pièce jointe
- Hyper-ciblé basé sur reconnaissance

*Exploitation de vulnérabilités*
- Zero-day ou vulnérabilités non patchées
- Services web exposés (RDP, SSH)
- Vulnérabilités d'application web

*Credential stuffing*
- Utilisation de credentials leakés d'autres breaches
- Password spraying sur services publics

*Supply chain*
- Compromission d'un fournisseur/partenaire
- Injection dans software updates

**Résultat:**

L'attaquant établit un "foothold" (prise de pied) initial, souvent:
- Un shell reverse sur un ordinateur de bureau
- Un backdoor sur un serveur
- Un compte de service compromis

---

### Phase 3: Privilege Escalation

**Qu'est-ce que c'est?**

L'attaquant élève ses permissions de simple utilisateur à administrateur ou administrateur de domaine.

**Techniques utilisées:**

*Exploitation de vulnérabilités système*
- Unpatched kernel vulnerabilities
- Local privilege escalation exploits

*Credential harvesting*
- Extraction de mots de passe en mémoire (Mimikatz)
- Extraction de tickets Kerberos
- Récupération de credentials dans les fichiers

*Misconfiguration exploitation*
- Sudoers mal configuré (Linux)
- UAC bypass (Windows)
- Services fonctionnant avec droits élevés

**Importance critique:**

Sans escalade de privilèges, l'attaquant reste limité aux permissions d'un utilisateur normal. C'est le passage obligatoire pour contrôler le réseau.

---

### Phase 4: Lateral Movement

**Qu'est-ce que c'est?**

L'attaquant se déplace à travers le réseau pour accéder aux systèmes de valeur.

**Techniques utilisées:**

*Pass-the-Hash / Pass-the-Ticket*
- Utilisation directe de hashes NTLM ou tickets Kerberos
- Pas besoin du vrai mot de passe

*Exploitation de services mal configurés*
- SMB shares avec mauvaises permissions
- Services Windows faisant confiance aux machines du réseau
- NFS mal configuré (Linux)

*Kerberoasting*
- Demande de tickets TGS pour comptes de service
- Tentative d'offline cracking

*Network enumeration*
- Scan des machines accessibles
- Identification des admin locaux
- Mapping du réseau

**Objectif:**

Trouver et accéder aux serveurs de données, bases de données, serveurs d'authentification (Domain Controllers).

---

### Phase 5: Data Exfiltration

**Qu'est-ce que c'est?**

L'attaquant extrait les données ciblées de l'organisation.

**Ce qui est exfiltré:**
- **Propriété intellectuelle** (plans, designs, code)
- **Données financières** (états comptables, contrats, stratégie)
- **Informations d'identification** (usernames, passwords, tokens)
- **Secrets d'état** (documents classifiés, intelligence)
- **Données clients** (PII, données de santé)

**Techniques d'exfiltration:**

*Encrypted channels*
- HTTPS, SSH tunnel
- Chiffrement custom

*Cloud storage*
- Upload sur Google Drive, Dropbox
- Compte cloud légitime de la cible compromis

*DNS tunneling*
- Données encodées dans requêtes DNS
- Difficile à détecter avec DLP traditionnel

*Covert C2 channels*
- Steganographie (données cachées dans images)
- Protocoles obscurs
- Low and slow exfiltration (peu de données, longtemps)

**Évasion DLP:**

L'attaquant contourne intentionnellement les Data Loss Prevention systems:
- Chiffrement avant exfiltration
- Petits volumes sur long terme
- Utilisation de protocoles non-standards

---

### Phase 6: Cover Tracks

**Qu'est-ce que c'est?**

L'attaquant efface les preuves de son intrusion pour rester indétecté longtemps.

**Actions de nettoyage:**

*Log deletion*
- Suppression des event logs Windows
- Suppression de logs syslog/auth (Linux)
- Suppression des logs de firewall/proxy

*Malware removal*
- Suppression des fichiers malveillants identifiés
- Arrêt des processus malveillants visibles

*Disabling security tools*
- Désactivation d'antivirus
- Arrêt des EDR (Endpoint Detection & Response)
- Désactivation de la monitoring

*Account cleanup*
- Suppression des comptes créés
- Réinitialisation des passwords changés

**Objectif:**

Rendre l'intrusion invisible, permettre un retour futur via les backdoors installées, prolonger l'accès maximum.

---

### Chronologie typique d'une APT

| Période | Phase |
|---------|-------|
| Mois 1-2 | Reconnaissance |
| Mois 2-3 | Initial Compromise (phishing réussi) |
| Jour 1 | Attaquant sur la machine |
| Jour 2-5 | Escalade de privilèges |
| Jour 5-30 | Lateral Movement, exploration |
| Jour 30-60 | Identification et exfiltration des données ciblées |
| Jour 60-90 | Cover tracks, installation de backdoors |
| Jour 90-365 | Attaquant dort, retour quand besoin |

> Découverte moyenne: Entre 200-300 jours après intrusion initiale

---

## Conventions de nommage

Dans le domaine de la Threat Intelligence, les chercheurs et entreprises de sécurité donnent des noms aux groupes APT pour faciliter la communication entre analystes, tracker les campagnes dans le temps, et identifier rapidement un groupe par sa signature.

**Le problème:** Il existe de nombreuses conventions, et un même groupe a souvent plusieurs noms. Je dois les connaître pour naviguer la littérature cyber.

---

### 1. Convention CrowdStrike

CrowdStrike est un leader en Threat Intelligence. Leur convention utilise des **noms d'animaux** pour catégoriser les acteurs par pays/motivation.

| Animal | Type | Exemples | Notes |
|--------|------|----------|-------|
| 🐻 Bear | APT Russe | APT29 (Cozy Bear), APT28 (Fancy Bear) | État-nation Russie |
| 🐼 Panda | APT Chinoise | APT10 (MenuPass), APT41 (Barium) | État-nation Chine |
| 🐱 Kitten | APT Iranienne | APT35 (Charming Kitten) | État-nation Iran |
| 🐎 Chollima | APT Nord-Coréenne | Velvet Chollima | État-nation Corée du Nord |
| 🦬 Buffalo | APT Vietnamienne | Ocean Buffalo | État-nation Vietnam |
| 🐯 Tiger | APT Indienne | Hazy Tiger | État-nation Inde |
| 🐆 Leopard | APT Pakistanaise | SideWinder | État-nation Pakistan |
| 🐺 Wolf | Hackers Solo | Cybercriminals for hire | Mercenaires cyber |
| 🐍 Snake | Espionnage cyber | Turla (groupe russe) | Espionnage cross-nation |
| 🦜 Parrot | Social engineering | Phishing & scams | Fraude et phishing |
| 🦡 Badger | Insider threats | Employés leakant data | Menaces internes |
| 🐺 Jackal | Hacktivistes | Anonymous, Syrian Electronic Army | Activism idéologique |
| 🕷️ Spider | eCrime | Cybercrime financier | Crimes pour profit |

**Comment les utiliser:**

Si j'entends parler du "Cozy Bear", je sais:
- C'est une APT russe (Bear = Russia)
- C'est aussi appelé APT29
- C'est de l'espionnage gouvernemental

---

### 2. Convention FireEye (Mandiant/Trellix)

FireEye utilise une simple **numérotation APT + pays**.

| APT IDs | Pays | Exemples |
|---------|------|----------|
| APT1, APT2, APT3, APT10, APT19, APT20, APT30, APT40, APT41 | 🇨🇳 Chine | APT10 (MenuPass), APT41 (Barium) |
| APT33, APT34, APT35, APT39 | 🇮🇷 Iran | APT34 (OilRig) |
| APT37, APT38 | 🇰🇵 Corée du Nord | APT38 (Lazarus) |
| APT28, APT29 | 🇷🇺 Russie | APT28 (Fancy Bear), APT29 (Cozy Bear) |
| APT32 | 🇻🇳 Vietnam | APT32 (OceanLotus) |

**Avantages:** Simple et systématique, numérotation = ordre de découverte.

**Désavantages:** Pas mémorable, beaucoup d'APT entre 1-40.

---

### 3. Convention Microsoft

Microsoft utilise une **thématique météorologique** pour les groupes nation-state et cybercrimels.

| Groupe | Alias | Type |
|--------|-------|------|
| Nobelium | APT29 | État-nation Russie |
| Storm-0558 | ? | Cybercrime |
| Sangria Tempest | FIN7 | Cybercrime |
| Iridium Tempest | APT28 | État-nation Russie |

---

### 4. Autres conventions populaires

**Proofpoint (TA + Number)** — Focus phishing & malware delivery
- TA505 = FIN7 (cybercrime)
- TA542 = Emotet (malware botnet)
- TA4557 = Groupe phishing spécifique

**Palo Alto Unit 42** — Noms de créatures/éléments
- Cobalt Spider = TA505
- Gallium = Groupe APT chinois

**SecureWorks** — Couleurs + descripteur
- GOLD EVERGREEN = Lazarus Group (Corée du Nord)
- COBALT MIRAGE = Groupe APT iranien

**Check Point** — Color-based
- IndigoZebra = APT chinois
- Camaro Dragon = Groupe APT

---

### Tableau comparatif: même groupe, plusieurs noms

```
GROUPE: Lazarus Group (Corée du Nord, principalement financier)

Noms possibles:
├─ CrowdStrike:  Chollima / Velvet Chollima
├─ FireEye:      APT38
├─ Microsoft:    Iridium Tempest
├─ Proofpoint:   TA444
├─ Unit 42:      Gallium
└─ SecureWorks:  GOLD EVERGREEN
```

C'est le même groupe, mais 6 noms différents.

---

### Cheat Sheet rapide

| Si je vois... | Ça veut dire... |
|---------------|-----------------|
| "Bear" | Russie, probable APT28/APT29 |
| "Panda" | Chine, probable APT10/APT41 |
| "Kitten" | Iran, probable APT35 |
| "Chollima" | Corée du Nord, probable APT38 |
| "Tempest" | Microsoft naming, état-nation probable |
| "TA" + numéro | Proofpoint, focus phishing/malware |

> Je ne mémorise pas les détails: c'est normal et accepté même par les experts. Je reconnais les patterns.

---

## Catégories de menaces cyber

Pas toute attaque cyber est une APT. Le paysage de menaces inclut plusieurs catégories, chacune avec des objectifs, méthodes et impacts différents.

---

### 1. Advanced Persistent Threats (APT)

**Définition:** Campagnes d'attaque hautement sophistiquées, souvent État-nation, avec accès long-terme et ciblage précis.

**Caractéristiques:**
- Techniques avancées
- Persistance (mois à années)
- Ciblage très précis
- Ressources abondantes

**Motivations principales:** Espionnage de gouvernement, vol de propriété intellectuelle, destabilisation politique, intelligence militaire.

**Exemples:** APT29 (Cozy Bear) Russie, APT10 (MenuPass) Chine, APT34 (OilRig) Iran

**Industries ciblées:** Gouvernement, défense, énergie, tech, finance

---

### 2. Cybercriminalité (eCrime)

**Définition:** Groupes criminels cherchant profit financier via cyberattaques.

**Caractéristiques:**
- Focus sur le profit
- Moins patient que les APT
- Attaques de masse possibles

**Méthodes principales:**
- **Ransomware**: Chiffrement de fichiers + demande de rançon
- **Fraude bancaire**: Vol de credentials, fausse représentation
- **Vol de crypto**: Attaque des exchanges
- **Phishing de masse**: Pour vols d'identité, fraud

**Exemples:** REvil (Russie), FIN7, Conti Group, Emotet

**Industries ciblées:** Toutes (focus: finance, healthcare, PME)

---

### 3. Hacktivism

**Définition:** Attaques cyber pour raisons idéologiques, politiques ou sociales.

**Caractéristiques:**
- Motivation idéologique (pas financière)
- Souvent public/revendication d'attaque
- Réseau distribué (loose organization)

**Tactiques:**
- **Defacement**: Modification de sites web
- **DDoS**: Attaques par saturation réseau
- **Data leaks**: Publication de documents sensibles

**Exemples:** Anonymous, Syrian Electronic Army, Killnet, GhostSec

**Causes typiques:** Censure gouvernementale, corruption politique, droits humains, libertés numériques

---

### 4. Menaces Internes (Insider Threats)

**Définition:** Employés, contractants ou freelancers avec accès interne conduisant des attaques.

**Types d'insider threats:**

*Type 1: Malveillant intentionnel*
- Employé furieux sabotant systèmes
- Vente intentionnelle de données
- Exemple: Edward Snowden (NSA whistleblower)

*Type 2: Négligent*
- Employé accidentellement causant une fuite
- Pas malveillant, juste careless

*Type 3: Compromis*
- Employé hacké/blackmailé
- Attaquant utilisant credentials de l'employé

**Prévention:**
- Least privilege access
- Monitoring des actions sensibles
- Audit des logs de départ

---

### 5. Script Kiddies

**Définition:** Hackers moins compétents utilisant tools/exploits publics sans comprendre le fonctionnement.

**Caractéristiques:**
- Compétences techniques limitées
- Motivation: Reconnaissance, chaos, fun
- Impact généralement faible (mais possible)

**Méthodes:** Exploits téléchargés, DDoS via botnets publics, SQL injection simple, phishing basique.

**Exemple:** "PlugwalkJoe" (hackant Twitter pour scam Bitcoin)

**Danger sous-estimé:** Même s'ils sont moins sophistiqués, ils peuvent causer du downtime, voler des données, coûter de l'argent en remédiation, ou servir de porte d'entrée pour une APT.

---

### 6. Supply Chain Attackers

**Définition:** Attaquants visant des fournisseurs/sous-traitants pour accéder à clients plus importants.

**Comment ça marche:**
```
Attaquant → Compromet fournisseur → Utilise comme pont → Accède au client important
```

**Exemples historiques:**
- **SolarWinds (2020)**: APT29 a injecté malware dans mise à jour logicielle — Affecta +18,000 clients dont le gouvernement US
- **Kaseya Ransomware (2021)**: REvil a compromis software update — Affecta 1500+ organizations en cascade

**Pourquoi c'est efficace:**
- Fournisseur = accès au client
- Clients font confiance aux updates du fournisseur
- Une seule compromission = accès à beaucoup d'organizations

---

### Matrice de comparaison

| Catégorie | Sophistication | Patience | Ciblage | Ressources | Motivation |
|-----------|----------------|----------|---------|-----------|-----------|
| APT | Très haute | Très haute | Hyper ciblé | État/org criminelle | Espionnage, géopolitique |
| eCrime | Moyenne-haute | Moyenne | Secteur | Crime syndicate | Profit financier |
| Hacktivism | Faible-moyenne | Basse | Idéologique | Bénévoles | Idéologie/politique |
| Insider | Moyenne | Variable | Très ciblé | Solo/petit groupe | Revanche, profit |
| Script Kiddies | Faible | Basse | Random/mass | Aucun | Reconnaissance, chaos |
| Supply Chain | Moyenne-haute | Haute | Via fournisseur | Variable | Variable |

---

## Motivations des APT

Chaque groupe APT a des motivations spécifiques qui dictent qui ils ciblent, quoi ils cherchent, comment ils opèrent, et quand ils attaquent. Je dois comprendre ces motivations pour prédire qui pourrait attaquer mon organisation, identifier les groupes basé sur le type de données volées, et préparer ma défense en conséquence.

---

### 1. Motivations Financières 💰

**Techniques:**
- Ransomware (chiffrement + demande rançon)
- Vol de crypto-monnaies
- Fraude bancaire
- Vol de propriété intellectuelle (IP)
- Extortion

**Cibles principales:**
- Institutions financières
- Crypto exchanges
- Corporations avec propriété intellectuelle
- PME/PMI (cibles faciles)
- Hôpitaux (données sensibles, willing to pay ransom)

**Groupes notables:**

| Groupe | Origine | Attaques principales | Motivation |
|--------|---------|---------------------|-----------|
| APT38 (Lazarus Group) | 🇰🇵 Corée du Nord | SWIFT banking heists, Bangladesh Bank ($81M) | Financer régime nord-coréen |
| REvil (Sodinokibi) | 🇷🇺 Russie | Kaseya, JBS Foods (rançon $11M) | Profit direct via ransomware |
| FIN7 (Carbanak) | Unknown | Vol $1B+ de banques, systèmes POS | Cybercrime syndicate |
| Conti Group | 🇷🇺 Russie | Extortion ransomware sur hôpitaux, gouvernements | Rançons et data leaks |
| DarkSide | 🇷🇺 Russie | Colonial Pipeline ransomware (2021) | Infrastructure critique = grosses rançons |

---

### 2. Motivations Politiques 🏛️

**Techniques:**
- Vol de documents classifiés
- Espionnage des agences gouvernementales
- Hack de systèmes militaires
- Interference électorale
- Disinformation campaigns

**Cibles principales:**
- Gouvernements étrangers
- Agences de défense & intelligence
- Organisations politiques (partis)
- Instituts de recherche sensibles
- Infrastructure critique (pour leverage politique)

**Groupes notables:**

| Groupe | Origine | Attaques principales | Motivation |
|--------|---------|---------------------|-----------|
| APT28 (Fancy Bear) | 🇷🇺 Russie (GRU) | DNC Hack 2016, NotPetya, hack anti-dopage Olympic | Influence politique, retaliation |
| APT29 (Cozy Bear) | 🇷🇺 Russie (FSB) | SolarWinds 2020, Democratic Party, NATO targeting | Long-term espionnage gouvernemental |
| APT33 (Elfin) | 🇮🇷 Iran | Secteur aéronautique, défense, énergie | Cyberwarfare, intelligence militaire |
| APT34 (OilRig) | 🇮🇷 Iran | Espionnage gouvernements Moyen-Orient | State-backed intelligence operations |
| Charming Kitten (APT35) | 🇮🇷 Iran | Phishing contre activistes, journalistes | Suppression politique interne |
| Turla (Snake Group) | 🇷🇺 Russie | Espionnage EU/NATO | Long-term intelligence gathering |
| APT10 (MenuPass) | 🇨🇳 Chine | Cloud Hopper supply chain | Vol secrets défense & industriels |

---

### 3. Motivations Sociales 🌍

**Techniques:**
- Defacement (modification de sites)
- DDoS (attaques par saturation)
- Data leaks (publication de documents)
- Hacking symbolique (message politique)

**Cibles principales:**
- Gouvernements répressifs
- Corporations "unethical"
- Agences de surveillance
- Organisations media
- Infrastructure utilisée pour oppression

**Groupes notables:**

| Groupe | Origine | Attaques principales | Motivation |
|--------|---------|---------------------|-----------|
| Anonymous | Worldwide | Operation Payback, DDoS PayPal, Project Chanology | Anti-establishment, liberté |
| Syrian Electronic Army (SEA) | 🇸🇾 Syrie | Defacement CNN, BBC, hack Associated Press | Pro-Assad propaganda |
| Killnet | 🇷🇺 Russie | DDoS NATO, pays western, Ukraine context | Pro-Russian hacktivism |
| LulzSec | Worldwide | Sony PSN hack, FBI defacement | Anti-corporate protest |
| GhostSec | Unknown | Attaques infrastructure ISIS | Anti-terrorism hacktivism |

---

### 4. Motivations Inconnues ❓

Certains groupes APT ont des motivations non claires ou camouflées. Raisons de l'ambiguïté:
- Opérations délibérément ambiguës
- Attribution difficile
- Changement de tactiques au fil du temps
- Possibles opérations sous faux drapeau (false flag)

**Exemples:**

| Groupe | Origine | Activités | Motivation possible |
|--------|---------|-----------|-------------------|
| Shadow Brokers | Unknown | Publication d'outils d'exploit NSA, vente, extorsion Kaspersky | Politique, financière, ou vendetta |
| APT17 (Deputy Dog) | 🇨🇳 Chine | Attaques sur secteurs variés | Possible espionnage, cibles floues |
| APT19 | 🇨🇳 Chine | Targeted law firms | IP theft ou espionnage? |
| Equation Group | 🇺🇸 USA (suspected NSA) | Cyber weapons très sophistiqués, infrastructure critique | Espionnage ou cyberwarfare, non-confirmé |

---

### Catégorisation CrowdStrike des motivations

CrowdStrike utilise une catégorisation plus précise:

1. **Cyber Espionage** — Vol de propriété intellectuelle, secrets d'état, long-term intelligence gathering
2. **eCrime** — Financial gain via ransomware, fraude, profit-driven uniquement
3. **Hacktivism** — Activism politique/social, ideological motivation
4. **Destruction** — Cyber warfare, sabotage d'infrastructure, disruptive intent

---

### Comment identifier la motivation d'une attaque?

| Données ciblées | Motivation probable |
|-----------------|-------------------|
| Données financières, crypto | Financière |
| Documents classifiés, secrets d'état | Politique |
| Données personnelles, activists | Sociale |
| Infrastructure critique | Warfare/destruction |
| IP/propriété intellectuelle | Variable (financier ou espionnage d'État) |

---

### Résumé: qui menace mon organisation?

| Ce que je possède | Menace probable |
|-------------------|----------------|
| Infrastructure critique | APT État-nation + Cyberwarfare |
| IP/secrets commerciaux | APT espionnage + eCrime |
| Données clients/PII | eCrime (ransomware) + Insider threats |
| Position politique exposée | Hacktivisme + APT politique |
| Données sensibles en général | APT + eCrime |

> La clé: je connais mon patrimoine, je prépare mes défenses en conséquence.

---

*Cours basé sur le module Jedha — Introduction to Threat Intelligence: Advanced Persistent Threats (45 min)*
