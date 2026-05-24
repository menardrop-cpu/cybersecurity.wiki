# Wiki Macro - Micro - Nexus 


---

## Comment lire ce document

Ce document est structuré selon un triptyque méthodologique strict permettant de lier la théorie à la réalité du terrain :

Macro : Situe la notion sur la carte globale de la cyber (Modèle OSI, Cyber Kill Chain, MITRE ATT&CK) pour comprendre où et quand elle intervient.

Micro : Dissèque l'anatomie technique de la brique à travers trois angles : sa théorie (le fonctionnement nominal), son détournement (l'usage offensif) et sa faille (la faiblesse conceptuelle sous-jacente).

Nexus : Explicite les liaisons systémiques, en identifiant les dépendances en amont nécessaires pour comprendre la notion, et les tremplins en aval qu'elle rend possibles.

---

# Bloc 1 : Les Fondations (Essentials)

## 1.1 Architecture système et Terminaux (Linux, Bash, processus, stockage)

### Macro

Couche fondationnelle. Pas une couche OSI au sens strict, mais le substrat sur lequel tout le reste s'exécute. Côté Kill Chain, c'est l'environnement opérationnel des phases tardives : Privilege Escalation, Discovery, Collection, Defense Evasion. Toute commande exécutée pendant une compromission s'exécute dans un shell sur un OS. Sans compréhension du substrat, le reste n'est qu'incantation.

### Micro

**La théorie.** Un OS Unix-like multiplexe les ressources matérielles entre plusieurs utilisateurs et processus. Le kernel arbitre les accès via des appels système (open, read, write, fork, exec). Bash est un interpréteur qui transforme du texte en chaînes de processus via fork/exec, redirige des flux via les file descriptors (stdin, stdout, stderr), et compose des outils en pipelines. Chaque processus a une identité (UID, GID, capabilities), un environnement, et un context d'exécution borné.

**Le détournement.** L'attaquant utilise le shell comme console d'opération après compromission. Énumération du système, persistance via mécanismes natifs (cron, systemd units, fichiers de profil), exfiltration via outils déjà présents (curl, wget, base64, openssl). Le shell est rarement l'arme, c'est presque toujours le poste de commande depuis lequel les armes sont actionnées.

**La faille.** Le système n'a aucune notion d'intention. Une commande légitime exécutée par un attaquant reste syntaxiquement légitime. Le kernel n'intervient que sur les appels système qui violent les permissions. Tout ce qui se trouve dans les limites des permissions accordées au processus est autorisé, peu importe la finalité. Cette neutralité est intrinsèque à la conception Unix.

### Nexus

**Dépendance amont.** Aucune. C'est la fondation. Toute analyse en sécurité commence ici : l'attaquant comme le défenseur opèrent à travers des shells.

**Tremplin aval.** Conditionne intégralement la compréhension de :
* Les permissions et la gestion des utilisateurs (qui rend possible la PrivEsc bloc 1.3 et bloc 5).
* L'exécution des protocoles réseau, qui sont matérialisés par des processus écoutant sur des sockets (bloc 1.2).
* L'automatisation et le scripting offensif (bloc 1.5).
* L'analyse forensique post-incident (bloc 6.2), qui consiste à reconstituer ce qui s'est exécuté sur l'OS.

Sans cette couche, les autres blocs sont incompréhensibles. Avec elle, ils deviennent des cas particuliers d'un même paradigme.

---

## 1.2 Fondamentaux Réseau (OSI, TCP/IP, HTTP, DNS)

### Macro

OSI couches 1 à 7, avec un focus opérationnel sur les couches 2 (Ethernet/ARP), 3 (IP), 4 (TCP/UDP), 7 (HTTP/DNS). Côté Kill Chain, ces protocoles sont mobilisés à toutes les phases : Delivery (HTTP), Exfiltration (DNS tunneling, HTTPS), Lateral Movement (SMB, RDP, SSH). La surface d'attaque réseau est la plus large et la plus exploitable par un attaquant externe avant compromission initiale.

### Micro

**La théorie.** Le modèle OSI sépare les responsabilités. Chaque couche fournit un service à la couche supérieure et utilise les services de la couche inférieure. La couche 2 résout des adresses MAC sur un segment physique (ARP). La couche 3 route les paquets entre segments (IP). La couche 4 fiabilise (TCP) ou non (UDP) le transport. La couche 7 transporte la sémantique applicative (HTTP transporte des documents, DNS transporte des résolutions de noms).

**Le détournement.** L'attaquant exploite l'absence d'authentification cryptographique entre couches. ARP spoofing en couche 2 redirige le trafic LAN. IP spoofing en couche 3 falsifie l'origine des paquets. SYN flood en couche 4 sature les ressources serveur. Au niveau 7, manipulation de headers HTTP, cache poisoning DNS, abus des fonctionnalités du protocole.

**La faille.** Les protocoles fondateurs (ARP, IP, TCP, DNS originel, HTTP) ont été conçus pour la fonctionnalité et la résilience, pas pour résister à un adversaire actif sur le chemin. Chaque couche fait confiance aux données fournies par la couche inférieure. Cette confiance par défaut signifie qu'une compromission d'une couche basse contamine automatiquement toutes les couches supérieures, qui n'ont aucun moyen de détecter la trahison.

### Nexus

**Dépendance amont.** Architecture système (1.1) : un protocole est implémenté par un processus sur un OS. Comprendre TCP demande de comprendre les sockets, les buffers, les file descriptors. Le réseau n'existe pas indépendamment de la machine qui l'instancie.

**Tremplin aval.** Conditionne toutes les attaques réseau ultérieures :
* La compréhension de ARP et IP rend possibles les attaques MITM (bloc 4.2).
* La compréhension de TCP rend possibles les scans Nmap (bloc 4.1).
* La compréhension de HTTP rend possibles les attaques web OWASP (bloc 3.1).
* La compréhension de DNS rend possibles les techniques d'exfiltration et de C2 (bloc 5, bloc 6.2 en détection).
* La compréhension du modèle en couches éclaire pourquoi un firewall L4 ne protège pas contre une attaque L7 (bloc 4.3).

Chaque attaque ultérieure exploite une faiblesse spécifique d'une couche spécifique. Sans la carte du modèle OSI, ces attaques apparaissent comme arbitraires.

---

## 1.3 System Security (utilisateurs, permissions, SUID, Cron, CVEs)

### Macro

Surface d'attaque locale post-accès. Position dans la Kill Chain : Privilege Escalation et Persistence. S'applique uniquement après une compromission initiale (le pied dans la porte est déjà acquis par un autre moyen). C'est le pivot entre "j'ai un shell utilisateur" et "j'ai contrôle total de la machine".

### Micro

**La théorie.** Le modèle de sécurité Unix repose sur un découpage rwx × owner/group/others. Le kernel enforce ces permissions à chaque appel système. SUID permet à un binaire de s'exécuter avec les droits de son propriétaire plutôt que de l'utilisateur appelant, pour résoudre le cas spécifique des opérations privilégiées nécessaires à des utilisateurs non privilégiés (changement de mot de passe, par exemple). Cron exécute des commandes planifiées avec les droits de leur propriétaire. Les CVE documentent les vulnérabilités connues dans les composants du système, dont les exploitations sont publiquement référencées.

**Le détournement.** L'attaquant énumère les permissions du système à la recherche d'incohérences exploitables : binaires SUID-root abusables (croisés avec GTFOBins), cron jobs root pointant vers des scripts ou dossiers writables par l'utilisateur, configurations sudo permissives, fichiers sensibles en lecture publique, capabilities accordées trop largement, kernel vulnérable à un exploit public.

**La faille.** Le modèle de permissions est statique et granulaire au fichier individuel. Il ne raisonne pas sur la composition de configurations. Un binaire SUID-root individuellement légitime, combiné à un cron individuellement légitime, combiné à un script writable individuellement banal, forme une chaîne d'élévation de privilèges que le système n'a aucun moyen de détecter. La sécurité émerge de la cohérence globale des configurations, et c'est précisément ce que le modèle Unix ne vérifie pas.

### Nexus

**Dépendance amont.** Architecture système (1.1) : sans compréhension de la mécanique processus/utilisateur/fichier, les permissions sont incompréhensibles. SUID n'a de sens que si on a compris ce qu'est un UID effectif et comment fork/exec propage l'identité.

**Tremplin aval.** Conditionne :
* L'exploitation des CVE Linux (bloc 5 PrivEsc).
* La compréhension symétrique des permissions Windows et de la PrivEsc Windows (bloc 5.1).
* La détection forensique des activités post-compromission (bloc 6.2) : un SOC doit savoir où chercher les traces de PrivEsc.
* L'audit GRC des configurations système (bloc 6.3) : les contrôles ISO 27001 et CIS sur la gestion des privilèges dérivent directement de cette mécanique.

Cette notion fait le pont entre les fondations techniques et la pratique offensive concrète.

---

## 1.4 Cryptographie basique (hashing, chiffrement)

### Macro

Couche transverse. La crypto n'est pas une étape de Kill Chain, c'est un outil utilisé à toutes les phases : protection des données au repos (Storage), protection en transit (Network), authentification (HTTPS, SSH, Kerberos, JWT), intégrité (hash de fichiers, signatures de code), preuves d'identité (certificats). C'est aussi un objet d'attaque (cracking de hashes, casse de chiffrement faible) et de défense.

### Micro

**La théorie.** Un hash cryptographique transforme une donnée arbitraire en empreinte de taille fixe, irréversible, sans collision pratique. Sa propriété centrale est la non-réversibilité : connaître le hash ne permet pas de reconstituer l'entrée. Un chiffrement symétrique (AES) utilise une seule clé pour chiffrer et déchiffrer. Un chiffrement asymétrique (RSA, ECC) utilise une paire clé publique / clé privée, où ce que l'une chiffre, seule l'autre peut le déchiffrer. Le password hashing combine hash + salt + ralentissement (PBKDF2, bcrypt, argon2) pour résister aux attaques par dictionnaire.

**Le détournement.** L'attaquant attaque les hashes via dictionnaire et rainbow tables (efficaces sur les hashes non-saltés ou avec algorithmes rapides comme MD5). Sur les hashes correctement saltés et ralentis, l'attaque par brute force devient impraticable, sauf si le mot de passe est faible. Le chiffrement faible est attaqué directement (DES, RC4, MD5 cassés). Le chiffrement fort est rarement attaqué cryptographiquement : il est contourné via vol de clé, mauvaise implémentation, ou attaque de l'écosystème (certificats frauduleux, side-channels).

**La faille.** La crypto bien implémentée résiste. Mais la cryptographie est un domaine où les erreurs d'implémentation sont catastrophiques et fréquentes : choix d'algorithme obsolète, paramètres faibles, génération de nombres pseudo-aléatoires prévisibles, gestion des clés défaillante, padding mal géré (Padding Oracle), réutilisation d'IV. La faille n'est presque jamais dans l'algorithme : elle est dans l'écosystème qui l'entoure.

### Nexus

**Dépendance amont.** Mathématiques de base et architecture système (1.1). Les opérations crypto sont des transformations algorithmiques exécutées par des processus.

**Tremplin aval.** Conditionne intégralement :
* HTTPS et TLS (bloc 1.2, approfondi en bloc 3 et 4).
* Le password cracking offensif (bloc 5, lors de la PrivEsc).
* Les protocoles d'authentification Active Directory (Kerberos, NTLM, bloc 5.2), qui sont entièrement construits sur la crypto.
* Les attaques Pass-the-Hash (bloc 5.3) : la mécanique exploite directement la propriété du hash NTLM d'être utilisable sans connaître le mot de passe.
* JWT, sessions, signatures de code, intégrité des artefacts CI/CD.

Aucune analyse en sécurité moderne ne se fait sans crypto. C'est l'épine dorsale invisible.

---

## 1.5 Scripting d'automatisation (Python, Bash)

### Macro

Outil transverse. Le scripting est l'arme par défaut de l'opérateur, attaquant comme défenseur. Côté offensif : automatisation de l'énumération, post-exploitation, exfiltration, persistance, lateral movement. Côté défensif : parsing de logs, automation SOAR, custom detection rules, forensic timeline reconstruction. Le scripting transforme un opérateur efficace à 10x.

### Micro

**La théorie.** Python et Bash résolvent des problèmes distincts mais complémentaires. Bash est optimal pour l'orchestration de processus système, le glue logic entre outils Unix, l'automatisation rapide. Python est optimal pour la manipulation de données complexes, l'interaction avec des API, le développement d'outils personnalisés. Les deux interagissent avec l'OS via des appels système et des appels à des binaires existants.

**Le détournement.** L'attaquant écrit des scripts custom pour des tâches que les outils existants ne couvrent pas, ou pour adapter des outils à un contexte spécifique. Les frameworks offensifs (Metasploit, Empire, Mythic) sont des collections de scripts. Côté défense, les scripts permettent au SOC de répondre à des incidents à grande échelle (isolation automatique d'endpoints compromis, parsing massif de logs).

**La faille.** Le scripting n'est pas une faille en lui-même, mais il abaisse drastiquement la barrière à l'entrée pour les attaquants comme pour les défenseurs. Une infrastructure mal défendue contre des attaques manuelles devient indéfendable contre des attaques scriptées qui itèrent à grande vitesse. Inversement, un SOC sans capacité de scripting est incapable d'opérer à l'échelle moderne. La capacité de scripting est devenue le différenciateur entre opérateur junior et senior.

### Nexus

**Dépendance amont.** Système (1.1) et réseau (1.2). On script *à travers* l'OS et *sur* le réseau. Sans compréhension de ces couches, le scripting reste cosmétique.

**Tremplin aval.** Conditionne la pratique opérationnelle de tout ce qui suit :
* Tous les outils offensifs sont des scripts ou utilisent des scripts.
* La capacité à customiser les payloads (bloc 5).
* La capacité à parser des logs et créer des règles de détection (bloc 6.1, 6.2).
* L'écriture de règles Sigma, YARA, Snort.
* L'automation de l'incident response.

Le scripting n'est pas optionnel. C'est ce qui transforme la compréhension théorique en capacité opérationnelle.

---

# Bloc 2 : Menaces Cyber et Reconnaissance

## 2.1 OSINT (Open Source Intelligence)

### Macro

Phase 1 de la Cyber Kill Chain : Reconnaissance. Avant tout contact avec la cible, l'attaquant cartographie sa surface d'attaque publique. Surface d'attaque : tout ce qui est exposé sur Internet ou dans des sources publiques. C'est la phase la plus invisible (aucun paquet n'est envoyé à la cible) et souvent la plus déterminante : elle conditionne tout le reste.

### Micro

**La théorie.** Chaque entité (personne, entreprise, infrastructure) laisse une empreinte distribuée sur Internet : DNS, certificats, réseaux sociaux, archives publiques, registres légaux, dépôts de code, conférences, archives web. Les services qui hébergent ces données les rendent disponibles par design, pour leurs propres finalités. Chaque service contrôle l'accès à ses propres données mais ignore les autres.

**Le détournement.** L'attaquant aggrège systématiquement ces fragments. Un nom sur LinkedIn croisé avec un email sur le site corporate, croisé avec des commits GitHub utilisant cet email, croisé avec des conférences où la personne a parlé de stack technique, croisé avec des sous-domaines révélés par Certificate Transparency. Chaque pièce isolée est anodine. L'agrégation produit une cartographie complète de l'organisation.

**La faille.** La vie privée et la sécurité sont conçues par silos indépendants. Chaque service décide localement ce qu'il expose. Aucun service ne donne à l'utilisateur une vue globale de ce qui est exposé sur lui à travers tous les services agrégés. L'utilisateur protège sa vie privée silo par silo, mais l'attaque est multi-silos. Cette asymétrie de vision (l'attaquant voit le tout, le défenseur voit ses morceaux) est structurelle.

### Nexus

**Dépendance amont.** Réseau et HTTP (1.2). L'OSINT requiert de comprendre DNS, HTTPS, les certificats, les structures web. Sans ces fondations, les outils OSINT (theHarvester, amass, crt.sh) sont des boîtes noires.

**Tremplin aval.** Conditionne toutes les phases ultérieures :
* La Threat Intelligence (2.2) utilise les techniques OSINT pour profiler les attaquants.
* Les campagnes de phishing (3.2) sont calibrées à partir des données OSINT (qui sont les VIP, quelles sont leurs habitudes, qui sont leurs fournisseurs).
* Les scans réseau (4.1) sont ciblés à partir de la surface identifiée par OSINT.
* Les attaques par mot de passe (5) utilisent les noms, dates de naissance, intérêts trouvés par OSINT pour générer des wordlists.

L'OSINT est la phase préparatoire qui définit l'efficacité de toutes les phases actives. Sans OSINT, les attaques sont aveugles. Avec OSINT, elles sont ciblées et personnalisées.

---

## 2.2 Threat Intelligence (APT, TTPs, MITRE ATT&CK)

### Macro

Couche analytique et stratégique. Pas une étape de Kill Chain, mais le cadre de lecture qui structure l'observation des attaques. Surface d'application : décision stratégique défensive, priorisation des contrôles, détection ciblée, attribution post-incident, communication exécutive.

### Micro

**La théorie.** La Threat Intelligence transforme des observations brutes (logs, IOCs, incidents) en compréhension structurée des adversaires. Trois niveaux : tactique (IOCs périssables, hashes de malware, IPs C2), opérationnelle (TTPs, comment un groupe agit), stratégique (intentions, motivations, ciblage). Le framework MITRE ATT&CK fournit le vocabulaire commun : 14 tactiques (intentions), centaines de techniques (méthodes), sous-techniques (variantes), procédures (implémentations spécifiques par les groupes). Cela permet de raisonner sur l'attaque concrète plutôt qu'en abstractions génériques.

**Le détournement.** Pas un détournement à proprement parler, mais inversion d'usage. Les attaquants connaissent ATT&CK et adaptent leurs TTPs pour éviter les détections les mieux couvertes (defense evasion). Ils ciblent les techniques sous-détectées. Ils utilisent le même framework pour cartographier leurs propres capacités. La défense et l'attaque utilisent le même outil intellectuel, ce qui crée une course aux armements épistémique.

**La faille.** La Threat Intelligence est consommatrice. Elle décrit ce qui a déjà été observé. Elle est nécessairement en retard sur les techniques émergentes (zero-days, nouvelles TTPs non encore catalogéées). Et elle peut produire une fausse sécurité : couvrir 80% des techniques ATT&CK ne protège pas contre les 20% restantes, qui sont souvent celles utilisées par les attaquants les plus sophistiqués (APT étatiques).

### Nexus

**Dépendance amont.** OSINT (2.1) pour les sources, fondations système et réseau (1.1, 1.2) pour comprendre ce que décrivent les TTPs. Sans compréhension technique des couches, ATT&CK est une taxonomie abstraite. Avec elle, c'est une carte opérationnelle.

**Tremplin aval.** Conditionne :
* La structuration du rapport de pentest (2.3) : un bon rapport mappe ses findings à ATT&CK.
* La stratégie de détection du SOC (6.1) : la couverture ATT&CK est devenue la métrique de référence pour évaluer la maturité défensive.
* La priorisation GRC (6.3) : la threat-informed defense priorise les contrôles selon les TTPs des adversaires probables.
* La conception d'exercices Red Team réalistes.

Threat Intelligence est le pont entre la connaissance technique et la décision stratégique. Sans elle, la défense est réactive et atomisée. Avec elle, elle devient priorisée et cohérente.

---

## 2.3 Analyse et structure des rapports de Pentest

### Macro

Livrable terminal du processus de Pentest. Position dans le cycle de vie défensif : sortie d'un test offensif, entrée d'un plan de remédiation. Surface d'application : communication entre équipes techniques (qui ont trouvé les failles) et équipes décisionnelles (qui doivent prioriser et financer les corrections).

### Micro

**La théorie.** Un rapport de pentest professionnel structure trois niveaux. Executive Summary : ce que le management doit retenir, en termes de risque business et budget. Technical Findings : chaque vulnérabilité trouvée, avec description, preuve (PoC), impact, complexité d'exploitation, recommandation de correction, mapping CVE/CVSS/CWE/ATT&CK. Methodology : ce qui a été testé, ce qui ne l'a pas été, dans quel scope et avec quelles limites. Le rapport est un objet juridique autant que technique.

**Le détournement.** Pas d'attaque sur le rapport en tant que tel, mais deux dérives observables. Côté attaquant : faux rapports utilisés pour social engineering (faire passer un mail de phishing pour une notification d'incident, par exemple). Côté défenseur : rapports gonflés pour justifier facturation, ou minimisés pour ne pas effrayer le client. La qualité du rapport est un proxy de la qualité du pentest, et un proxy mal aligné peut produire des rapports impressionnants sans valeur réelle.

**La faille.** Le rapport est un document statique sur une réalité dynamique. Au moment où il est livré, la cible a déjà évolué (nouvelles versions, nouveaux services). Les findings ont des durées de vie variables : certaines vulnérabilités persistent des années, d'autres sont corrigées dans la semaine. Sans tracking continu de la remédiation, le rapport devient un artefact historique sans impact opérationnel.

### Nexus

**Dépendance amont.** Tout l'ensemble du cursus offensif : pour produire un rapport, il faut d'abord avoir exécuté un pentest. Donc dépend de tous les blocs 2, 3, 4, 5.

**Tremplin aval.** Conditionne :
* La priorisation des corrections par l'équipe IT.
* L'évaluation par les auditeurs GRC (6.3) : un rapport de pentest est une pièce maîtresse du dossier de conformité ISO 27001, SOC 2, PCI DSS.
* La communication budgétaire vers la direction.
* La base de comparaison pour le pentest suivant (mesure de l'amélioration).

Le rapport est le point de contact entre la technique et la décision. C'est exactement la zone où un profil GRC/pre-sales apporte de la valeur : traduire les findings techniques en risques business compréhensibles.

---

# Bloc 3 : Sécurité des Applications

## 3.1 Vulnérabilités Web OWASP (SQLi, XSS, CSRF, authentification)

### Macro

Surface d'attaque applicative. Couches OSI 7 (HTTP) et 6 (présentation). Position Kill Chain : Initial Access et Execution, parfois Privilege Escalation horizontale (de utilisateur web standard à admin). C'est la surface d'attaque la plus large pour l'attaquant externe : toute application exposée sur Internet a une surface attaquable, peu importe la qualité du firewall.

### Micro

**La théorie.** Une application web reçoit des entrées utilisateur (paramètres URL, body, cookies, headers) et produit des sorties (HTML, JSON, redirections). Elle interagit avec des composants : base de données (via SQL), filesystem (via path), autres services (via HTTP outbound), navigateur du client (via HTML/JS). À chaque interface entre composants, des règles syntaxiques s'appliquent.

**Le détournement.** L'attaquant exploite les défauts de validation aux interfaces. SQL Injection : confusion entre données utilisateur et structure de requête SQL. XSS : confusion entre données utilisateur et code HTML/JS. CSRF : abus de la confiance que le navigateur accorde à un cookie de session, exploitée depuis un domaine tiers. Failles d'authentification : token prédictible, session non invalidée, brute force non limité, multi-factor mal implémenté, password reset cassé.

**La faille.** Chaque vulnérabilité OWASP est une variante d'un même problème conceptuel : la confusion entre données et code, ou entre identité et autorisation. SQLi confond données et SQL. XSS confond données et HTML. SSRF confond URL utilisateur et URL serveur. CSRF confond initiation utilisateur et initiation tierce. Path Traversal confond chemin logique et chemin filesystem. Le pattern est identique : à une interface, le système ne distingue pas correctement deux catégories qui devraient être séparées.

### Nexus

**Dépendance amont.** Réseau et HTTP (1.2) : sans compréhension de HTTP, les attaques web sont inintelligibles. Crypto (1.4) pour les failles d'authentification (sessions, JWT, password storage). Scripting (1.5) pour automatiser les tests.

**Tremplin aval.** Conditionne :
* La sécurisation des bases de données (3.3) : la SQLi est la première menace contre les DB.
* Le phishing (3.2) qui exploite parfois des XSS pour rendre les attaques plus crédibles.
* Les scans de vulnérabilités web (4.1) qui testent automatiquement ces classes de failles.
* L'exploitation post-initial-access pour escalader vers le système (3.1 → 5).
* La couverture ATT&CK : techniques T1190 (Exploit Public-Facing Application) et T1059 (Command and Scripting Interpreter) dérivent souvent de failles OWASP.

OWASP Top 10 est le vocabulaire commun de la sécurité applicative. Sans lui, impossible de communiquer avec les développeurs et les auditeurs.

---

## 3.2 Ingénierie sociale et campagnes de Phishing

### Macro

Vecteur d'Initial Access. Couche humaine (au-delà du modèle OSI strict, mais parfois appelée "couche 8"). Position Kill Chain : Delivery et Exploitation simultanées, l'humain étant à la fois le canal de livraison et le mécanisme d'exploitation. Surface d'attaque : tout employé ayant un email, un téléphone, ou un accès physique.

### Micro

**La théorie.** Les protections techniques (SPF, DKIM, DMARC, filtres anti-spam, sandboxes) filtrent les emails techniquement frauduleux. L'utilisateur final reçoit les emails qui passent ces filtres et applique son jugement pour identifier la malveillance. Les organisations forment leurs employés à reconnaître les signes d'un phishing (urgence artificielle, expéditeur suspect, demandes inhabituelles).

**Le détournement.** L'attaquant construit des emails qui passent les protections techniques (depuis des domaines légitimement enregistrés, parfois après typosquatting de la cible). Il exploite des biais cognitifs : autorité (mail prétendument du PDG), urgence (compte sera suspendu), peur (incident de sécurité à traiter), curiosité (document partagé), réciprocité (récompense méritée). Le contenu est calibré sur l'OSINT préalable (jargon interne, noms réels de collègues, contexte projet en cours).

**La faille.** Aucune protection technique ne peut valider l'*intention* d'un message, seulement sa *provenance*. Un message techniquement parfait (SPF/DKIM/DMARC tous valides) peut être malveillant. Un message techniquement imparfait peut être légitime. L'humain est censé combler ce gap, mais opère sous contrainte cognitive : il traite des centaines d'emails par jour, sous pression temporelle. Le phishing exploite ce mismatch entre la sophistication des protections techniques et les limites attentionnelles humaines.

### Nexus

**Dépendance amont.** OSINT (2.1) pour cibler les emails. Email et HTTP (1.2) pour comprendre comment construire les messages techniquement valides. Web OWASP (3.1) pour les landing pages de credential harvesting.

**Tremplin aval.** Conditionne :
* L'Initial Access dans la grande majorité des campagnes APT (T1566 dans ATT&CK).
* L'exécution post-clic : reverse shell, exécution de macro, exécution de script, redirect vers exploit kit.
* L'établissement de persistance après compromission de la station.
* Les attaques BEC (Business Email Compromise) qui contournent toutes les protections techniques par usurpation pure.

Le phishing reste, en 2026, le vecteur d'Initial Access le plus utilisé toutes catégories confondues. Sa centralité ne vient pas de sa sophistication technique mais de l'efficacité de son exploitation de l'humain.

---

## 3.3 Sécurisation des bases de données et environnements Cloud

### Macro

Surface d'attaque "trésor". Couches applicative et infrastructure. Les bases de données stockent l'actif de plus haute valeur (données clients, propriété intellectuelle, secrets). Position Kill Chain : Collection et Exfiltration, mais aussi parfois Impact (ransomware, suppression). Le cloud est devenu la couche d'hébergement majoritaire, ce qui déplace les surfaces classiques (réseau, périmètre) vers les surfaces cloud (IAM, configurations, métadonnées d'instance).

### Micro

**La théorie.** Une base de données est sécurisée par couches : authentification (utilisateurs DB avec mots de passe forts), autorisation (privilèges minimaux par utilisateur DB), chiffrement at-rest (données chiffrées sur disque), chiffrement in-transit (TLS pour les connexions), audit logs (qui a fait quoi quand), backups (testés et immutables). Le cloud ajoute des couches : IAM (Identity and Access Management) cloud, network policies, encryption keys (KMS), monitoring (CloudTrail, Activity Logs).

**Le détournement.** L'attaquant n'attaque presque jamais la DB elle-même. Il compromet l'application qui parle à la DB (via SQLi, 3.1) et hérite de ses droits DB. Ou il compromet les credentials DB stockés en clair quelque part. Ou il exploite une misconfiguration cloud : bucket S3 public, instance avec rôle IAM trop large, endpoint metadata accessible via SSRF (Capital One 2019). Le pattern dominant des breaches cloud n'est pas le hack sophistiqué, c'est l'agrégation de misconfigurations.

**La faille.** Le modèle de sécurité multi-couches est correct en théorie. En pratique, il est implémenté par couches indépendantes gérées par des équipes différentes. Le DBA gère la DB, le DevOps gère l'infra, le développeur gère l'application, le sysadmin gère l'OS. Aucune équipe n'a la vue globale. Une faille bénigne dans une couche s'amplifie en cascade dans les couches adjacentes. C'est exactement le pattern de SolarWinds, Capital One, et la majorité des breaches récents.

### Nexus

**Dépendance amont.** Vulnérabilités web (3.1) pour la chaîne d'attaque vers la DB. Crypto (1.4) pour les mécanismes de chiffrement. Réseau (1.2) pour comprendre les surfaces d'exposition.

**Tremplin aval.** Conditionne :
* Les architectures de défense en profondeur (4.3) qui multiplient les couches pour limiter l'impact d'une compromission individuelle.
* La détection SOC (6.1) : les logs DB et les logs cloud sont des sources critiques.
* La conformité GRC (6.3) : GDPR, PCI DSS, HIPAA exigent des contrôles spécifiques sur les données stockées.
* La gestion des incidents (6.2) : un breach DB déclenche obligations légales de notification.

La bascule vers le cloud a redessiné toute la sécurité d'entreprise. Le périmètre traditionnel a disparu. L'IAM cloud est devenu le nouveau périmètre.

---

# Bloc 4 : Sécurité des Réseaux

## 4.1 Footprinting et Scans de vulnérabilités (Nmap, Wireshark)

### Macro

Phase 2 de la Kill Chain : Reconnaissance active. Suit immédiatement l'OSINT. Couches OSI 3 (IP) et 4 (TCP/UDP), avec extension vers 7 (banner grabbing, version detection). Surface d'application : toute infrastructure réseau exposée. Différence fondamentale avec l'OSINT : le scan envoie des paquets à la cible, et donc devient visible côté défense.

### Micro

**La théorie.** Nmap exploite la conformité aux RFC des protocoles TCP/UDP/ICMP. Selon le type de paquet envoyé et la réponse reçue, il déduit l'état des ports (ouverts, fermés, filtrés). Une fois les ports identifiés, des probes spécifiques identifient les versions des logiciels écoutant. NSE (Nmap Scripting Engine) automatise des tests de vulnérabilités spécifiques. Wireshark capture le trafic réseau passivement et permet son analyse, soit en temps réel, soit sur des captures stockées (pcap).

**Le détournement.** L'attaquant utilise ces outils pour cartographier l'infrastructure cible avant exploitation. Il identifie les services exposés, leurs versions, donc les CVE applicables. Wireshark sur un réseau auquel l'attaquant a accès (MITM, ou compromission d'une machine pivot) révèle protocoles utilisés, identifiants en clair (si pas de chiffrement), structures applicatives.

**La faille.** Les protocoles réseau standards exigent que les machines répondent selon leurs spécifications, sinon elles deviennent inutilisables. Cette réponse standardisée révèle l'information aux scanners. Il n'existe pas de moyen technique de distinguer un scan reconnaissance d'un client légitime essayant de se connecter. Au mieux, on peut détecter des patterns (beaucoup de tentatives, sur beaucoup de ports différents, dans un temps court) et alerter, mais empêcher techniquement reste impossible.

### Nexus

**Dépendance amont.** Réseau (1.2) intégralement. Sans compréhension de TCP/IP, Nmap est inutilisable. Sans compréhension de HTTP, le banner grabbing est opaque.

**Tremplin aval.** Conditionne :
* Le choix des vecteurs d'attaque : on cible les services exposés vulnérables identifiés par le scan.
* Les attaques MITM (4.2) : Wireshark révèle les protocoles à intercepter.
* Le contournement des firewalls (4.3) : un scan révèle ce qui est filtré et ce qui passe.
* La détection SOC (6.1) : un SOC mature détecte les patterns de scan dès leur initiation.

Le scan est la phase qui transforme l'OSINT (carte publique) en cartographie technique exploitable. Sans scan, l'OSINT est incomplet pour l'attaque. Avec scan, l'attaquant a une vue précise des cibles à attaquer.

---

## 4.2 Attaques réseaux (Man-in-the-Middle, manipulation de trafic)

### Macro

Couche d'attaque réseau active. OSI couches 2 (ARP spoofing), 3 (IP spoofing, ICMP redirect), 7 (DNS spoofing, HTTP injection). Position Kill Chain : transverse, peut servir à Initial Access (interception de credentials), Lateral Movement (compromission de sessions), Collection (capture de trafic), Exfiltration (canaux cachés). Requiert un accès au chemin réseau : LAN compromis, routeur compromis, ISP, hotspot wifi sous contrôle.

### Micro

**La théorie.** Le trafic réseau, en condition normale, suit un chemin déterminé par les tables de routage et les caches ARP. Chaque équipement sur le chemin a un rôle défini : switch L2, routeur L3, proxy L7. Les protocoles standards supposent que ces équipements sont neutres et appliquent les règles correctement.

**Le détournement.** L'attaquant insère sa propre machine sur le chemin du trafic cible. ARP spoofing en couche 2 redirige le trafic LAN à travers la machine de l'attaquant. DNS spoofing en couche 7 fait pointer un nom de domaine vers l'IP de l'attaquant. Une fois MITM, l'attaquant lit le trafic non chiffré, modifie les requêtes/réponses, injecte du code (HTML, JS), capture les credentials, vole les sessions.

**La faille.** Les protocoles réseau ont été conçus sans authentification cryptographique entre les couches. ARP fait confiance à tout équipement qui s'annonce. DNS originel fait confiance au premier qui répond avec le bon transaction ID. Le chemin réseau est supposé neutre, ce qui est rarement vrai. Le chiffrement (TLS) protège le contenu mais pas la métadonnée (qui parle à qui, à quelle heure, combien). Les protections (DNSSEC, certificats client, ARP inspection) existent mais sont peu déployées.

### Nexus

**Dépendance amont.** Réseau (1.2) intégralement. Scan (4.1) pour identifier les cibles MITM viables. Crypto (1.4) pour comprendre quelles communications peuvent être lues vs juste interceptées.

**Tremplin aval.** Conditionne :
* La capture de credentials (mouvement vers PrivEsc et lateral movement, bloc 5).
* Les attaques sur protocoles internes Windows (NTLM relay, bloc 5.2).
* Le pivoting réseau (utiliser une machine compromise comme tremplin).
* La détection NDR (Network Detection and Response) côté défense (6.1).

MITM est le pivot entre l'observation passive (scan, sniffing) et l'action active sur le trafic. C'est la phase où l'attaquant cesse d'observer et commence à manipuler.

---

## 4.3 Architecture des infrastructures (contournement de pare-feux)

### Macro

Couche architecturale. Position dans le cycle défensif : conception du périmètre et de la défense en profondeur. Surface d'analyse : topologie réseau complète d'une organisation, segmentation, contrôles d'accès. Côté offensif : c'est ce qu'on étudie pour planifier comment traverser l'infrastructure (mouvement latéral et exfiltration).

### Micro

**La théorie.** Une infrastructure réseau d'entreprise est segmentée par fonction (DMZ, réseau bureau, datacenter, infra critique) avec des firewalls entre les segments. Les firewalls appliquent des règles selon des critères : adresses IP source/destination, ports, parfois inspection de contenu (DPI). La défense en profondeur ajoute des couches : firewalls, IDS/IPS, proxies applicatifs, segmentation interne par VLANs.

**Le détournement.** Un firewall L3/L4 ne voit pas le contenu applicatif. Si HTTP sortant est autorisé (et il l'est presque toujours), tout ce qui se déguise en HTTP passe : C2 via HTTP, exfiltration via POST, tunneling de protocoles arbitraires dans HTTP. Si DNS est autorisé sortant (et il l'est presque toujours), DNS tunneling permet d'exfiltrer dans des requêtes DNS. Les firewalls applicatifs (WAF) sont plus stricts mais peuvent être bypassés par variations d'encodage, fragmentation, ou exploitation de divergences entre WAF et backend (HTTP smuggling).

**La faille.** Un firewall protège selon des règles déclarées au moment où il a été configuré. Il ne s'adapte pas dynamiquement aux nouvelles techniques d'attaque. Et il ne peut pas bloquer le trafic qui doit fondamentalement être autorisé (HTTP/HTTPS sortant pour le navigateur des employés, DNS pour la résolution de noms). Les attaquants exploitent les protocoles qui doivent passer pour des raisons fonctionnelles.

### Nexus

**Dépendance amont.** Réseau (1.2), scan (4.1), MITM (4.2). Comprendre les contournements demande de comprendre ce que filtre un firewall et ce qu'il ne filtre pas.

**Tremplin aval.** Conditionne :
* Toute la phase Command and Control des attaques modernes (tactique TA0011 dans ATT&CK).
* Les techniques d'exfiltration (TA0010).
* La défense moderne (Zero Trust, microsegmentation) qui rejette le modèle périmétrique au profit de la vérification continue.
* La détection NDR au niveau des proxies (6.1, 6.2).

L'architecture infrastructure marque le passage du "périmètre comme protection" au "périmètre comme illusion". Les attaques modernes contournent les firewalls non pas par exploits sophistiqués, mais en exploitant les usages légitimes qui doivent passer.

---

# Bloc 5 : Sécurité des Systèmes et Post-Exploitation

## 5.1 Environnements Windows et Active Directory

### Macro

Surface d'attaque dominante en entreprise. Toute organisation moyenne ou grande utilise Active Directory. Position Kill Chain : Discovery, Privilege Escalation, Lateral Movement, Credential Access. C'est la phase où l'attaquant transforme un accès isolé en compromission systémique.

### Micro

**La théorie.** Active Directory centralise l'authentification, l'autorisation, et la gestion de configuration pour un ensemble de machines (workstations + serveurs) regroupées en un domaine. Les utilisateurs s'authentifient une fois auprès du Domain Controller (DC), et obtiennent des tickets qui leur permettent d'accéder aux ressources sans se réauthentifier. Les Group Policy Objects (GPO) propagent des configurations centralement. Les trusts inter-domaines permettent l'authentification croisée entre organisations.

**Le détournement.** L'attaquant énumère AD pour cartographier la topologie (utilisateurs, groupes, ordinateurs, GPO, ACLs). Outils principaux : BloodHound (visualisation des chemins d'attaque), PowerView (énumération). Il identifie les chemins les plus courts vers les Domain Admins, c'est-à-dire vers le contrôle total du domaine. Il exploite les misconfigurations classiques : permissions trop larges sur des comptes de service, kerberoastable SPN, AS-REP-roastable accounts, ACL sur des objets sensibles, GPO writables.

**La faille.** Active Directory est un système complexe avec des dizaines d'années de cumul de configurations dans les organisations matures. Les permissions s'accumulent par couches sans jamais être nettoyées. Les comptes de service oubliés gardent leurs privilèges. Les trusts inter-domaines créent des chemins d'attaque non documentés. La complexité elle-même devient la vulnérabilité : aucun administrateur ne maîtrise vraiment l'état complet de son AD. L'attaquant qui prend le temps de cartographier découvre des chemins que la défense n'avait pas anticipés.

### Nexus

**Dépendance amont.** Système (1.1) pour comprendre les processus et les permissions. Crypto (1.4) pour les protocoles d'authentification AD. Réseau (1.2) pour les protocoles utilisés (LDAP, Kerberos, SMB).

**Tremplin aval.** Conditionne :
* Les protocoles d'authentification Kerberos et NTLM (5.2).
* Toutes les techniques de PrivEsc et lateral movement Windows (5.3).
* La couverture ATT&CK pour environnements Windows (tactiques TA0006 Credential Access, TA0008 Lateral Movement).
* La détection SOC orientée AD (6.1) qui devient une spécialité distincte (AD-focused SIEM rules, BloodHound for defenders).

AD est la cible numéro un en environnement entreprise. Compromettre AD = compromettre tout. C'est aussi pour cette raison que les défenses spécifiques (tiered admin model, PAW, JIT/JEA, Microsoft Defender for Identity) se sont multipliées ces dernières années.

---

## 5.2 Protocoles d'authentification internes (Kerberos, NTLM)

### Macro

Couche cryptographique et d'authentification de l'environnement Windows. Pas une couche OSI standard, mais une couche applicative critique. Position Kill Chain : Credential Access (TA0006). Ces protocoles sont à la fois les mécanismes d'authentification légitimes ET les cibles privilégiées des attaques modernes.

### Micro

**La théorie.** NTLM (legacy mais encore massivement présent) authentifie via un challenge-response basé sur le hash NTLM du mot de passe. Le client n'envoie jamais le mot de passe en clair, mais il prouve qu'il le connaît en chiffrant un challenge avec son hash. Kerberos (moderne et préféré) utilise une architecture à tickets : le client s'authentifie une fois auprès du Key Distribution Center (KDC), reçoit un TGT (Ticket Granting Ticket), puis utilise ce TGT pour obtenir des tickets de service (TGS) sans réauthentification.

**Le détournement.** NTLM a deux faiblesses exploitées massivement. Premièrement, le hash NTLM est utilisable directement sans connaître le mot de passe : c'est Pass-the-Hash. Deuxièmement, NTLM est attaquable par relay : un attaquant MITM peut relayer l'authentification d'une victime vers une autre cible. Kerberoasting : demander un TGS pour un compte de service, le ticket est chiffré avec le hash du compte de service, cassable offline. AS-REP Roasting : pour les comptes sans pre-authentication, demander le ticket initial sans s'authentifier, cassable offline. Golden Ticket : avec le hash du compte krbtgt (qui signe tous les tickets), générer ses propres tickets pour n'importe qui.

**La faille.** NTLM a été conçu avant que la menace MITM interne ne soit prise au sérieux. Il manque d'authentification mutuelle et de signature de session par défaut. Kerberos est plus robuste mais expose des matériaux cryptographiques (tickets, hashes de comptes de service) qui sont attaquables offline. Et surtout : la sécurité Kerberos dépend entièrement de la sécurité du compte krbtgt. Si krbtgt est compromis, le domaine entier est compromis pour toujours (un Golden Ticket reste valide tant que le krbtgt n'est pas réinitialisé deux fois).

### Nexus

**Dépendance amont.** Crypto (1.4) intégralement. AD (5.1) pour le contexte. Réseau (1.2) pour les protocoles SMB/LDAP qui transportent NTLM/Kerberos.

**Tremplin aval.** Conditionne :
* Pass-the-Hash et lateral movement (5.3).
* Toute la post-exploitation AD moderne.
* La détection SOC des attaques credential-focused (6.1) : monitoring des tickets Kerberos anormaux, détection de Golden Tickets via durée de vie anormale, alertes sur compte krbtgt.
* L'architecture défensive moderne : Microsoft Defender for Identity, AD Tier Model, Protected Users group.

Ces protocoles sont au coeur de toutes les compromissions AD modernes. Les comprendre techniquement est non-négociable pour quiconque travaille sur Windows en entreprise, attaque ou défense.

---

## 5.3 Élévation de privilèges avancée et mouvements latéraux (Pass-the-Hash)

### Macro

Position Kill Chain : Privilege Escalation (TA0004) et Lateral Movement (TA0008). C'est la phase qui transforme un accès initial (souvent limité, sur une machine périphérique) en accès systémique. Toutes les compromissions majeures (NotPetya, SolarWinds, ransomwares) passent par cette phase. Sans lateral movement, un attaquant est limité à la machine initialement compromise.

### Micro

**La théorie.** Une fois sur une machine, l'attaquant énumère les privilèges disponibles, cherche les escalations possibles localement (PrivEsc local, qu'on a vue en bloc 1.3 pour Linux, équivalente sur Windows : services mal configurés, registry keys writable, DLL hijacking, token impersonation). Une fois admin local, il dumpe les credentials en mémoire (Mimikatz extrait les hashes NTLM en RAM). Avec ces hashes, il authentifie sur d'autres machines via Pass-the-Hash : l'authentification NTLM ne nécessite pas le mot de passe en clair, juste le hash.

**Le détournement.** Cycle classique : compromettre machine A, devenir admin local de A, extraire les credentials en mémoire, identifier sur quelles autres machines ces credentials sont valides (souvent : machines où un admin se connecte régulièrement), pivoter via Pass-the-Hash ou Pass-the-Ticket, répéter. Itération jusqu'à compromettre une machine sur laquelle un Domain Admin s'est connecté. Extraction des credentials Domain Admin. Compromission complète du domaine via DCSync ou Golden Ticket.

**La faille.** Le modèle d'authentification Windows considère que prouver la connaissance d'un secret équivaut à être autorisé. Le hash est ce secret. Tant que le hash circule dans la mémoire des machines (et il y circule à chaque ouverture de session), il peut être volé. La défense par changement régulier de mot de passe est inefficace : le hash NTLM ne change que si le mot de passe change, et changer le mot de passe d'un Domain Admin tous les 60 jours laisse une fenêtre largement suffisante pour la compromission.

### Nexus

**Dépendance amont.** AD (5.1) et protocoles d'authentification (5.2) intégralement. Système (1.1) et permissions (1.3) pour la PrivEsc locale. Réseau (1.2) pour les protocoles utilisés en lateral movement (SMB, WinRM, RDP).

**Tremplin aval.** Conditionne :
* L'exfiltration finale (Collection puis Exfiltration dans la Kill Chain).
* L'établissement de persistance multi-machine (T1098, T1136).
* La capacité à déployer du ransomware à grande échelle.
* Les architectures de défense modernes : tier admin model (séparer les comptes par niveau de privilège), Protected Users (empêche le cache des credentials), LAPS (mots de passe admin locaux différents par machine), Credential Guard (isolation cryptographique des credentials).
* La détection SOC orientée lateral movement (6.1) : alertes sur authentifications NTLM inhabituelles, connexions admin entre machines non-prévues.

Lateral movement est le moment où une compromission devient un incident catastrophique. C'est aussi le moment où une défense mature peut encore contenir l'incident, avant que l'attaquant n'atteigne les actifs critiques.

---

# Bloc 6 : Purple Team et Défense

## 6.1 Architecture et fonctionnement d'un SOC

### Macro

Couche défensive opérationnelle. Pas une couche OSI, mais l'organisation humaine et technologique qui surveille et répond aux incidents. Surface de couverture : l'ensemble des systèmes informationnels de l'organisation. Position dans le cycle défensif : Detect et Respond du NIST CSF.

### Micro

**La théorie.** Un SOC est structuré en tiers. Tier 1 (analystes junior) : tri des alertes, distinction faux positifs / vraies alertes. Tier 2 (analystes senior) : investigation des alertes confirmées, scoping de l'incident. Tier 3 (threat hunters, incident responders) : recherche proactive des compromissions non détectées, analyse forensique profonde. Les outils principaux : SIEM (Security Information and Event Management) qui centralise les logs et corrèle les événements, EDR (Endpoint Detection and Response) qui surveille les comportements sur les machines, NDR pour le réseau, SOAR pour automatiser les réponses.

**Le détournement.** Le SOC est ciblé par les attaquants sophistiqués qui veulent éviter d'être détectés. Defense evasion (TA0005 dans ATT&CK) regroupe les techniques visant à éviter, supprimer, ou corrompre les logs. Suppression des Event Logs Windows, désactivation des EDR, utilisation de techniques "living off the land" (utiliser des binaires légitimes pour des fins malveillantes), timing des actions hors des heures de monitoring intensif.

**La faille.** Un SOC est limité par trois contraintes structurelles. Volume : il reçoit des millions d'événements par jour, dont la majorité sont des faux positifs. Signal-to-noise ratio : trier les vraies alertes des faux positifs consomme l'essentiel du temps des analystes. Coverage : le SOC ne détecte que ce qu'il a été configuré pour détecter. Les techniques pas couvertes par des règles passent invisibles. La maturité d'un SOC se mesure à sa couverture ATT&CK et à son MTTD (Mean Time To Detect).

### Nexus

**Dépendance amont.** Toutes les notions offensives précédentes : un défenseur compétent doit comprendre les attaques pour les détecter. Threat Intelligence (2.2) pour cibler la détection sur les TTPs pertinentes. Système, réseau, AD, web (1, 4, 5, 3) pour comprendre les sources de logs et leur sémantique.

**Tremplin aval.** Conditionne :
* La détection technique (6.2) qui est l'exécution opérationnelle des règles SOC.
* La gouvernance GRC (6.3) qui évalue la maturité du SOC.
* La conformité réglementaire : SOC obligatoire pour beaucoup de standards (PCI DSS, SOC 2, ISO 27001 implicitement).
* L'architecture cyber des organisations modernes : le SOC est le centre névralgique de la défense.

Le SOC est l'organe qui transforme les capacités défensives théoriques en capacités opérationnelles continues. Sans SOC, les outils défensifs sont des coquilles vides. Avec SOC mature, ils deviennent un système de défense continu.

---

## 6.2 Détection de menaces, analyse de logs, SIEM (Blue Team)

### Macro

Couche défensive technique. Position dans le cycle défensif : Detect (identification active des compromissions). Surface d'application : tous les systèmes producteurs de logs. La capacité de détection détermine combien de temps un attaquant peut opérer dans un environnement avant d'être identifié (MTTD), métrique critique car directement liée à l'ampleur des dégâts.

### Micro

**La théorie.** Un SIEM agrège les logs de toutes les sources (firewalls, EDR, AD, applications, cloud, network devices) dans une base de données centrale. Des règles de détection (écrites en SPL pour Splunk, KQL pour Sentinel, EQL pour Elastic, ou en format universel Sigma) cherchent des patterns indicatifs de compromission. Quand une règle match, une alerte est générée. Les alertes sont triées par le SOC. Les patterns peuvent être basés sur signatures (hashes connus, IPs blacklistées), comportements anormaux (UEBA), ou TTPs ATT&CK.

**Le détournement.** L'attaquant tente d'éviter la détection : utilisation de techniques living off the land (PowerShell legitime, WMIC, certutil), encoding pour échapper aux signatures, fragmentation temporelle, utilisation de credentials légitimes (donc difficiles à distinguer du trafic normal). Quand il sait être détecté, il supprime ses traces (clearing Event Logs, anti-forensics).

**La faille.** Un SIEM détecte ce que ses règles cherchent. Les attaques nouvelles, les techniques pas encore catégorisées, les comportements légitimes détournés (un sysadmin légitime qui utilise les mêmes outils qu'un attaquant) ne sont pas détectables par règles statiques. Les approches comportementales (UEBA, machine learning) tentent de combler ce gap mais produisent beaucoup de faux positifs. La détection est intrinsèquement en course contre l'évasion.

### Nexus

**Dépendance amont.** SOC (6.1) comme cadre organisationnel. Threat Intelligence (2.2) pour orienter la détection. Toutes les notions offensives (3, 4, 5) pour comprendre ce que recherche la détection.

**Tremplin aval.** Conditionne :
* L'incident response : sans détection, pas d'incident à traiter (officiellement).
* La conformité réglementaire : la plupart des standards exigent des capacités de détection documentées.
* La GRC (6.3) : le niveau de détection est un indicateur de maturité critique.
* L'évolution vers l'XDR (Extended Detection and Response) qui unifie EDR + NDR + Cloud Detection.

La détection est le mécanisme par lequel la défense passe de réactive (subir l'incident) à proactive (le détecter avant que les dégâts ne soient maximaux). Elle est aussi le mécanisme par lequel la défense se mesure : MTTD est la métrique fondamentale.

---

## 6.3 Gouvernance, Risques et Conformité (GRC)

### Macro

Couche stratégique. Pas une couche OSI, pas une phase Kill Chain. Surface d'application : décisions stratégiques de l'organisation en matière de sécurité, alignement avec la régulation, communication exécutive. Position dans le cycle : Identify (NIST CSF), gouvernance qui structure les fonctions Protect, Detect, Respond, Recover.

### Micro

**La théorie.** La GRC aligne la sécurité avec les objectifs business et les obligations réglementaires. Elle identifie les actifs critiques, cartographie les risques (menaces × vulnérabilités × impact), définit les contrôles requis (selon des frameworks : ISO 27001, NIST CSF, NIST 800-53, CIS, PCI DSS, GDPR, sectoriels), mesure leur efficacité, et communique aux parties prenantes (direction, auditeurs, régulateurs, clients). Le risque est traité par quatre options : accepter, éviter, transférer (assurance), mitiger (contrôles).

**Le détournement.** Pas d'attaque directe sur la GRC, mais deux dérives observables. Compliance theater : organisations qui cochent les cases de conformité sans réellement implémenter les contrôles (audits passés, sécurité réelle médiocre). Inversement, security by checklist : appliquer les contrôles d'un standard sans raisonner sur les risques spécifiques de l'organisation, ce qui produit de la sécurité non-priorisée et inefficace contre les menaces réelles.

**La faille.** La GRC est un système de gouvernance, donc dépendant de la qualité de l'information remontée par les couches techniques. Si le SOC ne détecte pas certaines compromissions, la GRC ne les voit pas. Si les équipes techniques sous-estiment les risques, la GRC les sous-estime. La GRC est aussi limitée par la culture organisationnelle : une direction qui considère la sécurité comme un coût plutôt que comme une fonction critique produit de la GRC cosmétique. Le pont entre technique et stratégique est ténu et facilement rompu.

### Nexus

**Dépendance amont.** Toutes les notions précédentes. La GRC est la synthèse stratégique des fondations techniques. Sans compréhension technique de ce que sont les vulnérabilités, les menaces, les contrôles, la GRC devient un exercice formel sans contenu.

**Tremplin aval.** La GRC produit :
* La stratégie de sécurité de l'organisation.
* Le mapping des contrôles vers les standards applicables.
* La communication vers la direction, les auditeurs, les régulateurs, les clients.
* La priorisation budgétaire des investissements sécurité.
* Le rapport annuel de maturité (Security Roadmap, Maturity Assessment).

La GRC est la couche où la cybersécurité devient un enjeu de management. C'est aussi le métier qui demande le plus de capacité de traduction entre technique et stratégique. C'est précisément cette zone qui correspond au profil Pierre Menard : background commercial qui apporte la capacité de communication exécutive, formation technique Jedha qui apporte la crédibilité opérationnelle. Le couplage des deux est rare et précieux sur le marché.

---

# Synthèse : la cohérence systémique

La progression Essentials → Fullstack n'est pas un empilement de modules indépendants. C'est une montée en abstraction qui suit une logique stricte.

Les **fondations (bloc 1)** établissent le substrat technique : système, réseau, sécurité de base, crypto, automatisation. Sans ces fondations, toutes les notions ultérieures sont opaques.

La **reconnaissance (bloc 2)** transforme ce substrat en compréhension de cible : OSINT cartographie publiquement, Threat Intelligence structure la connaissance des adversaires, rapports formalisent les findings.

Les **attaques applicatives (bloc 3)** exploitent les surfaces web et humaine, qui sont les vecteurs d'Initial Access les plus larges.

Les **attaques réseau (bloc 4)** complètent par les couches basses : scan, MITM, contournement firewall. Ces attaques étendent la portée de l'attaquant et préparent le pivot vers les systèmes internes.

La **post-exploitation (bloc 5)** transforme un accès initial en compromission systémique via AD, protocoles d'authentification, lateral movement. C'est la phase qui distingue un incident contenu d'un incident catastrophique.

La **défense (bloc 6)** ferme la boucle : SOC, détection, GRC. Elle structure la réponse organisationnelle à tout ce qui précède.

Chaque bloc dépend des précédents et conditionne les suivants. La compréhension systémique vient de la visualisation de ces dépendances, pas de la mémorisation des notions isolées.

Pour le profil pre-sales / GRC visé : la valeur ajoutée se situe précisément aux jointures entre blocs. Connaître chaque bloc en profondeur est l'affaire des spécialistes. Voir les imbrications entre blocs, communiquer ces imbrications à des décideurs, et structurer une réponse cohérente sur l'ensemble : c'est le rôle hybride entre technique et stratégique. C'est exactement la zone où le background commercial + la formation technique Jedha produisent une combinaison rare sur le marché français.

---

*Pierre Menard, mai 2026*
*Wiki introductif du cursus Jedha Essentials + Fullstack*

