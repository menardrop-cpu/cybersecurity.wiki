# Wiki Linux Storage

> Suite de : *Wiki Linux Foundations* et *Wiki Processes and Execution*
> Objectif : comprendre comment Linux organise le stockage, du matériel brut jusqu'aux fichiers, et savoir le sécuriser. Tout ce qu'un système exécute ou retient dépend d'un stockage qui fonctionne de façon fiable et sûre.

De l'OS aux logs, des bases de données aux backups, tout repose sur le stockage. Cette page couvre les quatre cours du module : les couches de stockage (du block device jusqu'au montage), les systèmes de fichiers, la sécurité du stockage (chiffrement, suppression sûre, intégrité), et enfin la sauvegarde et la récupération.

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour : un montage mal configuré ressemble à un simple souci de démarrage, jusqu'au moment où je réalise que c'est la raison pour laquelle mes logs ne s'écrivent plus, mon backup a échoué en silence, et mes données d'investigation se sont volatilisées. Le stockage, c'est la confidentialité (chiffrer), l'intégrité (détecter l'altération) et la disponibilité (sauvegarder et restaurer) réunies au même endroit.

---

## Sommaire

1. [Les Couches de Stockage](#1-les-couches-de-stockage)
   - [Le modèle en couches](#le-modèle-en-couches)
   - [Block devices et identification des disques](#block-devices-et-identification-des-disques)
   - [Partitionner les disques](#partitionner-les-disques)
   - [Logical Volume Manager (LVM)](#logical-volume-manager-lvm)
   - [Montage et persistance](#montage-et-persistance)
   - [Options de montage pour la sécurité](#options-de-montage-pour-la-sécurité)
2. [Les Systèmes de Fichiers](#2-les-systèmes-de-fichiers)
   - [Comparatif des filesystems](#comparatif-des-filesystems)
   - [Créer et vérifier un filesystem](#créer-et-vérifier-un-filesystem)
   - [Le layout du système de fichiers Linux](#le-layout-du-système-de-fichiers-linux)
   - [Surveiller l'usage disque](#surveiller-lusage-disque)
3. [Sécurité du Stockage](#3-sécurité-du-stockage)
   - [Chiffrer les données au repos](#chiffrer-les-données-au-repos)
   - [Suppression sécurisée](#suppression-sécurisée)
   - [Contrôle d'intégrité des fichiers](#contrôle-dintégrité-des-fichiers)
   - [Dissimuler des données](#dissimuler-des-données)
4. [Sauvegarde et Récupération](#4-sauvegarde-et-récupération)
   - [Principes et stratégies de backup](#principes-et-stratégies-de-backup)
   - [Le backup en pratique](#le-backup-en-pratique)
   - [Récupérer des fichiers perdus](#récupérer-des-fichiers-perdus)
5. [Ressources](#5-ressources)

---

## 1. Les Couches de Stockage

### Le modèle en couches

Linux gère le stockage par une série d'abstractions empilées, chacune construite sur la précédente. De bas en haut :

1. **Block devices** : les unités de stockage physiques ou virtuelles (disques durs, SSD, clés USB).
2. **Partitions** : des sections logiques découpées dans un block device, pour séparer les usages (une pour l'OS, une pour les données, une pour le swap).
3. **Filesystem** : la couche la plus haute, qui fournit la structure permettant de lire, écrire et organiser les données.
4. **LVM (Logical Volume Manager)** : une couche d'abstraction au-dessus des partitions brutes, qui crée des volumes logiques redimensionnables.
5. **Chiffrement** : quand la confidentialité est requise, une couche de chiffrement s'insère entre le block device (ou LVM) et le filesystem, typiquement via **LUKS** et `cryptsetup`.

> **Pourquoi le stockage compte autant en sécurité.** Séparer système, données utilisateur et logs sur des partitions distinctes est une bonne pratique : si tout partage la même racine `/`, un seul utilisateur ou un processus emballé peut remplir le disque et empêcher le système de démarrer ou d'écrire ses logs critiques. Côté attaque, le stockage est une grosse surface : des données sensibles sur une partition non chiffrée sont un gain facile, un vieux périphérique oublié (USB monté, image loopback de debug) devient une porte dérobée ou un point de fuite. Les options de montage `noexec`, `nosuid`, `nodev` réduisent les risques de privilege escalation, et la préparation forensic impose de savoir détecter les données cachées ou récupérer des fichiers supprimés.

### Block devices et identification des disques

Un **block device** stocke les données en blocs de taille fixe et permet l'accès aléatoire à ces blocs. Exemples : disques durs (HDD), SSD, NVMe (protocole moderne pour SSD haute vitesse hors SATA), périphériques loopback (disques virtuels mappant un fichier régulier), clés USB, lecteurs CD/DVD. Ils diffèrent des **character devices** qui traitent les données en flux continu (clavier, terminal, imprimante).

> **Tout est un fichier :** le kernel expose les block devices comme des fichiers spéciaux sous `/dev`. Un disque SATA apparaît en `/dev/sda`, un SSD NVMe en `/dev/nvme0n1`. Ces noms sont attribués dynamiquement selon l'ordre de détection. Ce fichier spécial est différent du **point de montage** (le répertoire où le périphérique est rattaché au filesystem pour devenir accessible).

Au niveau kernel, quand je lis ou écris un fichier, trois composants entrent en jeu : le **VFS (Virtual File System)** traduit les syscalls (`open()`, `read()`) en opérations spécifiques au filesystem et gère les caches ; la **couche block I/O** ordonnance et fusionne les requêtes via des structures `bio` ; le **pilote de périphérique** convertit ces requêtes en commandes matérielles (NVMe, SATA).

Trois commandes d'inspection à connaître :

**`lsblk`** donne une vue en arbre de tous les block devices, avec points de montage, tailles et relations :

```bash
$ lsblk
nvme0n1                   259:0    0    20G  0 disk
├─nvme0n1p1               259:1    0   953M  0 part /boot/efi
├─nvme0n1p2               259:2    0   1.8G  0 part /boot
└─nvme0n1p3               259:3    0  17.3G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0    10G  0 lvm  /
```

Colonnes clés : `NAME` (nom), `RM` (amovible 1/0), `SIZE`, `RO` (lecture seule 1/0), `TYPE` (`disk`, `part`, `lvm`, `rom`, `loop`), `MOUNTPOINTS`. Les nombreux `loop` viennent des paquets snap (chaque appli snap crée un loopback).

**`blkid`** affiche les détails : UUID et type de filesystem :

```bash
$ blkid
/dev/nvme0n1p2: UUID="da84daa7-..." BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="425b6473-..."
```

`UUID` identifie de façon unique un filesystem (ou un volume physique LVM). `TYPE` reflète le contenu (`ext4`, `LVM2_member`, `crypto_LUKS`). `BLOCK_SIZE` est la plus petite unité gérée (souvent 4096 octets en ext4 : un fichier de 100 octets occupe quand même un bloc de 4 Ko). Utile pour identifier une partition inconnue ou récupérer l'UUID d'un disque à monter au boot.

**`udevadm`** interroge les attributs gérés par udev (le gestionnaire de périphériques) : nom, numéro de série, modèle, fabricant, sous-système. Utile pour identifier un modèle de disque ou écrire des règles udev :

```bash
$ udevadm info --query=all --name=/dev/nvme0n1
```

### Partitionner les disques

Les partitions donnent un contrôle précis sur l'organisation, l'isolation et la gestion de l'espace disque. Elles permettent différents filesystems, options de montage ou schémas de chiffrement sur le même disque, et sont indispensables pour le boot (partition EFI, swap).

Derrière chaque disque, une **table de partition** définit le découpage. Deux grands formats :

- **MBR (Master Boot Record)** : ancien standard, limité à 4 partitions primaires et 2 To. Pour plus, une partition doit devenir étendue et contenir des partitions logiques.
- **GPT (GUID Partition Table)** : standard moderne, gros disques et nombreuses partitions, requis pour le boot UEFI. Il supprime le schéma étendu/logique, toutes les partitions sont juste des partitions.

```bash
# Connaître le format de table d'un disque
$ lsblk -o NAME,PTTYPE
```

**`fdisk`** est un utilitaire interactif pour les partitions MBR (il lit le GPT mais son interface est moins adaptée). Pour voir la table : `sudo fdisk -l /dev/nvme0n1`.

Pour s'entraîner sans risque, je crée un **périphérique loopback** (disque virtuel) :

```bash
# dd : copie bas niveau. if=/dev/zero produit des zéros, of=disk.img le fichier de sortie,
# bs=1M chunks de 1 Mo, count=100 -> 100 Mo
$ dd if=/dev/zero of=disk.img bs=1M count=100

# losetup mappe le fichier vers un block device virtuel, --partscan active le scan de partitions
$ sudo losetup --find --partscan disk.img
$ losetup -l   # lister les loop devices actifs et leur fichier

# fdisk dessus (table MBR par défaut). n = nouvelle partition, w = écrire les changements
$ sudo fdisk /dev/loop3
```

> Tant que la partition n'a pas de filesystem, `blkid` n'affiche rien pour elle : il n'y a aucun contenu à décrire.

**`parted`** gère MBR **et** GPT, convient aux disques modernes (plus de 2 To) et au scripting. Mode interactif : `mklabel` crée la table, `mkpart` crée une partition (nom, filesystem, début, fin) :

```bash
$ sudo parted /dev/loop3
(parted) mklabel
New disk label type? gpt
(parted) mkpart
Partition name? test
File system type? [ext2]?
Start? 1MiB
End? 100%
(parted) quit
```

En non-interactif (idéal pour automatiser le déploiement de serveurs) :

```bash
$ parted /dev/sda mklabel gpt mkpart primary ext4 1MiB 100MiB
```

> **Début et fin de partition.** Je commence à **1 MiB** : démarrer à 0 chevaucherait la table de partition, et 1 MiB garantit un bon alignement, ce qui améliore les performances (surtout sur SSD). Créer une partition qui remplit tout le disque a du sens : beaucoup d'outils attendent une table de partition, et elle documente l'intention (le disque entier est utilisé) tout en facilitant un redimensionnement futur.

L'outil graphique `gparted` offre les mêmes fonctions, et **GParted Live** est une mini-distro bootable (sur USB) pour réparer des tables de partition quand le système ne démarre plus.

### Logical Volume Manager (LVM)

LVM s'insère entre les disques physiques (ou partitions) et les filesystems. Contrairement au partitionnement classique où l'espace est figé, LVM traite le stockage comme du logiciel : dynamique et ajustable. Trois composants :

| Composant | Rôle |
|---|---|
| **PV** (Physical Volume) | un disque ou une partition que LVM gère |
| **VG** (Volume Group) | un pool de stockage fait d'un ou plusieurs PV |
| **LV** (Logical Volume) | une tranche d'un VG, qu'on formate et monte, qui se comporte comme une partition mais en plus souple |

Les avantages que le partitionnement classique ne permet pas : redimensionner un volume (agrandir/réduire) sans reformater ni rebooter, ajouter un disque à un VG existant sans interruption, créer des **snapshots** (copies à un instant T), et séparer les volumes par rôle puis ajuster selon les besoins.

```bash
# Créer la chaîne PV -> VG -> LV
$ sudo pvcreate /dev/loop3
$ sudo vgcreate myvg /dev/loop3
$ sudo lvcreate -L 50M -n mydata myvg     # LV de 50 Mo nommé mydata

# Redimensionner à chaud
$ sudo lvextend -L +10M /dev/myvg/mydata
```

Le volume apparaît dans `lsblk` avec le type `lvm`. Pour le snapshot, je formate et monte d'abord (voir partie 2 et plus loin) :

```bash
$ sudo mkfs.ext4 -L myvol /dev/myvg/mydata   # -L génère un UUID
$ sudo mkdir /mnt/my_mountpoint
$ sudo mount /dev/myvg/mydata /mnt/my_mountpoint/

# Créer un snapshot (-s), puis modifier la donnée d'origine
$ sudo lvcreate -s -L 10M -n mydata-snap /dev/myvg/mydata
```

Le snapshot se monte comme n'importe quel volume et garde l'état figé au moment de sa création.

> **Trois pièges sur les snapshots LVM :**
> - **Copy-on-write** : un snapshot ne copie pas toute la donnée, il n'enregistre que les **changements** faits sur le volume d'origine après sa création.
> - **Taille limitée** : la taille (`-L`) est l'espace alloué pour stocker ces différences. Si le volume d'origine change beaucoup et dépasse cette taille, le snapshot déborde et devient **invalide**.
> - **Ce ne sont pas des backups** : ils dépendent du volume d'origine et sont temporaires. Bons pour une sauvegarde courte avant une mise à jour, ou une vue cohérente en lecture seule, pas pour de l'archivage.

### Montage et persistance

Le **montage** rend une partition ou un volume accessible dans l'arborescence. Sans montage, même un périphérique parfaitement formaté reste invisible.

**Voir les périphériques montés** avec `df -h` (qui montre aussi l'espace restant) :

```bash
$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv  9.8G  7.6G  1.8G  82% /
/dev/nvme0n1p2                     1.7G  203M  1.4G  13% /boot
```

Les `tmpfs` sont des filesystems en mémoire (RAM, volatils), `efivarfs` stocke les variables firmware UEFI.

**Monter et démonter manuellement.** Le périphérique doit contenir un filesystem valide et le point de montage doit déjà exister :

```bash
$ sudo mount /dev/myvg/mydata /mnt/my_mountpoint
$ sudo umount /mnt/my_mountpoint
```

**Persistance avec `/etc/fstab`.** Ce fichier automatise les montages au boot. J'utilise l'**UUID** (pas le nom de périphérique, qui peut changer) pour la fiabilité :

```text
UUID=04a7d4a0-...  /mnt/my_mountpoint  ext4  defaults  0  2
```

Les champs en fin de ligne : type de filesystem, options de montage (`defaults`), `0` pour l'utilitaire de backup `dump` (ne pas inclure), `2` pour l'ordre de `fsck` au boot. Je vérifie mon entrée sans erreur avec `sudo mount -a`.

> **Attention :** une entrée fstab erronée (périphérique inexistant, faute dans l'UUID) peut faire **bloquer le système au boot** ou le faire tomber en mode urgence. C'est un classique des incidents.

### Options de montage pour la sécurité

Les options de montage restreignent le comportement d'un filesystem monté, réduisant les chances qu'un utilisateur, un attaquant ou un script malveillant l'exploite. Particulièrement utiles là où des utilisateurs non fiables peuvent écrire (`/tmp`, médias externes, loopback) :

| Option | Effet |
|---|---|
| `noexec` | empêche l'exécution de binaires depuis ce filesystem (ex : `/var/log`, `/mnt/usb`) |
| `nodev` | empêche l'utilisation de fichiers de périphériques (stoppe la création de faux devices pour tromper le kernel) |
| `nosuid` | désactive les bits SUID/SGID, bloquant l'élévation de privilèges |
| `ro` | montage en lecture seule (idéal pour `/boot`, médias de secours) |

Ces options ne doivent **pas** s'appliquer aux filesystems système critiques (`/`, `/usr`, `/bin`) sous peine de casser le fonctionnement, mais sont fortement recommandées pour `/home`, `/tmp`, `/var/log` et tout média externe.

```bash
# Voir les options d'un filesystem monté
$ mount | grep /mnt/my_mountpoint

# Vue en arbre des montages et sous-montages
$ findmnt
```

> **Sous-montages :** `/` a de nombreux sous-montages comme `/sys`, `/dev`, `/proc`, montés automatiquement par le kernel ou systemd. Connaître la différence entre périphérique, partition et point de montage est essentiel pour réparer un problème ou enquêter sur une attaque qui utilise le stockage pour cacher des données malveillantes.

---

## 2. Les Systèmes de Fichiers

Le filesystem définit comment la donnée est stockée, consultée, protégée et récupérée. Un filesystem mal configuré peut ralentir la machine, perdre des logs critiques, ou laisser des surfaces d'attaque grandes ouvertes. La phrase à retenir : un attaquant adore un `/tmp` non surveillé à qui il manque `noexec`.

### Comparatif des filesystems

Linux supporte plusieurs filesystems généralistes, chacun pour des besoins différents. Le choix affecte performance, fiabilité et réponse en cas d'incident :

- **ext4** : le plus déployé. Stable, bien documenté, avec **journalisation** (protège contre la corruption). Supporté par tous les outils de récupération, mais sans snapshot ni compression natifs. Bon pour serveur généraliste et environnement à faible risque.
- **xfs** : excellent sur gros fichiers et I/O à haut débit, journalisé, scalable jusqu'au multi-To. Mais on ne peut pas le **rétrécir** et l'outillage de récupération est limité. Parfait pour serveurs de logs, cibles de backup, streaming.
- **btrfs** : moderne, avec snapshots, checksums et compression. Snapshots utiles pour la récupération rapide, mais complexe et parfois imprévisible sous charge ou erreurs disque.
- **fat32** : courant sur USB et médias amovibles. Supporté partout, mais sans permissions, journalisation ni contrôle de sécurité. Risqué sur système partagé (max 4 Go par fichier).
- **NTFS** : défaut Windows. Support Linux via `ntfs-3g`, plus lent et moins fiable en écriture. Pour dual-boot ou disques partagés.

| Caractéristique | ext4 | XFS | Btrfs | FAT32 | NTFS |
|---|---|---|---|---|---|
| Journalisation | Oui | Oui | Oui | Non | Oui |
| Snapshots | Non | Non | Oui | Non | Non |
| Compression | Non | Non | Oui | Non | Via outils |
| Checksums | Métadonnées | Non | Données + métadonnées | Non | Métadonnées |
| Chiffrement | fscrypt | via LUKS | Natif | Non | Oui |
| Cas d'usage | Linux général | Gros fichiers, perf | Fonctions avancées | USB, legacy | Systèmes Windows |

À côté de ces filesystems généralistes (choisis au formatage), des **filesystems spéciaux** sont créés automatiquement par le système, repérables dans les sous-montages de `findmnt` : `tmpfs` (en mémoire, pour `/tmp`, `/run`, rapide mais volatil), `squashfs` (compressé, lecture seule, pour live CD et conteneurs), et `configfs`/`debugfs`/`tracefs` (interfaces kernel virtuelles). Bonne pratique de sécurité : ne pas monter ces derniers en production.

### Créer et vérifier un filesystem

Je crée un filesystem avec `mkfs`. Pour préparer un nouveau périphérique de test :

```bash
$ dd if=/dev/zero of=bigdisk.img bs=1M count=320
$ sudo losetup --find --partscan bigdisk.img
$ sudo parted /dev/loop9 mktable gpt mkpart part0 1MiB 100%

# Formater en ext4 (deux syntaxes équivalentes)
$ sudo mkfs.ext4 /dev/loop9p1
$ sudo mkfs -t ext4 /dev/loop9p1
```

Pour xfs ou btrfs, il faut des paquets supplémentaires :

```bash
$ sudo apt install xfsprogs && sudo mkfs.xfs -f /dev/loop9p1
$ sudo apt install btrfs-progs && sudo mkfs.btrfs -f /dev/loop9p1
```

> Formater un périphérique **efface toutes les données** qui s'y trouvent.

Pour vérifier un filesystem (après coupure de courant, arrêt brutal, ou suspicion de problème disque), chaque famille a son outil. Je prévois un backup ou snapshot **avant** toute réparation :

```bash
$ sudo fsck /dev/loop9p1          # ext4
$ sudo xfs_repair /dev/loop9p1    # xfs
$ sudo btrfs check /dev/loop9p1   # btrfs
```

### Le layout du système de fichiers Linux

Le filesystem Linux est un **arbre unique** enraciné en `/`, qui mélange dossiers système, données utilisateur et filesystems virtuels. Les principaux répertoires :

| Chemin | Usage | Réel/virtuel | Partition séparée ? |
|---|---|---|---|
| `/` | racine de l'arbre | réel | couche de base |
| `/bin`, `/sbin` | binaires essentiels | réel | en général dans `/` |
| `/etc` | configuration système | réel | rarement |
| `/usr` | apps et libs partagées (lecture seule) | réel | souvent |
| `/home` | répertoires utilisateurs | réel | souvent |
| `/var` | logs, grossit vite | réel | souvent |
| `/tmp` | fichiers temporaires, vidé au reboot | tmpfs ou réel | souvent |
| `/boot` | kernel, config bootloader | réel | souvent (parfois en ro) |
| `/dev` | périphériques virtuels (udev) | devtmpfs | toujours |
| `/proc` | interface kernel pour les processus | proc | toujours |
| `/sys` | interface kernel pour le matériel | sysfs | toujours |
| `/run` | données runtime volatiles | tmpfs | oui |

> **Côté sécu, les points sensibles par répertoire :**
> - `/etc` : surveiller les configs, utilisateurs ou clés SSH malveillants. Toute altération change le comportement du système.
> - `/bin`, `/sbin`, `/usr` : devraient être immuables ou monitorés. Un binaire modifié = backdoor potentielle.
> - `/home` : utilisable pour la persistance (alias, scripts, crontabs). À chiffrer si besoin, à monter avec `nodev` (et idéalement `noexec`).
> - `/var` : les logs peuvent être effacés, inondés, ou servir à cacher des payloads. Partition séparée avec limite de taille, montée `nosuid,nodev`.
> - `/tmp` : zone classique de payloads temporaires. **Toujours** monter avec `noexec,nodev,nosuid`.
> - `/boot` : monter en `ro,nodev,nosuid`, n'autoriser l'écriture que pour mettre à jour le kernel.
> - Médias externes : toujours `nodev,noexec,nosuid`.

### Surveiller l'usage disque

Un usage disque inattendu peut crasher des services, cacher une exfiltration, ou signaler une attaque en cours. `df -h` montre l'usage par filesystem (pour repérer un disque qui se remplit). Pour enquêter sur ce qui prend de la place :

```bash
# Taille des sous-dossiers de /var
$ du -sh /var/*

# ncdu : explorateur interactif, idéal pour scanner un gros disque
$ ncdu
```

Pour surveiller les I/O, **`iotop`** affiche une vue temps réel de l'usage disque **par processus**. Un `cron` ou un script utilisateur avec des I/O élevés peut indiquer un log flooding, un cryptominer ou une exfiltration. `iotop -a` accumule le total des I/O, ce qui aide à attraper les processus faisant de petites écritures constantes (keyloggers, beacons).

---

## 3. Sécurité du Stockage

Maintenant que je sais organiser le stockage, je le protège. Ce cours couvre les trois piliers : confidentialité (chiffrer), intégrité (détecter l'altération), et la connaissance des techniques de dissimulation utilisées par les attaquants.

### Chiffrer les données au repos

Chiffrer les données **au repos**, c'est protéger ce qui est sur le disque, pour que même si le périphérique physique est volé ou accédé hors de l'OS, l'information reste illisible.

Le scénario qui justifie tout : le laptop de l'admin système est volé. Un mot de passe utilisateur fort ne suffit pas, l'attaquant peut booter sur une clé USB, contourner l'OS et lire le disque brut. Sans chiffrement, il récupère clés SSH, configs VPN, identifiants navigateur, et même des dumps mémoire depuis le swap, sans jamais connaître le mot de passe.

**Chiffrement intégral du disque (FDE) avec LUKS.** Sous Linux, on utilise **LUKS (Linux Unified Key Setup)** au-dessus de **`dm-crypt`**, le sous-système kernel qui chiffre/déchiffre réellement les blocs. C'est un chiffrement **transparent** : une fois le volume déverrouillé (au boot en général), le système le traite comme un disque normal, l'OS n'a même pas besoin de savoir que c'est chiffré.

Comment LUKS fonctionne :

1. À la création, LUKS génère aléatoirement une **clé maître** qui chiffre/déchiffre les données, puis me demande une **passphrase** pour chiffrer cette clé maître.
2. Il crée un **header** spécial contenant les paramètres de chiffrement, la clé maître chiffrée et un identifiant magique. **Si ce header est perdu ou corrompu, les données sont irrécupérables.**
3. À l'ouverture, je tape ma passphrase, LUKS déchiffre la clé maître, et `dm-crypt` crée un périphérique virtuel `/dev/mapper/<nom>` où la donnée est déchiffrée à la lecture et chiffrée à l'écriture.

```bash
# Créer un volume chiffré avec cryptsetup
$ dd if=/dev/zero of=secure.img bs=1M count=100
$ sudo losetup -fP secure.img
$ sudo cryptsetup luksFormat /dev/loop10     # demande une passphrase
$ sudo cryptsetup open /dev/loop10 secure_volume

# Le traiter comme un volume normal
$ sudo mkfs.ext4 /dev/mapper/secure_volume
$ sudo mkdir /mnt/secure
$ sudo mount /dev/mapper/secure_volume /mnt/secure

# Fermer le volume
$ sudo umount /mnt/secure
$ sudo cryptsetup close secure_volume
$ sudo losetup -d /dev/loop10
```

> **La preuve par `strings`.** Sur un volume **non chiffré**, je retrouve mon texte en clair dans l'image brute :
> ```bash
> $ strings disk.img | grep -i hello
> hello.txt
> ```
> Sur le volume **chiffré fermé**, la même commande ne montre rien. Sans la passphrase, le contenu est inaccessible. C'est la démonstration concrète de ce que protège le chiffrement au repos.

En pratique, LUKS se configure souvent à l'installation : l'installeur propose de chiffrer le disque, le boot demande la passphrase avant de monter la racine (géré par l'**initramfs** qui charge `cryptsetup` tôt), `/etc/crypttab` dit quels périphériques déverrouiller, et `/etc/fstab` référence `/dev/mapper/cryptroot`. Dans ce cas je n'utilise jamais `cryptsetup` à la main, sauf pour des disques externes ou un environnement de secours.

**Chiffrement d'un dossier spécifique.** Quand le FDE est excessif, je chiffre juste un dossier avec **`gocryptfs`**, qui chiffre chaque fichier individuellement et permet à un utilisateur de créer et monter son filesystem **sans root** :

```bash
$ sudo apt install gocryptfs
$ mkdir ~/secrets
$ gocryptfs -init ~/secrets        # initialiser

$ mkdir access_secrets
$ gocryptfs secrets/ access_secrets/   # monter en clair
$ echo "phrase secrète" >> access_secrets/secret.txt

$ fusermount -u ~/access_secrets   # démonter
```

> **LUKS contre gocryptfs.** LUKS pour chiffrer tout un système ou une partition (OS, logs, swap, données d'un coup), avec passphrase au boot, idéal pour laptops et serveurs. gocryptfs pour chiffrer seulement certains dossiers, sans repartitionner, accessible depuis une session utilisateur après login, idéal pour systèmes multi-utilisateurs et dossiers synchronisés cloud, sans droits root.

**Chiffrement du swap.** Le swap peut contenir des fragments sensibles (mots de passe, fichiers déchiffrés). Non chiffré, il est récupérable, surtout lors d'une **cold boot attack** (accès à la RAM après extinction) ou en forensic. Deux stratégies : **éphémère** (nouvelle clé aléatoire à chaque boot, sûr mais la donnée ne persiste pas, ce qui convient au swap), ou **persistante via LUKS** (rare, sauf hibernation où la RAM est sauvée dans le swap). Si je chiffre le disque entier avec LUKS et LVM à l'installation, le swap est chiffré automatiquement.

### Suppression sécurisée

Quand je supprime un fichier avec `rm`, seul le **pointeur** vers le fichier est retiré : la donnée reste sur le disque jusqu'à être écrasée. Elle est donc souvent récupérable avec des outils forensic, surtout sur disque dur classique.

Pour effacer vraiment, **`shred`** écrase le contenu plusieurs fois avec des données aléatoires :

```bash
$ shred -u -z secret.txt
```

`-u` supprime le fichier après écrasement, `-z` ajoute une passe finale de zéros pour masquer le shredding.

> **Limites de `shred`.** Il ne fonctionne de façon fiable que sur des fichiers réguliers. Résultats incertains sur les **filesystems journalisés** (la donnée peut être dans le journal), sur les **SSD** (le wear leveling déplace constamment les données), et sur les **filesystems virtuels** (qui n'écrivent peut-être pas sur le stockage physique). Sur les setups modernes, le **chiffrement intégral** et l'**effacement cryptographique** (détruire la clé) sont plus sûrs. Pour les SSD, utiliser les outils de secure erase du constructeur comme `nvme-cli`.

Pour écraser une partition ou un périphérique entier, **`wipe`** :

```bash
$ sudo wipe /dev/loop3
```

### Contrôle d'intégrité des fichiers

La triade **CIA** (Confidentialité, Intégrité, Disponibilité) structure toute la sécurité. Même un stockage bien chiffré (confidentialité) doit voir son intégrité vérifiée. Les outils de **File Integrity Monitoring (FIM)** comme **AIDE (Advanced Intrusion Detection Environment)** détectent les modifications de fichiers non autorisées, une défense clé contre l'altération, les rootkits et les malwares furtifs.

Ces outils créent une **base de référence (baseline)** des fichiers critiques en enregistrant : chemin et permissions, timestamps, propriété (user/group), taille, et surtout des **hashes cryptographiques** (qui détectent tout changement de contenu). Ensuite je relance un scan et compare l'état courant à la baseline ; toute différence produit un rapport. AIDE est léger et open source, Tripwire offre des fonctions avancées et l'intégration SIEM en version commerciale.

```bash
# Initialiser la baseline (long, ~10 min)
$ sudo aide --init --config /etc/aide/aide.conf

# Vérifier le filesystem contre la baseline
$ sudo aide --check --config /etc/aide/aide.conf
```

> **Point crucial :** la base de référence doit être stockée sur un **média en lecture seule**, voire sur une autre machine. Sinon un attaquant n'a qu'à la modifier pour rendre les alertes inutiles. Une baseline altérée est une baseline qui ment.

### Dissimuler des données

Tout le hiding de données ne passe pas par le chiffrement. Les attaquants aiment cacher en pleine vue. À reconnaître en forensic ou réponse à incident :

- **Stéganographie** : cacher des données dans des images, de l'audio ou d'autres médias, pour rendre l'exfiltration moins évidente. Avec un outil comme **Steghide** : `steghide embed -cf cover.jpg -ef secret.txt`. Le fichier paraît normal sauf analyse poussée, utile pour exfiltrer de petits payloads.
- **Conteneurs chiffrés** : avec VeraCrypt, gocryptfs ou LUKS, stocker la donnée dans des volumes chiffrés déguisés en fichiers anodins (`.iso`), difficiles à détecter sans la clé ou l'activité de montage.
- **Abus du filesystem** : manipuler le nommage et le placement des fichiers. Les **dotfiles** et **dotdirs** (commençant par `.`) n'apparaissent qu'avec `ls -a` et ressemblent à des fichiers de config. Les attaquants donnent aussi des noms anodins ou système (`README.txt`, `syslogd`) ou enterrent les fichiers dans des sous-répertoires obscurs.

> **Réflexe défensif :** en investigation, je liste toujours avec `ls -a` (ou `ls -la`) pour démasquer les fichiers cachés, et je me méfie d'un binaire au nom légitime placé dans un répertoire inattendu. C'est le miroir des techniques de processus déguisés vues au jour 2.

---

## 4. Sauvegarde et Récupération

Après la confidentialité et l'intégrité, le troisième pilier : la **disponibilité**. Des backups réguliers et pertinents garantissent que même après une brèche ou une panne, je récupère mes données importantes et restaure l'activité vite.

### Principes et stratégies de backup

La perte de données est inévitable (suppression accidentelle, panne matérielle, malware, catastrophe). Sans backup, la récupération peut être impossible ou très coûteuse. Il n'y a pas de recette magique : je dois d'abord identifier le **quoi** (quelles données sont essentielles, dont la perte perturberait le service ou ce qui est légalement à conserver : bases, configs, données utilisateur, documents clés), puis le **quand** (les données à fort impact se sauvegardent plus souvent).

La bonne pratique de référence est la **règle 3-2-1** :

- **3** copies des données,
- sur **2** types de média différents (ex : disque local et cloud),
- dont **1** copie hors site (cloud ou lieu distant).

Suivre cette règle réduit le risque de tout perdre à cause d'un point de défaillance unique (défaut matériel, dégât environnemental).

Trois types de backup, à choisir selon la fréquence et la vitesse de restauration voulues :

| Type | Ce qu'il copie | Avantage | Inconvénient |
|---|---|---|---|
| **Full** | toutes les données à chaque fois | restauration simple et rapide | lent, gros volume |
| **Incrémental** | les changements depuis le **dernier backup** (full ou incrémental) | rapide, peu d'espace | restauration longue (il faut toute la chaîne) |
| **Différentiel** | les changements depuis le **dernier full** | restauration plus simple que l'incrémental | grossit jusqu'au prochain full |

### Le backup en pratique

Plusieurs outils en ligne de commande, chacun pour un besoin :

**`rsync`** est efficace pour synchroniser des répertoires, surtout sur le réseau : il ne transfère que les fichiers changés et préserve permissions, timestamps et liens symboliques (`-a`) :

```bash
$ mkdir ~/backup
$ rsync -av ~/Documents/ ~/backup
```

**`tar`** pour des backups de type snapshot faciles à stocker ou transférer :

```bash
$ tar -czf backup-home.tar.gz /home/jedha/
```

**`dd`** pour des copies bit à bit de disques ou partitions entiers : il capture tout mais est lent et peu économe en espace :

```bash
$ sudo dd if=/dev/ubuntu-vg/ubuntu-lv of=backup.img bs=4M status=progress
```

**`partclone`** est spécialisé dans le clonage de partitions : il ne copie que les blocs utilisés du filesystem, ce qui le rend plus rapide et plus économe que `dd` pour la récupération système complète.

Une fois la politique et l'outil choisis, j'automatise avec des scripts et des cron jobs. Des outils plus complets comme **BorgBackup** ou **Restic** intègrent snapshots, compression et chiffrement.

> **Restaurer.** La méthode dépend de la création : inverser le `rsync`, extraire l'archive `tar`, ou réécrire une image sur le disque. Avec Borg ou Restic, je parcours les backups et restaure sélectivement. **Règle d'or : toujours tester le processus de restauration à l'avance. Un backup ne vaut que ma capacité à m'en servir.**

### Récupérer des fichiers perdus

Quand les backups manquent, sont périmés ou incomplets, les outils de récupération sont le dernier recours. La récupération est la plus efficace **immédiatement**, avant que la donnée perdue soit écrasée par une nouvelle activité disque.

- **`testdisk`** : récupération au niveau disque, spécialisé dans la restauration de partitions perdues et la réparation de tables de partition corrompues. Si un système ne démarre plus ou qu'un disque paraît vide, il reconstruit souvent la structure pour rendre la donnée à nouveau accessible.
- **`photorec`** : pour récupérer des **fichiers individuels** plutôt que des partitions. Malgré son nom, il récupère bien plus que des photos : il scanne les secteurs bruts à la recherche de **signatures de fichiers**, utile même quand le filesystem est très endommagé ou a été formaté.

> **Règle critique :** je travaille toujours depuis une **image disque** quand c'est possible. `dd` clone le disque affecté, ce qui préserve l'état d'origine et permet plusieurs tentatives de récupération sans risque supplémentaire.

---

## 5. Ressources

**Les Couches de Stockage**
- How To Configure Storage On Linux (Mohamed Boubaker) : https://embeddedprojects101.com/the-beginners-guide-to-linux-storage-configuration/
- Linux: The block I/O layer (ari-ava) : https://ari-ava.blogspot.com/2014/06/opw-linux-block-io-layer-part-1-base.html
- Basic Administration Tasks for Storage Devices (Justin Ellingwood, DigitalOcean)
- Findmnt Command (Egidio Docile, linuxconfig.org)

**Les Systèmes de Fichiers**
- The Linux Filesystem Explained (The Linux Foundation)
- Securing Linux Filesystems: Best Practices for DevOps Security (Dulanjana Lakmal)

**Sécurité du Stockage**
- Install and Configure AIDE on Ubuntu (kifarunix) : https://kifarunix.com/install-and-configure-aide-on-ubuntu-20-04/
- Recommandations de configuration d'un système GNU/Linux (ANSSI) : https://cyber.gouv.fr/sites/default/files/document/linux_configuration-en-v2.pdf

**Sauvegarde et Récupération**
- Essential Tips for Reliable Linux Backups (Jack M. Germain) : https://www.linuxinsider.com/story/essential-tips-for-reliable-linux-backups-177398.html
- Linux Admin - Backup and Recovery (tutorialspoint)
- 5 Linux backup and restore tips from the trenches (Ken Hess, Red Hat)

---

> Fiche de révision personnelle, module Linux System Security, jour 3 (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après les wikis *Linux Foundations* et *Processes and Execution*.
