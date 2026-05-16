# MITRE ATT&CK Framework — Cours Complet

---

## Table des matières

1. [Pourquoi collecter du renseignement sur les adversaires?](#pourquoi-collecter-du-renseignement-sur-les-adversaires)
2. [Du Cyber Kill Chain à MITRE](#du-cyber-kill-chain-à-mitre)
3. [Démarrer avec MITRE ATT&CK](#démarrer-avec-mitre-attck)
4. [Tactics, Techniques & Procedures (TTPs)](#tactics-techniques--procedures-ttps)
5. [Mapper des comportements aux TTPs](#mapper-des-comportements-aux-ttps)
6. [Exemple de mapping réel](#exemple-de-mapping-réel)
7. [Écrire un rapport avec MITRE](#écrire-un-rapport-avec-mitre)
8. [Où trouver de bons rapports?](#où-trouver-de-bons-rapports)

---

## Pourquoi collecter du renseignement sur les adversaires?

La meilleure façon de répondre à cette question est de parler de la **Pyramid of Pain** (Pyramide de la douleur). Elle représente à quel point il est difficile pour un adversaire de changer ses indicateurs.

```
        /\
       /  \
      / TTPs \          ← Le plus difficile à changer
     /--------\
    / Tools    \
   /------------\
  / Network/Host \
 /  Artifacts    \
/------------------\
/ Domain Names     \
/--------------------\
/ IP Addresses       \
/----------------------\
/ Hash Values          \   ← Le plus facile à changer
/------------------------\
```

**Lecture de la pyramide:**

- **Hash values (bas)**: Il suffit de changer un seul caractère dans un fichier pour générer un nouveau hash. Trivial à modifier.
- **IP Addresses**: Changer d'IP est simple, il suffit de louer un nouveau serveur.
- **Domain Names**: Un peu plus coûteux, mais pas difficile à remplacer.
- **Network/Host Artifacts**: Signatures réseau ou système, plus difficile à modifier sans casser les outils.
- **Tools**: Recompiler ou remplacer un outil prend du temps et des ressources.
- **TTPs (haut)**: Ce sont les comportements fondamentaux de l'attaquant. Les changer demande des années de développement, de formation et d'investissements massifs.

**Conclusion:** Connaître les TTPs des adversaires me donne un avantage considérable. Je construis des défenses solides que l'attaquant aura énormément de mal à contourner, car modifier ses TTPs lui coûte bien plus que de changer une IP ou un hash.

---

## Du Cyber Kill Chain à MITRE

### Le Cyber Kill Chain

Avant de plonger dans MITRE, il faut connaître un framework plus ancien: le **Cyber Kill Chain**, développé par Lockheed Martin. Il découpe une cyberattaque en 7 phases séquentielles.

| Phase | Description |
|-------|-------------|
| **Reconnaissance** | L'attaquant collecte des informations sur la cible |
| **Weaponization** | L'attaquant crée un payload malveillant (ex: malware) |
| **Delivery** | L'attaquant livre le payload (ex: phishing, exploit kits) |
| **Exploitation** | L'attaquant exploite une vulnérabilité pour exécuter du code |
| **Installation** | L'attaquant installe un malware ou un backdoor pour persister |
| **Command and Control (C2)** | L'attaquant établit une communication avec le système compromis |
| **Actions on Objectives** | L'attaquant atteint son objectif (vol de données, destruction, etc.) |

### Pourquoi le Cyber Kill Chain est moins utilisé aujourd'hui?

Même si le Cyber Kill Chain reste utile pour avoir une vue d'ensemble, il a perdu du terrain face à MITRE ATT&CK pour trois raisons principales:

**1. Focus sur les attaques périmètre-based**
Le framework est principalement conçu pour les intrusions réseau traditionnelles. Les attaques modernes exploitent de plus en plus les environnements cloud, le social engineering et les supply chain vulnerabilities, qui ne sont pas bien représentés.

**2. Modèle linéaire vs réalité**
Le framework suit un processus d'attaque séquentiel, étape par étape. En réalité, les attaquants sautent, répètent ou chevauchent souvent les phases d'attaque. Le Cyber Kill Chain est donc moins adaptable aux menaces persistantes complexes.

**3. Couverture limitée du post-exploitation**
Le Cyber Kill Chain se concentre sur les phases initiales de l'attaque. Il manque d'informations détaillées sur les techniques post-exploitation comme l'escalade de privilèges, le mouvement latéral et l'évasion de défense.

> **À retenir:** Je dois savoir que le Cyber Kill Chain existe, comprendre ses étapes, et l'utiliser comme introduction aux concepts plus profonds que je vais couvrir dans MITRE ATT&CK.

---

## Démarrer avec MITRE ATT&CK

MITRE ATT&CK est une base de connaissances constamment mise à jour sur les TTPs des attaquants réels. C'est le standard de facto dans l'industrie de la cybersécurité.

### Les 3 domaines MITRE

MITRE divise les cibles en 3 catégories:

| Domaine | Description |
|---------|-------------|
| **Enterprise** | Infrastructure enterprise classique incluant réseaux, serveurs et desktops |
| **Mobile** | Tous les appareils mobiles (Android et iOS couverts aujourd'hui) |
| **ICS** | Base de connaissances spécialisée sur les menaces ciblant les environnements industriels (énergie, production, eau, transport) |

> Dans ce cours, je suis le domaine **Enterprise**. La même théorie s'applique aux deux autres domaines.

---

## Tactics, Techniques & Procedures (TTPs)

Les TTPs sont les concepts fondamentaux du framework. Ils définissent le comportement des adversaires à différents niveaux.

### Tactics — Le "Pourquoi"

Les Tactics représentent les objectifs que l'adversaire cherche à atteindre. Il y a **14 tactiques** définies dans MITRE:

| ID | Nom | Description |
|----|-----|-------------|
| TA0043 | Reconnaissance | L'adversaire essaie de collecter des informations pour planifier de futures opérations |
| TA0042 | Resource Development | L'adversaire essaie d'établir des ressources pour soutenir ses opérations |
| TA0001 | Initial Access | L'adversaire essaie d'entrer dans mon réseau |
| TA0002 | Execution | L'adversaire essaie d'exécuter du code malveillant |
| TA0003 | Persistence | L'adversaire essaie de maintenir sa présence |
| TA0004 | Privilege Escalation | L'adversaire essaie d'obtenir des permissions de niveau supérieur |
| TA0005 | Defense Evasion | L'adversaire essaie d'éviter d'être détecté |
| TA0006 | Credential Access | L'adversaire essaie de voler des noms de compte et des mots de passe |
| TA0007 | Discovery | L'adversaire essaie de comprendre mon environnement |
| TA0008 | Lateral Movement | L'adversaire essaie de se déplacer dans mon environnement |
| TA0009 | Collection | L'adversaire essaie de collecter des données intéressantes pour son objectif |
| TA0011 | Command and Control | L'adversaire essaie de communiquer avec les systèmes compromis pour les contrôler |
| TA0010 | Exfiltration | L'adversaire essaie de voler des données |
| TA0040 | Impact | L'adversaire essaie de manipuler, interrompre ou détruire mes systèmes et données |

---

### Techniques — Le "Comment"

Les Techniques représentent **comment** un acteur menace atteint son objectif tactique. Chaque tactique peut avoir plusieurs techniques associées.

Il existe aussi des **sub-techniques**, qui sont des déclinaisons plus spécifiques d'une technique.

**Structure de nommage:**

```
Technique: T1059 — Command and Scripting Interpreter
│
├─ Sub-technique: T1059.001 — PowerShell
├─ Sub-technique: T1059.002 — AppleScript
├─ Sub-technique: T1059.003 — Windows Command Shell
└─ Sub-technique: T1059.007 — JavaScript
```

**Lecture:** La technique T1059 couvre l'utilisation générale des interpréteurs de commandes et scripts. La sub-technique T1059.001 spécifie que c'est PowerShell qui est utilisé.

---

### Procedures — Le "Quoi"

Les Procedures (aussi appelées **Software** dans MITRE) représentent exactement quel malware, quel code ou quel outil un acteur menace utilise pour exécuter une technique donnée.

**Exemple:**

```
Tactic:       Execution (TA0002)
Technique:    T1059.001 - PowerShell
Procedure:    APT29 utilise un script PowerShell encodé en Base64
              pour télécharger et exécuter un payload distant
```

**Résumé TTPs:**

| Niveau | Question | Exemple |
|--------|----------|---------|
| Tactic | Pourquoi? | Maintenir un accès (Persistence) |
| Technique | Comment? | Scheduled Task (T1053) |
| Procedure | Quoi exactement? | WinUpdateChecker task qui exécute update.ps1 chaque heure |

---

## Mapper des comportements aux TTPs

Dans le contexte de la Threat Intelligence, j'utilise MITRE ATT&CK pour mapper des comportements (ou des acteurs menaces) à des TTPs. En faisant ça, je construis une base de connaissances pour mon organisation que les équipes d'Incident Response, les analystes SOC et les Threat Hunters utilisent.

### Les utilisations de MITRE ATT&CK

| Use Case | Description | Audience | Exemple |
|----------|-------------|----------|---------|
| Threat Intelligence | Mapper les acteurs menaces réels et leurs TTPs | Threat Intel Analysts | Tracker les groupes APT et leurs tactiques |
| Incident Response | Investiguer et répondre aux incidents de sécurité | SOC Analysts, IR Teams | Mapper des artefacts d'attaque pour comprendre la progression |
| Red Teaming | Simuler des scénarios d'attaque réels | Red Teams, Ethical Hackers | Créer des plans d'émulation d'adversaires |
| SOC Detection Engineering | Développer et affiner des règles SIEM | SOC Engineers, Blue Teams | Écrire des règles de détection basées sur MITRE |
| Purple Teaming | Faire le lien entre Red et Blue Teams | Red & Blue Teams | Tester détections et défenses avec des comportements mappés |
| Threat Hunting | Chercher proactivement des menaces | Threat Hunters | Chasser les exécutions PowerShell via les TTPs |
| Security Awareness | Former les équipes sur les techniques adversaires | Cybersecurity Teams, CISOs | Training avec scénarios réels mappés sur ATT&CK |
| Security Policy & Compliance | Aligner les politiques de sécurité | CISOs, Compliance Teams | Justifier des implémentations de contrôles sécurité |
| CTI Sharing | Communiquer les TTPs entre organisations | CTI Analysts, Security Teams | Partager des tendances d'attaque via des rapports mappés |
| Security Product Evaluation | Tester l'efficacité des EDR, SIEM, IDS/IPS | Security Engineers, Vendors | Évaluer la capacité d'un EDR à détecter des comportements mappés |
| Risk Assessment | Identifier des failles de sécurité | Risk Analysts, CISOs | Conduire une gap analysis contre les tactiques ATT&CK |

---

### Les 5 étapes du mapping comportement → TTPs

```
1. Trouver le comportement
        ↓
2. Rechercher le comportement
        ↓
3. Traduire en tactique
        ↓
4. Identifier les techniques & sub-techniques
        ↓
5. Comparer avec d'autres analystes
```

---

**Étape 1: Trouver le comportement**

J'analyse ce que le logiciel ou l'activité suspecte fait concrètement. Mon analyse doit répondre à la question: comment l'adversaire a-t-il obtenu l'accès initial au système/réseau compromis, et comment s'est-il déplacé à l'intérieur?

Je cherche des **Indicators of Compromise (IoCs)**:
- Pièces jointes d'email suspectes
- Adresses IP
- Tâches planifiées
- Outils installés sur le système
- Processus inhabituels

---

**Étape 2: Rechercher le comportement**

Après avoir collecté les IoCs, j'approfondis la recherche. Je cherche à répondre à:
- Pourquoi l'adversaire utilise-t-il ce port non-standard sur le réseau?
- Quels sont les services associés?
- Qu'est-ce que l'adversaire cherche à gagner?

Une bonne façon de procéder est via l'OSINT.

---

**Étape 3: Traduire en tactique**

Avec les informations collectées, je distingue les tactiques basées sur le comportement. Plus j'accumule de connaissances techniques, meilleur je deviens à cette étape.

---

**Étape 4: Identifier les techniques & sub-techniques**

Je ne saute pas aux conclusions. Parfois, une fois le comportement identifié, les techniques et sub-techniques semblent évidentes, mais peuvent cacher autre chose. Il n'est pas rare d'avoir des techniques concurrentes pour un même comportement.

---

**Étape 5: Comparer avec d'autres analystes**

En tant qu'analyste, j'ai un biais sur les données que je regarde. Les raisons sont multiples:
- Plus d'expérience sur certains outils que d'autres
- Les techniques que j'analyse peuvent être complètement nouvelles (et donc plus difficiles à détecter)
- Je peux être familier avec certains comportements mais moins avec d'autres

C'est pourquoi il est important de comparer mes findings avec d'autres et de les challenger.

---

## Exemple de mapping réel

Voici un exemple concret de mapping comportement → TTPs, en suivant les 5 étapes.

---

### Étape 1: Trouver le comportement

Un analyste SOC remarque une alerte dans le SIEM indiquant une activité PowerShell inhabituelle sur le poste de travail d'un utilisateur. Les IoCs suivants sont identifiés:

| Type | Détail |
|------|--------|
| **Process Execution** | `powershell.exe -enc JABsAG8AYwBhAGwA...` (commande encodée en Base64) |
| **Network Connection** | Le processus tente de contacter une IP externe: `185.220.101.1` |
| **Scheduled Task** | Une nouvelle tâche planifiée `WinUpdateChecker` apparaît, exécutant un script PowerShell |
| **Downloaded File** | Un script `update.ps1` a été téléchargé depuis `hxxp://malicioussite[.]com/update.ps1` |

> **Note:** Un SIEM (Security Information and Event Management) est un outil qui collecte des logs depuis diverses sources (systèmes, réseaux, etc.) et les centralise pour que les analystes puissent monitorer toute leur infrastructure sans devoir vérifier chaque appareil individuellement.

---

### Étape 2: Rechercher le comportement

En approfondissant l'analyse, je découvre:

- **Décodage Base64**: La commande PowerShell, une fois décodée, révèle qu'elle télécharge et exécute un script distant.
- **Réputation IP**: L'IP externe est connue comme serveur de communication avec des systèmes compromis (C2 server).
- **Analyse de la tâche planifiée**: La tâche est configurée pour s'exécuter toutes les heures, ce qui indique un mécanisme de persistance.

**Déductions:**
- L'attaquant utilise PowerShell pour télécharger et exécuter un payload distant, en contournant les contrôles de sécurité traditionnels.
- La tâche planifiée assure la persistance, permettant à l'attaquant de regagner l'accès après un redémarrage.
- La connexion au serveur distant suggère une exfiltration de données ou une exécution de commandes à distance.

---

### Étape 3: Mapper aux Tactics

| Comportement observé | Question pour identifier la tactique | Tactique mappée |
|---------------------|--------------------------------------|----------------|
| Exécution de PowerShell encodé | L'attaquant essaie-t-il d'exécuter une commande malveillante? | **Execution** |
| Téléchargement et exécution d'un script distant | L'attaquant essaie-t-il de livrer ou préparer un payload? | **Command and Control** |
| Création d'une tâche planifiée | L'attaquant essaie-t-il de maintenir l'accès au système? | **Persistence** |
| Établissement d'une connexion vers un serveur distant | L'attaquant essaie-t-il de communiquer externalement? | **Command and Control** |

---

### Étape 4: Mapper les Techniques & Sub-techniques

| Comportement observé | Analyse | Technique & sub-technique |
|---------------------|---------|--------------------------|
| Exécution de PowerShell encodé | L'attaquant a utilisé PowerShell comme méthode d'exécution, et la technique couvre explicitement l'exécution de commandes encodées | **T1059.001** — Command and Scripting Interpreter: PowerShell |
| Téléchargement et exécution d'un script distant | Le transfert de fichiers depuis un serveur d'attaque vers la machine cible est explicitement couvert par Ingress Tool Transfer | **T1105** — Ingress Tool Transfer (pas de sub-techniques) |
| Création d'une tâche planifiée | `WinUpdateChecker` est un nom typique qu'un adversaire utilise pour une tâche planifiée abusée | **T1053.005** — Scheduled Task/Job: Scheduled Task |
| Connexion vers un serveur distant | La connexion passe via le web, le protocole est très probablement HTTP | **T1071.001** — Application Layer Protocol: Web Protocols |

---

### Résultat final du mapping

```
Comportement détecté: Activité PowerShell suspecte
│
├─ T1059.001 (PowerShell) ────────────────► Tactic: Execution (TA0002)
│
├─ T1105 (Ingress Tool Transfer) ─────────► Tactic: Command and Control (TA0011)
│
├─ T1053.005 (Scheduled Task) ────────────► Tactic: Persistence (TA0003)
│
└─ T1071.001 (Web Protocols) ─────────────► Tactic: Command and Control (TA0011)
```

### Ce que les équipes font avec ce mapping

- **Incident Response**: Triage et investigation basés sur les patterns d'attaque connus, en cherchant des techniques liées comme le credential dumping (T1003) ou les mécanismes de persistance (T1547).
- **SOC Analysts**: Création de règles SIEM qui déclenchent des alertes quand PowerShell s'exécute avec des flags suspects ou des payloads encodés.
- **Threat Hunters**: Recherche proactive d'occurrences historiques de la même technique pour déterminer si l'adversaire est encore actif dans l'environnement.
- **Red Teams**: Simulation de la même technique pour tester à quel point l'organisation détecte et répond à ces attaques.
- **Blue Teams**: Affinage des défenses en implémentant les logs PowerShell, en restreignant les politiques d'exécution, et en utilisant des outils EDR pour détecter les tentatives d'obfuscation.

---

### ATT&CK Navigator

L'ATT&CK Navigator est un outil web officiel de MITRE qui me permet de visualiser et d'annoter la matrice ATT&CK. Je l'utilise pour:
- Visualiser les TTPs d'un groupe APT spécifique
- Comparer les TTPs de plusieurs groupes
- Annoter les techniques avec mes findings
- Partager visuellement mes analyses avec mon équipe

> Accessible sur: [https://mitre-attack.github.io/attack-navigator/](https://mitre-attack.github.io/attack-navigator/)

---

## Écrire un rapport avec MITRE

Une fois que j'ai mappé des comportements aux TTPs, l'étape logique suivante est d'écrire un rapport pour que d'autres puissent bénéficier de mes recherches. Il n'y a pas de format spécifique imposé. Je dois considérer deux questions clés:

### Question 1: Qui est mon audience?

| Audience | Ce que j'adapte |
|----------|----------------|
| **Personnes techniques** (autres analystes) | Langage technique, détails sur les TTPs, IoCs, règles de détection |
| **Personnes non-techniques** (management) | Résumé exécutif, impact business, recommandations en langage clair |
| **Machines** (SIEM, outils d'automatisation) | Format structuré (JSON, STIX/TAXII) |

### Question 2: Quels outils j'utilise?

- **Microsoft Word / Google Docs**: Rapports narratifs pour management ou équipes
- **Excel / Spreadsheets**: Tableaux de TTPs, listes d'IoCs
- **Threat Intelligence Platforms (TIP)**: Pour stocker et partager l'intelligence de façon structurée et durable

### Threat Intelligence Platforms (TIP)

Il existe des outils spécifiquement conçus pour stocker et partager l'intelligence:

**Open-Source & Community-Driven:**
- **MISP** (Malware Information Sharing Platform)
- **OpenCTI** (Open Cyber Threat Intelligence)
- **YETI** (Your Everyday Threat Intelligence)

**Commerciales:**
- Anomali ThreatStream
- ThreatConnect
- IBM X-Force Exchange
- FireEye Threat Intelligence (Trellix)

---

## Où trouver de bons rapports?

### Rapports incluant un mapping ATT&CK

- **CISA** — Rapport sur les emails de phishing utilisés pour déployer KONNI Malware
- **MISP Platform** — Plateforme open-source avec des rapports téléchargeables
- **Vendors privés** — CrowdStrike, Mandiant, FireEye, Proofpoint

### Rapports bruts (raw reports)

| Source | Description |
|--------|-------------|
| [Malpedia](https://malpedia.caad.fkie.fraunhofer.de/) | Base de données de familles de malwares |
| [Proofpoint](https://www.proofpoint.com/us/blog/threat-insight) | Threat insights, focus phishing et malware delivery |
| [CERT-FR](https://www.cert.ssi.gouv.fr/) | Alertes et avis de sécurité du CERT français |
| [Palo Alto Networks - Unit42](https://unit42.paloaltonetworks.com/) | Recherche threat intelligence de Palo Alto |
| [McAfee](https://www.mcafee.com/blogs/other-blogs/mcafee-labs/) | McAfee Labs research |
| [CrowdStrike](https://www.crowdstrike.com/blog/category/threat-intelligence/) | Intelligence et analyses APT |
| [NCSC](https://www.ncsc.gov.uk/section/keep-up-to-date/reports) | National Cyber Security Centre (UK) |

---

## Ressources complémentaires

| Ressource | Description |
|-----------|-------------|
| [ATT&CK For CTI](https://medium.com/mitre-attack/att-ck-for-cyber-threat-intelligence-2-0-2158989fd68c) | Guide ATT&CK pour la Cyber Threat Intelligence |
| [ATT&CK 101](https://www.youtube.com/watch?v=PBZK7gBhQHs) | Introduction vidéo au framework |
| [Getting Started with ATT&CK: Threat Intelligence](https://medium.com/mitre-attack/getting-started-with-att-ck-threat-intelligence-4aed4f8366a8) | Article de démarrage officiel MITRE |
| [How to use ATT&CK Navigator](https://www.youtube.com/watch?v=pcclNdwG8Vs) | Tutoriel Navigator |
| [Three levels of using MITRE](https://www.youtube.com/watch?v=OufJvyeqmLc) | Approche par niveaux |
| [Using ATT&CK to Advance CTI - Part 1](https://medium.com/mitre-attack/using-att-ck-to-advance-cyber-threat-intelligence-part-1-c5ad14d59724) | Série d'articles MITRE avancés |

---

*Cours basé sur le module Jedha — MITRE ATT&CK Framework (Introduction to Threat Intelligence)*
