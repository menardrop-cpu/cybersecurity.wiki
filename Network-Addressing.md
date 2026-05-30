# Attribution réseau


## Table des matières

1. [GNS3 : Environnement de lab](#gns3)
2. [CIDR et calcul de subnets](#cidr)
3. [VLSM : Allocation dynamique](#vlsm)
4. [Supernetting et route summarization](#supernetting)
5. [VLANs et segmentation logique](#vlans)
6. [Trunking et propagation VLAN](#trunking)
7. [ARP et switching](#arp)
8. [Analyse technique : implications offensives et défensives](#analyse)

---

## 1. GNS3 : Environnement de lab {#gns3}

GNS3 est le simulateur réseau qu'on utilise dans le bootcamp pour pratiquer les configs Cisco dans un environnement distant.

### Architecture de connexion

```
Machine locale → WireGuard VPN → Serveur GNS3 distant → VMs réseau émulées
```

Le client GNS3 tourne en local, les VMs tournent sur le serveur distant. La connexion passe par VPN WireGuard.

### Installation Linux

```bash
pipx install "gns3-gui==2.2.54"
pipx inject gns3-gui PyQt5
pipx ensurepath && source ~/.bashrc
gns3
```

Si erreur PyQt5 :
```bash
sudo apt install libxcb-xinerama0 libxcb-cursor0 libxkbcommon-x11-0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1
```

### Connexion WireGuard (Linux)

```bash
sudo cp <config.conf> /etc/wireguard/
sudo wg-quick up <config>
```

### Accéder aux VMs émulées via SSH tunnel

Les VMs émulées ne sont pas directement accessibles depuis la machine locale. Il faut un tunnel SSH à travers la VM GNS3.

```bash
# Tunnel SSH vers une VM émulée (port 2222 local → port 22 de la VM)
ssh -L 2222:<ip_vm_emulée>:22 gns3@<ip_gns3>

# Dans un autre terminal
ssh -p 2222 user@localhost
```

Pour RDP (Windows VM) :
```bash
ssh -L 3389:<ip_vm_emulée>:3389 user@<ip_gns3>
# Puis ouvrir le client RDP sur localhost:3389
```

### Règle importante

Toujours utiliser un **nœud NAT** dans la topologie GNS3, jamais un nœud Cloud. Le nœud Cloud crée des conflits d'adresses avec les autres étudiants sur le même serveur. NAT isole le réseau émulé dans son propre subnet.

---

## 2. CIDR et calcul de subnets {#cidr}

### Rappel : Classful vs CIDR

Le système historique Classe A/B/C était rigide et gaspilleur. Une Classe B = 65k adresses. Si tu en avais besoin de 1000, tu bloquais 64k pour rien.

CIDR (Classless Inter-Domain Routing, RFC 4632) résout ça : tu alloues exactement ce dont tu as besoin via un préfixe `/n`.

### Notation CIDR

```
192.168.1.0/24
           ^^
           24 bits = partie réseau
           8 bits restants = partie hôtes
```

| Préfixe | Bits réseau | Bits hôtes | Adresses totales | Hôtes utilisables |
|---------|------------|-----------|-----------------|-------------------|
| /8 | 8 | 24 | 16 777 216 | 16 777 214 |
| /16 | 16 | 16 | 65 536 | 65 534 |
| /24 | 24 | 8 | 256 | 254 |
| /26 | 26 | 6 | 64 | 62 |
| /30 | 30 | 2 | 4 | 2 |

### Formules de calcul

**Hôtes utilisables dans un subnet :**
```
Hôtes = 2^(32 - préfixe) - 2
```
Les -2 = adresse réseau (première) + adresse broadcast (dernière).

Exemple pour /26 :
```
32 - 26 = 6 bits hôtes
2^6 = 64 adresses totales
64 - 2 = 62 hôtes utilisables
```

**Nombre de subnets créés en empruntant des bits :**
```
Subnets = 2^(bits empruntés)
```

Exemple : diviser un /24 en 4 subnets → emprunter 2 bits → /26
```
2^2 = 4 subnets
Chaque /26 = 62 hôtes utilisables
```

---

## 3. VLSM : Allocation dynamique {#vlsm}

VLSM (Variable Length Subnet Masking) permet d'attribuer des masques différents selon les besoins de chaque subnet. Au lieu d'un masque uniforme pour tout le réseau, chaque segment a la taille exacte qu'il lui faut.

### Méthode

1. Trier les besoins par taille décroissante.
2. Allouer du plus grand au plus petit.
3. Chaque subnet commence là où le précédent finit.

### Exemple concret

Réseau disponible : `192.168.1.0/24`

| Subnet | Hôtes requis | Préfixe choisi | Hôtes dispo | Plage |
|--------|-------------|----------------|-------------|-------|
| A | 50 | /26 | 62 | 192.168.1.0 → 192.168.1.63 |
| B | 30 | /27 | 30 | 192.168.1.64 → 192.168.1.95 |
| C | 10 | /28 | 14 | 192.168.1.96 → 192.168.1.111 |
| D | 5 | /29 | 6 | 192.168.1.112 → 192.168.1.119 |

**Justification des préfixes :**
* 50 hôtes → besoin de 6 bits hôtes (2^6 - 2 = 62) → /26
* 30 hôtes → besoin de 5 bits hôtes (2^5 - 2 = 30) → /27
* 10 hôtes → besoin de 4 bits hôtes (2^4 - 2 = 14) → /28
* 5 hôtes → besoin de 3 bits hôtes (2^3 - 2 = 6) → /29

**Règle :** Toujours choisir le préfixe le plus petit (moins de bits hôtes) qui couvre juste le besoin. Ne jamais gaspiller.

**Point-to-point links :** Pour les liaisons entre routeurs (2 interfaces), utiliser /30 = 2 hôtes utilisables. Pas besoin de /24 pour ça.

---

## 4. Supernetting et route summarization {#supernetting}

Le problème inverse du subnetting : regrouper plusieurs petits réseaux en une seule route pour alléger les tables de routage.

### Principe

Au lieu de 4 routes séparées :
```
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
```

On annonce une seule route :
```
192.168.0.0/22
```

### Méthode : trouver le bon préfixe

**Étape 1 :** Écrire le 3ème octet de chaque réseau en binaire (les deux premiers sont identiques)

```
192.168.0.0 → 00000000
192.168.1.0 → 00000001
192.168.2.0 → 00000010
192.168.3.0 → 00000011
```

**Étape 2 :** Identifier les bits communs

```
00000000
00000001
00000010
00000011
```

Les 6 premiers bits sont identiques → 6 bits communs dans le 3ème octet.

**Étape 3 :** Calculer le préfixe total

```
8 (1er octet) + 8 (2ème octet) + 6 (bits communs 3ème octet) = /22
```

**Étape 4 :** Vérifier la plage

Un /22 couvre 2^(8-6) = 4 réseaux /24, soit 192.168.0.0 → 192.168.3.255. Correct.

**Condition obligatoire :** Les réseaux agrégés doivent être *contigus* et alignés sur une puissance de 2. Tu ne peux pas agréger 192.168.0.0/24 et 192.168.5.0/24.

---

## 5. VLANs et segmentation logique {#vlans}

### Problème résolu par les VLANs

Sans VLAN, tout appareil sur un switch parle à tous les autres. Broadcast = tout le monde entend. Aucune isolation logique sans infrastructure physique séparée.

Les VLANs créent des domaines de broadcast séparés sur la même infrastructure physique.

### Principe

Un VLAN = un identifiant numérique (1 à 4094) + un groupe d'appareils logiquement isolés.

```
VLAN 10 : RH
VLAN 20 : IT
VLAN 30 : Finance
```

Les appareils du VLAN 10 ne peuvent pas communiquer directement avec ceux du VLAN 20. Pour passer d'un VLAN à un autre, il faut un routeur ou un switch Layer 3. C'est voulu.

### VLAN Tagging : IEEE 802.1Q

Quand une trame traverse un lien trunk (voir section suivante), un tag 802.1Q de 4 octets est inséré dans l'en-tête Ethernet pour identifier le VLAN d'appartenance.

Structure du tag :
```
[ TPID 16 bits | PCP 3 bits | DEI 1 bit | VID 12 bits ]
```

| Champ | Taille | Rôle |
|-------|--------|------|
| TPID | 16 bits | Identifie la trame comme 802.1Q (valeur : 0x8100) |
| PCP | 3 bits | Priorité QoS (0 = bas, 7 = haut) |
| DEI | 1 bit | Eligibilité à être droppé en cas de congestion |
| VID | 12 bits | ID du VLAN (1 à 4094) |

### Ports Access vs Trunk

**Port Access :** Appartient à un seul VLAN. Utilisé pour connecter les équipements terminaux (PC, imprimante). Ne tag pas les trames.

**Port Trunk :** Transporte plusieurs VLANs simultanément. Utilise le tagging 802.1Q pour différencier les trames. Utilisé pour les liens inter-switches ou switch-routeur.

### VLAN Natif

Le VLAN natif est le seul VLAN dont les trames circulent *sans tag* sur un lien trunk. Par défaut : VLAN 1 sur Cisco.

**Risque :** Si le VLAN natif diffère des deux côtés d'un trunk (mismatch), les trames non taguées arrivent dans le mauvais VLAN. Erreur classique de configuration.

### Attaque : VLAN Hopping

**Switch Spoofing :** L'attaquant négocie un lien trunk avec le switch (via DTP) depuis son port et accède à tous les VLANs.

**Double Tagging :** L'attaquant envoie une trame avec deux tags VLAN imbriqués. Le premier switch retire le tag natif, le second switch lit le deuxième tag et envoie la trame dans le VLAN cible.

**Mitigations :**
* Assigner manuellement chaque port access à son VLAN
* Désactiver DTP sur tous les ports non-trunk : `switchport nonegotiate`
* Changer le VLAN natif pour un VLAN vide non utilisé
* Implémenter des VACLs (VLAN ACLs) pour contrôler le trafic inter-VLAN

---

## 6. Trunking et propagation VLAN {#trunking}

### Configuration trunk Cisco

```bash
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
```

Par défaut, un trunk laisse passer *tous* les VLANs. Restreindre explicitement est une bonne pratique de sécurité.

Changer le VLAN natif :
```bash
Switch(config-if)# switchport trunk native vlan 99
```

### DTP : Dynamic Trunking Protocol

Protocole propriétaire Cisco. Permet aux switches de négocier automatiquement si un lien devient trunk ou access.

| Mode | Comportement |
|------|-------------|
| `dynamic auto` | Devient trunk si l'autre côté l'initie. Passif. |
| `dynamic desirable` | Initie activement la négociation trunk. |
| `trunk` | Trunk fixe, pas de négociation. |
| `access` | Access fixe, refuse toute négociation trunk. |

**Bonne pratique sécurité :** Désactiver DTP sur tous les ports qui ne nécessitent pas de trunk auto.
```bash
Switch(config-if)# switchport nonegotiate
```

### Troubleshooting trunk

```bash
# Vérifier l'état des trunks actifs
Switch# show interfaces trunk

# Vérifier les VLANs existants
Switch# show vlan brief

# Vérifier STP
Switch# show spanning-tree
```

**Erreurs fréquentes :**
* VLAN natif différent des deux côtés → trafic non tagué dans le mauvais VLAN
* DTP mal configuré → trunk ne monte pas
* VLAN non créé sur un des switches → propagation échoue
* Boucle sans STP → broadcast storm

### Sécuriser les trunks

```bash
# Désactiver DTP
Switch(config-if)# switchport nonegotiate

# Limiter les VLANs autorisés
Switch(config-if)# switchport trunk allowed vlan 10,20,30

# Limiter les MAC addresses sur le port
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security violation restrict
```

---

## 7. ARP et switching {#arp}

### Problème fondamental résolu par ARP

IP fonctionne à la couche 3. Les switches fonctionnent à la couche 2 (MAC addresses). Une machine connaît l'IP de destination, mais pas son adresse MAC. ARP (Address Resolution Protocol) fait la traduction.

### Mécanisme ARP

1. La machine source connaît l'IP destination (ex : 192.168.1.10) mais pas son MAC.
2. Elle envoie un broadcast ARP : `"Qui a 192.168.1.10 ? Réponds à 192.168.1.1"`
3. La machine avec 192.168.1.10 répond en unicast : `"192.168.1.10 is at AA:BB:CC:DD:EE:FF"`
4. La source stocke le mapping IP → MAC dans sa table ARP (cache).

ARP est limité au subnet local. Pour joindre une IP hors du subnet, la machine envoie une requête ARP pour l'IP du *routeur* (default gateway), pas de la destination finale.

### Commandes ARP

**Linux :**
```bash
ip neigh show
# 192.168.1.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE

sudo ip neigh flush all   # vider le cache ARP
```

**Windows :**
```cmd
arp -a
netsh interface ip delete arpcache
```

**Cisco :**
```bash
Switch# show ip arp
Switch# clear ip arp
```

### Switching logic : la table MAC

Un switch apprend les adresses MAC en observant le trafic entrant.

1. Trame reçue sur le port Fa0/1 avec source MAC `AA:BB:CC`.
2. Switch enregistre : `AA:BB:CC → Fa0/1` dans sa table MAC.
3. Pour envoyer une trame à `AA:BB:CC`, le switch consulte la table et envoie uniquement sur Fa0/1.

**Si la destination est inconnue :** Flooding → la trame est envoyée sur tous les ports sauf celui d'entrée.

**Si la destination est un broadcast :** Flooding systématique sur tous les ports du VLAN.

```bash
Switch# show mac address-table

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0011.2233.4455    DYNAMIC     Fa0/1
   1    A1B2.C3D4.E5F6    STATIC      Fa0/2
  10    00FF.1122.3344    DYNAMIC     Gi0/1
```

### Problèmes courants

| Problème | Cause | Conséquence | Fix |
|---------|-------|-------------|-----|
| **ARP stale** | Cache expiré non mis à jour | Trafic vers mauvais MAC | Vider le cache ARP |
| **ARP Spoofing** | Attaquant envoie de faux ARP replies | MitM, interception trafic | DAI (Dynamic ARP Inspection) |
| **Broadcast storm** | Trop de requêtes ARP / boucle | Saturation réseau | STP, segmentation VLAN |
| **MAC table overflow** | Table pleine (attaque ou trop de MACs) | Switch floode tout | Port security, limiter MACs |
| **Port security violation** | MAC non autorisé sur port sécurisé | Port désactivé (err-disabled) | Reconfigurer ou whitelister |

### Debug ARP Cisco

```bash
Switch# debug arp
# Affiche en temps réel les requêtes et réponses ARP

Switch# show interfaces status
# Vérifie l'état des interfaces (connected, notconnect, err-disabled)

Switch# show spanning-tree
# Vérifie que STP tourne et qu'aucune boucle n'est active
```

---

## 8. Analyse technique {#analyse}

### CIDR / VLSM : Pourquoi ça compte en sécu

Le subnetting n'est pas juste une question d'optimisation d'adresses. C'est une primitive de segmentation réseau.

**Impact offensif :** Un scan réseau sur un /24 = 254 hôtes à tester. Un scan sur un /16 = 65k. Un attaquant qui comprend les préfixes peut calibrer ses outils pour scanner uniquement les plages utilisées.

**Impact défensif :** Une bonne segmentation VLSM isole les actifs critiques dans des subnets petits et bien contrôlés. Un serveur de base de données dans un /30 avec seulement son IP + le gateway = surface minimale.

**Erreur classique :** Mettre toute l'infra dans un seul /24 parce que "c'est plus simple". Si un hôte est compromis, l'attaquant est directement dans le même domaine broadcast que tout le reste.

### VLANs : Segmentation logique et ses limites

Les VLANs permettent l'isolation logique sans infrastructure physique séparée. C'est le fondement de la microsegmentation.

**Ce qu'un VLAN fait :** Empêche la communication directe Layer 2 entre deux segments. Un broadcast VLAN 10 ne traverse jamais vers VLAN 20.

**Ce qu'un VLAN ne fait pas :** Il ne remplace pas un firewall. Si le routeur inter-VLAN n'a pas d'ACL, tout le trafic routé entre VLANs passe librement au niveau Layer 3.

**VLAN Hopping en pratique :**

Double tagging exploite le fait que le switch retire seulement le premier tag. Si tu envoies une trame avec deux tags (VLAN 1 puis VLAN 20), le premier switch retire le tag VLAN 1 (son natif), le deuxième switch lit le tag VLAN 20 et livre la trame là. Une direction seulement (pas de réponse), mais suffisant pour exfiltrer ou injecter.

Prérequis de l'attaque : l'attaquant doit être sur le VLAN natif. Changer le natif vers un VLAN vide non utilisé coupe ce vecteur.

### ARP Spoofing : Le classique MitM Layer 2

ARP n'a aucune authentification. N'importe qui peut envoyer un ARP reply sans qu'on lui ait demandé quoi que ce soit. C'est l'attaque fondamentale du réseau local.

**Mécanisme :**

1. Attaquant sur le même LAN que la victime et le routeur.
2. Il envoie un faux ARP reply à la victime : `"L'IP du routeur (192.168.1.1) → mon MAC (AA:BB:CC)"`
3. Il envoie un faux ARP reply au routeur : `"L'IP de la victime (192.168.1.50) → mon MAC (AA:BB:CC)"`
4. Victime et routeur mettent à jour leur cache ARP.
5. Tout le trafic victime ↔ routeur passe maintenant par l'attaquant.

Outil : `arpspoof` (dsniff), `ettercap`.

**Défense :** DAI (Dynamic ARP Inspection) sur les switches Cisco. DAI vérifie chaque ARP reply contre une base DHCP snooping pour s'assurer que le mapping IP/MAC est légitime. Les ARP replies non conformes sont droppés silencieusement.

### DTP : Protocole dangereux par défaut

DTP est activé par défaut sur les ports Cisco. Si tu branches un appareil qui envoie des trames DTP (ou si tu utilises un outil comme `yersinia`), le port peut passer en mode trunk automatiquement.

En mode trunk, l'attaquant peut envoyer et recevoir des trames taguées pour n'importe quel VLAN du switch. C'est un accès complet à l'infrastructure VLAN.

**Fix :** `switchport nonegotiate` + `switchport mode access` sur tous les ports utilisateurs. Ne laisser trunk que les ports qui en ont réellement besoin.

### Boucles et STP

Un switch qui reçoit une trame, la floode sur tous ses ports. Si deux switches sont connectés sans STP, cette trame revient, est re-floodée, et ainsi de suite. Broadcast storm en quelques secondes. Le réseau est mort.

STP (Spanning Tree Protocol) résout ça en bloquant un port de chaque boucle physique potentielle, créant une topologie sans cycle. RSTP (Rapid STP) est la version moderne avec convergence en secondes au lieu de 30-50 secondes.

**Attaque :** Un attaquant peut envoyer des BPDUs (les messages STP) avec une priorité très basse pour se faire élire Root Bridge. Il devient alors le nœud central de la topologie spanning tree, et tout le trafic lui passe par dessus. Solution : BPDU Guard sur les ports access.

---

## Références

* RFC 4632 : CIDR
* RFC 1918 : Adresses privées IPv4
* IEEE 802.1Q : VLAN Tagging
* Cisco CCNA Official Guide (Subnetting, VLANs, STP)
* SANS : VLAN Hopping Attacks
* Cisco Dynamic ARP Inspection Guide
