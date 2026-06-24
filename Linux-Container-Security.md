# Wiki Container Security 

> Module : **Linux System Security** (jour 5)
> Suite de : *Linux Foundations*, *Processes and Execution*, *Linux Storage*, *Linux Kernel*
> Objectif : comprendre comment les conteneurs s'isolent, par quels mécanismes du kernel, et comment durcir Docker pour éviter qu'un conteneur compromis ne prenne le contrôle de l'hôte.

Les conteneurs apportent vitesse et flexibilité, mais aussi une famille de risques bien à eux. Cette page couvre les trois cours du module : les modèles de sécurité (VM contre conteneur, architecture Docker et LXC, menaces et configuration sûre), les mécanismes d'isolation (namespaces, cgroups, user namespaces), et le durcissement (capabilities, seccomp, MAC, volumes).

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour repose sur un fait technique central : **tous les conteneurs d'une machine partagent le même kernel**. Il n'y a pas d'hyperviseur entre eux et l'hôte, juste des barrières définies par configuration et imposées par le kernel. Ces barrières peuvent être serrées ou dangereusement lâches. Tout le travail consiste à les serrer : limiter ce qu'un conteneur voit, ce qu'il peut faire, et ce qu'il peut atteindre.

---

## Sommaire

1. [Les Modèles de Sécurité des Conteneurs](#1-les-modèles-de-sécurité-des-conteneurs)
   - [Machines virtuelles contre conteneurs](#machines-virtuelles-contre-conteneurs)
   - [Docker et LXC](#docker-et-lxc)
   - [Les menaces courantes](#les-menaces-courantes)
   - [Pratiques de configuration sécurisée](#pratiques-de-configuration-sécurisée)
2. [Les Mécanismes d'Isolation](#2-les-mécanismes-disolation)
   - [Les namespaces](#les-namespaces)
   - [Les control groups (cgroups)](#les-control-groups-cgroups)
   - [Les user namespaces](#les-user-namespaces)
   - [Construire une stratégie d'isolation robuste](#construire-une-stratégie-disolation-robuste)
3. [Le Durcissement des Conteneurs](#3-le-durcissement-des-conteneurs)
   - [Les capabilities pour les conteneurs](#les-capabilities-pour-les-conteneurs)
   - [Seccomp](#seccomp)
   - [AppArmor et SELinux pour les conteneurs](#apparmor-et-selinux-pour-les-conteneurs)
   - [Bind mounts et named volumes](#bind-mounts-et-named-volumes)
   - [Checklist de durcissement](#checklist-de-durcissement)
4. [Ressources](#4-ressources)

---

## 1. Les Modèles de Sécurité des Conteneurs

### Machines virtuelles contre conteneurs

VM et conteneurs isolent tous les deux des charges de travail, mais le **niveau et le mécanisme** de cette isolation sont fondamentalement différents.

**Isolation au niveau matériel (virtualisation).** Une VM tourne sur un **hyperviseur** qui émule le matériel et fournit à chaque OS invité son **propre kernel** et ses ressources. C'est une frontière dure entre invité et hôte : même si une VM est compromise, l'attaquant reste cantonné à l'environnement virtualisé, sauf s'il exploite une faille de l'hyperviseur. Cette séparation forte rend les VM attractives pour le multi-tenant (un serveur physique hébergeant des VM pour différents clients). Le revers : une VM est **gourmande en ressources**, chaque instance porte un OS complet, donc le passage à l'échelle est plus lent.

**Isolation au niveau processus (conteneurs).** Un conteneur est isolé au niveau processus via les fonctionnalités kernel **namespaces** et **cgroups**. Tous les conteneurs d'un hôte **partagent le même kernel**, mais chacun a son filesystem isolé (userspace), qui peut contenir une distribution différente (Ubuntu, Alpine). D'où leur légèreté et leur démarrage instantané, mais aussi de nouveaux risques.

> **Le point de sécurité central :** un conteneur offre une isolation **plus forte qu'un simple chroot**, mais **plus faible qu'une VM**. Il n'y a pas de couche hyperviseur, le conteneur dialogue directement avec le kernel de l'hôte via les syscalls. Si une faille existe dans le kernel partagé ou dans le runtime de conteneur, un attaquant peut **s'évader (escape)** et interagir directement avec l'hôte. L'exemple célèbre est la **vulnérabilité runC (CVE-2019-5736)** : un conteneur pouvait écraser le binaire `runc` de l'hôte et obtenir ainsi un accès root sur la machine hôte. Les conteneurs ne sont pas intrinsèquement non sûrs, mais leur couche d'isolation plus fine doit être renforcée délibérément.

### Docker et LXC

Les deux reposent sur les namespaces et cgroups, mais servent des buts différents.

**LXC : conteneurisation système.** LXC se comporte comme un système Linux complet : en démarrant un conteneur LXC, j'obtiens un init complet (systemd), un userland, et la possibilité de faire tourner plusieurs services dans le même conteneur. C'est comme une VM minimale sans hyperviseur. Sa force en sécurité : le support des **conteneurs non privilégiés**, où le root **dans** le conteneur est mappé à un utilisateur non-root sur l'hôte, ce qui réduit drastiquement l'impact d'une évasion. Mais sa flexibilité laisse plus de place aux erreurs : un conteneur autorisé à monter certains filesystems ou à accéder à `/proc` ou `/sys` peut potentiellement s'évader.

**Docker : conteneurisation applicative.** Docker isole **une seule application** et ses dépendances. Chaque conteneur fait typiquement tourner **un processus**, et les orchestrateurs comme Kubernetes supposent ce modèle. Docker tourne comme un **daemon (`dockerd`) avec les privilèges root** et gère les conteneurs via son API REST. D'où un risque clé : **tout utilisateur ayant accès au socket Docker (`/var/run/docker.sock`) contrôle l'hôte entier**, y compris lancer des conteneurs privilégiés ou monter le filesystem racine.

En pratique, Docker est utilisé par les devs et DevOps dans les pipelines CI/CD (vitesse, portabilité). LXC est plutôt utilisé par les sysadmins pour isoler des services longue durée ou simuler des VM. La formation se concentre sur **Docker**, le plus répandu.

### Les menaces courantes

Le risque le plus sérieux est le **container escape** : un processus dans le conteneur accède à l'hôte. Causes possibles : failles kernel (isolation de namespace ou gestion de filesystem défaillante), conteneurs mal configurés avec privilèges élevés, montages dangereux (accès au filesystem hôte), accès au socket Docker.

**Abus de privilèges et de capabilities.** Par défaut, un conteneur Docker tourne en **root à l'intérieur**. Non contraint, ce root peut installer des logiciels, ouvrir des sockets brutes, modifier la config. Un conteneur lancé avec `--privileged` ou doté de capabilities sensibles (comme `CAP_SYS_ADMIN`) gagne un contrôle quasi-root sur l'hôte, ce qui désactive de fait l'isolation.

**Montages et volumes dangereux.** Monter des répertoires hôte dans un conteneur est courant mais souvent mal sécurisé. Un attaquant peut modifier des fichiers de l'hôte via les volumes montés, utiliser `/proc` ou `/sys` pour observer ou manipuler l'hôte, ou récupérer des secrets stockés dans des répertoires exposés. Monter `/`, `/var/run` ou `/dev` peut être catastrophique.

**Exposition de l'API et du daemon.** Si les API de gestion sont exposées au réseau, un attaquant peut démarrer des conteneurs privilégiés, monter des volumes hôte, ou accéder à des secrets. Le socket Docker `/var/run/docker.sock` en est l'exemple parfait : tout processus y ayant accès contrôle l'hôte en root.

### Pratiques de configuration sécurisée

Avant toute mise en production, j'établis une base sûre : minimiser la surface d'attaque, imposer des restrictions, ne lancer que des charges de confiance.

**Utiliser des images de confiance.** Un conteneur n'est aussi sûr que l'image dont il vient. Les risques : télécharger des images non vérifiées de registres publics, utiliser des images de base obsolètes, inclure des secrets dans les couches d'image. Les attaquants uploadent parfois des images malveillantes (backdoors, cryptominers) sur les registres publics. Je dois donc utiliser des images de base officielles ou validées en interne, et **épingler une version exacte** plutôt que `:latest` :

```dockerfile
FROM ubuntu:22.04
```

Je scanne régulièrement mes images avec **Trivy**, **Grype** ou **Docker Scout** :

```bash
$ docker scout cves ubuntu:22.04
```

Et je peux vérifier l'intégrité et l'authenticité avec des signatures cryptographiques (**Sigstore**, **Notation**).

**Tourner en non-root.** Beaucoup de conteneurs tournent en root par défaut. Même si ce root n'est pas celui de l'hôte par défaut, en cas d'évasion il peut s'y mapper directement. Par moindre privilège, j'évite root :

```bash
# Au lancement (l'image doit fournir l'utilisateur)
$ docker run --rm --user guest alpine id

# Ou directement dans le Dockerfile
USER appuser
```

**Éviter les conteneurs privilégiés.** Le flag `--privileged` donne un accès total à tous les périphériques de l'hôte, toutes les capabilities, et les opérations kernel : il **désactive l'isolation**. À proscrire sauf environnement contrôlé et air-gapped. Si un conteneur a besoin d'une permission précise, j'utilise `--cap-add` pour cette seule capability, et je largue le reste avec `--cap-drop=ALL` :

```bash
$ docker run --rm --cap-drop=ALL alpine chown nobody:nobody /tmp
chown: /tmp: Operation not permitted
```

J'impose des défauts plus stricts avec `--security-opt` : `no-new-privileges` (empêche un processus de gagner des privilèges même via un binaire setuid), `apparmor=profil`, `label:type:container_t` (SELinux), et `seccomp=default.json` (filtrage des syscalls dangereux).

**Filesystem en lecture seule et montages minimaux.** Par défaut, un conteneur peut écrire partout dans son filesystem, ce qu'un attaquant peut abuser (altérer des binaires, effacer des logs). Le flag `--read-only` bloque toute écriture, forçant l'usage de volumes ou de tmpfs pour ce qui doit être écrit :

```bash
$ docker run --rm --read-only -v /home/kali/data:/data alpine sh -c 'touch /data/test.txt'
```

J'évite de monter les répertoires critiques (`/`, `/etc`, `/var/run/docker.sock`, `/home`, `/dev`) et je préfère des points de montage minimaux, en lecture seule avec `:ro` quand c'est possible. **Je traite un volume monté comme une extension de la frontière de confiance du conteneur.**

**Minimiser les ports exposés.** Je ne publie un port (`-p 80:80`) que si c'est nécessaire. Pour un conteneur interne, je le garde sur un **réseau Docker défini par l'utilisateur** plutôt que le bridge par défaut, ce qui segmente le trafic : deux conteneurs sur des réseaux différents ne peuvent pas se joindre sans règle explicite.

**Restreindre les variables d'environnement.** Pratiques mais elles fuient des données sensibles. J'évite de mettre des secrets dans `-e` ou le Dockerfile (n'importe qui avec accès au processus, aux logs ou à `docker inspect` les récupère). J'utilise plutôt un gestionnaire de secrets (Docker Swarm secrets, Vault, AWS Secrets Manager) ou des volumes en lecture seule.

**Définir des limites de ressources.** Par défaut, un conteneur accède sans limite au CPU, à la mémoire et aux I/O de l'hôte. Un conteneur qui consomme trop, par accident ou volontairement, peut dégrader ou crasher l'hôte. Je fixe `--memory`, `--cpus`, `--pids-limit` selon la charge attendue.

---

## 2. Les Mécanismes d'Isolation

Quand Docker lance un conteneur, il monte un environnement sandboxé avec des fonctionnalités kernel. Ces barrières ne sont **pas absolues** : elles sont définies par configuration et imposées par le kernel, donc serrées ou dangereusement lâches. Docker applique trois familles : les **namespaces** (ce qu'un conteneur voit), les **cgroups** (ce qu'il peut utiliser), et optionnellement les **user namespaces** (qui il est).

### Les namespaces

Les namespaces sont des structures kernel qui contrôlent **ce qu'un processus peut voir**. Quand un namespace est créé, le kernel monte une nouvelle instance d'un contexte de ressource (nouvelle table de processus, nouvelle pile réseau). Chaque processus référence les namespaces auxquels il appartient dans sa `task_struct`. Au démarrage d'un conteneur, Docker utilise les syscalls **`clone()`** ou **`unshare()`** avec des flags précis (`CLONE_NEWNS` pour le mount, `CLONE_NEWPID` pour le PID, etc.). `clone()` est une version plus générale et puissante de `fork()`.

Les principaux namespaces :

**PID** isole l'espace des identifiants de processus. Un conteneur avec son propre namespace PID ne voit que ses processus, à partir de PID 1. Il ne peut ni tracer, ni tuer, ni monitorer les processus extérieurs (mais l'hôte, lui, peut inspecter ceux du conteneur). Docker en assigne un nouveau par défaut.

```bash
# Conteneur isolé : il ne voit que lui-même
$ docker run --rm alpine ps
PID   USER     TIME  COMMAND
    1 root      0:00 ps

# Avec --pid=host : /proc expose toute la table des processus de l'hôte
$ docker run --rm --pid=host alpine ps
    1 root      0:06 {systemd} /sbin/init splash
    2 root      0:00 [kthreadd]
    ...
```

> **Côté sécu :** `--pid=host` partage l'arbre de processus de l'hôte. Un attaquant dans le conteneur peut alors lire `/proc` et inspecter tous les processus hôte, par exemple pour identifier des services vulnérables.

**NET** donne à chaque conteneur sa propre pile réseau (interfaces, IP, tables de routage, ports). Par défaut, Docker connecte les conteneurs à un bridge virtuel (`docker0`) via des paires veth, avec NAT vers l'extérieur. Avec un namespace dédié, un conteneur ne peut pas sniffer le trafic des autres. **`--network=host`** désactive cette isolation (le conteneur utilise directement les interfaces de l'hôte), ce qui ouvre la porte au monitoring passif ou à la manipulation réseau depuis le conteneur.

**MNT** isole la vue du filesystem : chaque conteneur a sa propre racine, ses montages. C'est ainsi que Docker fournit une vue lecture-écriture par-dessus une image en lecture seule (overlay). Le **bind-mount** d'un répertoire hôte peut percer cette isolation (`/var/run/docker.sock`, `/etc`, `/`). Les modes de **propagation de montage** comptent :

| Mode | Comportement |
|---|---|
| **private** (défaut Docker) | les changements de montage ne se propagent pas entre namespaces |
| **shared** | propagation dans les deux sens, **risqué** : un montage dans le conteneur peut apparaître sur l'hôte |
| **slave** | propagation hôte vers conteneur seulement |

**IPC** contrôle l'accès aux mécanismes de communication inter-processus (System V IPC, et POSIX IPC souvent sous `/dev/shm`). Sans namespace IPC, tous les processus du système peuvent voir et utiliser les mêmes segments de mémoire partagée, y compris entre conteneurs. `--ipc=host` donne accès aux segments de l'hôte (fuite ou interférence de données).

**UTS** isole le hostname et le nom de domaine NIS. Chaque conteneur peut fixer son propre hostname (`--hostname`). Moins critique en sécurité que PID ou NET, mais avec `--uts=host`, changer le hostname dans le conteneur le change pour l'hôte entier.

> **L'évasion de namespace (namespace escape)** survient quand un processus dans un namespace parvient à affecter des ressources extérieures (hôte, autres conteneurs). Elle repose en général sur : une **faille kernel** (ex : CVE-2022-0185), une **mauvaise configuration** (`--privileged`, partage de namespaces sensibles `--pid=host`/`--net=host`, montage de `/proc` ou `/sys` sans restriction), ou l'**absence de user namespaces** (root conteneur = root hôte rend l'évasion bien plus facile). Rare en config par défaut, plus probable quand le conteneur est sur-privilégié.

### Les control groups (cgroups)

Les cgroups limitent, monitorent et isolent **l'usage des ressources** d'un groupe de processus : temps CPU, mémoire, I/O disque. Chaque conteneur Docker reçoit son propre jeu de cgroups, imposé au niveau kernel, donc un conteneur ne peut pas dépasser ses bornes même s'il déraille. Deux versions existent (v1 et v2, cette dernière offrant une hiérarchie unifiée).

> **Point important :** par défaut, Docker n'applique **pas** de contrainte stricte. La création du cgroup donne à Docker la *possibilité* d'imposer des limites, mais les limites elles-mêmes sont **opt-in**. Sans configuration, un conteneur peut consommer autant que l'hôte le permet.

Les ressources contrôlables :

| Ressource | Flags Docker |
|---|---|
| **CPU** | `--cpu-shares` (priorité relative), `--cpus="1.5"` (quota dur en cœurs) |
| **Mémoire** | `--memory` (limite dure, le kernel tue le processus si dépassée), `--memory-swap` (RAM+swap), `--memory-reservation` (limite souple) |
| **PIDs** | `--pids-limit` (anti fork bomb) |
| **Block I/O** | `--device-read-bps`/`--device-write-bps` (débit), `--device-read-iops`/`--device-write-iops` (opérations/s) |

Pour observer et vérifier :

```bash
$ docker stats                 # usage temps réel (CPU, mémoire, I/O) de tous les conteneurs
$ docker inspect <id>          # voir les contraintes sous HostConfig (Memory, CpuQuota, PidsLimit...)

# Démonstration : un dd sans limite prend 100% du CPU
$ docker run -d --rm alpine dd if=/dev/zero of=/dev/null
# Avec --cpus="0.5", il est plafonné à 50%
$ docker run -d --rm --cpus="0.5" alpine dd if=/dev/zero of=/dev/null
```

### Les user namespaces

Contrairement aux autres namespaces qui isolent des ressources, le **user namespace remappe les UID/GID** du conteneur vers d'autres identifiants (en général non privilégiés) sur l'hôte. Un processus peut être root **dans** le conteneur tout en étant un simple utilisateur non-root du **point de vue de l'hôte**.

```bash
# Sans user namespace : le processus du conteneur est root sur l'hôte
$ docker run -d --rm alpine sleep 300
$ ps aux | grep sleep
root     1372970  ...  sleep 300
```

Avec les user namespaces activés, Docker mappe par exemple l'UID 0 (root) du conteneur vers l'UID 100000 (non-root) de l'hôte. Même si le processus se croit root, il ne peut pas faire d'opération privilégiée sur l'hôte. **Cela casse une hypothèse fondamentale sur laquelle les attaquants comptent : root dans le conteneur n'égale plus root sur l'hôte.**

Docker ne les active **pas** par défaut (compatibilité, simplicité). Pour les activer, j'édite `/etc/docker/daemon.json` :

```json
{
  "userns-remap": "default"
}
```

Puis `sudo systemctl restart docker`, et je vérifie avec `docker info | grep userns`. Le même `sleep` tourne alors sous un UID hôte non-root (ex : 165536), tout en restant root **dans** le conteneur.

> **Bénéfices et compromis.** Bénéfice majeur : une évasion donne à l'attaquant un accès **non-root** à l'hôte, ce qui réduit l'impact ; et même en montant des chemins hôte, le conteneur ne peut pas les modifier sans permission de l'UID mappé. Crucial en CI/CD et multi-tenant où du code non fiable tourne. Compromis : certaines applications cassent si elles attendent un vrai root, et la propriété des fichiers devient confuse avec les bind mounts (les mappings UID/GID ne se reportent pas sans config). D'où une adoption encore limitée.

### Construire une stratégie d'isolation robuste

Aucun mécanisme ne suffit seul. L'isolation robuste vient de la **superposition** de ces outils, configurés délibérément, en évitant les défauts trop permissifs de Docker (root par défaut, user namespaces désactivés, bind mounts exposant l'hôte). Concrètement : placer les conteneurs dans des namespaces PID/NET/MNT/IPC séparés, activer le remapping user namespace, appliquer des limites cgroup (CPU, mémoire, PIDs), isoler selon le rôle et le niveau de confiance, utiliser des réseaux séparés, et ne monter que le strict nécessaire.

---

## 3. Le Durcissement des Conteneurs

L'isolation seule ne suffit pas. Un conteneur bien isolé reste dangereux s'il a trop de privilèges. Cette partie verrouille le conteneur **de l'intérieur** : je limite ce qu'il a le droit de faire, pas seulement ce qu'il peut voir. Un conteneur n'est qu'un processus, namespacé et restreint, mais qui tourne quand même sous le kernel Linux.

### Les capabilities pour les conteneurs

Les capabilities découpent l'ancien "accès root" en unités de privilège distinctes. Beaucoup d'exploits de conteneur ne reposent pas sur l'UID 0, mais sur la **présence de capabilities spécifiques** qui permettent de dépasser les frontières. Docker tourne avec un jeu par défaut **réduit**, mais qui inclut encore plus que ce dont la plupart des applications ont besoin :

| Capability | Risque |
|---|---|
| `CAP_CHOWN` | changer les UID/GID de fichiers, dangereux sur des fichiers hôte |
| `CAP_DAC_OVERRIDE`, `CAP_FOWNER` | contourner les vérifications de permissions |
| `CAP_NET_RAW` | envoyer des paquets bruts (sniff ou spoof réseau) |
| `CAP_SYS_CHROOT` | changer la racine, pour brouiller ou s'évader d'un chroot |
| `CAP_KILL` | envoyer des signaux à n'importe quel processus |

Pour inspecter les capabilities d'un conteneur :

```bash
$ docker inspect --format '{{.State.Pid}}' <nom>   # récupérer le PID
$ cat /proc/<pid>/status | grep Cap                # CapEff = capabilities effectives
$ capsh --decode=00000000a80425fb                  # décoder le masque
```

Je réduis la surface avec `--cap-drop`. La base la plus sûre : tout larguer puis ré-ajouter seulement le nécessaire :

```bash
# Sans capabilities, chown échoue
$ docker run --cap-drop=ALL alpine chown nobody /tmp
chown: /tmp: Operation not permitted

# On ré-ajoute uniquement CAP_CHOWN
$ docker run --cap-drop=ALL --cap-add=CAP_CHOWN alpine chown nobody /tmp
```

La plupart des conteneurs (contenu statique, API, jobs batch) n'ont besoin d'aucun privilège supplémentaire.

### Seccomp

**Seccomp (secure computing mode)** filtre **quels syscalls** un processus peut utiliser. Comme les syscalls sont l'interface entre les applications et le kernel, en bloquer les dangereux réduit drastiquement ce qu'un conteneur compromis peut faire. Docker applique un **profil seccomp par défaut** à tous les conteneurs (sauf désactivation), qui bloque une quarantaine de syscalls rarement utiles mais souvent exploités, comme `keyctl`, `unshare` et `mount`, présents dans d'anciennes vulnérabilités d'évasion. Il n'est pas recommandé de le modifier.

```bash
# Vérifier que seccomp est actif dans le conteneur (2 = filtre actif)
$ docker run --rm alpine cat /proc/self/status | grep Seccomp
Seccomp:	2

# Seccomp bloque unshare (création de nouveaux namespaces)
$ docker run --rm alpine unshare
unshare: unshare(0x20000): Operation not permitted

# La preuve : sans seccomp, la commande passe
$ docker run --rm --security-opt seccomp=unconfined alpine unshare
```

### AppArmor et SELinux pour les conteneurs

Même avec namespaces, cgroups, capabilities et seccomp, un risque demeure : si un processus accède à quelque chose de sensible (un volume hôte), il peut quand même l'utiliser. C'est le rôle du **MAC**.

> **Prérequis crucial :** comme les conteneurs Docker tournent sur le kernel de l'hôte (pas sur une VM séparée), **AppArmor et SELinux doivent être activés et configurés sur l'hôte** pour que leur protection s'applique. Construire des conteneurs durcis et les déployer sur un hôte non confiné fait perdre tout le bénéfice du MAC. Le durcissement au niveau hôte est un prérequis.

Pour **AppArmor**, Docker applique automatiquement un profil `docker-default` (sur les conteneurs, pas sur le daemon) sauf override. Pour **SELinux**, les processus de conteneur sont lancés avec un label confiné `container_t`, et les fichiers du conteneur sont labellisés `container_file_t`. La règle de politique dit en substance que les processus `container_t` ne peuvent lire/écrire/exécuter que des fichiers `container_file_t`. Si un processus s'évade et tente d'écrire sur l'hôte, le kernel **refuse**. Même les profils par défaut offrent une protection réelle.

### Bind mounts et named volumes

Les volumes et bind mounts laissent un conteneur persister des données, accéder à des logs, partager des fichiers. Mais ils sont l'un des moyens les plus courants d'évasion, surtout quand un chemin hôte sensible est monté sans restriction. Un **bind mount** donne un accès direct à un fichier ou répertoire de l'hôte :

```bash
$ docker run --rm -v /etc:/mnt alpine sh -c 'ls /mnt'
```

Le conteneur peut alors lire et potentiellement écrire dans `/etc`, un risque majeur s'il tourne en root ou garde des capabilities dangereuses. Un attaquant dans un conteneur cherche les volumes montés pour : accéder ou modifier les configs hôte, injecter de la persistance (`.bashrc`, cronjobs), chercher des identifiants dans les logs ou les `.env`, créer des périphériques si `CAP_MKNOD` est présent.

Je préfère les **named volumes**, une ressource de stockage gérée par Docker plutôt qu'un chemin hôte direct :

```bash
$ docker volume create mydata
$ docker run -v mydata:/data alpine
```

Docker les stocke sous `/var/lib/docker/volumes/`. Avantages : pas d'exposition accidentelle de répertoires hôte sensibles, pas de permissions ou fichiers risqués hérités de l'hôte, indépendance vis-à-vis de la structure de répertoires de l'hôte, et gestion via la CLI Docker.

> **La sécurité du socket Docker.** `/var/run/docker.sock` est l'endpoint de l'API Docker. Tout processus y ayant accès peut créer des conteneurs privilégiés, monter le filesystem hôte, accéder aux données des autres conteneurs, bref **obtenir root sur l'hôte**. C'est parfois utile à monter pour du CI/CD ou du monitoring, mais à éviter autant que possible, et **jamais en production**.

### Checklist de durcissement

Durcir un conteneur, c'est limiter ce qu'il voit, ce qu'il fait, et ce qu'il atteint. Ma checklist pratique :

**Larguer les privilèges** : tourner en non-root, `--cap-drop=ALL` puis n'ajouter que le nécessaire.

**Restreindre les syscalls** : garder le profil seccomp par défaut, voire un profil custom plus strict.

**Appliquer le MAC** : AppArmor (Ubuntu) ou SELinux (Red Hat), ne pas désactiver avec `--security-opt`.

**Limiter le risque des volumes** : préférer les named volumes aux bind mounts, monter les chemins sensibles en `:ro`, éviter de monter le socket Docker ou `/proc`, `/sys`.

**Options de runtime** : `--read-only` si aucune écriture nécessaire, `--no-new-privileges` contre l'élévation, limites `--memory`/`--cpus`/`--pids-limit`.

**Images minimales** : éviter les images d'OS complètes, utiliser distroless ou scratch pour les applications statiques.

> Chaque case non cochée doit être un **choix conscient**, pas un oubli. Tous les conteneurs n'ont pas besoin de toutes les restrictions, mais je dois savoir pourquoi je m'en passe.

---

## 4. Ressources

**Les Modèles de Sécurité**
- Docker Security Deep Dive (Docker, YouTube) : https://www.youtube.com/watch?v=tL4IYSKu7ZU
- Docker Security: 5 Risks and 5 Best Practices (Tigera) : https://www.tigera.io/learn/guides/container-security-best-practices/docker-security/
- Docker Security Best Practices (Thomas Segura, GitGuardian) : https://blog.gitguardian.com/how-to-improve-your-docker-containers-security-cheat-sheet/
- runC CVE-2019-5736 (Unit 42) : https://unit42.paloaltonetworks.com/breaking-docker-via-runc-explaining-cve-2019-5736/

**Les Mécanismes d'Isolation**
- How to Use Docker Namespaces to Isolate Containers (Christoph Berger) : https://earthly.dev/blog/namespaces-and-containers-in-depth/
- Isolate containers with a user namespace (Docker docs) : https://docs.docker.com/engine/security/userns-remap/

**Le Durcissement**
- Seccomp Security Profiles for Docker (Docker docs) : https://docs.docker.com/engine/security/seccomp/
- SELinux for Containers (Alex Rhea) : https://www.arhea.net/posts/2020-04-28-selinux-for-containers/

---

> Fiche de révision personnelle, module Linux System Security, jour 5 (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après les wikis *Linux Foundations*, *Processes and Execution*, *Linux Storage* et *Linux Kernel*.
