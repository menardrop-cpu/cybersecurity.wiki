# Network Hardening — Wiki Complète Pour Débutant

**Objectif** : Comprendre comment défendre un réseau complètement

---

## INTRODUCTION

Jusqu'à présent, tu as **attaqué** les réseaux (scanning, exploitation).

Maintenant tu vas apprendre à les **défendre**.

**Stratégie de défense** :
```
1. Firewalls → blocage du trafic malveillant
2. Encryption → protection des données
3. Monitoring → détection des attaques
4. Intelligence → prévention des attaques futures
```

---

# PARTIE 1 : Firewalls

## Pourquoi Un Firewall?

Imagine ta maison :
* Sans firewall = porte ouverte à tous
* Avec firewall = gardien qui contrôle qui entre

**Pare-feu réseau** = gardien du réseau.

## Comment Ça Fonctionne?

**Le firewall regarde chaque paquet** et pose 2 questions :

1. **Est-ce que ce paquet est autorisé?**
2. **Sinon, le bloquer!**

## Règles Firewall

Une règle dit :

```
SI packet matches (condition)
ALORS (action)
```

**Exemple** :

```
SI:
  Source IP = 192.168.10.0/24 (IT department)
  Destination IP = 192.168.1.10 (Database server)
  Destination Port = 3306 (MySQL)
  Protocol = TCP
ALORS:
  ALLOW (laisser passer)

SI:
  Source IP = 192.168.20.0/24 (Finance department)
  Destination IP = 192.168.1.10 (Database server)
  Destination Port = 3306 (MySQL)
ALORS:
  DENY (bloquer)
```

**Résultat** :
* IT department → peut accéder à la base de données
* Finance department → ne peut pas accéder

## Ordre Des Règles (TRÈS IMPORTANT!)

Les règles sont évaluées dans **l'ordre** :

```
Règle 1 : ALLOW 192.168.10.0/24 → 192.168.1.10:3306
Règle 2 : DENY 192.168.0.0/16 → 192.168.1.10:3306
Règle 3 : DENY all (par défaut)
```

**Paquet de 192.168.10.1** :
→ Teste Règle 1 : MATCH! → **ALLOW** (stop, règles 2&3 ignorées)

**Paquet de 192.168.20.1** :
→ Teste Règle 1 : no match
→ Teste Règle 2 : MATCH! → **DENY** (stop, règle 3 ignorée)

**Paquet de 10.0.0.1** :
→ Teste Règle 1 : no match
→ Teste Règle 2 : no match
→ Teste Règle 3 : MATCH! → **DENY** (bloc par défaut)

### Pourquoi L'Ordre Est Important?

```
BAD ORDER:
Règle 1 : DENY 192.168.10.0/24 → 192.168.1.10:3306
Règle 2 : ALLOW 192.168.10.5 → 192.168.1.10:3306

Paquet de 192.168.10.5 → Règle 1 : MATCH! → DENIED
(On voulait l'autoriser mais c'est trop tard)

GOOD ORDER:
Règle 1 : ALLOW 192.168.10.5 → 192.168.1.10:3306 (spécifique)
Règle 2 : DENY 192.168.10.0/24 → 192.168.1.10:3306 (général)

Paquet de 192.168.10.5 → Règle 1 : MATCH! → ALLOWED
Paquet de 192.168.10.6 → Règle 1 : no match → Règle 2 : MATCH! → DENIED
```

## Segmentation Réseau

Un **firewall** interne divise le réseau en **zones** :

```
Zone 1: PUBLIC (serveurs web)
    ↓ firewall rule
Zone 2: INTERNAL (serveurs d'app)
    ↓ firewall rule
Zone 3: CRITICAL (données sensibles)
```

**Avantage** : Si une zone est compromise, les autres restent protégées.

## Best Practices

### 1. "Deny All" Par Défaut

```
Mauvais :
ALLOW all
DENY attacker_ip

Bon :
DENY all (par défaut)
ALLOW specific_traffic
```

**Pourquoi?** : Tu ne sais pas qui est l'attaquant, donc bloquer tout d'abord!

### 2. Spécifique > Générique

```
Mauvais :
ALLOW 192.168.0.0/16 → any:any

Bon :
ALLOW 192.168.10.5 → 192.168.1.10:3306
ALLOW 192.168.10.6 → 192.168.1.10:3306
```

### 3. Documenter Les Règles

```
ALLOW SSH from IT team to Linux server
Purpose: Remote administration
Created: 2024-01-15
Owner: Security team
```

### 4. Revoir Régulièrement

Chaque trimestre : supprimer les règles non utilisées.

---

# PARTIE 2 : Encryption & VPN

## Pourquoi Chiffrer?

Imagine envoyer une postcard par courrier :
* **Sans chiffrement** = texte en clair, tout le monde peut lire
* **Avec chiffrement** = message en code, seulement destinataire peut déchiffrer

**Réseau** = même chose.

## Deux Types De Chiffrement

### 1. Symétrique (AES)

**Même clé pour chiffrer ET déchiffrer**.

```
Alice veut envoyer "Bonjour"
Clé secrète : "secret123"

Alice chiffre :
"Bonjour" + "secret123" → "X7fG9kL2"

Envoyer "X7fG9kL2" sur internet (en clair)

Bob déchiffre :
"X7fG9kL2" + "secret123" → "Bonjour"
```

**Avantage** : Très rapide, chiffre beaucoup de données.

**Problème** : Comment partager la clé sans qu'elle soit interceptée?

### 2. Asymétrique (RSA)

**Deux clés différentes** : Public (partager) + Private (garder secrète).

```
Alice a :
- Public key : "ABC123" (elle la donne à tout le monde)
- Private key : "XYZ789" (elle la garde secrète)

Bob chiffre avec la PUBLIC key d'Alice :
"Bonjour" + Alice_public_key → "X7fG9kL2"

Alice déchiffre avec sa PRIVATE key :
"X7fG9kL2" + Alice_private_key → "Bonjour"
```

**Avantage** : Tu peux partager la clé publique sans risque!

**Utilisation** : HTTPS, certificats, signatures numériques.

## Comment RSA Fonctionne (Simplifié)

### Les Étapes

1. **Choisir 2 nombres premiers** (P et Q)
   ```
   P = 61
   Q = 53
   ```

2. **Calculer N** (le modulus)
   ```
   N = P × Q = 61 × 53 = 3233
   ```

3. **Calculer T** (Euler's totient)
   ```
   T = (P-1) × (Q-1) = 60 × 52 = 3120
   ```

4. **Choisir E** (public exponent)
   ```
   E doit être premier et < T
   E = 17
   ```

5. **Calculer D** (private exponent)
   ```
   Trouver D tel que : D × E mod T = 1
   D = 2753 (car 2753 × 17 mod 3120 = 1)
   ```

### Chiffrement

```
Message M = "50" (example)
Ciphertext C = M^E mod N
C = 50^17 mod 3233 = "3790"
```

### Déchiffrement

```
Ciphertext C = "3790"
Message M = C^D mod N
M = 3790^2753 mod 3233 = "50"
```

**Le truc magique** : Connaître E + N ne suffit pas pour calculer D!

(Casser RSA = factoriser N en P×Q = difficile pour grands nombres)

## VPN (Virtual Private Network)

### Concept

Imagine tu envoies un colis :

**Sans VPN** :
```
Toi → [Colis non sécurisé] → Internet → Destination
(N'importe qui peut lire le contenu)
```

**Avec VPN** :
```
Toi → [Colis dans coffre-fort chiffré] → [VPN tunnel] → Destination
(Personne ne peut voir le contenu)
```

### Comment Ça Marche

```
1. Tu te connectes au VPN server
2. VPN server te donne une clé de chiffrement
3. Tout ton trafic est chiffré
4. VPN server déchiffre et envoie à la vraie destination
5. Réponse revient chiffrée
6. Tu déchiffres
```

### Types De VPN

**Remote Access VPN** (pour individus) :
```
Employé à la maison
    ↓
[VPN Client]
    ↓
Internet (chiffré via tunnel)
    ↓
[VPN Server] (à l'entreprise)
    ↓
Réseau interne de l'entreprise
```

**Site-to-Site VPN** (pour réseaux entiers) :
```
Bureau Paris          Bureau Londres
    ↓                      ↓
[VPN Gateway]  ===  [VPN Gateway]
    ↓                      ↓
Réseau Paris    Internet   Réseau Londres
```

### Protocoles VPN

**WireGuard** (MODERNE - recommandé) :
* Très simple (5000 lignes de code)
* Très rapide
* Cryptographie moderne

**OpenVPN** (POPULAIRE) :
* Flexible
* Open source
* Un peu plus lent que WireGuard

**IPsec** (ANCIEN) :
* Très sûr
* Plus complexe
* Moins utilisé maintenant

---

# PARTIE 3 : Monitoring

## Pourquoi Monitorer?

Même avec firewall + VPN, un attaquant peut entrer (insider threat, compromised account, etc.).

**Tu as besoin de VOIR ce qui se passe** pour détecter l'attaque!

## Network Monitoring (SIEM)

### Qu'est-ce Qu'Un SIEM?

**SIEM** = "Security Information and Event Management"

C'est un **big data system** pour la sécurité :

```
Firewall logs         ↘
Web server logs        → SIEM ← Collect, normalize, analyze
Database logs         ↗         ↓
                              Detect threats
```

### Comment SIEM Fonctionne

**Étape 1 : Collect**

SIEM collecte les logs de :
* Firewalls (paquets bloqués)
* Serveurs web (tentatives d'accès)
* Bases de données (queries suspectes)
* Active Directory (loginséchouées)
* Etc.

**Étape 2 : Normalize**

Convertir tous les logs au même format :

```
Raw log 1 (Firewall): "DROP 192.168.1.1 → 10.0.0.1:22"
Raw log 2 (IDS): "ALERT SSH brute force 192.168.1.1"

Normalized:
{
  timestamp: 2024-01-15 14:30:00
  source_ip: 192.168.1.1
  dest_ip: 10.0.0.1
  dest_port: 22
  action: DROP
  threat_type: brute_force
  severity: HIGH
}
```

**Étape 3 : Aggregate**

Grouper les événements similaires :

```
100 logs SSH failed login from 192.168.1.1
→ Aggregate as ONE event: "SSH brute force detected"
```

**Étape 4 : Analyze**

Appliquer des **règles de détection** :

```
Rule: SSH Brute Force
IF:
  source_ip = same
  dest_port = 22
  event_type = failed_login
  count > 10 in 5 minutes
THEN:
  Alert: "SSH brute force detected!"
  Severity: HIGH
```

**Étape 5 : Alert**

Notifier l'équipe de sécurité :

```
Email : "SSH brute force from 192.168.1.1 on server prod-01"
Alert status : Active
Recommended action : Block IP at firewall
```

## Endpoint Monitoring (EDR)

### Qu'est-ce Qu'Un EDR?

**EDR** = "Endpoint Detection and Response"

Agent installé sur chaque ordinateur qui enregistre **TOUT** :

```
Processus créés
Fichiers modifiés
Connexions réseau
Clés registre modifiées
Etc.
```

### EDR vs Antivirus

**Antivirus** :
* Cherche juste des signatures connues
* Si trouvé = supprime le fichier
* C'est tout

**EDR** :
* Enregistre tous les événements
* Détecte les comportements suspects
* Aide à enquêter après l'attaque
* Peut bloquer en temps réel

**Exemple** :

```
Malware crée un processus :
  wscript.exe (script)
  
Antivirus : "Pas ma signature, j'y touche pas"

EDR : "Hmm, wscript créant des connexions réseau,
       writing to registry, accessing system files...
       SUSPICIOUS! Block it!"
```

### Détections EDR Typiques

* **Malware** : virus, trojans, worms
* **Ransomware** : Bloquer = demander rançon
* **APTs** : Advanced Persistent Threats
* **0-days** : Exploits inconnus

---

# PARTIE 4 : Threat Intelligence

## Pourquoi La Threat Intelligence?

C'est de la **défense proactive**.

**Réactive** : quelqu'un m'attaque → je me défends
**Proactive** : je sais qui m'attaque → j'anticipe

## IOCs (Indicators Of Compromise)

Les "empreintes" qu'un attaque laisse :

### Types D'IOCs

**File Hash** :
```
SHA256: X7fG9kL2mN8pQ1rS2tU3vW4xY5zA6bC7
= Malware Ratankba
Action : Bloquer ce fichier partout
```

**IP Address** :
```
IP: 192.168.1.100
= C&C server (Command & Control du malware)
Action : Bloquer trafic vers cette IP
```

**Domain** :
```
Domain: malicious.example.com
= Phishing site
Action : Bloquer accès au domaine
```

**URL** :
```
URL: http://example.com/malware.exe
= Malware download
Action : Bloquer cette URL
```

## TTPs (Tactics, Techniques, Procedures)

Les **méthodes d'attaque** d'un groupe.

**Exemple - Lazarus Group** (Corée du Nord) :

```
Tactic 1 : Initial Access
  Technique : Phishing email
  Procedure : Envoyer email avec Excel malveillant

Tactic 2 : Exploitation
  Technique : Office 0-day
  Procedure : Excel exploit CVE-2024-XXXXX

Tactic 3 : Persistence
  Technique : Registry modification
  Procedure : Ajouter clé run pour persistance

Tactic 4 : Exfiltration
  Technique : DNS tunneling
  Procedure : Envoyer données via DNS queries
```

**Utilité** : Si tu reconnais une tactic/technique, tu sais qui c'est!

## Intelligence Cycle

### 1. Collection (Collecte)

D'où tu recueilles les IOCs et TTPs :

* **Malware sandboxes** : Any.run, Joe Sandbox
* **Public feeds** : VirusTotal, AlienVault OTX
* **Government** : CISA alerts
* **Partenaires** : Autres entreprises partageant data

### 2. Processing (Traitement)

Organiser avec des **tags** :

```
File : malware.exe
Hash : X7fG9kL2
Tags : malware, windows, ransomware, Ryuk
Family : Ryuk Ransomware
First seen : 2023-11-15
Last seen : 2024-01-10
Countries : USA, Europe
```

### 3. Analysis (Analyse)

Chercher les patterns et tactiques :

```
Observation 1 : Phishing email → Excel → malware A
Observation 2 : Phishing email → Word → malware B
Observation 3 : Phishing email → PDF → malware C

Pattern : Toutes les attaques commencent par phishing
TTP : "Phishing is initial access vector"
Threat Actor : Unknown group specializing in spear-phishing
```

### 4. Dissemination (Partage)

Envoyer le renseignement aux équipes :

```
À SIEM : "Bloquer les IPs X, Y, Z"
À EDR : "Alerter sur les fichiers avec ces hashes"
À Firewall : "Bloquer trafic vers ces domaines"
À équipe IR : "Voici le profil du groupe d'attaque"
```

### 5. Feedback (Amélioration)

Boucle d'amélioration :

```
Attaque détectée?
  → Oui : la détection a marché! ✓
  → Non : améliorer les règles de détection
```

---

# STRUCTURE COMPLÈTE DE DÉFENSE

```
┌──────────────────────────────────┐
│       INTERNET (Untrusted)       │
└─────────────┬────────────────────┘
              │
     ┌────────▼────────┐
     │   FIREWALL      │  ← Layer 1 : Contrôle entrée/sortie
     │  (pfSense)      │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │  IDS/IPS System │  ← Layer 2 : Détecte menaces réseau
     │  (Suricata)     │
     └────────┬────────┘
              │
    ┌─────────┴──────────┐
    │                    │
┌───▼────┐         ┌────▼──┐
│  SIEM  │         │  VPN  │  ← Layer 3 : Encryption
│(Splunk)│         │Server │     + Monitoring centralisé
└────┬───┘         └───────┘
     │
     │ ← Collect logs
     │
 ┌───▼──────────────┐
 │  MACHINES        │
 │  + EDR Agent     │  ← Layer 4 : Protection endpoint
 │  + Firewall local│
 └──────────────────┘

Plus : Threat Intelligence feeds updating rules
```

---

## Checklist Défense Complète

✓ Firewall (contrôle trafic)
✓ VPN (chiffrement données)
✓ SIEM (monitoring réseau)
✓ EDR (monitoring machines)
✓ Threat Intel (prévention proactive)
✓ Regular updates (patching)
✓ Backups (recovery)
✓ Training (sensibilisation)

---

## Points Clés Finaux

1. **Defense in Depth** = plusieurs couches
2. **Deny by default** = bloquer tout sauf autorisé
3. **Least privilege** = minimum d'accès
4. **Monitor everything** = détection rapide
5. **Know thy enemy** = threat intel
6. **Prepare for worst** = incident response
7. **Stay updated** = patches + training

**La sécurité n'est jamais "terminée"**, c'est un processus continu! 🛡️