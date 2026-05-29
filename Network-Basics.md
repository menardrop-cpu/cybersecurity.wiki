# Network Foundations Wiki / Cyber Essentials

## Vue d'ensemble

Je documente ici les fondations des réseaux TCP / IP : l'adressage (IPv4 et IPv6), la distinction public / privé, et le système de noms de domaines (DNS). Ces briques de base sont critiques pour comprendre aussi bien les architectures défensives que les vecteurs d'attaque offensifs (reconnaissance, tunneling, C2).

---

## Partie 1 : L'Adressage IP / Les Couches 3

### Pourquoi on a besoin d'adresses IP

Chaque appareil connecté au réseau a besoin d'une identité unique pour communiquer. Sans ça, c'est l'anarchie. L'adresse IP joue ce rôle : c'est l'équivalent d'une adresse postale sur Internet.

Il existe deux protocoles majeurs en circulation :

* **IPv4** : le standard depuis 1981, limité mais omniprésent
* **IPv6** : créé en 1998 pour résoudre la saturation d'IPv4, déploiement croissant

---

## IPv4 : Le Standard Hérité

### Structure

Une adresse IPv4 est un nombre 32 bits représenté en notation décimale pointée. L'espace est divisé en 4 octets (8 bits chacun).

**Exemple :**
```
11000000.10101000.00000001.00000001  (binaire)
192.168.1.1                          (décimal)
```

Chaque octet varie de 0 à 255 (soit 2⁸ = 256 valeurs). Format général : `xxx.xxx.xxx.xxx` où xxx ∈ [0, 255].

### Espace d'adressage

IPv4 offre 2³² adresses au total, soit environ 4,3 milliards. À première vue, c'est énorme. Mais avec les appareils IoT, mobiles et les serveurs cloud, on a brûlé cet espace beaucoup plus vite qu'on ne l'avait prévu.

**Chiffres clés :**
* Population mondiale : 8 milliards
* Appareils IoT prévus (2025) : 38 milliards
* Adresses IPv4 disponibles : 4,3 milliards

Le calcul est brutal. C'est une des raisons pour lesquelles IPv6 a été créé.

---

## IPv6 : L'Avenir

### Structure

Une adresse IPv6 est un nombre 128 bits représenté en notation hexadécimale sur 8 groupes (hextet) de 4 chiffres, séparés par des deux-points.

**Exemple complet :**
```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

Cela donne 2^128 adresses, soit approximativement 3,4 × 10³⁸. Pour mettre en perspective : assez pour donner à chaque grain de sable sur terre une tranche d'un million d'adresses.

### Notation abrégée

IPv6 permet de raccourcir les adresses pour en améliorer la lisibilité.

**Règle 1 : Omission des zéros de tête**
```
2001:0db8:0000:0000:0000:0000:0000:0001
→ 2001:db8:0:0:0:0:0:1
```

**Règle 2 : Remplacement d'une série de zéros par ::**

On peut remplacer *une seule fois* des groupes de zéros consécutifs par `::`. C'est crucial : une adresse ne peut contenir qu'un seul `::`.

```
2001:db8:0:0:0:0:0:1
→ 2001:db8::1
```

```
fe80:0000:0000:0000:0202:b3ff:fe1e:8329
→ fe80::202:b3ff:fe1e:8329
```

### Préfixes et subnetting

Contrairement à IPv4 qui utilise des masques de sous-réseau (ex : 255.255.255.0), IPv6 emploie la notation CIDR pour indiquer la taille du préfixe réseau.

**Exemple :**
```
2001:db8::/32
```

Cela signifie que les 32 premiers bits (les 2 premiers hextets) identifient le réseau ; les 96 bits restants identifient les appareils.

**Structure typique d'une allocation IPv6 :**

```
Préfixe global : 2001:db8:1234::/48
  → 48 bits = identité de l'organisation (assignée par l'ISP)
  
Subnet : 2001:db8:1234:56::/64
  → 16 bits additionnels pour subdiviser le réseau
  → Donne 2^16 = 65 536 subnets internes possibles
  
Interface : 2001:db8:1234:56::1/64
  → Les 64 derniers bits identifient l'appareil (souvent auto-configuré via EUI-64)
```

**Avantage clé :** Une ISP peut assigner un simple `/48` à une organisation, qui génère instantanément 65 536 subnets `/64`. C'est scalable et flexible, contrairement au subnetting IPv4 qui nécessite des calculs manuels fastidieux.

---

## Types d'adresses (IPv4 et IPv6)

### Unicast

Communication 1-vers-1. La majorité du trafic Internet. Un source envoie à une destination.

### Anycast

Communication 1-vers-le-plus-proche. Plusieurs systèmes partagent la même adresse IP ; le trafic est routé vers le nœud le plus proche (selon le coût de routage).

**Cas d'usage :** CDNs, serveurs racine DNS, réseaux de cache.

### Multicast

Communication 1-vers-plusieurs. Les appareils s'abonnent à un groupe multicast et reçoivent tous le même trafic.

**Plages réservées :**
* **IPv4 :** 224.0.0.0 à 239.255.255.255
* **IPv6 :** FF00::/8 (prédéfini par la norme)

**Cas d'usage :** Streaming vidéo, mise à jour audio en temps réel.

### Broadcast

Communication 1-vers-tous *sur le sous-réseau local uniquement*. IPv4 l'utilise ; IPv6 ne supporte pas le broadcast (trop bruyant pour le réseau).

**Adresse réservée IPv4 :** 255.255.255.255

**Cas d'usage :** ARP, DHCP discovery, alertes réseau locales.

---

## Adresses réservées et spéciales

### IPv4 réservées

| Adresse | Utilisation | Contexte |
|---------|-----------|----------|
| 127.0.0.1 | Loopback (boucle locale) | Teste ton propre système |
| 169.254.0.0/16 | APIPA (Auto-private IP) | Appareil sans DHCP qui auto-assigne |
| 192.168.0.0/16 | Réseau privé | Foyers, petites entreprises |
| 10.0.0.0/8 | Réseau privé | Grandes entreprises (16,7 millions d'adresses) |
| 172.16.0.0/12 | Réseau privé | Entreprises moyennes (1 million d'adresses) |
| 255.255.255.255 | Broadcast limité | Atteint tous les appareils du sous-réseau |

### IPv6 réservées

| Adresse | Utilisation |
|---------|-----------|
| ::1 | Loopback |
| fe80::/10 | Lien-local (communication sur le lien physique uniquement) |
| fc00::/7 | ULA (Unique Local Address) / Adresses privées IPv6 |
| ::/128 | Non spécifiée (pas encore configurée) |

---

## IPv4 vs IPv6 : Coexistence pendant la transition

Le monde ne va pas basculer d'IPv4 à IPv6 du jour au lendemain. Des stratégies de coexistence ont été développées.

### Dual Stack

Un appareil possède *à la fois* une adresse IPv4 et une IPv6. Il peut communiquer avec les vieux systèmes IPv4-only et les nouveaux IPv6-only.

**Avantage :** Simple, progressif.
**Inconvénient :** Complique la gestion réseau.

### Tunneling

Les paquets IPv6 sont encapsulés dans des paquets IPv4, créant un "tunnel" à travers l'infrastructure IPv4.

**Protocoles :** 6to4, ISATAP, Teredo.

**Cas d'usage :** Traverser un réseau IPv4-only pour se connecter à un réseau IPv6.

### Translation (NAT64 / DNS64)

Convertit le trafic IPv6 en IPv4 et vice versa.

* **NAT64 :** Traduction d'adresses pour les sessions en cours.
* **DNS64 :** Résolution DNS synthétique : quand un client IPv6-only cherche un service IPv4-only, le DNS64 fabrique une adresse IPv6 dérivée de l'adresse IPv4.

---

## Partie 2 : Adresses Publiques vs Privées

### Distinction fondamentale

* **Adresses publiques :** Routables sur l'Internet public, attribuées par les RIRs (Regional Internet Registries), uniques globalement.
* **Adresses privées :** Utilisées *à l'intérieur* des réseaux locaux, NOT routables publiquement, réutilisables sans conflit.

### Qui gère les adresses publiques ?

Cinq Regional Internet Registries (RIRs) contrôlent l'allocation globale :

| RIR | Région |
|-----|--------|
| ARIN | Amérique du Nord |
| RIPE NCC | Europe, Moyen-Orient |
| APNIC | Asie-Pacifique |
| AFRINIC | Afrique |
| LACNIC | Amérique latine |

Quand tu contractes un service Internet, ton ISP reçoit un bloc d'adresses publiques de son RIR régional, puis t'en assigne une (ou un petit bloc).

---

## RFC 1918 : Les Blocs Privés

RFC 1918 est la norme officielle qui définit quels blocs IPv4 sont réservés à un usage privé interne. Tout le monde peut les utiliser sans coordination globale.

### Les trois blocs

| Plage | CIDR | Nombre d'adresses | Usage typique |
|-------|------|------------------|---------------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | 16,7 millions | Grandes entreprises |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | 1 million | Entreprises moyennes |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65 536 | Petites entreprises, foyers |

**Point clé :** Ces blocs ne se chevauchent jamais avec les adresses publiques et ne sont pas routés sur l'Internet public. Un routeur public refusera de transmettre un paquet ayant une source dans ces plages.

### Cas d'usage

Tu es chez toi avec un routeur WiFi. Ton ordinateur reçoit l'adresse 192.168.1.100. C'est privé et local. Quand tu accèdes à un serveur Web public (IP 104.26.3.42), ton routeur intercepte la requête, change ton adresse source de 192.168.1.100 en son adresse publique (disons 203.0.113.5), et envoie le paquet. C'est la magie de NAT.

---

## NAT : Network Address Translation

NAT est le mécanisme qui permet à des centaines d'appareils d'un réseau privé de partager une ou quelques adresses publiques.

### Comment fonctionne NAT

1. Ton appareil (192.168.1.100) envoie un paquet vers une destination publique.
2. Le routeur / firewall (le "NAT device") intercepte le paquet.
3. Il remplace l'adresse source 192.168.1.100 par sa propre adresse publique (ex : 203.0.113.5).
4. Il enregistre ce mapping dans une table de traduction :

```
Interne                        Public
192.168.1.100:54321  ------->  203.0.113.5:54321
```

5. La réponse revient au routeur, qui consulte sa table, identifie le flux original, et redirige le paquet vers 192.168.1.100.

Le serveur public ne voit que 203.0.113.5 ; il ne sait jamais que la vraie source est 192.168.1.100.

### Types de NAT

* **Static NAT :** Une adresse privée -> une adresse publique fixe. 1-vers-1.
* **Dynamic NAT :** Plusieurs adresses privées -> un petit pool d'adresses publiques, assignées dynamiquement selon les disponibilités.
* **PAT (Port Address Translation)** / *NAT Overload* : Plusieurs appareils partageant une *seule* adresse publique, différenciés par leurs numéros de port. C'est ce que ta box Internet fait : toute ta maison utilise une seule IP publique.

### Limitations de NAT

* **Casse la connectivité end-to-end :** Si tu veux qu'un serveur externe établisse une connexion *vers* un appareil privé derrière NAT, ça devient compliqué. Il faut du port forwarding ou des techniques comme UPnP.
* **Complexity pour les protocoles :** FTP, SIP, VoIP ont des problèmes avec NAT parce qu'ils encodent des adresses IP dans la payload. NAT ne peut pas les modifier automatiquement.
* **Latence ajoutée :** Chaque traduction prend du temps (minime, mais cumulé).

C'est une des raisons pour lesquelles IPv6 a supprimé le besoin de NAT : assez d'adresses pour tout le monde, communication end-to-end directe.

---

## IPv6 et Adresses Locales Uniques (ULA)

IPv6 n'a techniquement *pas besoin* de NAT. Mais on veut quand même des adresses "privées" pour l'isolation interne.

Entrez les **ULAs** (Unique Local Addresses).

### Format ULA

Les ULAs sont définies dans RFC 4193 et utilisent le préfixe `fd00::/8`.

```
ULA = fd00:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx
```

Les 40 bits après le `fd` sont générés aléatoirement (pseudo-aléatoirement). Cela garantit une très haute probabilité d'unicité globale.

### Propriétés clés

* **Non routables publiquement :** Un ULA n'est jamais visible sur l'Internet public.
* **Uniques dans ton organisation :** Grâce à la composante aléatoire, deux organisations ne généreront presque jamais le même ULA.
* **Pas d'allocation centrale :** Tu n'as pas à demander la permission à personne. Génère un ULA aléatoire et utilise-le en interne.

### Cas d'usage

* Réseaux d'entreprise internes (datacenters, infrastrucure de gestion).
* Serveurs VPN / communications chiffrées entre sites.
* Environnements où l'isolation du réseau est critique (recherche, sécurité).

### Différence IPv4 vs IPv6 pour l'adressage privé

| Aspect | IPv4 | IPv6 |
|--------|------|------|
| Plages privées | RFC 1918 (trois blocs fixes) | RFC 4193 (ULA, pseudo-aléatoire) |
| Masquage réseau requis ? | Oui (NAT quasi obligatoire) | Non (adresses publiques suffisent) |
| Subnetting | Manuel, complexe | Automatique, flexible (/48 → 65k subnets) |

---

## Partie 3 : Le Système de Noms de Domaines (DNS)

### Pourquoi DNS existe

Sans DNS, tu devrais taper des adresses IP brutes : `104.26.10.78` au lieu de `rebellion.org`. C'est ni humain, ni mémorisable, ni maintenable. DNS résout ce problème : c'est un traducteur décentralisé qui mappe des noms de domaines en adresses IP.

Techniquement, DNS est un service sur le port UDP / TCP 53. C'est une base de données distribuée, hiérarchisée, qui fonctionne avec une logique de cache et de délégation.

---

## La Hiérarchie DNS

DNS n'est pas plat. Il est organisé en arborescence, du sommet vers le bas.

### Étage 1 : La Zone Racine

Au sommet : le `.` (un point seul). Tout ce qu'on connaît du DNS remonte finalement à 13 clusters de serveurs racine (A-M), distribués globalement via Anycast.

Quand ton navigateur demande "où est google.com ?", les serveurs racine ne répondent pas directement. Ils disent : "Demande au TLD .com."

### Étage 2 : Top-Level Domains (TLDs)

Le TLD est le segment final du nom. Ils existent en deux familles :

**Domaines génériques (gTLDs) :**
* .com (commercial)
* .org (organisation)
* .net (infrastructure réseau)
* .info (information)
* .io (technologie, startups)

**Domaines de code pays (ccTLDs) :**
* .fr (France)
* .uk (Royaume-Uni)
* .jp (Japon)
* .de (Allemagne)

Chaque TLD a un registre (une autorité centrale) qui maintient la base des domaines enregistrés dans ce TLD. ICANN (Internet Corporation for Assigned Names and Numbers) supervise l'ensemble.

Quand tu demandes "où est google.com ?", les serveurs TLD .com répondent : "Demande au nameserver de Google."

### Étage 3 : Second-Level Domains (SLDs)

Le SLD est le nom que tu choisis. Dans `example.com`, `example` est le SLD. C'est le nom unique *dans le TLD*.

Tu enregistres un SLD auprès d'un registrar (GoDaddy, OVH, Namecheap, etc.). Le registrar s'assure que c'est unique et le publie dans la base du registre TLD.

### Étage 4 : Subdomains

Avec contrôle sur le SLD, tu peux créer des subdomains librement.

**Exemples :**
* `www.example.com` → le site web principal
* `api.example.com` → l'API backend
* `blog.example.com` → le blog
* `mail.example.com` → le serveur mail

**Structure complète :**
```
mail.example.org
└── mail       (subdomain)
└── example    (second-level domain, SLD)
└── org        (top-level domain, TLD)
└── .          (racine)
```

---

## Comment fonctionne la résolution DNS

Tu tapes `google.com` dans ton navigateur. Derrière les coulisses, voici ce qui se passe.

### Requête récursive

La plupart des clients utilisent une requête **récursive**. Le client dit au resolver (souvent fourni par l'ISP ou un service public comme Google DNS 8.8.8.8) : "Trouve-moi l'adresse IP. Je m'en fout comment, mais tu dois me la rapporter."

Le resolver accepte la responsabilité entière.

**Flux :**

1. Client → Resolver : "L'IP de google.com ?"
2. Resolver → Root server : "L'IP de google.com ?"
3. Root → Resolver : "Je ne sais pas, demande au TLD .com"
4. Resolver → .com TLD : "L'IP de google.com ?"
5. TLD → Resolver : "Je ne sais pas, demande le nameserver de google.com"
6. Resolver → google's nameserver : "L'IP de google.com ?"
7. Nameserver → Resolver : "C'est 142.250.182.78"
8. Resolver → Client : "142.250.182.78"

Le client n'a fait qu'une seule requête. Tout le travail de récursion a été fait par le resolver. D'où le nom "récursif".

### Requête itérative

Dans une requête **itérative**, le client ne fait pas confiance à un resolver. Au lieu de cela, il fait le travail lui-même.

1. Client → Root : "L'IP de google.com ?"
2. Root → Client : "Non, demande au TLD .com"
3. Client → .com : "L'IP de google.com ?"
4. TLD → Client : "Non, demande le nameserver de google.com"
5. Client → Nameserver : "L'IP de google.com ?"
6. Nameserver → Client : "142.250.182.78"

Le client a fait tout le travail. Chaque serveur dit simplement "Je ne sais pas, essaie celui-ci."

**En pratique :** Les clients modernes font presque toujours des requêtes récursives. Les requêtes itératives sont plutôt utilisées par les resolvers qui parlent entre eux.

---

## Enregistrements DNS (DNS Records)

Les informations DNS sont stockées sous forme d'enregistrements. Il en existe plusieurs types, chacun servant un but différent.

### Enregistrement A (Address Record)

Le plus courant. Mappe un domaine à une adresse IPv4.

```
google.com. IN A 142.250.182.78
```

Traduction : "Pour google.com, l'adresse IPv4 est 142.250.182.78."

Le `.` final est important : c'est l'indicateur FQDN (Fully Qualified Domain Name), signifiant "à partir de la racine".

### Enregistrement AAAA

Variante pour IPv6.

```
google.com. IN AAAA 2607:f8b0:4004:809::200e
```

### Enregistrement MX (Mail eXchange)

Indique à quel serveur envoyer les emails pour ce domaine.

```
google.com. IN MX 10 aspmx.l.google.com.
google.com. IN MX 20 alt1.aspmx.l.google.com.
```

Le nombre (10, 20) est la *priorité*. Plus bas = priorité plus haute. Si le serveur #10 ne répond pas, essaie le #20.

**Cas d'usage :** S'assurer que les emails arrivent au bon endroit même si un serveur mail est hors ligne.

### Enregistrement CNAME (Canonical Name)

Crée un alias. Le domaine ne pointe pas directement vers une IP, mais vers un *autre domaine*.

```
shop.example.com. IN CNAME store.example.com.
```

Quand tu demandes l'IP de shop.example.com, DNS te dit : "C'est un alias. Cherche store.example.com."

**Limitation :** Tu ne peux pas avoir de CNAME sur la racine du domaine (example.com.), seulement sur les subdomains (shop.example.com.).

### Enregistrement PTR (Pointer)

DNS inverse. Au lieu de "nom → IP", c'est "IP → nom".

```
78.182.250.142.in-addr.arpa. IN PTR google.com.
```

**Cas d'usage :** Vérifier que le serveur d'email qui t'envoie un message est vraiment celui qu'il prétend être (reverse DNS lookup). Les serveurs de mail rejetteront des messages si le PTR ne match pas.

### Enregistrement NS (Name Server)

Liste les serveurs de noms autorisés pour ce domaine.

```
google.com. IN NS ns1.google.com.
google.com. IN NS ns2.google.com.
```

**Cas d'usage :** Délégation. Si Google a changé ses nameservers, cet enregistrement le reflète.

### Enregistrement TXT

Texte libre, souvent utilisé pour la sécurité.

```
google.com. IN TXT "v=spf1 include:_spf.google.com ~all"
```

**Cas d'usage :**
* **SPF** (Sender Policy Framework) : liste les serveurs d'email autorisés pour ce domaine.
* **DKIM** : signatures de mail chiffré.
* **DMARC** : politique de gestion des mails échoués.

---

## TTL : Time to Live

Chaque enregistrement DNS a un TTL, un nombre en secondes.

```
google.com. 3600 IN A 142.250.182.78
```

Cela signifie : "Les caches peuvent garder cet enregistrement pendant 3600 secondes (1 heure) avant de demander à nouveau."

**Effet :**
* **TTL bas (300s = 5 min) :** Les changements se propagent rapidement, mais plus de requêtes à l'authority.
* **TTL haut (86400s = 1 jour) :** Moins de requêtes, mais les changements mettent longtemps à se propager.

---

## Outils DNS : Requêtes en ligne de commande

### dig (Domain Information Groper)

Le couteau suisse du DNS.

**Requête simple :**
```bash
dig google.com
```

Retourne :
```
;; ANSWER SECTION:
google.com.		300	IN	A	142.250.182.78
```

**Enregistrement spécifique :**
```bash
dig MX google.com
```

Retourne les serveurs mail.

```bash
dig NS google.com
```

Retourne les nameservers.

**Lookup inverse (IP → domaine) :**
```bash
dig -x 142.250.182.78
```

Retourne l'enregistrement PTR.

**Requête sur un DNS spécifique :**
```bash
dig @8.8.8.8 google.com
```

Force dig à interroger le DNS de Google au lieu de celui de l'ISP.

### nslookup

Plus simple que dig, moins puissant.

```bash
nslookup google.com
```

Retourne l'IP rapidement.

```bash
nslookup -query=MX google.com
```

Requête MX spécifique.

```bash
nslookup google.com 8.8.8.8
```

Utilise un DNS spécifique.

### host

Équivalent léger de nslookup.

```bash
host google.com
```

Retourne les A et AAAA.

```bash
host -t MX google.com
```

Retourne les MX.

---

## DNS en attaque (Red Team perspective)

### Reconnaissance via DNS

Avant de lancer une attaque, les attaquants font de la reconnaissance. DNS expose des informations précieuses.

#### Zone transfers

Si un serveur DNS est mal configuré, un attaquant peut demander une *zone transfer* (AXFR). Le serveur enverrait alors tous les enregistrements.

```bash
dig @dns.target.com target.com AXFR
```

Si c'est autorisé, l'attaquant obtient une liste complète des subdomains, des serveurs, etc. C'est comme avoir le plans du réseau.

**Mitigation :** Restreindre les zone transfers à des IPs de confiance uniquement (généralement tes autres nameservers).

#### Subdomain enumeration

Un attaquant peut tester des noms de subdomains courants (api, admin, dev, test, backup, etc.) pour découvrir des services cachés.

Outils : sublist3r, amass, etc.

```bash
sublist3r -d target.com
```

Retourne : admin.target.com, test.target.com, dev.target.com, etc.

Chacun d'eux est un vecteur d'attaque potentiel.

**Mitigation :** Auditer et supprimer les subdomains non utilisés. Utiliser les wildcards DNS avec prudence.

### DNS Tunneling

C'est une technique où l'attaquant encode les données qu'il veut exfiltrer dans des requêtes DNS, puis les transfère vers un serveur DNS qu'il contrôle.

**Mécanisme :**

1. Malware sur une machine compromises encodes les données à exfiltrer dans les *noms de subdomains*.
2. Exemples : `data_chunk_xyz.attacker.com`
3. Comme les requêtes DNS traversent quasiment tous les firewalls (c'est un service légitime), l'attaquant reçoit le trafic.
4. L'attaquant peut aussi utiliser les réponses DNS pour envoyer des commandes à la malware.

**Pourquoi c'est dangereux :** Les IDS / firewalls focalisent généralement sur le port 443 (HTTPS) et le port 80 (HTTP). Port 53 (DNS) est rarement inspecté en détail. Résultat : tu peux exfiltrer des giga-octets de données sans déclencher d'alarmes.

**Exemples d'outils :** dns2tcp, iodine, dnscat2.

**Mitigation :** Inspection des requêtes DNS (rate limiting, analyse des patterns anormaux), protocoles DNS chiffrés (DoH, DoT).

### DNS Spoofing / Cache Poisoning

L'attaquant envoie une fausse réponse DNS au resolver, l'incitant à mettre en cache un enregistrement incorrect.

**Scénario :**

1. Attaquant envoie au resolver une réponse DNS forgée : "gmail.com → 192.0.2.1 (adresse de l'attaquant)"
2. Resolver met cette réponse en cache.
3. Pendant la durée du cache, quand un utilisateur tape gmail.com, il est redirigé vers le site de l'attaquant (un clone).
4. L'utilisateur entre ses identifiants. L'attaquant les vole.

C'est une **phishing attack** alimentée par le DNS.

**Mitigation :** DNSSEC (signatures cryptographiques sur les enregistrements), chiffrer DNS avec DoH / DoT.

### Command & Control (C2) via DNS

Une malware sur une machine compromises communique avec le serveur de l'attaquant *uniquement via DNS*.

**Flux :**

1. Malware envoie une requête DNS à c2.attacker.com.
2. Le serveur C2 répond avec une commande encodée dans la réponse (TXT record, un sous-domaine forgé, etc.).
3. La malware exécute la commande.
4. Tout ça passe par DNS, qui est trust-listed par le firewall.

**Pourquoi :** Pas de connexion TCP / HTTP sortante suspecte, moins d'alertes.

**Exemples :** Malware RAT utilisant des sous-domaines pour C2.

**Mitigation :** Monitoring DNS (alertes sur des patterns anormaux), liste noire de domaines, segmentation réseau.

---

## DNSSEC : Sécuriser DNS

DNSSEC (DNS Security Extensions) ajoute une couche de signature cryptographique sur les enregistrements DNS. Son but : garantir que la réponse vient vraiment du serveur autorisé et n'a pas été modifiée.

### Comment ça marche

1. **Signature :** Le serveur DNS signe chaque enregistrement avec sa clé privée.
2. **Vérification :** Le resolver vérifie la signature avec la clé publique.
3. **Chaîne de confiance :** La clé publique du domaine est elle-même signée par son parent TLD, qui est signé par la racine.

### Ce que DNSSEC ne fait PAS

DNSSEC ne chiffre pas le trafic. Quelqu'un peut toujours écouter tes requêtes DNS en clair. Il garantit l'*authenticité*, pas la *confidentialité*.

Pour la confidentialité, utilise DoH (DNS over HTTPS) ou DoT (DNS over TLS).

### Avantages

* Détecte cache poisoning
* Détecte les réponses forgées
* Prévient les redirections malveillantes

---

## DNS Moderne : Performance et Confidentialité

### CDNs et Smart Routing

Cloudflare, Akamai, Fastly utilisent DNS pour diriger le trafic intelligemment.

* Si tu demandes une image, DNS te pointe vers le serveur CDN le plus proche, réduisant la latence.
* Si une DDoS attaque le serveur principal, DNS redirige vers un autre serveur sain.
* Tout en cache, tout optimisé.

### DNS chiffré : DoH et DoT

DNS traditionnel passe en clair. L'ISP (ou n'importe quel attaquant réseau) peut voir chaque site que tu visites.

**DNS over HTTPS (DoH) :**

Les requêtes DNS sont chiffrées dans une requête HTTPS standard. Au firewall, c'est indistinguishable d'un trafic web normal.

```
https://dns.example.com/dns-query?dns=...base64...
```

**DNS over TLS (DoT) :**

Les requêtes DNS utilisent une connexion TLS. Sécurisé, mais identifiable (port 853).

**Services :** Google DNS (8.8.8.8), Cloudflare (1.1.1.1), Quad9 supportent DoH / DoT.

**Avantage :** Confidentialité. L'ISP ne peut pas voir quels sites tu visites.

**Inconvénient :** Certains ISP / pays bloquent DoH / DoT pour conserver le contrôle.

---

## Synthèse

| Concept | Clé |
|---------|-----|
| **IPv4** | 32 bits, 4,3 mds adresses, hérité, saturé |
| **IPv6** | 128 bits, 3,4×10³⁸ adresses, scalable, avenir |
| **Adresses publiques** | Routables globalement, attribuées par RIRs |
| **Adresses privées** | RFC 1918, non routables, réutilisables |
| **NAT** | Masque adresses privées derrière une publique |
| **DNS** | Résout noms de domaines en adresses IP |
| **Hiérarchie DNS** | Racine → TLD → Registrar → Domaine → Subdomains |
| **Enregistrements** | A, AAAA, MX, CNAME, PTR, NS, TXT |
| **Résolution** | Récursive (resolver fait le travail) vs itérative (client fait le travail) |
| **DNS en attaque** | Zone transfers, subdomain enum, tunneling, spoofing, C2 |
| **Défense DNS** | DNSSEC, DoH / DoT, monitoring, segmentation, rate limiting |

---

## Références et ressources

* IETF RFC 791 (IPv4)
* IETF RFC 8200 (IPv6)
* IETF RFC 1918 (Adresses privées)
* IETF RFC 4193 (IPv6 ULA)
* ICANN (icann.org)
* Cisco Learning Network (DNS, subnetting)
* Hurricane Electric (IPv6 training)
* DNSSEC Essentials (ICANN)
