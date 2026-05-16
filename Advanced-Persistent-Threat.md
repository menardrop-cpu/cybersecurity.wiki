<html><head></head><body><h1>Introduction to Threat Intelligence: Advanced Persistent Threats (APT)</h1>
<hr>
<h2>Table des matières</h2>
<ol>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#quest-ce-quune-apt">Qu'est-ce qu'une APT?</a></li>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#caract%C3%A9ristiques-cl%C3%A9s-des-apt">Caractéristiques clés des APT</a></li>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#le-cycle-de-vie-dune-apt">Le cycle de vie d'une APT</a></li>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#conventions-de-nommage">Conventions de nommage</a></li>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#cat%C3%A9gories-de-menaces-cyber">Catégories de menaces cyber</a></li>
<li><a href="https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#motivations-des-apt">Motivations des APT</a></li>
</ol>
<hr>
<h2>Qu'est-ce qu'une APT?</h2>
<p>Une <strong>Advanced Persistent Threat (APT)</strong> est une campagne d'attaque cyberattaque sophistiquée et continue, orchestrée par des acteurs menaces hautement compétents, souvent soutenus par des états ou des organisations criminelles bien financées.</p>
<h3>Décomposition du terme</h3>
<ul>
<li><strong>Advanced</strong> = Techniques sophistiquées (exploits zero-day, malware personnalisé, ingénierie sociale)</li>
<li><strong>Persistent</strong> = L'attaquant maintient un accès long terme et discret</li>
<li><strong>Threat</strong> = C'est une véritable menace pour les organisations</li>
</ul>
<h3>Qui crée les APT?</h3>
<ul>
<li><strong>États-nations</strong> (Russie, Chine, Iran, Corée du Nord, etc.)</li>
<li><strong>Organisations criminelles bien financées</strong> (syndicats cybercrimines)</li>
<li><strong>Groupes de hackers mercenaires</strong> (hackers à louer)</li>
</ul>
<h3>Est-ce que mon organisation est menacée?</h3>
<p>Pas toutes les organisations sont menacées par les APT au même niveau.</p>
<p><strong>Organisations hautement ciblées:</strong></p>
<ul>
<li>Agences gouvernementales</li>
<li>Infrastructure critique (énergie, transports, santé)</li>
<li>Grandes entreprises (défense, tech, finance)</li>
<li>Institutions de recherche</li>
</ul>
<p><strong>Organisations moins ciblées directement, mais à risque via supply chain:</strong></p>
<ul>
<li>PME et startups</li>
<li>Fournisseurs et sous-traitants</li>
<li>Services de support tiers</li>
</ul>
<h3>Autres menaces cyber (non-APT)</h3>
<p>Même si mon organisation n'est pas ciblée par une APT, je dois connaître ces autres menaces:</p>
<p><strong>Cybercriminels</strong>
Groupes plus petits cherchant un profit financier via ransomware, fraude bancaire, vol de données, vol de crypto-monnaies.</p>
<blockquote>
<p>Exemple: REvil, Conti Group</p>
</blockquote>
<p><strong>Hacktivistes</strong>
Groupes idéologiques conduisant des attaques pour activism social ou politique, exposer la corruption, raisons de principe.</p>
<blockquote>
<p>Exemple: Anonymous, Syrian Electronic Army</p>
</blockquote>
<p><strong>Menaces internes (Insider Threats)</strong>
Employés, contractants, freelancers avec accès interne qui fuient des données, abusent de leurs privilèges, sabotent l'infrastructure.</p>
<blockquote>
<p>Exemple célèbre: Edward Snowden (fuite NSA)</p>
</blockquote>
<p><strong>Script Kiddies</strong>
Hackers moins compétents qui utilisent des exploits basiques, cherchent la reconnaissance, causent du chaos.</p>
<blockquote>
<p>Exemple: "PlugwalkJoe" (hackant Twitter pour scams Bitcoin)</p>
</blockquote>
<hr>
<h2>Caractéristiques clés des APT</h2>
<h3>1. Techniques Avancées</h3>
<p>Les APT utilisent des méthodes sophistiquées qui vont bien au-delà des attaques de masse:</p>
<ul>
<li><strong>Exploits zero-day</strong>: Vulnérabilités non découvertes utilisées avant que personne les connaisse</li>
<li><strong>Malware custom</strong>: Code malveillant conçu spécifiquement pour l'attaque</li>
<li><strong>Social Engineering raffiné</strong>: Phishing hyper-ciblé avec recherche OSINT approfondie</li>
<li><strong>Supply chain attacks</strong>: Compromission des fournisseurs pour accéder à la cible</li>
</ul>
<blockquote>
<p>Exemple: SolarWinds (APT29) a injecté du code malveillant dans les mises à jour officielles du logiciel.</p>
</blockquote>
<h3>2. Persistance</h3>
<p>Une APT ne disparaît pas après une première intrusion:</p>
<ul>
<li><strong>Backdoors</strong>: Accès "portes dérobées" installées pour un retour facile</li>
<li><strong>Multiple implants</strong>: Plusieurs malwares pour redondance si l'un est découvert</li>
<li><strong>Dormant periods</strong>: L'attaquant reste silencieux pendant des mois, puis se réactive</li>
<li><strong>Credential harvesting</strong>: Vol de credentials pour accès légitimes</li>
</ul>
<blockquote>
<p>Durée typique: 6 mois à plusieurs années avant découverte</p>
</blockquote>
<h3>3. Ciblage Précis</h3>
<p>Les APT ne lancent pas des filets larges. Elles visent:</p>
<ul>
<li>Une industrie spécifique (secteur aérien, énergie, santé)</li>
<li>Un gouvernement particulier</li>
<li>Une grande entreprise avec données précieuses</li>
<li>Un projet de recherche sensible</li>
</ul>
<p>Contrairement aux ransomware de masse qui attaquent n'importe quelle entreprise.</p>
<h3>4. Discrétion et Évasion</h3>
<p>L'APT veut rester invisible longtemps. Techniques utilisées:</p>
<ul>
<li><strong>Encryption</strong>: Trafic réseau chiffré pour éviter la détection</li>
<li><strong>Polymorphic malware</strong>: Le malware change sa signature constamment</li>
<li><strong>Fileless attacks</strong>: Exploitation de tools légitimes (PowerShell, cmd.exe) sans fichiers malveillants</li>
<li><strong>Log deletion</strong>: Suppression des traces dans les event logs</li>
<li><strong>Living-off-the-land</strong>: Utilisation de outils système légitimes pour opérations malveillantes</li>
</ul>
<h3>5. Approche Multi-étapes</h3>
<p>Une APT suit un processus structuré et patient (détaillé dans la section "Cycle de vie"):</p>
<ol>
<li>Reconnaissance préalable</li>
<li>Accès initial discret</li>
<li>Escalade de privilèges</li>
<li>Mouvement latéral dans le réseau</li>
<li>Exfiltration des données ciblées</li>
<li>Couverture des traces</li>
</ol>
<h3>Pourquoi les APT sont-elles si efficaces?</h3>
<ol>
<li><strong>Ressources abondantes</strong>: Financement d'état ou criminel</li>
<li><strong>Expertise élevée</strong>: Équipes de spécialistes en sécurité</li>
<li><strong>Temps illimité</strong>: Pas de pression pour agir rapidement</li>
<li><strong>Patience</strong>: Peuvent attendre des mois avant de passer à l'action</li>
<li><strong>Objectif clair</strong>: Savent exactement ce qu'elles cherchent</li>
</ol>
<h3>Indicateurs d'une APT (IOCs - Indicators of Compromise)</h3>
<p>Quand je chasse une APT, je regarde:</p>
<ul>
<li><strong>Fichiers mal à propos</strong>: Exécutables bizarres, scripts dans des dossiers système</li>
<li><strong>Connexions réseau suspectes</strong>: IP/domaines inconnus, ports non-standards</li>
<li><strong>Activité de compte suspecte</strong>: Logins en heures bizarres, escalade de privilèges</li>
<li><strong>Comportement anormal</strong>: Volumes de données énormes transférées</li>
<li><strong>Tools de reconnaissance</strong>: Présence de Mimikatz, PsExec sur les systèmes</li>
</ul>
<hr>
<h2>Le cycle de vie d'une APT</h2>
<p>Une APT suit un processus structuré en 6 phases principales. Comprendre ce cycle me permet d'identifier où une attaque se situe et comment réagir.</p>
<pre><code>Reconnaissance → Initial Compromise → Privilege Escalation → Lateral Movement → Data Exfiltration → Cover Tracks
</code></pre>
<hr>
<h3>Phase 1: Reconnaissance</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant rassemble des informations sur la cible avant toute intrusion réelle.</p>
<p><strong>Tactiques utilisées:</strong></p>
<p><em>OSINT (Open Source Intelligence)</em></p>
<ul>
<li>Recherche Google, Shodan, LinkedIn</li>
<li>Analyse des sites web publics</li>
<li>Recherche DNS, WHOIS</li>
<li>Archivage de pages (Wayback Machine)</li>
</ul>
<p><em>Social Engineering reconnaissance</em></p>
<ul>
<li>Appels prétexting</li>
<li>Connexion avec des employés sur LinkedIn</li>
<li>Recherche des points faibles des personnes clés</li>
</ul>
<p><em>Technical scanning</em></p>
<ul>
<li>Port scanning (Nmap)</li>
<li>Vulnerability scanning</li>
<li>Recherche de services exposés</li>
</ul>
<p><strong>Ce que j'identifie:</strong></p>
<ul>
<li>Architecture réseau et systèmes</li>
<li>Employés clés (IT, managers, execs)</li>
<li>Niveau de sécurité existant</li>
<li>Services exposés à internet</li>
<li>Dépendances et fournisseurs</li>
</ul>
<blockquote>
<p>Durée typique: Plusieurs semaines</p>
</blockquote>
<hr>
<h3>Phase 2: Initial Compromise</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant gagne son premier accès au réseau de la cible.</p>
<p><strong>Vecteurs d'attaque courants:</strong></p>
<p><em>Phishing</em></p>
<ul>
<li>Email malveillant contenant lien ou pièce jointe</li>
<li>Hyper-ciblé basé sur reconnaissance</li>
</ul>
<p><em>Exploitation de vulnérabilités</em></p>
<ul>
<li>Zero-day ou vulnérabilités non patchées</li>
<li>Services web exposés (RDP, SSH)</li>
<li>Vulnérabilités d'application web</li>
</ul>
<p><em>Credential stuffing</em></p>
<ul>
<li>Utilisation de credentials leakés d'autres breaches</li>
<li>Password spraying sur services publics</li>
</ul>
<p><em>Supply chain</em></p>
<ul>
<li>Compromission d'un fournisseur/partenaire</li>
<li>Injection dans software updates</li>
</ul>
<p><strong>Résultat:</strong></p>
<p>L'attaquant établit un "foothold" (prise de pied) initial, souvent:</p>
<ul>
<li>Un shell reverse sur un ordinateur de bureau</li>
<li>Un backdoor sur un serveur</li>
<li>Un compte de service compromis</li>
</ul>
<hr>
<h3>Phase 3: Privilege Escalation</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant élève ses permissions de simple utilisateur à administrateur ou administrateur de domaine.</p>
<p><strong>Techniques utilisées:</strong></p>
<p><em>Exploitation de vulnérabilités système</em></p>
<ul>
<li>Unpatched kernel vulnerabilities</li>
<li>Local privilege escalation exploits</li>
</ul>
<p><em>Credential harvesting</em></p>
<ul>
<li>Extraction de mots de passe en mémoire (Mimikatz)</li>
<li>Extraction de tickets Kerberos</li>
<li>Récupération de credentials dans les fichiers</li>
</ul>
<p><em>Misconfiguration exploitation</em></p>
<ul>
<li>Sudoers mal configuré (Linux)</li>
<li>UAC bypass (Windows)</li>
<li>Services fonctionnant avec droits élevés</li>
</ul>
<p><strong>Importance critique:</strong></p>
<p>Sans escalade de privilèges, l'attaquant reste limité aux permissions d'un utilisateur normal. C'est le passage obligatoire pour contrôler le réseau.</p>
<hr>
<h3>Phase 4: Lateral Movement</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant se déplace à travers le réseau pour accéder aux systèmes de valeur.</p>
<p><strong>Techniques utilisées:</strong></p>
<p><em>Pass-the-Hash / Pass-the-Ticket</em></p>
<ul>
<li>Utilisation directe de hashes NTLM ou tickets Kerberos</li>
<li>Pas besoin du vrai mot de passe</li>
</ul>
<p><em>Exploitation de services mal configurés</em></p>
<ul>
<li>SMB shares avec mauvaises permissions</li>
<li>Services Windows faisant confiance aux machines du réseau</li>
<li>NFS mal configuré (Linux)</li>
</ul>
<p><em>Kerberoasting</em></p>
<ul>
<li>Demande de tickets TGS pour comptes de service</li>
<li>Tentative d'offline cracking</li>
</ul>
<p><em>Network enumeration</em></p>
<ul>
<li>Scan des machines accessibles</li>
<li>Identification des admin locaux</li>
<li>Mapping du réseau</li>
</ul>
<p><strong>Objectif:</strong></p>
<p>Trouver et accéder aux serveurs de données, bases de données, serveurs d'authentification (Domain Controllers).</p>
<hr>
<h3>Phase 5: Data Exfiltration</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant extrait les données ciblées de l'organisation.</p>
<p><strong>Ce qui est exfiltré:</strong></p>
<ul>
<li><strong>Propriété intellectuelle</strong> (plans, designs, code)</li>
<li><strong>Données financières</strong> (états comptables, contrats, stratégie)</li>
<li><strong>Informations d'identification</strong> (usernames, passwords, tokens)</li>
<li><strong>Secrets d'état</strong> (documents classifiés, intelligence)</li>
<li><strong>Données clients</strong> (PII, données de santé)</li>
</ul>
<p><strong>Techniques d'exfiltration:</strong></p>
<p><em>Encrypted channels</em></p>
<ul>
<li>HTTPS, SSH tunnel</li>
<li>Chiffrement custom</li>
</ul>
<p><em>Cloud storage</em></p>
<ul>
<li>Upload sur Google Drive, Dropbox</li>
<li>Compte cloud légitime de la cible compromis</li>
</ul>
<p><em>DNS tunneling</em></p>
<ul>
<li>Données encodées dans requêtes DNS</li>
<li>Difficile à détecter avec DLP traditionnel</li>
</ul>
<p><em>Covert C2 channels</em></p>
<ul>
<li>Steganographie (données cachées dans images)</li>
<li>Protocoles obscurs</li>
<li>Low and slow exfiltration (peu de données, longtemps)</li>
</ul>
<p><strong>Évasion DLP:</strong></p>
<p>L'attaquant contourne intentionnellement les Data Loss Prevention systems:</p>
<ul>
<li>Chiffrement avant exfiltration</li>
<li>Petits volumes sur long terme</li>
<li>Utilisation de protocoles non-standards</li>
</ul>
<hr>
<h3>Phase 6: Cover Tracks</h3>
<p><strong>Qu'est-ce que c'est?</strong></p>
<p>L'attaquant efface les preuves de son intrusion pour rester indétecté longtemps.</p>
<p><strong>Actions de nettoyage:</strong></p>
<p><em>Log deletion</em></p>
<ul>
<li>Suppression des event logs Windows</li>
<li>Suppression de logs syslog/auth (Linux)</li>
<li>Suppression des logs de firewall/proxy</li>
</ul>
<p><em>Malware removal</em></p>
<ul>
<li>Suppression des fichiers malveillants identifiés</li>
<li>Arrêt des processus malveillants visibles</li>
</ul>
<p><em>Disabling security tools</em></p>
<ul>
<li>Désactivation d'antivirus</li>
<li>Arrêt des EDR (Endpoint Detection &amp; Response)</li>
<li>Désactivation de la monitoring</li>
</ul>
<p><em>Account cleanup</em></p>
<ul>
<li>Suppression des comptes créés</li>
<li>Réinitialisation des passwords changés</li>
</ul>
<p><strong>Objectif:</strong></p>
<p>Rendre l'intrusion invisible, permettre un retour futur via les backdoors installées, prolonger l'accès maximum.</p>
<hr>
<h3>Chronologie typique d'une APT</h3>

Période | Phase
-- | --
Mois 1-2 | Reconnaissance
Mois 2-3 | Initial Compromise (phishing réussi)
Jour 1 | Attaquant sur la machine
Jour 2-5 | Escalade de privilèges
Jour 5-30 | Lateral Movement, exploration
Jour 30-60 | Identification et exfiltration des données ciblées
Jour 60-90 | Cover tracks, installation de backdoors
Jour 90-365 | Attaquant dort, retour quand besoin


<blockquote>
<p>La clé: je connais mon patrimoine, je prépare mes défenses en conséquence.</p>
</blockquote>
<hr>
<p><em>Cours basé sur le module Jedha — Introduction to Threat Intelligence: Advanced Persistent Threats (45 min)</em></p></body></html># Introduction to Threat Intelligence: Advanced Persistent Threats (APT)

---

## Table des matières

1. [[Qu'est-ce qu'une APT?](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#quest-ce-quune-apt)](#quest-ce-quune-apt)
2. [[Caractéristiques clés des APT](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#caract%C3%A9ristiques-cl%C3%A9s-des-apt)](#caractéristiques-clés-des-apt)
3. [[Le cycle de vie d'une APT](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#le-cycle-de-vie-dune-apt)](#le-cycle-de-vie-dune-apt)
4. [[Conventions de nommage](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#conventions-de-nommage)](#conventions-de-nommage)
5. [[Catégories de menaces cyber](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#cat%C3%A9gories-de-menaces-cyber)](#catégories-de-menaces-cyber)
6. [[Motivations des APT](https://claude.ai/chat/68241894-9117-4b69-a96f-fc993bb13ee5#motivations-des-apt)](#motivations-des-apt)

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