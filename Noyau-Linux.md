# Wiki Linux Kernel 

> Module : **Linux System Security** 
> Suite de : *Linux Foundations*, *Processes and Execution*, *Linux Storage*
> Objectif : comprendre le kernel, le maintenir à jour, maîtriser ses modules, et le protéger avec les modules de sécurité. Même un système parfaitement verrouillé (permissions durcies, processus isolés, stockage chiffré) ne vaut rien si le kernel est vulnérable, car s'il tombe, l'attaquant contourne tout le reste.

Le kernel est la fondation : il fait le pont entre le logiciel et le matériel, et il tourne en mode privilégié avec un accès total au système. Cette page couvre les quatre cours du module : les composants internes du kernel, son versioning et son patching, ses modules chargeables, et enfin SELinux/AppArmor, les deux modules de sécurité qui imposent un contrôle d'accès obligatoire.

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour : je ne vais pas écrire mes propres patches kernel ni inspecter les syscalls à la main sur chaque machine. Mon travail concret, c'est de connaître ma version, surveiller les vulnérabilités, patcher vite, contrôler ce qui se charge dans le kernel (les modules), et activer puis affiner les protections que le kernel m'offre déjà. Et comprendre pourquoi un attaquant cherche d'abord à désactiver SELinux ou AppArmor.

---

## Sommaire

1. [Le Kernel et ses Composants](#1-le-kernel-et-ses-composants)
   - [touch file.txt, vu côté kernel](#touch-filetxt-vu-côté-kernel)
   - [Les autres composants importants](#les-autres-composants-importants)
2. [Versioning du Kernel](#2-versioning-du-kernel)
   - [Pourquoi les vulnérabilités kernel sont si dangereuses](#pourquoi-les-vulnérabilités-kernel-sont-si-dangereuses)
   - [Connaître sa version de kernel](#connaître-sa-version-de-kernel)
   - [Surveiller les vulnérabilités](#surveiller-les-vulnérabilités)
   - [Patcher le kernel](#patcher-le-kernel)
   - [Branches et pratiques des distributions](#branches-et-pratiques-des-distributions)
3. [Les Modules Kernel](#3-les-modules-kernel)
   - [Ce qu'est un module kernel](#ce-quest-un-module-kernel)
   - [Gérer les modules](#gérer-les-modules)
   - [Fichiers et dossiers importants](#fichiers-et-dossiers-importants)
   - [Sécuriser les modules](#sécuriser-les-modules)
4. [SELinux et AppArmor](#4-selinux-et-apparmor)
   - [DAC contre MAC et le framework LSM](#dac-contre-mac-et-le-framework-lsm)
   - [SELinux](#selinux)
   - [AppArmor](#apparmor)
   - [SELinux et AppArmor en pratique](#selinux-et-apparmor-en-pratique)
5. [Ressources](#5-ressources)

---

## 1. Le Kernel et ses Composants

### touch file.txt, vu côté kernel

Depuis le premier jour, mon exemple fil rouge est `touch file.txt`. Cette fois, je regarde ce qui se passe **à l'intérieur du kernel**. Les composants impliqués :

- **System Call Interface (SCI)** : le point d'entrée dans le kernel depuis le userspace. C'est par là que les applications demandent des services. Ici, le shell appelle `fork()` pour créer le processus `touch`, qui appelle ensuite `open()`.
- **Gestion des processus (process management)** : responsable de la création, gestion et terminaison des processus. Elle contient des sous-composants comme le gestionnaire de signaux et l'**ordonnanceur (scheduler)** : ici, le scheduler place le nouveau processus `touch` dans la run queue et décide quand il obtient du temps CPU.
- **Virtual File System (VFS)** : l'interface commune pour interagir avec différents filesystems, ce qui permet à Linux de les supporter de façon uniforme. Ici, le VFS interprète le syscall, vérifie l'existence du fichier, route vers la bonne implémentation de filesystem, et **vérifie que les permissions sont correctes** (que `touch` a le droit de créer un fichier ici).
- **Linux Security Modules (LSM)** : SELinux ou AppArmor peuvent imposer des contrôles supplémentaires lors d'une création ou d'un accès, mais ils ne sont pas toujours activés (toute la partie 4 leur est consacrée).
- **Pilotes de périphériques (device drivers)** : les modules kernel qui dialoguent avec le matériel. Toute interaction matérielle (disque, réseau) passe par un pilote.

### Les autres composants importants

Il est très peu probable que je doive bricoler ces composants, mais bon à connaître pour diagnostiquer un problème précis :

- **Gestion de la mémoire (memory management)** : gère la mémoire physique et virtuelle. Inclut la pagination, le swapping, et l'isolation de l'espace mémoire de chaque processus.
- **Communication inter-processus (IPC)** : fournit les mécanismes pour que les processus communiquent et se synchronisent (signaux, pipes, mémoire partagée).
- **Pile réseau (network stack)** : gère toutes les opérations réseau, de la transmission de paquets bas niveau aux protocoles hauts comme TCP/IP.

Comme je n'irai pas modifier ces composants, la suite du module se concentre sur la façon dont j'interagis avec le kernel **en tant qu'administrateur pour le protéger** : par le versioning et le patching, par les modules kernel, et par les modules de sécurité (LSM).

---

## 2. Versioning du Kernel

### Pourquoi les vulnérabilités kernel sont si dangereuses

Le kernel tourne en **mode privilégié** : son code a un accès illimité à toutes les parties du système (contrôle direct du matériel, visibilité totale sur la mémoire, autorité sur tous les processus). Toute faille dans le kernel devient donc un vecteur d'attaque puissant, capable de **contourner les permissions utilisateur, désactiver les mécanismes de sécurité, ou installer un malware persistant**.

Contrairement aux logiciels userspace, le kernel **tourne en permanence** : on ne peut pas le redémarrer ou le sandboxer facilement, et il est intimement intégré à l'OS. Corriger un problème kernel n'est donc pas aussi simple que mettre à jour un logiciel ordinaire, d'où l'importance du patching.

Les vulnérabilités kernel prennent plusieurs formes : **race conditions**, **use-after-free**, **buffer overflows**, **contrôles de permissions incorrects**. Ce qui les rend particulièrement dangereuses, c'est qu'elles peuvent souvent être déclenchées par un utilisateur **non privilégié** ou à distance via des entrées forgées. Une fois exploitées, elles contournent les protections userspace et donnent un accès root sans laisser de traces évidentes.

> **Dirty COW (CVE-2016-5195), l'exemple à connaître.** Ce bug existait silencieusement dans le kernel depuis 2007 et n'a été découvert qu'en 2016. Il exploitait une **race condition** dans le mécanisme de copy-on-write, utilisé quand un processus tente d'écrire dans une mémoire partagée marquée en lecture seule. Normalement, le kernel doit faire une copie privée pour l'écriture. Dirty COW permettait à un processus userspace de gagner la course (race) contre le kernel et de modifier des mappings mémoire en lecture seule, donc d'écrire dans des fichiers interdits, y compris des binaires système critiques. L'exploit transformait un utilisateur normal en root en quelques secondes, sur presque toutes les distributions. Le réveil collectif sur l'importance de connaître sa version de kernel et de patcher vite.

### Connaître sa version de kernel

Première étape pour sécuriser : savoir ce que je fais tourner. Plusieurs commandes, chacune avec sa nuance :

| Commande | Ce qu'elle donne |
|---|---|
| `uname -r` | la version (release) du kernel, vue rapide : `6.8.0-60-generic` |
| `uname -a` | infos système complètes : nom, version, architecture, hostname |
| `hostnamectl` | sur système systemd : version kernel + infos matérielles, résumé lisible |
| `cat /proc/version` | chaîne brute : version, **compilateur utilisé**, date de build (utile pour repérer une compilation custom) |
| `sudo dmesg \| grep Linux` | le log de boot où le kernel annonce sa version |
| `lsb_release -a` | pas le kernel mais la **version de distribution** (utile pour comparer distro et kernel) |

Connaître la version, c'est bien, mais l'idée est de la **corréler aux vulnérabilités existantes** : en blue team je patche si elle est vulnérable, en red team j'exploite pour élever mes privilèges.

### Surveiller les vulnérabilités

**Côté Blue Team : automatiser la surveillance.** L'objectif est de réduire le temps d'exposition entre la divulgation d'une vulnérabilité et le déploiement du patch. Je m'abonne aux sources fiables : **NVD (National Vulnerability Database)**, **LKML (Linux Kernel Mailing List)**, et les advisories des éditeurs (Ubuntu Security Notices, Red Hat Security Announcements). Des outils automatiques comme **Grype** ou **Vulners** scannent les vulnérabilités connues et les mappent à la version du kernel. En production, je maintiens un **inventaire des versions** sur tous les actifs avec **Ansible**, **osquery** ou des scripts. Les bons réflexes : automatiser la vérification des mises à jour, monitorer les logs pour les anomalies kernel, imposer une politique de patch avec délais, et valider les patches en staging avant déploiement.

**Côté Red Team : trouver les exploits.** Une fois la version identifiée, l'attaquant évalue immédiatement si elle correspond à un exploit public. Les vulnérabilités kernel sont attirantes car elles mènent souvent à une élévation complète avec un minimum d'interaction.

```bash
# searchsploit : recherche dans la copie locale et hors ligne d'ExploitDB
$ searchsploit linux kernel 4.5
$ searchsploit -p linux/local/41886.c   # détails d'un exploit précis

# Metasploit : la grosse librairie d'exploits prêts à l'emploi
$ msfconsole
$ search linux kernel 4.5
```

> ExploitDB se concentre sur des **proof-of-concept fonctionnels**, pas seulement sur les annonces de CVE, donc il a tendance à être en retard sur les vulnérabilités très récentes. Pour une CVE fraîche, une simple recherche web par numéro de CVE est souvent le meilleur moyen de trouver un POC.

### Patcher le kernel

Trois méthodes, avec des compromis différents en downtime, complexité et contrôle :

**Patching manuel.** Télécharger, compiler et installer une nouvelle version. Le plus de contrôle, mais le plus de risque. Rare aujourd'hui, mais valable pour un kernel custom, du matériel exotique, ou une distro durcie. Étapes : télécharger la source sur kernel.org, configurer (`make menuconfig` ou réutiliser `/boot/config-<version>`), compiler et installer (`make`, `make install`), mettre à jour le bootloader, rebooter. **Toujours tester en staging d'abord** : un kernel mal configuré rend la machine non bootable.

**Patching automatique.** La plupart des distros supportent les mises à jour planifiées ou sans surveillance via leur gestionnaire de paquets : **`unattended-upgrades`** sur Debian/Ubuntu, **`yum-cron`** ou **`dnf-automatic`** sur Red Hat/CentOS. Idéal pour desktops et serveurs non critiques où rebooter est acceptable. Le hic : le patching traditionnel **nécessite un reboot**, donc les systèmes critiques restent vulnérables jusqu'au redémarrage.

```bash
$ sudo apt upgrade linux-image-*   # mettre à jour vers une version précise
```

**Live patching.** Applique les correctifs **sans rebooter**, en remplaçant dynamiquement le code vulnérable dans le kernel en cours d'exécution. Crucial pour les environnements sensibles à l'uptime (serveurs de prod, conteneurs), mais nécessite un kernel **5.10+**. Solutions : **Canonical Livepatch** sur Ubuntu (`snap install canonical-livepatch`, token gratuit ou commercial), **`kpatch`** sur Red Hat. Le live patching ne supporte que certains types de correctifs (surtout sécurité), est souvent légèrement en retard sur les patches manuels, et n'est **pas un remplacement** des upgrades complets. Mais c'est précieux pour réagir vite à une vulnérabilité connue.

### Branches et pratiques des distributions

Le kernel est publié en plusieurs branches :

| Branche | Description |
|---|---|
| **Mainline** | la plus récente, en développement actif (Linus Torvalds). Nouvelles fonctions et drivers arrivent ici en premier. Pas pour la production sauf dev/test de pointe. |
| **Stable** | après une release mainline (ex : 6.8), reçoit des corrections de bugs quelques semaines à mois. Sûre mais vite remplacée. |
| **Longterm (LTS)** | maintenue des années (2 à 6 ans), reçoit patches de sécurité et corrections sérieuses. Le choix de référence pour la production. |

Les distributions n'utilisent pas toujours le kernel vanilla : elles appliquent des **backports**, patches custom et durcissements. Ubuntu livre des kernels LTS et backporte les correctifs de sécurité. Red Hat/CentOS/Rocky utilise des versions anciennes très patchées (RHEL 9 tourne encore sur un kernel 5.x). Debian privilégie la stabilité avec de vieux LTS. Arch suit la branche stable de près.

> **Point critique pour évaluer l'exposition :** deux systèmes affichant "kernel 5.15" peuvent se comporter très différemment selon leur distribution et leur jeu de patches. Comprendre la politique kernel de ma distro est indispensable quand j'évalue ma vulnérabilité à une CVE donnée.

---

## 3. Les Modules Kernel

Le kernel Linux est un **monolithe**, mais son architecture permet d'insérer de nouvelles fonctionnalités au runtime via des **modules**. C'est à la fois pratique et risqué. L'image à retenir : un module est comme une clé USB pour mon kernel, utile, mais je dois vraiment savoir d'où il vient.

### Ce qu'est un module kernel

Un module kernel est un fichier objet à l'extension **`.ko`** que je peux insérer dans le kernel en cours d'exécution pour étendre ses capacités : supporter du matériel, des filesystems ou des protocoles supplémentaires **sans recompiler ni rebooter**. Écrits en C, compilés séparément, ils s'interfacent avec les internes du kernel via des API définies et peuvent enregistrer des **hooks** (pointeurs de fonctions que le kernel appellera lors de certains évènements).

La plupart des distros sont préchargées avec un grand nombre de modules, stockés dans `/lib/modules/<version-kernel>/` et chargés automatiquement quand le besoin est détecté (nouveau matériel branché, protocole activé). Un kernel nu sans modules aurait un support matériel très limité.

> **Le point de sécurité capital :** un module chargé devient **partie de l'espace mémoire du kernel et s'exécute avec les pleins privilèges kernel**. Donc n'importe quel bug ou backdoor dans un module compromet le système entier. La gestion des modules est une pièce maîtresse de la sécurité kernel.

### Gérer les modules

Cinq commandes à connaître :

**`lsmod`** liste tous les modules chargés (nom, taille, compteur d'usage) :

```bash
$ lsmod
Module                  Size  Used by
tls                   159744  0
videodev              368640  2 videobuf2_v4l2,uvcvideo
```

La colonne `Used by` : `0` = module inactif, retirable ; `>1` avec des noms = utilisé par ces modules ; `>1` sans détail = utilisé par d'autres composants (pilotes liés au matériel, sous-systèmes kernel). Équivalent par fichier : `cat /proc/modules`. Utile pour voir les modules actifs, diagnostiquer un souci de driver, et **détecter des modules malveillants ou rootkits**.

**`modinfo`** affiche les métadonnées d'un module : auteur, licence, version, description, paramètres acceptés, et surtout le **statut de signature** :

```bash
$ modinfo qrtr
filename:    /lib/modules/6.8.0-60-generic/kernel/net/qrtr/qrtr.ko.zst
license:     GPL v2
description: Qualcomm IPC-router driver
sig_id:      PKCS#7
signer:      Build time autogenerated kernel key
```

Pour la sécurité, `modinfo` révèle licence, auteur et signature, ce qui est précieux pour auditer un module tiers ou propriétaire (drivers VPN, outils de VM, support matériel vendeur).

**`modprobe`** charge un module **en résolvant ses dépendances**. Il cherche dans `/lib/modules/` et lit les configs de `/etc/modprobe.d/`. C'est la méthode **préférée** :

```bash
$ sudo modprobe dummy            # charge le module dummy (interfaces réseau factices)
$ sudo modprobe -r dummy         # décharge le module et ses dépendances
$ sudo modprobe -v dummy numdummies=1   # charge avec un paramètre
```

Pour rendre un paramètre permanent, je crée `/etc/modprobe.d/dummy.conf` avec `options dummy numdummies=2`.

**`rmmod`** retire un module, mais **échoue si un autre module l'utilise** (contrairement à `modprobe -r` qui retire aussi les dépendances) :

```bash
$ sudo rmmod dummy
```

**`insmod`** insère directement un module par son chemin exact, **sans vérifier les dépendances ni la config** :

```bash
$ sudo insmod /lib/modules/6.8.0-60-generic/kernel/drivers/net/dummy.ko.zst
```

> **Deux subtilités modernes.** L'extension `.ko.zst` (au lieu de `.ko`) vient de la compression **Zstandard** des modules sur Ubuntu/Debian récents pour gagner de l'espace. Normalement `insmod` attend un module décompressé, mais ça marche quand même car `insmod` est en fait un lien symbolique vers **`kmod`** (`file $(which insmod)` le montre), la suite moderne d'outils qui fournit `insmod`, `rmmod`, `modprobe`, `lsmod`. En production, `modprobe` est presque toujours le choix le plus sûr ; `insmod` sert au test et au debug.

### Fichiers et dossiers importants

| Chemin / Fichier | Rôle |
|---|---|
| `/lib/modules/<version>/` | tous les modules (`.ko`) et métadonnées. Répertoire principal de `modprobe` et `depmod` |
| `/etc/modules-load.d/` | config systemd : modules à charger au boot (un `.conf` par module) |
| `/etc/modprobe.d/` | paramètres de modules, blacklists, alias. Utilisé par `modprobe` |
| `/proc/modules` | modules chargés en temps réel (taille, usage) |
| `/sys/module/` | détails live des modules chargés (paramètres, refcount, statut) |

Dans `/lib/modules/<version>/` je trouve aussi `modules.dep` (dépendances), `modules.alias` (mappe les alias de périphériques aux modules pour l'auto-chargement), et `modules.builtin` (modules compilés dans le kernel, non chargeables au runtime). Pour charger un module au boot, je crée un `.conf` dans `/etc/modules-load.d/` avec juste le nom du module, puis `sudo systemctl restart systemd-modules-load`.

### Sécuriser les modules

Puisqu'un module tourne avec les pleins privilèges kernel, n'importe lequel (officiel, tiers ou malveillant) a le même pouvoir que le kernel. Le risque majeur : les **rootkits kernel**.

> **Qu'est-ce qu'un rootkit ?** Un logiciel malveillant conçu pour cacher sa présence et maintenir un accès privilégié. Un rootkit kernel (sous forme de module) peut **cacher des fichiers, processus ou connexions réseau** aux outils userspace (`ps`, `ls`, `netstat`), **intercepter et modifier les syscalls** pour effacer les traces du malware, journaliser ou détourner des infos sensibles (mots de passe, sessions SSH), et **désactiver ou tromper les outils de sécurité**. Comme il opère au niveau du kernel, il contrôle totalement le système et reste souvent invisible aux antivirus.

Plusieurs leviers de durcissement :

**Désactiver le chargement dynamique** avec le sysctl `kernel.modules_disabled`. Mis à `1`, il interdit tout chargement ou déchargement de module pour le reste de l'uptime :

```bash
$ echo 1 | sudo tee /proc/sys/kernel/modules_disabled
```

Une fois fait, `insmod`, `modprobe` et `rmmod` échouent, même pour root, et c'est **irréversible sans reboot**.

**Exiger des modules signés.** Sans signature cryptographique, le kernel ne peut pas vérifier qui a construit le module ni s'il a été modifié. Un attaquant pourrait injecter un module backdooré. Je vérifie le support de la signature avec :

```bash
$ grep CONFIG_MODULE_SIG /boot/config-$(uname -r)
CONFIG_MODULE_SIG=y
# CONFIG_MODULE_SIG_FORCE is not set
```

Ici le kernel **supporte** la signature mais ne la **force** pas : il vérifie et journalise, mais charge quand même les modules non signés. En revanche, si **Secure Boot** est activé, le kernel entre en mode lockdown et **rejette** les modules non signés quoi qu'il arrive. C'est le compromis courant : sécurité plus liberté de charger des drivers custom (VirtualBox, NVIDIA) si Secure Boot est désactivé.

> **Pourquoi sécuriser les modules si l'attaquant a déjà root ?** Parce qu'une compromission au niveau kernel est bien pire que root. Root peut être temporaire, alors que la persistance kernel est plus dure à détecter et retirer. Un module peut cacher l'activité de l'attaquant et évader la détection. Si j'empêche root de charger des modules, je force l'attaquant vers des techniques plus bruyantes et risquées, et je facilite détection et nettoyage. La sécurité, ce n'est pas abandonner à la première brèche : c'est limiter les dégâts en supposant qu'elle arrivera.

**Blacklister les modules inutiles ou risqués.** Je crée un `.conf` dans `/etc/modprobe.d/` :

```bash
$ cat /etc/modprobe.d/blacklist-firewire.conf
blacklist ohci1394
blacklist sbp2
blacklist dv1394
```

Ça empêche `modprobe` de charger ces modules (mais pas un root qui utiliserait `insmod` manuellement). Exemples à blacklister en environnement durci : `usb_storage` (accès USB non autorisé), `firewire_ohci` (attaques DMA FireWire), `bluetooth` (inutile sur serveur, vecteur d'attaque), `cramfs`/`hfs`/`jffs2` (filesystems rares exploitables).

**Auditer et monitorer.** Même sans tout bloquer, je détecte l'activité suspecte. Avec **`auditd`** (le démon d'audit Linux) :

```bash
# Logguer les modifications des fichiers .ko
$ sudo auditctl -w /lib/modules/ -p rwxa -k module_store

# Tracer l'insertion de modules (syscall init_module)
$ sudo auditctl -a always,exit -F arch=b64 -S init_module -k mod_insert
$ sudo ausearch -k mod_insert
```

Je surveille aussi `journalctl -k` ou `dmesg` pour les lignes de chargement de module et les échecs de signature, et **AIDE** pour les changements dans `/lib/modules/`. Enfin, les frameworks **MAC (AppArmor, SELinux)** peuvent restreindre quels programmes ont le droit de charger des modules, ce qui m'amène à la partie suivante.

---

## 4. SELinux et AppArmor

Je ne vais pas écrire mes propres patches kernel sur chaque machine. Ce que je fais concrètement pour protéger le kernel, c'est activer, régler et faire confiance à SELinux ou AppArmor. Et je dois comprendre pourquoi un attaquant cherche souvent à les désactiver en premier, pour rendre ça le plus difficile possible.

### DAC contre MAC et le framework LSM

Linux repose traditionnellement sur le **DAC (Discretionary Access Control)** : les utilisateurs et propriétaires de fichiers décident des permissions. Si Alice crée un fichier, elle décide qui peut le lire, l'écrire, l'exécuter. C'est simple et flexible, mais le défaut est critique : **ça fait confiance aux utilisateurs et processus pour bien se comporter**. Un processus compromis abuse facilement des permissions de son propriétaire.

D'où le **MAC (Mandatory Access Control)** : des règles de sécurité définies centralement que **personne, pas même root, ne peut outrepasser**. Le MAC est implémenté via le framework **LSM (Linux Security Modules)**, un système kernel qui permet de brancher différents moteurs de sécurité comme SELinux et AppArmor.

> **Le framework LSM** place des **hooks** aux points clés de décision du kernel : contrôle d'accès aux fichiers, gestion des processus, activité réseau. Chaque fois qu'un processus tente de lire un fichier, se lier à un port ou interagir avec un autre processus, le kernel consulte le LSM actif pour décider d'autoriser ou non. Contrairement aux modules kernel ordinaires, SELinux et AppArmor sont profondément intégrés et ne peuvent pas être retirés ou contournés à la légère : changer leur mode demande typiquement un reboot et une modification de config.

Les deux diffèrent par leur modèle : **SELinux** est **basé sur des labels** (chaque processus et objet a un contexte de sécurité), défaut sur Red Hat/CentOS/Fedora (et Android). **AppArmor** est **basé sur les chemins** (profils appliqués selon le chemin de l'exécutable), défaut sur Ubuntu/Debian/SUSE, plus simple à gérer mais un peu moins granulaire.

### SELinux

**Concepts de base.** Un **sujet** est un processus, un **objet** est tout ce qu'un sujet peut accéder (fichiers, répertoires, ports réseau, périphériques, IPC). Chaque sujet et objet porte un **contexte de sécurité** à quatre champs :

```text
user:role:type:level
```

- **user** : l'utilisateur SELinux (pas l'utilisateur Linux). Ex : `user_u`, ou `system_u` pour les processus système.
- **role** : partie du RBAC (Role-Based Access Control), groupe ce qu'un utilisateur SELinux peut faire. Ex : `system_r` pour les daemons système.
- **type** : **le champ le plus important**. Définit le domaine pour les processus (`httpd_t` pour Apache) et le type pour les fichiers (`httpd_sys_content_t` pour le contenu web). Les politiques s'écrivent surtout autour de quels types peuvent accéder à quels autres types.
- **level** : pour le MLS (Multi-Level Security), contextes militaires ou haute sécurité. Souvent ignoré (`s0`).

Exemple : un processus Apache en `system_u:system_r:httpd_t:s0` veut lire `/var/www/html/index.html` en `system_u:object_r:httpd_sys_content_t:s0`. La politique contient une règle "les processus de type `httpd_t` peuvent lire les fichiers de type `httpd_sys_content_t`". Pour les fichiers, le contexte est stocké en **attributs étendus** (visibles avec `ls -Z`). Un processus hérite souvent du contexte de l'utilisateur qui le lance, mais peut être **transitionné** par une règle de politique en exécutant un programme précis.

**Trois modes** : `Enforcing` (politiques appliquées, violations bloquées), `Permissive` (violations journalisées mais pas bloquées), `Disabled` (désactivé).

```bash
$ getenforce              # mode actuel : Enforcing
$ sestatus                # rapport détaillé (mode, type de politique, etc.)
$ sudo setenforce 0       # passer en Permissive (temporaire)
$ sudo setenforce 1       # passer en Enforcing
# Permanent : éditer /etc/selinux/config (SELINUX=permissive)
```

**Gérer les contextes de fichiers.** Quand je déplace un fichier, il **garde son label d'origine**, ce qui peut créer un mismatch avec l'emplacement cible (déplacer de `/home/user` vers `/var/www/html` garde `user_home_t` au lieu de `httpd_sys_content_t`). Les outils de backup ne préservent pas toujours les attributs étendus, d'où un relabel nécessaire après restauration.

```bash
# Voir les labels
$ ls -Z /var/

# chcon : changement temporaire (test, correctif rapide)
$ chcon -t httpd_sys_content_t index.html

# semanage : changement permanent dans la base de règles
$ sudo semanage fcontext -a -t httpd_sys_content_t '/srv/web(/.*)?'

# restorecon : applique réellement les règles aux fichiers
$ sudo restorecon -Rv /srv/web
```

L'ordre compte : `semanage` met à jour la **base de règles** mais ne change pas les labels existants ; `restorecon` scanne et applique. Un nouvel objet créé hérite automatiquement du contexte d'après son répertoire parent. Pour un relabel massif : `fixfiles`, ou créer `/.autorelabel` (avec `touch`) pour relabéliser tout le filesystem au prochain boot.

**Gérer les booleans.** Les booleans SELinux sont des options de politique activables qui adaptent le comportement sans recompiler :

```bash
$ getsebool -a                          # lister tous les booleans
$ getsebool httpd_can_network_connect   # vérifier un boolean
$ setsebool virt_use_nfs on             # activer (temporaire)
$ sudo setsebool -P virt_use_nfs on     # -P pour permanent
```

**Logs et troubleshooting.** SELinux journalise tout ce qu'il refuse, ce qui sert au debug **et** révèle des attaques (service accédant à un fichier interdit, malware tentant d'élever ses privilèges, attaquant sondant le système). Les refus apparaissent comme messages **AVC (Access Vector Cache)** :

```bash
$ cat /var/log/audit/audit.log         # log principal (messages AVC)
$ journalctl -t AVC                    # via systemd
$ ausearch -m avc -ts recent           # AVC récents
$ sealert -a /var/log/audit/audit.log  # résumés lisibles avec suggestions (setroubleshoot)
```

### AppArmor

**Concepts de base.** AppArmor utilise un modèle MAC **basé sur les chemins** : au lieu de labéliser fichiers et processus, il applique des **profils** selon le chemin des exécutables. Plus simple à comprendre, parfois moins flexible. Un programme est **confiné** (si un profil existe et est chargé) ou **non confiné** (il retombe sur les permissions Unix standard). Un profil définit fichiers accessibles, capabilities autorisées et opérations réseau permises. Deux modes : **enforce** (actions hors profil bloquées et journalisées) et **complain** (violations seulement journalisées, utile pour développer un profil sans interrompre le service).

```bash
$ sudo apt install apparmor-utils    # la suite complète d'outils

$ sudo aa-status                     # statut, profils chargés et leur mode
$ sudo aa-enforce /usr/sbin/sssd     # passer un profil en enforce
$ sudo aa-complain /usr/sbin/sssd    # passer un profil en complain
$ sudo aa-logprof                    # affiner les profils d'après les logs récents
```

Les profils se trouvent dans `/etc/apparmor.d/`, nommés en général d'après le chemin de l'exécutable (`/usr/bin/man`). **`aa-logprof`** est l'outil interactif clé : il lit les refus dans les logs et propose, pour chaque action refusée, de l'autoriser (mise à jour du profil), la refuser explicitement, l'autoriser dans certains modes, éditer manuellement, ou s'abstenir. Exemple où il signale que le daemon CUPS demande la capability `net_admin` (sévérité 8/10) : pour un service d'impression, `net_admin` est probablement inutile, et l'accorder serait risqué.

**Logs et troubleshooting.** Quand AppArmor bloque, il écrit un log de refus :

```bash
$ journalctl -t apparmor
$ grep apparmor /var/log/syslog
$ sudo dmesg | grep DENIED
```

> **Choisir entre SELinux et AppArmor ?** En général c'est ma **distribution** qui choisit, pas moi : SELinux sur RHEL/CentOS/Fedora, AppArmor sur Ubuntu/Debian/SUSE. Je prends SELinux pour un contrôle fin sur du multi-tenant, des environnements entreprise ou gouvernementaux à MAC strict, ou une infra RHEL. Je prends AppArmor pour une création de politique plus facile, des environnements conteneurisés ou de dev. En pratique on change rarement de système MAC après déploiement.

### SELinux et AppArmor en pratique

Ces outils valent surtout intégrés à des systèmes réels. **Je ne les désactive jamais, sauf en dernier recours** : pour diagnostiquer, j'utilise les modes permissive/complain plutôt que de désactiver.

**Adapter et affiner les politiques.** Les distros livrent des politiques pour les services courants (Apache, Nginx, SSH), mais pensées pour les configs par défaut. Si je stocke les fichiers d'un site hors de `/var/www`, SELinux bloque jusqu'à ce que je relabélise le répertoire ou active le bon boolean (`httpd_read_user_content`). Sous AppArmor, un programme accédant à un dossier custom génère un refus en complain mode que je résous avec `aa-logprof`. Même un port non standard ou un plugin peut déclencher un refus MAC. Le workflow central : **démarrer en permissive/complain, observer les logs, ajuster, puis passer en enforce**. Je profile en priorité les applications exposées aux menaces externes (serveurs web, services réseau).

> **Contenir les dégâts et révéler les attaques.** C'est là que le MAC brille. Si un service est compromis, une bonne politique empêche l'attaquant d'accéder à d'autres fichiers, d'élever ses privilèges ou de pivoter. Un serveur web confiné **ne peut pas lire `/etc/shadow` ni lancer un shell, même exploité**. Et les logs générés par ces tentatives bloquées sont des alertes précoces et des indices forensic. C'est exactement pour ça que l'attaquant veut désactiver SELinux/AppArmor en premier, et que mon job est de rendre ça très difficile.

---

## 5. Ressources

**Le Kernel et ses Composants**
- The Linux Kernel Documentation : https://www.kernel.org/doc/html/latest/

**Versioning du Kernel**
- What is Linux kernel live patching? (Red Hat) : https://www.redhat.com/en/topics/linux/what-is-linux-kernel-live-patching
- Understanding and mitigating the Dirty COW Vulnerability (Red Hat) : https://www.redhat.com/en/blog/understanding-and-mitigating-dirty-cow-vulnerability
- Understanding Dirty COW (Thaddeus Pearson) : https://github.com/thaddeuspearson/Understanding_DirtyCOW
- National Vulnerability Database : https://nvd.nist.gov/
- ExploitDB : https://www.exploit-db.com/

**Les Modules Kernel**
- Working with kernel modules (Red Hat Documentation)
- Essential Guide for Securing the Linux Kernel Environment Effectively (Brittany Day)
- Linux rootkits explained (Avigayil Mechtinger)

**SELinux et AppArmor**
- SELinux and RHEL: a technical exploration of security hardening (Red Hat) : https://www.redhat.com/en/blog/selinux-and-rhel-technical-exploration-security-hardening
- Sécuriser Linux simplement avec AppArmor (Stéphane Robert) : https://blog.stephane-robert.info/docs/securiser/durcissement/apparmor/
- Securing Linux with SELinux (or AppArmor) (James Hayden) : https://linuxblog.io/securing-linux-selinux-apparmor/

---

> Fiche de révision personnelle, module Linux System Security, jour 4 (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après les wikis *Linux Foundations*, *Processes and Execution* et *Linux Storage*.
