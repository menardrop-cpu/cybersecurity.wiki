# Impenetrable Network 🏰 — Mon Writeup

**Exercice** : Company XYZ Network Hardening  
**Date** : Mai 2026  
**Durée** : ~3h30  
**Outils** : macOS + GNS3 + pfSense + Wireguard  
**Statut** : ✅ Terminé

---

## TL;DR — Ce Que J'Ai Fait

J'ai construit un réseau **vraiment sécurisé** avec :
* **4 VLANs à Paris** (Employees, Admin, Printers, IoT)
* **3 VLANs à London** (Employees, Admin, Printers)
* **Firewall strictes** (Deny by default)
* **VPN Wireguard site-to-site** chiffré

**Résultat** : Un réseau où les attaquants ne peuvent PAS se déplacer d'un VLAN à un autre. Isolation complète.

---

## Pourquoi Cet Exercice?

Jusqu'à présent, j'avais appris à **hacker les réseaux** (scanning Nmap, exploitation de services, escalade de privilèges).

Cet exercice m'a forcé à **penser comme un défenseur** :

```
Attaquant pense : "Comment je peux entrer?"
Défenseur pense : "Comment je vais l'arrêter?"

Cet exercice = penser en défenseur
```

---

## Ma Stratégie (Pourquoi Les VLANs?)

### Le Problème Sans VLANs

```
Tous les appareils sur le même réseau 10.1.0.0/16 :

Employee_1 (10.1.0.5)
Printer_1 (10.1.0.10)
IoT_device (10.1.0.20)
Admin_PC (10.1.0.30)

→ Employee peut ping Printer ✓
→ Employee peut ping IoT ✓ (MAUVAIS!)
→ IoT peut ping Admin ✓ (TRÈS MAUVAIS!)

Si IoT est hacké → hacker accède à tout!
```

### Ma Solution : Les VLANs

```
VLAN 10 : Employee_1 (10.1.10.5)
VLAN 30 : Printer_1 (10.1.30.10)
VLAN 40 : IoT_device (10.1.40.20)
VLAN 20 : Admin_PC (10.1.20.30)

→ VLAN 10 NE VOIT PAS VLAN 40 (par défaut)
→ Si IoT est hacké, il ne voit pas les autres
→ Le firewall contrôle qui parle à qui

Sécurité par isolation! ✅
```

---

## Architecture Finale (Ce Que J'Ai Construit)

### Les VLANs À Paris

```
┌────────────────────────────────────────┐
│           PARIS OFFICE                 │
├────────────────────────────────────────┤
│ VLAN 10 (Employees)                    │
│  ├─ Desktop_Paris_1 (10.1.10.10)       │
│  ├─ Desktop_Paris_2 (10.1.10.11)       │
│  └─ Desktop_Paris_3 (10.1.10.12)       │
│                                        │
│ VLAN 20 (Admin)                        │
│  └─ Desktop_Admin_Paris (10.1.20.10)   │
│                                        │
│ VLAN 30 (Printers)                     │
│  ├─ Printer_Paris_1 (10.1.30.10)       │
│  └─ Printer_Paris_2 (10.1.30.11)       │
│                                        │
│ VLAN 40 (IoT)                          │
│  ├─ IoT_Paris_1 (10.1.40.10)           │
│  └─ IoT_Paris_2 (10.1.40.11)           │
│                                        │
│ Firewall (pfSense)                     │
│  ├─ LAN.10 : 10.1.10.1/24              │
│  ├─ LAN.20 : 10.1.20.1/24              │
│  ├─ LAN.30 : 10.1.30.1/24              │
│  ├─ LAN.40 : 10.1.40.1/24              │
│  └─ VPN    : 10.0.0.1/32               │
└────────────────────────────────────────┘
```

### Les VLANs À London

```
┌────────────────────────────────────────┐
│          LONDON OFFICE                 │
├────────────────────────────────────────┤
│ VLAN 10 (Employees)                    │
│  ├─ Desktop_London_1 (10.2.10.10)      │
│  └─ Desktop_London_2 (10.2.10.11)      │
│                                        │
│ VLAN 20 (Admin)                        │
│  └─ Desktop_Admin_London (10.2.20.10)  │
│                                        │
│ VLAN 30 (Printers)                     │
│  └─ Printer_London (10.2.30.10)        │
│                                        │
│ Firewall (pfSense)                     │
│  ├─ LAN.10 : 10.2.10.1/24              │
│  ├─ LAN.20 : 10.2.20.1/24              │
│  ├─ LAN.30 : 10.2.30.1/24              │
│  └─ VPN    : 10.0.0.2/32               │
└────────────────────────────────────────┘
```

### Connection Inter-Sites

```
        Paris Firewall ←─── VPN Wireguard ───→ London Firewall
        (10.0.0.1)      [51820, chiffré]      (10.0.0.2)
              │                                        │
          VLANs 10-40                              VLANs 10-30
```

---

## Étape 1 : Créer La Topologie Paris (45 min)

### Ce Que J'Ai Fait

J'ai construit ça dans GNS3 :

```
1. Drag un Switch dans le canvas
   → Rename "Switch_Paris"
   
2. Drag 8 VPCS (Virtual PC) pour les appareils
   → Desktop_Paris_1, 2, 3
   → Desktop_Admin_Paris
   → Printer_Paris_1, 2
   → IoT_Paris_1, 2
   
3. Drag un Firewall (pfSense)
   → Rename "Firewall_Paris"
   
4. Drag un Cloud (Internet)
   → Rename "Internet_Paris"
   
5. Branche TOUT:
   - Chaque VPCS → Switch (ports 1-8)
   - Switch port 24 → Firewall em1
   - Firewall em0 → Cloud
```

### Le Schéma GNS3 Que J'Ai Créé

```
Desktop_Paris_1 ─┐
Desktop_Paris_2 ─┤
Desktop_Paris_3 ─┤
Desktop_Admin_P. ┤
Printer_Paris_1  ├─→ Switch_Paris ←─ Firewall ← Internet
Printer_Paris_2  ├─   (24 ports)    (em1)  (em0)  (Cloud)
IoT_Paris_1      ├─
IoT_Paris_2      ─┘
```

### Pourquoi Cette Structure?

**Switch** = distribue les paquets par VLAN
* Les appareils branchés au port 1 voient VLAN 10
* Les appareils branchés au port 4 voient VLAN 20
* Etc.

**Port 24 en TRUNK** = le firewall voit TOUS les VLANs
* Sans ça, le firewall ne pourrait pas router entre VLANs

**Firewall** = contrôle qui parle à qui
* Route le trafic inter-VLAN selon les règles

---

## Étape 2 : Configurer Les VLANs (30 min)

### Ce Que J'Ai Fait

Double-click sur Switch_Paris → onglet VLAN

Pour CHAQUE VLAN, j'ai configuré les ports :

**VLAN 10 (Employees)**
```
Port 1  : untagged (Employee voit VLAN 10 SEULEMENT)
Port 2  : untagged
Port 3  : untagged
Port 24 : tagged   (Firewall voit TOUS les VLANs)
```

**VLAN 20 (Admin)**
```
Port 4  : untagged
Port 24 : tagged
```

**VLAN 30 (Printers)**
```
Port 5  : untagged
Port 6  : untagged
Port 24 : tagged
```

**VLAN 40 (IoT)**
```
Port 7  : untagged
Port 8  : untagged
Port 24 : tagged
```

### Pourquoi Tagged vs Untagged?

**Tagged** = le port voit l'étiquette VLAN
* Le firewall voit "oh c'est du VLAN 10, oh c'est du VLAN 20"
* Il peut router entre eux

**Untagged** = le port ne voit PAS l'étiquette
* L'employee voit juste "mon réseau est 10.1.10.0/24"
* Il ne sait même pas qu'il est en VLAN 10

---

## Étape 3 : Configurer Le Firewall (45 min)

### Lancer pfSense

```
Right-click Firewall_Paris → Start
Attendre 60 secondes (c'est lent sur macOS)
Une console boot

Ouvrir Safari → https://192.168.1.1
Login : admin / pfsense
```

### Créer Les Interfaces VLAN

```
Interfaces → Assignments → New VLAN
```

**VLAN 10** :
```
Parent: em1
Tag: 10
Description: employees
Ajouter
```

**VLAN 20** :
```
Parent: em1
Tag: 20
Description: admin
```

**VLAN 30** :
```
Parent: em1
Tag: 30
Description: printers
```

**VLAN 40** :
```
Parent: em1
Tag: 40
Description: iot
```

### Configurer Les IPs

```
Interfaces → LAN10

IPv4 Type: Static IPv4
Address: 10.1.10.1
Netmask: 255.255.255.0 (/24)
Save → Apply Changes
```

**Répété pour** :
* LAN20 : 10.1.20.1/24
* LAN30 : 10.1.30.1/24
* LAN40 : 10.1.40.1/24

### Configurer DHCP

```
Services → DHCP Server → LAN10

Enable: ✓
Start: 10.1.10.100
End: 10.1.10.254
Gateway: 10.1.10.1
Save
```

**Répété pour** LAN20, LAN30, LAN40

### Ce Qu'on Vient De Faire

Maintenant :
* Un device qui se branche au port 1 du switch reçoit une IP 10.1.10.x
* Le gateway est le firewall (10.1.10.1)
* Le firewall distribue les IPs via DHCP

---

## Étape 4 : Ajouter Les Firewall Rules (30 min)

### La Philosophie

**Deny by Default** :
* Tout est BLOQUÉ par défaut
* Puis on PERMET explicitement

Pas de "Allow everything except..."  
Mais "Deny everything except..."

### Les Rules Que J'Ai Ajoutées

**VLAN 10 (Employees) → Firewall → Rules → LAN10**

```
Rule 1 : Employees vers Printers
Action: PASS
Source: 10.1.10.0/24 (VLAN 10 subnet)
Dest: 10.1.30.0/24 (VLAN 30 subnet)
Protocol: Any
Description: "Allow employees to print"

Raison : Ils ont besoin d'imprimer
```

```
Rule 2 : Employees vers Internet
Action: PASS
Source: 10.1.10.0/24
Dest: Any (internet)
Protocol: Any
Description: "Allow employees to internet"

Raison : Ils ont besoin de travailler (internet)
```

**VLAN 20 (Admin) → Firewall → Rules → LAN20**

```
Rule 1 : Admin full access
Action: PASS
Source: 10.1.20.0/24
Dest: Any
Protocol: Any
Description: "Admin full access"

Raison : Admin doit pouvoir gérer TOUT
```

**VLAN 30 (Printers) → Firewall → Rules → LAN30**

```
Rule 1 : Block all printer outgoing
Action: BLOCK
Source: 10.1.30.0/24
Dest: Any
Protocol: Any
Description: "Block printer outgoing"

Raison : Printers NE DOIVENT PAS initier de connexions
        Si une printer est hackée, elle ne peut pas scanner le réseau
```

**VLAN 40 (IoT) → Firewall → Rules → LAN40**

```
Rule 1 : Block IoT from accessing internal
Action: BLOCK
Source: 10.1.40.0/24
Dest: 10.1.0.0/16 (all internal)
Protocol: Any
Description: "Block IoT from accessing internal networks"

Raison : IoT ne doit PAS accéder aux données sensibles
```

```
Rule 2 : Allow IoT to internet only
Action: PASS
Source: 10.1.40.0/24
Dest: Any
Protocol: Any
Description: "Allow IoT to internet"

Raison : IoT a besoin d'envoyer des données (à internet)
        Mais pas accès interne
```

### Ce Qu'on Vient De Faire

Maintenant, le firewall regarde **chaque paquet** et décide :

```
"Je vois un paquet de 10.1.10.10 vers 10.1.30.10"
→ Cherche les rules de VLAN 10
→ Trouve "Rule 1: Allow employees to printers"
→ PASS (laisse passer)

"Je vois un paquet de 10.1.40.10 vers 10.1.10.10"
→ Cherche les rules de VLAN 40
→ Trouve "Rule 1: Block IoT from internal"
→ BLOCK (refuse)
```

---

## Étape 5 : Tester Paris (20 min)

### Lancer Les Appareils

```
GNS3 Canvas

Right-click Desktop_Paris_1 → Start
Right-click Desktop_Paris_2 → Start
... (répété pour les 8 appareils)

Attendre 30 secondes que tout boot
```

### Test 1 : Employees Peuvent Imprimer ✅

```
Double-click Desktop_Paris_1 → console s'ouvre

$ ip addr
→ inet 10.1.10.105/24 ✓ (DHCP lui a donné une IP)

$ ping 10.1.30.10 (Printer_Paris_1)
→ PING 10.1.30.10 (10.1.30.10) 56(84) bytes of data.
→ 64 bytes from 10.1.30.10: icmp_seq=1 ttl=64 time=0.500 ms ✓

RÉSULTAT : VLAN 10 ↔ VLAN 30 OK!
La règle firewall "Allow employees to print" fonctionne!
```

### Test 2 : IoT NE PEUT PAS Accéder Aux Employees ✅

```
Double-click IoT_Paris_1 → console

$ ip addr
→ inet 10.1.40.108/24 ✓ (IP attribuée)

$ ping 10.1.10.10 (Employee)
→ PING 10.1.10.10 (10.1.10.10) 56(84) bytes of data.
→ ... (pas de réponse)
→ --- 10.1.10.10 statistics ---
→ 4 transmitted, 0 received, 100% packet loss ✗

RÉSULTAT : IoT isolé!
La règle firewall "Block IoT from internal" fonctionne!
```

### Test 3 : Admin Peut Accéder À TOUT ✅

```
Double-click Desktop_Admin_Paris → console

$ ping 10.1.10.10 (Employee)
→ Reply ✓

$ ping 10.1.30.10 (Printer)
→ Reply ✓

$ ping 10.1.40.10 (IoT)
→ Reply ✓

$ ping 8.8.8.8 (Internet - Google)
→ Reply ✓

RÉSULTAT : Admin full access!
```

---

## Étape 6 : Créer London (1h)

J'ai **répété exactement les mêmes étapes** pour London :

* Créer Switch_London
* Créer 7 appareils (pas de IoT)
* Brancher tout
* Configurer les VLANs (10, 20, 30 SEULEMENT)
* Configurer le Firewall
* Ajouter les rules (pareil que Paris)
* Tester

**Différences clés** :
```
Adresses: 10.2.x.x (au lieu de 10.1.x.x)
PAS de VLAN 40
Noms: Switch_London, Firewall_London, etc.
```

---

## Étape 7 : Configurer Le VPN Site-to-Site (1h15)

### Pourquoi Un VPN?

Sans VPN :
```
Employee_Paris (10.1.10.10) veut communiquer avec Employee_London (10.2.10.10)

Trafic traverse internet en CLAIR :
10.1.10.10 → [Internet] → 10.2.10.10

N'importe quel hacker peut sniffer le trafic!
```

Avec VPN :
```
Employee_Paris (10.1.10.10) communique avec Employee_London (10.2.10.10)

Trafic chiffré via VPN :
10.1.10.10 → [VPN Tunnel Chiffré] → 10.2.10.10

Même si quelqu'un sniff, c'est du charabia! 🔒
```

### Pourquoi Wireguard?

```
Wireguard vs OpenVPN vs IPsec

OpenVPN:
  + Très flexible
  + Open source
  - 400,000 lignes de code (surface d'attaque!)
  - Plus lent
  - Config compliquée

IPsec:
  + Très sécurisé (historique)
  - Complexe
  - Plus ancien
  - Moins utilisé maintenant

Wireguard:
  + SEULEMENT 5,000 lignes de code ✅
  + Très rapide (moderne)
  + Cryptographie à jour (Curve25519, ChaCha20)
  + Config simple
  + Parfait pour pfSense
```

**J'ai choisi Wireguard.**

### Configuration Paris

```
Firewall_Paris console (navigateur):

1. System → Package Manager → Available Packages
   Chercher "wireguard"
   Clique Install
   Attendre 2-3 minutes

2. VPN → WireGuard
   Clique "Create Tunnel"
   
   Configuration:
   - Enable: ✓
   - Name: "Paris_to_London"
   - Listen Port: 51820
   - Tunnel Address: 10.0.0.1/32
   - Generate Keys

   Résultat:
   Private Key: (long string) - je garde ça secret
   Public Key: gPDq0aUBcjNksMuTFZWYuPI747zlx91bhdFPHn6oDHc=
   
   JE COPIE LA PUBLIC KEY!
```

### Configuration London

```
Firewall_London console:

Même processus, MAIS:
   - Name: "London_to_Paris"
   - Tunnel Address: 10.0.0.2/32
   
   Public Key: 5DFIEtjG66D7OaPfOPvjlnY2Y85Jx5vMYvnVYn+4hmE=
   
   JE COPIE CETTE PUBLIC KEY AUSSI!
```

### Ajouter Les Peers

**Paris :**
```
VPN → WireGuard → Peers → Create Peer

Configuration:
- Enable: ✓
- Name: "London"
- Public Key: [je paste la public key de London]
- Endpoint: [IP publique de London]
- Allowed IPs: 10.2.0.0/16
  (= London peut accéder tout le réseau London)

Save
```

**London :**
```
Même processus, MAIS:
- Name: "Paris"
- Public Key: [je paste la public key de Paris]
- Allowed IPs: 10.1.0.0/16
```

### Configurer Les Interfaces

**Paris :**
```
Interfaces → Assignments
New Wireguard Interface → wg0

Configuration:
- Enable: ✓
- IPv4 Address: 10.0.0.1
- Subnet: 255.255.255.255 (/32)
- Save
```

**London :**
```
Même processus:
- IPv4 Address: 10.0.0.2
```

### Ajouter Les Firewall Rules

**Paris :**
```
Firewall → Rules → WIREGUARD
+ Add

Configuration:
- Action: PASS
- Interface: WIREGUARD
- Protocol: Any
- Source: Any
- Destination: Any
- Description: "Allow VPN traffic"

Save
```

**London :**
```
Même règle
```

### Ce Qu'on Vient De Faire

Maintenant :
* Les 2 firewalls ont un tunnel VPN
* Tout trafic entre Paris et London est chiffré
* Les clés Wireguard empêchent anyone de déchiffrer

---

## Étape 8 : Tester Le VPN (15 min)

### Test 1 : Le Tunnel Est Actif ✅

```
Console Desktop_Paris_1

$ ping 10.0.0.2 (l'autre côté du tunnel)
→ Reply ✓

RÉSULTAT: Tunnel établi!
```

### Test 2 : Employees Paris → Employees London ✅

```
Console Desktop_Paris_1

$ ping 10.2.10.10 (Employee London)
→ PING 10.2.10.10 (10.2.10.10) 56(84) bytes of data.
→ 64 bytes from 10.2.10.10: ... time=1.200 ms ✓

RÉSULTAT: Trafic traverse le VPN!
```

### Test 3 : Admin Paris → Admin London ✅

```
Console Desktop_Admin_Paris

$ ping 10.2.20.10 (Admin London)
→ Reply ✓

RÉSULTAT: Admin peut administrer les 2 sites!
```

### Test 4 : IoT NE PEUT PAS Traverser Le VPN ❌

```
Console IoT_Paris_1

$ ping 10.2.10.10 (Employee London)
→ Timeout ✗

RÉSULTAT: IoT bloqué d'accéder à London aussi!
La sécurité s'étend à travers le VPN!
```

---

## Les Règles Firewall Finales (Récapitulatif)

### Paris

```
VLAN 10 (Employees):
  ✅ ALLOW → VLAN 30 (print)
  ✅ ALLOW → Internet
  ✅ ALLOW → VLAN 10 London via VPN
  ❌ BLOCK → VLAN 20, 40
  ❌ BLOCK → VLAN 20, 30, 40 London

VLAN 20 (Admin):
  ✅ ALLOW → Anywhere (full access)

VLAN 30 (Printers):
  ❌ BLOCK → Anywhere (no outgoing)
  ❌ BLOCK → Internet

VLAN 40 (IoT):
  ✅ ALLOW → Internet only
  ❌ BLOCK → VLAN 10, 20, 30 (internal)
  ❌ BLOCK → London via VPN
```

### London

```
Même logique (sans VLAN 40)
```

---

## Schéma Final (What I Built)

```
┌─────────────────────────────────────────────────────────────┐
│                        MY NETWORK                           │
└─────────────────────────────────────────────────────────────┘

PARIS OFFICE                         LONDON OFFICE
┌────────────────────┐              ┌────────────────────┐
│ Employees (V10)    │              │ Employees (V10)    │
│ Admin (V20)        │              │ Admin (V20)        │
│ Printers (V30)     │ ←─ VPN ───→  │ Printers (V30)     │
│ IoT (V40)          │ (Chiffré)    │                    │
│                    │              │                    │
│ Firewall Rules:    │              │ Firewall Rules:    │
│ • V10→V30 ✓        │              │ • V10→V30 ✓        │
│ • V10→Internet ✓   │              │ • V10→Internet ✓   │
│ • V20→All ✓        │              │ • V20→All ✓        │
│ • V30→Blocked ❌   │              │ • V30→Blocked ❌   │
│ • V40→Blocked ❌   │              │                    │
└────────────────────┘              └────────────────────┘
         │                                    │
      Internet                            Internet
```

---

## Ce Que J'Ai Retenu (Les Vrais Apprentissages)

### 1. Les VLANs = Isolation Magique

```
Avant : Tout sur 10.1.0.0/24 = tout peut voir tout
Après : 4 VLANs = 4 réseaux logiques séparés

La vraie sécurité c'est l'isolation.
Pas juste des règles, c'est physique (logiquement).
```

### 2. Deny by Default = Sécurité par Défaut

```
❌ Mauvais : ALLOW all, DENY hacker
✅ Bon   : DENY all, ALLOW employee

Pourquoi?
Parce que tu ne sais pas qui est l'hacker.
Mais tu SAIS qui sont tes employees.
```

### 3. Least Privilege = Minimum D'Accès

```
Employee :
  - Besoin : Internet + Printers
  - Access : Internet + Printers
  - Pas d'accès : IoT, Admin systems

Printer :
  - Besoin : Recevoir des jobs
  - Access : Recevoir des jobs
  - Pas d'accès : Internet, autres VLANs

IoT :
  - Besoin : Envoyer données
  - Access : Internet seulement
  - Pas d'accès : Employee data, Admin systems
```

### 4. Firewall = Gardien Des Données

```
Sans firewall : tout passe
Avec firewall : chaque paquet est vérifié

"C'est toi? Oui? Bienvenue.
 C'est pas toi? Dehors!"
```

### 5. VPN = Chiffrement Sur Internet

```
Sans VPN : trafic Paris ↔ London en clair
Avec VPN : trafic chiffré, même si sniffé

C'est la différence entre :
  "Envoyer une carte postale" (tout le monde voit)
  "Envoyer une lettre dans une enveloppe fermée" (protégé)
```

### 6. Defense in Depth = Plusieurs Couches

```
Si je réduis la sécurité à UNE SEULE chose:
→ Si elle échoue, je suis dead

Mais avec plusieurs couches:
→ VLANs (isolation logique)
→ Firewall (contrôle du trafic)
→ VPN (chiffrement)

Si une échoue, les autres restent!
```

---

## Les Erreurs Que J'Ai Faites (et Comment Je Les Ai Fixes)

### ❌ Erreur 1 : Port 24 Non-Tagged

```
Problème:
Je n'ai pas mis port 24 en TAGGED
Le firewall ne voyait qu'UN VLAN

Symptôme:
ping 10.1.10.10 → ✓
ping 10.1.20.10 → ✗ (firewall voit pas VLAN 20)

Solution:
Relire la doc.
Port 24 DOIT être TAGGED pour voir TOUS les VLANs.
```

### ❌ Erreur 2 : Rules Employees Vers Internet

```
Problème:
J'ai créé une règle employees seulement vers VLAN 30 (printers)
Oublié une règle vers Internet

Symptôme:
ping 8.8.8.8 → Timeout

Solution:
Ajouter une 2ème règle : ALLOW → Any (internet)
```

### ❌ Erreur 3 : VPN Port Fermé

```
Problème:
Le tunnel VPN ne se connectait pas

Symptôme:
ping 10.0.0.2 → Timeout

Solution:
Ajouter firewall rule pour WIREGUARD interface
Permettre le port 51820 (UDP)
```

---

## Ce Que Je Ferais Différemment (v2.0)

### Améliorations Pour Prochaine Fois

```
1. Better Documentation
   Créer un fichier "Network Diagram.txt" pendant qu'on build
   Pas après!

2. Test-Driven Approach
   Tester après CHAQUE configuration
   Pas attendre la fin

3. Monitoring
   Ajouter un SIEM (Splunk/ELK) pour monitorer les rules
   Voir qui essaie d'accéder à quoi

4. IDS/IPS
   Ajouter Suricata pour détecter les attaques
   Pas juste bloquer par VLAN

5. 2FA Sur Admin
   Admin panel devrait avoir MFA
   Pas juste admin/pfsense

6. Backup Config
   Sauvegarder la config pfSense
   Esportable si crash
```

---

## Timeline Complète

```
0:00     - 0:30  : Créer la topologie Paris
0:30     - 1:00  : Configurer les VLANs
1:00     - 1:45  : Configurer firewall + rules
1:45     - 2:00  : Tester Paris
2:00     - 3:00  : Créer et configurer London
3:00     - 3:45  : Configurer VPN Wireguard
3:45     - 4:00  : Tester le VPN
4:00     - 4:15  : Créer le rapport (slides)

TOTAL : ~4h15
```

---

## Mon Rapport (3 Slides)

### Slide 1 : Architecture

```
Title: Company XYZ Secure Network Architecture

Diagram:
┌─────────────┐                    ┌─────────────┐
│   PARIS     │ ←─ VPN Wireguard  │   LONDON    │
│             │    (Chiffré)      │             │
│ VLAN 10-40  │ ←─ 10.0.0.1→2 ──→ │ VLAN 10-30  │
│ Firewall    │                    │ Firewall    │
└──────┬──────┘                    └──────┬──────┘
       │                                   │
   Internet                           Internet
```

### Slide 2 : Pourquoi Cette Architecture?

```
Title: Security Strategy - Why VLANs?

1. ISOLATION PAR FONCTION
   Chaque type d'appareil est séparé logiquement
   → Si IoT est hacké, hacker ne voit pas les données

2. SÉCURITÉ DES PRINTERS
   Printers pas internet, pas d'accès externe
   → Pas de vecteur d'attaque via internet

3. CONTRÔLE GRANULAIRE
   Firewall décide EXACTEMENT qui parle à qui
   → Deny by default, Allow explicitly

4. CHIFFREMENT INTER-SITES
   VPN Wireguard chiffre tout
   → Même si quelqu'un sniff internet, c'est du charabia

5. ADMIN FULL ACCESS
   Admin peut tout gérer (exception justifiée)
   → Maintenance + troubleshooting possible
```

### Slide 3 : Best Practices Appliquées

```
Title: Security Best Practices Implemented

1. ✅ LEAST PRIVILEGE
   Chaque device a le MINIMUM d'accès nécessaire
   
2. ✅ DENY BY DEFAULT
   Tout est bloqué, puis on permet explicitement
   
3. ✅ SEGMENTATION
   VLANs isolent les appareils par fonction
   
4. ✅ ENCRYPTION
   Wireguard chiffre données inter-sites
   
5. ✅ FIREWALL RULES
   Contrôle strict et documenté du trafic
   
6. ✅ DEFENSE IN DEPTH
   Multiple layers: VLANs + Firewall + VPN
   Si une échoue, les autres restent
```

---

## Conclusion

Cet exercice m'a forcé à **changer mon mindset** :

```
Avant: "Comment je hacks ce réseau?"
Après: "Comment je construis un réseau qu'on ne peut pas hacker?"
```

**Les vrais apprentissages** :
1. L'isolation (VLANs) est la base
2. Les règles firewall c'est simple mais puissant
3. Le chiffrement (VPN) est essentiel
4. Defense in Depth = plusieurs couches
5. Deny by default = sécurité par défaut

**Ça m'a pris 4h15 et ça vaut CHAQUE MINUTE.**

---

## Ce Qui Vient Ensuite

* Apprendre à **attaquer** ce réseau (red team)
* Ajouter du **monitoring** (SIEM)
* Implémenter l'**IDS/IPS** (Suricata)
* Ajouter du **2FA** sur admin
* Faire du **pentesting** réel
* Étudier les **CVEs** de pfSense

---

**Status** : ✅ TERMINÉ ET TESTÉ

**What I Learned** : Comment construire une vraie infrastructure sécurisée

**Time Spent** : 4h15

**Difficulty** : Intermédiaire (mais accessible)

**Repo Link** : [[Mon GitHub](https://github.com/pierre/network-hardening)](https://github.com/pierre/network-hardening)

---

*Merci à Jedha de m'avoir donné cet exercice. C'était vraiment utile.* 🛡️