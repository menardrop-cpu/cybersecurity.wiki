# macOS + GNS3 — Impenetrable Network Exercise — Guide Complet Étape Par Étape

**Environnement** : macOS + GNS3 + pfSense + Wireguard (Jedha VPN)  
**Objectif** : Paris + London networks sécurisés avec VPN site-to-site  
**Durée** : ~2-3h

---

## 🔑 COMPRENDRE LE VPN JEDHA

Le VPN Jedha qu'on t'a donné c'est pour **toi** :

```
[Interface]
PrivateKey = gPDq0aUBcjNksMuTFZWYuPI747zlx91bhdFPHn6oDHc=
Address = 10.0.1.120/32

[Peer]
PublicKey = 5DFIEtjG66D7OaPfOPvjlnY2Y85Jx5vMYvnVYn+4hmE=
AllowedIPs = 192.168.128.0/18
Endpoint = labs.jedha.co:51819
PersistentKeepalive = 25
```

**Ça signifie quoi?**
```
- Ton adresse dans le VPN Jedha : 10.0.1.120
- Tu te connectes à : labs.jedha.co:51819
- Tu peux accéder à : 192.168.128.0/18 (tous les labs)
```

**Pour cet exercice** : Tu utilises ce VPN pour accéder aux ressources Jedha si besoin.

**Dans GNS3** : Tu vas créer un **VPN DIFFÉRENT** entre Paris et London (site-to-site).

---

# PHASE 1 : PRÉPARER GNS3 SUR MACOS

## Étape 1.1 : Vérifier GNS3 Est Bien Installé

```
1. Ouvre Applications
2. Cherche "GNS3"
3. Double-click pour lancer
4. Attends le chargement (~30 secondes)
```

## Étape 1.2 : Configuration GNS3 Sur macOS

**Important sur macOS** : GNS3 utilise une VM Linux pour les appliances.

```
Quand GNS3 se lance, tu dois voir :

┌─────────────────────────────────┐
│  GNS3 Interface                 │
├─────────────────────────────────┤
│ Left Panel : All devices        │
│ Center : Canvas blanc           │
│ Right Panel : Topology          │
└─────────────────────────────────┘

Si tu vois ça → GNS3 est bien installé ✅
```

## Étape 1.3 : Vérifier Les Ressources GNS3

```
Sur macOS, il faut assez de RAM pour GNS3:

Vérifier :
1. GNS3 → Preferences (ou GNS3 → Settings)
2. Cherche "Server"
3. Cherche "VM Settings" ou "Memory"
4. Assure-toi d'avoir au moins:
   - RAM: 4GB minimum (8GB recommended)
   - CPU: 2 cores minimum
5. Clique Save
```

---

# PHASE 2 : CRÉER LE PROJET COMPANY XYZ

## Étape 2.1 : Créer Un Nouveau Projet

```
1. Dans GNS3 : File → New Project
2. Nomme-le : "Company_XYZ_Network"
3. Clique : Create
4. Tu dois voir un canvas blanc avec le nom du projet en haut
```

## Étape 2.2 : Organiser Le Canvas

**Important sur macOS** : tu vas créer 2 sections (Paris et London).

```
Je vais te montrer comment organiser:

Top-left corner : PARIS SECTION
┌──────────────────┐
│  PARIS NETWORK   │
│                  │
│ [Switch, appareils]
│ [Firewall]       │
│ [Internet]       │
└──────────────────┘

Top-right corner : LONDON SECTION
┌──────────────────┐
│ LONDON NETWORK   │
│                  │
│ [Switch, appareils]
│ [Firewall]       │
│ [Internet]       │
└──────────────────┘

Bottom : VPN TUNNEL CONNECTING THEM
[Firewall_Paris] ←─── VPN ───→ [Firewall_London]
```

---

# PHASE 3 : CRÉER LE RÉSEAU PARIS (DÉTAILLÉ)

## Étape 3.1 : Ajouter Le Switch Managé

```
DANS GNS3:

Left Panel: Cherche "Switches" ou "Network"
   ↓
Tu dois voir: "Ethernet Switch"
   ↓
Drag-drop dans le canvas (top-left)
   ↓
Un carré noir apparaît
   ↓
Double-click dessus
   ↓
Configure:
   - Name: "Switch_Paris"
   - Port count: 24
   - Clique OK

Result: Une boîte avec 24 ports
```

## Étape 3.2 : Ajouter Les 8 Appareils Paris (VPCS)

**VLAN 10 (Employees) - 3 desktops:**

```
Left Panel: End devices → Cherche "VPCS"
   ↓
Drag-drop VPCS dans le canvas (à côté du Switch_Paris)
   ↓
Double-click
   ↓
Name: "Desktop_Paris_1"
   ↓
Clique OK
   ↓
Répète 2 fois pour Desktop_Paris_2 et Desktop_Paris_3

Organise-les verticalement:
┌─ Desktop_Paris_1
├─ Desktop_Paris_2
├─ Desktop_Paris_3
└─ (va continuer avec d'autres appareils)
```

**VLAN 20 (Admin) - 1 desktop:**

```
Drag-drop VPCS une fois
   ↓
Name: "Desktop_Admin_Paris"
```

**VLAN 30 (Printers) - 2 printers:**

```
Drag-drop VPCS 2 fois
   ↓
Name: "Printer_Paris_1"
   ↓
Name: "Printer_Paris_2"
```

**VLAN 40 (IoT) - 2 IoT devices:**

```
Drag-drop VPCS 2 fois
   ↓
Name: "IoT_Paris_1"
   ↓
Name: "IoT_Paris_2"

Ton canvas Paris doit ressembler à:
┌─────────────────────────┐
│ Desktop_Paris_1         │
├─ Desktop_Paris_2        │
├─ Desktop_Paris_3        │
├─ Desktop_Admin_Paris    │
├─ Printer_Paris_1        │
├─ Printer_Paris_2        │
├─ IoT_Paris_1            │
├─ IoT_Paris_2            │
│                         │
│     Switch_Paris        │
│     (24 ports)          │
└─────────────────────────┘
```

## Étape 3.3 : Brancher Les Appareils Au Switch

**Comment faire sur macOS :**

```
1. Clique sur Desktop_Paris_1
2. Tiens le clique
3. Drag vers le Switch_Paris
4. Drop sur le port 1 du switch
5. Un cable apparaît!

Répète pour TOUS les appareils:

Port 1  ← Desktop_Paris_1
Port 2  ← Desktop_Paris_2
Port 3  ← Desktop_Paris_3
Port 4  ← Desktop_Admin_Paris
Port 5  ← Printer_Paris_1
Port 6  ← Printer_Paris_2
Port 7  ← IoT_Paris_1
Port 8  ← IoT_Paris_2
Port 24 ← Firewall_Paris (on va le faire après)
```

## Étape 3.4 : Ajouter Le Firewall Paris

```
Left Panel: Appliances → Cherche "pfSense"
   ↓
Drag-drop dans le canvas
   ↓
Double-click
   ↓
Name: "Firewall_Paris"
   ↓
Clique OK

Tu dois voir une boîte avec 2 interfaces (em0, em1)
```

## Étape 3.5 : Brancher Le Firewall

```
Switch_Paris port 24 ← drag-drop → Firewall_Paris em1

Result:
Port 24 du switch = TRUNK vers le firewall
(Le firewall verra TOUS les VLANs)

em0 sera vers internet (on va le faire après)
```

## Étape 3.6 : Ajouter Internet (Cloud)

```
Left Panel: Other (ou End devices) → Cherche "Cloud"
   ↓
Drag-drop dans le canvas (à droite du Firewall)
   ↓
Name: "Internet_Paris"
   ↓
Clique OK

Branche:
Firewall_Paris em0 ← → Internet_Paris (eth0)
```

**Canvas Paris Complète:**
```
┌─────────────────────────────────────┐
│ Desktop_Paris_1                     │
├─ Desktop_Paris_2                    │
├─ Desktop_Paris_3                    │
├─ Desktop_Admin_Paris                │
├─ Printer_Paris_1                    │
├─ Printer_Paris_2                    │
├─ IoT_Paris_1                        │
├─ IoT_Paris_2                        │
│                                     │
└─ Switch_Paris ─ Firewall_Paris ─ Internet_Paris
                  (port 24)    (em1)
```

---

# PHASE 4 : CONFIGURER LES VLANs DANS LE SWITCH PARIS

## Étape 4.1 : Accéder À La Configuration Du Switch

```
1. Double-click sur Switch_Paris
2. Une fenêtre apparaît avec une liste de ports
3. Tu dois voir des onglets en haut:
   - Ports
   - VLAN
   - Configuration
4. Clique sur l'onglet "VLAN"
```

## Étape 4.2 : Créer VLAN 10 (Employees)

```
Dans l'onglet VLAN:

1. Cherche ou crée "VLAN 10"
2. Tu dois voir des checkbox pour chaque port
3. Coche:
   ☑ Port 1 (untagged)
   ☑ Port 2 (untagged)
   ☑ Port 3 (untagged)
   ☑ Port 24 (tagged) ← IMPORTANT!

EXPLICATION:
- untagged = l'appareil voit VLAN 10 SEULEMENT
- tagged = le firewall voit TOUS les VLANs
```

## Étape 4.3 : Créer VLAN 20 (Admin)

```
Dans l'onglet VLAN:

Cherche ou crée "VLAN 20"
Coche:
   ☑ Port 4 (untagged)
   ☑ Port 24 (tagged)
```

## Étape 4.4 : Créer VLAN 30 (Printers)

```
Cherche ou crée "VLAN 30"
Coche:
   ☑ Port 5 (untagged)
   ☑ Port 6 (untagged)
   ☑ Port 24 (tagged)
```

## Étape 4.5 : Créer VLAN 40 (IoT)

```
Cherche ou crée "VLAN 40"
Coche:
   ☑ Port 7 (untagged)
   ☑ Port 8 (untagged)
   ☑ Port 24 (tagged)
```

## Étape 4.6 : Sauvegarder Et Fermer

```
Clique "OK" ou "Apply" ou "Save"
La fenêtre doit se fermer
```

---

# PHASE 5 : CONFIGURER LE FIREWALL PARIS

## Étape 5.1 : Lancer Le Firewall

```
1. Dans GNS3, right-click sur Firewall_Paris
2. Clique "Start"
3. Attends 45-60 secondes
4. La boîte devient verte/orange (running)
5. Tu vois une fenêtre noire (console) s'ouvre
```

## Étape 5.2 : Accéder À L'Interface Web

```
Attends que le firewall finisse de booter

Ouvre Safari ou Chrome:
1. Va à: https://192.168.1.1
2. Tu verras un warning "connection not secure"
3. Clique "Advanced" ou "Visit Anyway"
4. Username: admin
5. Password: pfsense
6. Clique Login

Tu dois voir le dashboard de pfSense!
```

## Étape 5.3 : Configurer Les Interfaces VLAN

```
DANS pfSense (dans le navigateur):

1. Va à: Interfaces → Assignments
2. Tu dois voir em0 et em1
3. En bas, clique "+ New VLAN"

Crée VLAN 10:
   Parent: em1
   Tag: 10
   Description: employees
   Clique Add

Répète pour VLAN 20, 30, 40
```

## Étape 5.4 : Configurer Les IPs Pour Chaque VLAN

```
DANS pfSense:

1. Va à: Interfaces → [LAN10]
2. Configure:
   Enable: ☑
   IPv4 Type: Static IPv4
   IPv4 Address: 10.1.10.1
   Subnet: 255.255.255.0
   Clique Save
   Clique Apply Changes

Répète pour:
   - LAN20: 10.1.20.1/24
   - LAN30: 10.1.30.1/24
   - LAN40: 10.1.40.1/24
```

## Étape 5.5 : Configurer DHCP Pour Chaque VLAN

```
DANS pfSense:

1. Va à: Services → DHCP Server
2. Clique l'onglet "LAN10"
3. Configure:
   Enable DHCP: ☑
   Start: 10.1.10.100
   End: 10.1.10.254
   Gateway: 10.1.10.1
   Clique Save

Répète pour LAN20, LAN30, LAN40
```

---

# PHASE 6 : AJOUTER LES FIREWALL RULES PARIS

## Étape 6.1 : Rules Pour VLAN 10 (Employees)

```
DANS pfSense:

1. Va à: Firewall → Rules
2. Clique l'onglet "LAN10"
3. Clique "+ Add" (en bas à droite)

Rule 1 (Employees → Printers):
   - Action: PASS
   - Interface: LAN10
   - Protocol: Any
   - Source: LAN 10 subnet
   - Destination: LAN 30 subnet
   - Description: Allow printing
   Clique Save

Rule 2 (Employees → Internet):
   - Action: PASS
   - Interface: LAN10
   - Protocol: Any
   - Source: LAN 10 subnet
   - Destination: Any
   - Description: Allow internet
   Clique Save
```

## Étape 6.2 : Rules Pour VLAN 20 (Admin)

```
1. Va à: Firewall → Rules
2. Clique l'onglet "LAN20"
3. Clique "+ Add"

Rule 1 (Admin full access):
   - Action: PASS
   - Interface: LAN20
   - Protocol: Any
   - Source: LAN 20 subnet
   - Destination: Any
   - Description: Admin full access
   Clique Save
```

## Étape 6.3 : Rules Pour VLAN 30 (Printers)

```
1. Va à: Firewall → Rules
2. Clique l'onglet "LAN30"
3. Clique "+ Add"

Rule 1 (Block printer outgoing):
   - Action: BLOCK
   - Interface: LAN30
   - Protocol: Any
   - Source: LAN 30 subnet
   - Destination: Any
   - Description: Block printer outgoing
   Clique Save
```

## Étape 6.4 : Rules Pour VLAN 40 (IoT)

```
1. Va à: Firewall → Rules
2. Clique l'onglet "LAN40"
3. Clique "+ Add"

Rule 1 (Block IoT from internal):
   - Action: BLOCK
   - Interface: LAN40
   - Protocol: Any
   - Source: LAN 40 subnet
   - Destination: 10.1.0.0/16
   - Description: Block IoT internal
   Clique Save

Rule 2 (Allow IoT internet):
   - Action: PASS
   - Interface: LAN40
   - Protocol: Any
   - Source: LAN 40 subnet
   - Destination: Any
   - Description: Allow IoT internet
   Clique Save
```

---

# PHASE 7 : TESTER PARIS

## Étape 7.1 : Lancer Les Appareils

```
DANS GNS3:

Right-click sur chaque appareil Paris:
1. Desktop_Paris_1 → Start
2. Desktop_Paris_2 → Start
3. Desktop_Paris_3 → Start
4. Desktop_Admin_Paris → Start
5. Printer_Paris_1 → Start
6. Printer_Paris_2 → Start
7. IoT_Paris_1 → Start
8. IoT_Paris_2 → Start

Attends 30 secondes que tout boot
```

## Étape 7.2 : Test 1 - Employees Peuvent Imprimer

```
1. Double-click sur Desktop_Paris_1
2. Une console s'ouvre
3. Tape: ip addr
   Tu dois voir: 10.1.10.x/24 ✅
4. Tape: ping 10.1.30.10
   Tu dois voir: Reply ✅

Si ça marche: VLAN 10 → VLAN 30 OK!
```

## Étape 7.3 : Test 2 - IoT Bloqué

```
1. Double-click sur IoT_Paris_1
2. Tape: ip addr
   Tu dois voir: 10.1.40.x/24 ✅
3. Tape: ping 10.1.10.10 (employee)
   Tu dois voir: Timeout ❌

Si timeout: IoT est bien isolé!
```

---

# PHASE 8 : CRÉER LONDON (PAREIL QUE PARIS)

**Répète EXACTEMENT les phases 3-7 MAIS:**

```
À droite du canvas (top-right)
Adresses: 10.2.x.x (au lieu de 10.1.x.x)
PAS de VLAN 40 (IoT)
Nomme: Switch_London, Firewall_London, etc.

Timeline:
- Étape 3: Switch + appareils (7 appareils, pas de IoT)
- Étape 4: VLANs (10, 20, 30 seulement)
- Étape 5: Firewall config
- Étape 6: Rules
- Étape 7: Tests
```

---

# PHASE 9 : SETUP VPN WIREGUARD SITE-TO-SITE

## Étape 9.1 : Installer Wireguard Sur pfSense (Paris)

```
DANS pfSense (navigateur):

1. Va à: System → Package Manager → Available Packages
2. Cherche "wireguard"
3. Clique "Install"
4. Clique "Confirm"
5. Attends 2-3 minutes
6. Quand c'est fini: "Package installed successfully"
```

## Étape 9.2 : Créer Le Tunnel Wireguard (Paris)

```
DANS pfSense (Paris):

1. Va à: VPN → WireGuard
2. Clique l'onglet "General"
3. Scroll vers le bas
4. Clique "+ Create Tunnel"

Configure:
   - Enable: ☑
   - Name: "Paris_to_London"
   - Listen Port: 51820
   - Tunnel Address: 10.0.0.1/32
5. Scroll et clique "Generate" (pour générer les clés)

Tu dois voir:
   Private Key: [long string]
   Public Key: [long string]

COPIE LA PUBLIC KEY DE PARIS!
(Tu vas la paster à London)
```

## Étape 9.3 : Créer Le Tunnel Wireguard (London)

**Répète EXACTEMENT le même processus MAIS:**

```
Name: "London_to_Paris"
Tunnel Address: 10.0.0.2/32

Generate les clés
COPIE LA PUBLIC KEY DE LONDON!
```

## Étape 9.4 : Ajouter Les Peers (Paris)

```
DANS pfSense (Paris):

1. Va à: VPN → WireGuard
2. Clique l'onglet "Peers"
3. Clique "+ Create Peer"

Configure:
   - Enable: ☑
   - Name: "London"
   - Public Key: [PASTE la public key de London qu'on a copié]
   - Endpoint: [L'IP publique de London - pour simulation utilise 192.168.1.2 ou Cloud IP]
   - Allowed IPs: 10.2.0.0/16 (tout le réseau London)

4. Clique Save
```

## Étape 9.5 : Ajouter Les Peers (London)

**Répète EXACTEMENT le même processus MAIS:**

```
Name: "Paris"
Public Key: [PASTE la public key de Paris]
Endpoint: [L'IP publique de Paris]
Allowed IPs: 10.1.0.0/16 (tout le réseau Paris)
```

## Étape 9.6 : Configurer Les Interfaces Wireguard

```
DANS pfSense (Paris):

1. Va à: Interfaces → Assignments
2. En bas: "New WireGuard Interface"
3. Cherche et clique "wg0"
4. Clique "Add"
5. Configure:
   - Enable: ☑
   - IPv4 Address: 10.0.0.1
   - Subnet: 255.255.255.255 (/32)
   - Clique Save

DANS pfSense (London):

Répète EXACTEMENT pareil MAIS:
   - IPv4 Address: 10.0.0.2
```

## Étape 9.7 : Ajouter Les Firewall Rules Pour VPN

```
DANS pfSense (Paris):

1. Va à: Firewall → Rules
2. Clique l'onglet "WIREGUARD"
3. Clique "+ Add"

Configure:
   - Action: PASS
   - Interface: WIREGUARD
   - Protocol: Any
   - Source: Any
   - Destination: Any
   - Description: Allow VPN traffic
   Clique Save

DANS pfSense (London):

Répète la même règle
```

---

# PHASE 10 : TESTER LE VPN

## Test 1 : VPN Tunnel Actif

```
GNS3:
1. Double-click sur Desktop_Paris_1
2. Tape: ping 10.0.0.2 (l'autre côté du tunnel)
3. Doit répondre ✅
```

## Test 2 : Employees Paris → Employees London

```
1. Double-click sur Desktop_Paris_1
2. Tape: ping 10.2.10.10 (Employee London)
3. Doit répondre ✅

Ça signifie: La data traverse le tunnel VPN chiffré!
```

## Test 3 : Admin Paris → Admin London

```
1. Double-click sur Desktop_Admin_Paris
2. Tape: ping 10.2.20.10 (Admin London)
3. Doit répondir ✅
```

---

# CHECKLIST AVANT DE SOUMETTRE

☐ Paris a 4 VLANs (10, 20, 30, 40)
☐ London a 3 VLANs (10, 20, 30)
☐ Tous les appareils bootent correctement
☐ Firewall configuré (interfaces, DHCP, rules)
☐ Wireguard tunnel établi entre Paris et London
☐ Test intra-VLAN réussi
☐ Test inter-site réussi via VPN
☐ Rapport 1-3 slides prêt avec:
   - Diagramme de l'architecture
   - Explication des VLANs
   - Pourquoi cette architecture
   - Best practices appliquées

---

# 📝 CRÉER LE RAPPORT (Slides 1-3)

## Slide 1 : Architecture

```
[Inclure un schéma ASCII ou image montrant:]

PARIS OFFICE
├─ VLAN 10 (Employees)
├─ VLAN 20 (Admin)
├─ VLAN 30 (Printers)
├─ VLAN 40 (IoT)
└─ Firewall + VPN

        ↔ VPN WireGuard Tunnel ↔

LONDON OFFICE
├─ VLAN 10 (Employees)
├─ VLAN 20 (Admin)
├─ VLAN 30 (Printers)
└─ Firewall + VPN
```

## Slide 2 : Pourquoi Cette Architecture?

```
"Nous avons segmenté le réseau en VLANs parce que:

1. ISOLATION: Chaque type d'appareil est isolé.
   Si un IoT est hacké, il ne peut pas accéder
   aux données des employés.

2. SÉCURITÉ: Les printers n'ont pas internet.
   Les IoT sont complètement isolés.

3. CONTRÔLE: Le firewall décide qui communique
   avec qui via des règles strictes.

4. CHIFFREMENT: Le VPN Wireguard chiffre le trafic
   entre Paris et London."
```

## Slide 3 : Best Practices

```
"Nous avons appliqué les principes de sécurité suivants:

1. LEAST PRIVILEGE: Chaque VLAN a le minimum d'accès.
2. DENY BY DEFAULT: Tout est bloqué sauf si autorisé.
3. SEGMENTATION: Les VLANs isolent les appareils.
4. ENCRYPTION: Wireguard chiffre les données.
5. FIREWALL RULES: Contrôle strict du trafic inter-VLAN.
6. ADMIN FULL ACCESS: Admin peut tout gérer."
```

---

# 🎯 BRAVO!

Tu as créé un réseau vraiment sécurisé avec:
✅ VLANs pour isolation
✅ Firewall avec règles
✅ VPN Wireguard chiffré
✅ Best practices appliquées
✅ Tests réussis

**Excellent travail sur macOS!** 🛡️

Des questions? Demande-moi! 🚀