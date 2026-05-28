# 🛡️ Wiki Cybersécurité 


📁 **Projets pratiques et labs** : [Repository principal](https://github.com/menardrop-cpu/cybersecurity)

🔍 **Notes OSINT** (référentiel indépendant, veille continue) : [Repository OSINT](https://github.com/menardrop-cpu/osint)

---

## 🗂️ Index

| # | Domaine | Contenu |
|---|---------|---------|
| 01 | [Fondations & Outils](#-01-fondations--outils) | Python, Bash, scripting, OS |
| 02 | [Infrastructure & Réseau](#-02-infrastructure--réseau) | Protocoles, durcissement, conteneurs, CI/CD |
| 03 | [Sécurité Offensive](#-03-sécurité-offensive) | CTF, OWASP, PrivEsc, authentification web |
| 04 | [GRC, Audit & Intel](#-04-grc-audit--intel) | MITRE ATT&CK, APT, Threat Intel, OSINT |
| 05 | [Cloud Security](#-05-cloud-security) | AWS IAM, VPC, monitoring, conformité |
| — | [Fiches de Synthèse](#-fiches-de-synthèse) | Cheatsheets, outils, commandes rapides |

---

## 📌 Accès rapide

| Ressource | Description |
|-----------|-------------|
| 📚 [Commandes rapides & Astuces](Commandes-Astuces-Cybersécurité) | One-liners, reverse shells, PrivEsc, Kali, raccourcis Mac |
| 📑 [Cheatsheet Master](Cheatsheet-Master) | Payloads, commandes offensives et défensives condensées |
| 🔧 [Outils](Outils) | Tous les outils de la cybersécurité expliqués et détaillés |
| 🌐 [Ressources & Références](Ressources-Cyber) | GTFOBins, PayloadsAllTheThings, PortSwigger, MITRE et +40 ressources classées |
| 🏛️ [Fondamentaux Cybersécurité](Fondamentaux-Cybersécurité) | Cryptographie, IAM, DFIR, GRC, OWASP en un seul document |

---

## 📁 01. Fondations & Outils

| Page | Description |
|------|-------------|
| 🐍 [Python Basic : Syntaxe & Automatisation](Python-Basic) | Bases Python pour l'automatisation de tâches sécurité |
| 🐚 [Bash : Manipulation de flux](Bash) | Redirection, pipes, filtres, commandes système |
| 🐚 [Bash avancé & Scripting](Bash-avancé) | Scripting complet, boucles, conditions, fonctions |
| 📄 [Scripts Python appliqués à la Sécurité](Script-Python-pour-la-sécurité) | Scanner réseau, parser de logs, automatisation d'audits |
| 🔠 [HTML/CSS](HTLML-CSS) | Bases du web pour comprendre les vulnérabilités front-end |
| 💻 [Système d'exploitation](Système-d'exploitation) | Gestion des processus, permissions, utilisateurs |

---

## 📁 02. Infrastructure & Réseau

| Page | Description |
|------|-------------|
| 🌐 [Modèle OSI](OSI) | Les 7 couches et leur rôle en sécurité |
| 🔌 [Architecture des Ports Réseau](Port) | Ports critiques, services associés, vecteurs d'attaque |
| 🌐 [Protocoles HTTP & Headers](HTTP) | HTTP/S, headers de sécurité, cookies |
| 🛡️ [Renforcement Réseau & Cloisonnement](Renforcement-Réseau) | Segmentation, durcissement des équipements |
| 🌐 [Architecture Durcie (Guide SNG3)](Réseau-Impénétrable-guide-SNG3) | Architecture de référence haute sécurité |
| 📧 [Sécurité des Mails (SPF, DKIM, DMARC)](Sécurité-des-mails) | Authentification des emails, protection anti-phishing |
| 🐋 [Docker & Isolation de conteneurs](Docker) | Sécurité des conteneurs, namespaces, capabilities |
| 🔄 [CI/CD & Déploiement Continu](CI-CD-:-Déploiement-continu) | Pipeline sécurisé, secrets management |
| 🏗️ [Sécurité des Infrastructures](Sécurité-des-infrastructures) | Hardening Linux/Windows, gestion des services |

---

## 📁 03. Sécurité Offensive

| Page | Description |
|------|-------------|
| 🎯 [Méthodologie CTF & Reconnaissance](Capture-The-Flag-Guide) | Phases de pentest, énumération, outils |
| 🛡️ [Interception de flux avec Burp Suite](BURP) | Proxy, Intruder, Repeater, workflow complet |
| 🪲 [Top 10 OWASP & Failles Web](Vulnérabilités-Web) | SQLi, XSS, CSRF, SSRF, IDOR et plus |
| 🗄️ [Sécurisation & Injections SQL](Base-de-données) | Types de SQLi, payloads, contremesures |
| 🪟 [Mécanismes d'Authentification Web](Authentification-Web) | JWT, OAuth, sessions, contournements |
| 🔓 [Abus de privilèges (SUID/GUID)](Exploitation-de-permission) | SUID, SGID, GTFOBins, Linux PrivEsc |
| ⏳ [Exploitation de Crontabs](Exploitation-de-tâches-automatisées) | Crontab hijacking, PATH exploitation |
| ⚙️ [Exploitation de Vulnérabilités Kernel](Exploitation-du-noyau) | Kernel exploits, CVE ciblées, méthodologie |
| 🕸️ [Attaques de Protocoles de Routage](Exploitation-Réseau) | ARP spoofing, BGP, MITM réseau |

---

## 📁 04. GRC, Audit & Intel

| Page | Description |
|------|-------------|
| 📊 [Framework MITRE ATT&CK](MITRE) | 14 tactiques, techniques, groupes APT |
| 🥷 [Modes Opératoires APT Étatiques](Advanced-Persistent-Threat) | Profils de groupes, TTPs, infrastructure C2 |
| 👁️ [Centralisation Threat Intel (OpenCTI)](OPEN-CTI) | Déploiement, connecteurs, gestion des IoC |
| 🕵️‍♂️ [Cartographie Offensive OSINT](OSINT) | Sources ouvertes, outils, méthodologie |
| 🗺️ [Cartographie Macro - Micro - Nexus](Wiki-Macro-‐-Micro-‐-Nexus) | Modélisation des risques systémiques |

---

## 📁 05. Cloud Security

| Page | Description |
|------|-------------|
| ☁️ [Cloud & IAM — AWS Fondamentaux](Cloud-IAM) | Cloud 101, shared responsibility, IAM users/groups/roles/policies |
| 🌐 [VPC & Sécurité Réseau AWS](VPC-Network-Security) | VPC, subnets, Security Groups, NACLs, architecture three-tier |
| 🛡️ [AWS Security Monitoring & Compliance](AWS-Security-Monitoring) | CloudTrail, Config, GuardDuty, Security Hub |

---

## 🛠️ Fiches de Synthèse

| Page | Description |
|------|-------------|
| 📚 [Commandes rapides & Astuces Cybersécurité](Commandes-Astuces-Cybersécurité) | Nmap, Metasploit, PrivEsc, transfers, raccourcis Mac |
| 📑 [Cheatsheet Master](Cheatsheet-Master) | Référence condensée pour CTF et pentest |
| 🗺️ [Stratégie cyber](Strategie-cyber) | Vision personnelle, roadmap certifications |
| 🔧 [Outils](Outils) | Inventaire et usage des outils |
| 🌐 [Ressources & Références](Ressources-Cyber) | +40 ressources classées par usage opérationnel |
| 🏛️ [Fondamentaux Cybersécurité](Fondamentaux-Cybersécurité) | Cryptographie, protocoles, IAM, DFIR, GRC — document de référence complet |

