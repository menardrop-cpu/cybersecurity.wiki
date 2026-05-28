<html><head></head><body><h1>🛡️ Wiki Cybersécurité — Pierre Menard</h1>
<blockquote>
<p>Base de connaissances personnelle constituée dans le cadre du cursus <strong>Jedha Bootcamp</strong> (Essentials + Fullstack + Lead — RNCP Niveau 6).
Chaque page est rédigée à la première personne, orientée mémorisation rapide et usage opérationnel.</p>
</blockquote>
<p>📁 <strong>Projets pratiques et labs</strong> : <a href="https://github.com/menardrop-cpu/cybersecurity">Repository principal</a>
🔍 <strong>Notes OSINT</strong> (référentiel indépendant, veille continue) : <a href="https://github.com/menardrop-cpu/osint">Repository OSINT</a></p>
<hr>
<h2>🗂️ Index général</h2>

# | Domaine | Contenu
-- | -- | --
01 | Fondations & Outils | Python, Bash, scripting, OS
02 | Infrastructure & Réseau | Protocoles, durcissement, conteneurs, CI/CD
03 | Sécurité Offensive | CTF, OWASP, PrivEsc, authentification web
04 | GRC, Audit & Intel | MITRE ATT&CK, APT, Threat Intel, OSINT
05 | Cloud Security | AWS IAM, VPC, monitoring, conformité
— | Fiches de Synthèse | Cheatsheets, outils, commandes rapides


<hr>
<p><em>Wiki personnel — Pierre Menard. Contenu rédigé dans le cadre du Jedha Bootcamp, enrichi en continu.</em></p></body></html># 🛡️ Wiki Cybersécurité — Pierre Menard

> Base de connaissances personnelle constituée dans le cadre du cursus **Jedha Bootcamp** (Essentials + Fullstack + Lead — RNCP Niveau 6).
> Chaque page est rédigée à la première personne, orientée mémorisation rapide et usage opérationnel.

📁 **Projets pratiques et labs** : [[Repository principal](https://github.com/menardrop-cpu/cybersecurity)](https://github.com/menardrop-cpu/cybersecurity)
🔍 **Notes OSINT** (référentiel indépendant, veille continue) : [[Repository OSINT](https://github.com/menardrop-cpu/osint)](https://github.com/menardrop-cpu/osint)

---

## 🗂️ Index général

| # | Domaine | Contenu |
|---|---------|---------|
| 01 | [[Fondations & Outils](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-01-fondations--outils)](#-01-fondations--outils) | Python, Bash, scripting, OS |
| 02 | [[Infrastructure & Réseau](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-02-infrastructure--r%C3%A9seau)](#-02-infrastructure--réseau) | Protocoles, durcissement, conteneurs, CI/CD |
| 03 | [[Sécurité Offensive](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-03-s%C3%A9curit%C3%A9-offensive)](#-03-sécurité-offensive) | CTF, OWASP, PrivEsc, authentification web |
| 04 | [[GRC, Audit & Intel](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-04-grc-audit--intel)](#-04-grc-audit--intel) | MITRE ATT&CK, APT, Threat Intel, OSINT |
| 05 | [[Cloud Security](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-05-cloud-security)](#-05-cloud-security) | AWS IAM, VPC, monitoring, conformité |
| — | [[Fiches de Synthèse](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a#-fiches-de-synth%C3%A8se)](#-fiches-de-synthèse) | Cheatsheets, outils, commandes rapides |

---

## 📌 Accès rapide

| Ressource | Description |
|-----------|-------------|
| 📚 [[Commandes rapides & Astuces](https://claude.ai/chat/Commandes-Astuces-Cybers%C3%A9curit%C3%A9)](Commandes-Astuces-Cybersécurité) | One-liners, reverse shells, PrivEsc, Kali, raccourcis Mac |
| 📑 [[Cheatsheet Master](https://claude.ai/chat/Cheatsheet-Master)](Cheatsheet-Master) | Payloads, commandes offensives et défensives condensées |
| 🔧 [[Outils](https://claude.ai/chat/Outils)](Outils) | Tous les outils de la cybersécurité expliqués et détaillés |
| 🌐 [[Ressources & Références](https://claude.ai/chat/Ressources-Cyber)](Ressources-Cyber) | GTFOBins, PayloadsAllTheThings, PortSwigger, MITRE et +40 ressources classées |
| 🏛️ [[Fondamentaux Cybersécurité](https://claude.ai/chat/Fondamentaux-Cybers%C3%A9curit%C3%A9)](Fondamentaux-Cybersécurité) | Cryptographie, IAM, DFIR, GRC, OWASP en un seul document |

---

## 📁 01. Fondations & Outils

| Page | Description |
|------|-------------|
| 🐍 [[Python Basic : Syntaxe & Automatisation](https://claude.ai/chat/Python-Basic)](Python-Basic) | Bases Python pour l'automatisation de tâches sécurité |
| 🐚 [[Bash : Manipulation de flux](https://claude.ai/chat/Bash)](Bash) | Redirection, pipes, filtres, commandes système |
| 🐚 [[Bash avancé & Scripting](https://claude.ai/chat/Bash-avanc%C3%A9)](Bash-avancé) | Scripting complet, boucles, conditions, fonctions |
| 📄 [[Scripts Python appliqués à la Sécurité](https://claude.ai/chat/Script-Python-pour-la-s%C3%A9curit%C3%A9)](Script-Python-pour-la-sécurité) | Scanner réseau, parser de logs, automatisation d'audits |
| 🔠 [[HTML/CSS](https://claude.ai/chat/HTLML-CSS)](HTLML-CSS) | Bases du web pour comprendre les vulnérabilités front-end |
| 💻 [[Système d'exploitation](https://claude.ai/chat/Syst%C3%A8me-d'exploitation)](Système-d'exploitation) | Gestion des processus, permissions, utilisateurs |

---

## 📁 02. Infrastructure & Réseau

| Page | Description |
|------|-------------|
| 🌐 [[Modèle OSI](https://claude.ai/chat/OSI)](OSI) | Les 7 couches et leur rôle en sécurité |
| 🔌 [[Architecture des Ports Réseau](https://claude.ai/chat/Port)](Port) | Ports critiques, services associés, vecteurs d'attaque |
| 🌐 [[Protocoles HTTP & Headers](https://claude.ai/chat/HTTP)](HTTP) | HTTP/S, headers de sécurité, cookies |
| 🛡️ [[Renforcement Réseau & Cloisonnement](https://claude.ai/chat/Renforcement-R%C3%A9seau)](Renforcement-Réseau) | Segmentation, durcissement des équipements |
| 🌐 [[Architecture Durcie (Guide SNG3)](https://claude.ai/chat/R%C3%A9seau-Imp%C3%A9n%C3%A9trable-guide-SNG3)](Réseau-Impénétrable-guide-SNG3) | Architecture de référence haute sécurité |
| 📧 [[Sécurité des Mails (SPF, DKIM, DMARC)](https://claude.ai/chat/S%C3%A9curit%C3%A9-des-mails)](Sécurité-des-mails) | Authentification des emails, protection anti-phishing |
| 🐋 [[Docker & Isolation de conteneurs](https://claude.ai/chat/Docker)](Docker) | Sécurité des conteneurs, namespaces, capabilities |
| 🔄 [[CI/CD & Déploiement Continu](https://claude.ai/chat/8601c2cb-6c20-4ce5-aab5-5bffb5f88c0a)](CI-CD-:-Déploiement-continu) | Pipeline sécurisé, secrets management |
| 🏗️ [[Sécurité des Infrastructures](https://claude.ai/chat/S%C3%A9curit%C3%A9-des-infrastructures)](Sécurité-des-infrastructures) | Hardening Linux/Windows, gestion des services |

---

## 📁 03. Sécurité Offensive

| Page | Description |
|------|-------------|
| 🎯 [[Méthodologie CTF & Reconnaissance](https://claude.ai/chat/Capture-The-Flag-Guide)](Capture-The-Flag-Guide) | Phases de pentest, énumération, outils |
| 🛡️ [[Interception de flux avec Burp Suite](https://claude.ai/chat/BURP)](BURP) | Proxy, Intruder, Repeater, workflow complet |
| 🪲 [[Top 10 OWASP & Failles Web](https://claude.ai/chat/Vuln%C3%A9rabilit%C3%A9s-Web)](Vulnérabilités-Web) | SQLi, XSS, CSRF, SSRF, IDOR et plus |
| 🗄️ [[Sécurisation & Injections SQL](https://claude.ai/chat/Base-de-donn%C3%A9es)](Base-de-données) | Types de SQLi, payloads, contremesures |
| 🪟 [[Mécanismes d'Authentification Web](https://claude.ai/chat/Authentification-Web)](Authentification-Web) | JWT, OAuth, sessions, contournements |
| 🔓 [[Abus de privilèges (SUID/GUID)](https://claude.ai/chat/Exploitation-de-permission)](Exploitation-de-permission) | SUID, SGID, GTFOBins, Linux PrivEsc |
| ⏳ [[Exploitation de Crontabs](https://claude.ai/chat/Exploitation-de-t%C3%A2ches-automatis%C3%A9es)](Exploitation-de-tâches-automatisées) | Crontab hijacking, PATH exploitation |
| ⚙️ [[Exploitation de Vulnérabilités Kernel](https://claude.ai/chat/Exploitation-du-noyau)](Exploitation-du-noyau) | Kernel exploits, CVE ciblées, méthodologie |
| 🕸️ [[Attaques de Protocoles de Routage](https://claude.ai/chat/Exploitation-R%C3%A9seau)](Exploitation-Réseau) | ARP spoofing, BGP, MITM réseau |

---

## 📁 04. GRC, Audit & Intel

| Page | Description |
|------|-------------|
| 📊 [[Framework MITRE ATT&CK](https://claude.ai/chat/MITRE)](MITRE) | 14 tactiques, techniques, groupes APT |
| 🥷 [[Modes Opératoires APT Étatiques](https://claude.ai/chat/Advanced-Persistent-Threat)](Advanced-Persistent-Threat) | Profils de groupes, TTPs, infrastructure C2 |
| 👁️ [[Centralisation Threat Intel (OpenCTI)](https://claude.ai/chat/OPEN-CTI)](OPEN-CTI) | Déploiement, connecteurs, gestion des IoC |
| 🕵️‍♂️ [[Cartographie Offensive OSINT](https://claude.ai/chat/OSINT)](OSINT) | Sources ouvertes, outils, méthodologie |
| 🗺️ [[Cartographie Macro - Micro - Nexus](https://claude.ai/chat/Wiki-Macro-%E2%80%90-Micro-%E2%80%90-Nexus)](Wiki-Macro-‐-Micro-‐-Nexus) | Modélisation des risques systémiques |

---

## 📁 05. Cloud Security

| Page | Description |
|------|-------------|
| ☁️ [[Cloud & IAM — AWS Fondamentaux](https://claude.ai/chat/Cloud-IAM)](Cloud-IAM) | Cloud 101, shared responsibility, IAM users/groups/roles/policies |
| 🌐 [[VPC & Sécurité Réseau AWS](https://claude.ai/chat/VPC-Network-Security)](VPC-Network-Security) | VPC, subnets, Security Groups, NACLs, architecture three-tier |
| 🛡️ [[AWS Security Monitoring & Compliance](https://claude.ai/chat/AWS-Security-Monitoring)](AWS-Security-Monitoring) | CloudTrail, Config, GuardDuty, Security Hub |

---

## 🛠️ Fiches de Synthèse

| Page | Description |
|------|-------------|
| 📚 [[Commandes rapides & Astuces Cybersécurité](https://claude.ai/chat/Commandes-Astuces-Cybers%C3%A9curit%C3%A9)](Commandes-Astuces-Cybersécurité) | Nmap, Metasploit, PrivEsc, transfers, raccourcis Mac |
| 📑 [[Cheatsheet Master](https://claude.ai/chat/Cheatsheet-Master)](Cheatsheet-Master) | Référence condensée pour CTF et pentest |
| 🗺️ [[Stratégie cyber](https://claude.ai/chat/Strategie-cyber)](Strategie-cyber) | Vision personnelle, roadmap certifications |
| 🔧 [[Outils](https://claude.ai/chat/Outils)](Outils) | Inventaire et usage des outils |
| 🌐 [[Ressources & Références](https://claude.ai/chat/Ressources-Cyber)](Ressources-Cyber) | +40 ressources classées par usage opérationnel |
| 🏛️ [[Fondamentaux Cybersécurité](https://claude.ai/chat/Fondamentaux-Cybers%C3%A9curit%C3%A9)](Fondamentaux-Cybersécurité) | Cryptographie, protocoles, IAM, DFIR, GRC — document de référence complet |

---

## 📊 Statistiques du wiki

| Métrique | Valeur |
|---------|--------|
| Pages | 40 |
| Domaines couverts | 5 + fiches synthèse |
| Formation associée | Jedha Bootcamp — RNCP Niveau 6 |
| Dernière mise à jour | Mai 2026 |

---

*Wiki personnel — Pierre Menard. Contenu rédigé dans le cadre du Jedha Bootcamp, enrichi en continu.*