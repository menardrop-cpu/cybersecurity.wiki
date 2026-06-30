# Cours : Le noyau Apple (XNU), architecture et sécurité

> Mon cours de référence sur le noyau d'Apple. Objectif : comprendre comment XNU est construit (Mach, BSD, IOKit), comment il démarre et protège le système, et où se situe sa surface d'attaque. Périmètre : XNU commun à macOS et iOS, avec les différences de plateforme.

Dernière mise à jour : 30 juin 2026.

---

## 1. Cadrage : Darwin, XNU, et le reste

Avant tout, je remets les noms à leur place car ils se confondent vite.

- **Darwin** : le système d'exploitation open-source à la base de macOS, iOS, iPadOS, watchOS, tvOS et visionOS. C'est la fondation, sans l'interface graphique propriétaire.
- **XNU** : le noyau de Darwin. L'acronyme signifie "X is Not Unix". C'est le cœur que j'étudie ici. Son code source est partiellement publié par Apple, ce qui en fait un objet d'étude rare pour un système commercial.
- **Au-dessus** : les frameworks (Cocoa, UIKit), les services et l'UI, qui ne sont pas dans le noyau.

Le noyau, c'est la couche qui s'exécute en mode privilégié (ring 0 sur le processeur). Il a le contrôle total du matériel et de la mémoire. Tout le reste, les applications, tourne en mode utilisateur, isolé et sans accès direct au matériel. Cette frontière entre mode noyau et mode utilisateur est la ligne que toute la sécurité cherche à défendre.

---

## 2. Vue d'ensemble : un noyau hybride

XNU n'est ni un microkernel pur ni un noyau monolithique classique. C'est un **noyau hybride** qui assemble trois briques :

1. **Mach** : le cœur de bas niveau (gestion mémoire, ordonnancement des threads, communication entre processus). Origine : microkernel développé à Carnegie Mellon.
2. **BSD** : la couche Unix par-dessus Mach (appels POSIX, processus, système de fichiers, réseau, sécurité). Origine : FreeBSD.
3. **IOKit** : le framework objet en C++ pour écrire les pilotes de périphériques.

Le pari de ce design : obtenir la modularité et l'isolation des fautes d'un microkernel, tout en gardant les performances d'un noyau monolithique. En pratique, Mach et BSD tournent dans le même espace d'adressage noyau, donc XNU est plus monolithique qu'il n'en a l'air. Le terme "microkernel" décrit l'héritage de Mach, pas une isolation stricte des composants.

---

## 3. Mach : le socle de bas niveau

Mach fournit les abstractions les plus fondamentales. Je dois les maîtriser car la sécurité d'iOS et de macOS repose largement dessus.

### 3.1 Tâches et threads

Une **tâche** (task) est un conteneur de ressources : un espace d'adressage virtuel, un ensemble de droits, et un ou plusieurs threads. Un **thread** est l'unité d'exécution ordonnançable. La tâche ne s'exécute pas, ses threads s'exécutent.

### 3.2 Les ports Mach et l'IPC

C'est le concept central de Mach. Un **port Mach** est une file de messages unidirectionnelle gérée par le noyau, qui sert de canal de communication entre tâches. On ne communique pas en accédant directement à un port, mais en détenant un **droit** (port right) sur ce port : droit d'envoi, droit de réception.

Le modèle de sécurité de Mach repose entièrement sur ces droits de port : posséder un droit d'envoi sur un port, c'est avoir la permission de parler au service qu'il représente. C'est une logique de capacités (capability-based security). Le noyau lui-même est accessible via des ports spéciaux. Détenir le port d'une tâche (task port), c'est pouvoir lire et écrire sa mémoire et manipuler ses threads, ce qui en fait une cible de choix en exploitation.

### 3.3 Mémoire virtuelle et ordonnancement

Mach gère la **mémoire virtuelle** : chaque tâche voit un espace d'adressage isolé, et le noyau fait le lien avec la mémoire physique via la couche **pmap** (dépendante de l'architecture matérielle). Il gère aussi l'**ordonnancement** des threads sur les cœurs du processeur, avec des priorités.

---

## 4. BSD : la couche Unix

Par-dessus Mach, la couche BSD apporte tout ce qui rend le système utilisable comme un Unix.

- **Appels système POSIX** : open, read, write, fork, exec. C'est l'API standard que les programmes utilisent.
- **Gestion des processus** : la notion de processus Unix (PID), les signaux, les utilisateurs et groupes.
- **VFS (Virtual File System)** : la couche d'abstraction des systèmes de fichiers (APFS aujourd'hui, HFS+ historiquement).
- **Pile réseau** : TCP/IP, sockets.
- **Sécurité** : les permissions Unix classiques (propriétaire, groupe, autres), les ACL, et surtout le **MAC Framework** (Mandatory Access Control), point d'ancrage du sandboxing (section 9).

### 4.1 Le pont Mach et BSD

Point d'architecture essentiel à comprendre : chaque processus BSD est associé à une tâche Mach. Le processus que je vois avec un PID Unix correspond, en interne, à une task Mach contenant ses threads. Les deux modèles de sécurité coexistent : BSD raisonne en termes de propriété de processus (qui possède quoi), Mach raisonne en termes de droits de port (qui peut parler à quoi). Un attaquant doit composer avec les deux.

---

## 5. IOKit : les pilotes de périphériques

**IOKit** est le framework orienté objet, écrit dans un sous-ensemble du C++, qui sert à développer les pilotes (drivers). Il gère la détection du matériel (plug-and-play), la gestion de l'alimentation, et expose une hiérarchie d'objets représentant les périphériques.

Du point de vue sécurité, IOKit est historiquement le plus gros pourvoyeur de vulnérabilités noyau. Raisons : beaucoup de code, écrit par des tiers ou pour du matériel varié, exposé à l'espace utilisateur via des interfaces (les user clients) qu'une application peut appeler. Une faille dans un driver IOKit donne souvent un accès direct au noyau.

Apple pousse depuis plusieurs années à sortir les drivers du noyau : les anciens **kexts** (kernel extensions, chargés dans le noyau, donc dangereux) sont remplacés par **DriverKit** et les **System Extensions**, qui exécutent le code de pilote en espace utilisateur, isolé. Sur iOS, le chargement de kexts tiers n'a jamais été permis. Sur macOS Apple Silicon, charger un kext exige d'abaisser le niveau de sécurité au démarrage, ce qui est un signal fort.

---

## 6. La chaîne de démarrage et l'intégrité

La sécurité du noyau commence avant son exécution, dans la chaîne de boot. Je la décris car elle conditionne tout le reste : un noyau ne peut être de confiance que si tout ce qui l'a chargé l'est aussi.

Le principe est le **secure boot** par chaîne de confiance. Chaque maillon vérifie cryptographiquement la signature du maillon suivant avant de lui passer la main.

1. **Boot ROM** : code immuable gravé dans le silicium, racine de confiance matérielle. Il vérifie et lance l'étape suivante.
2. **iBoot / LLB** : le ou les bootloaders, qui vérifient le noyau.
3. **Noyau XNU** : chargé seulement si sa signature est valide.

Sur macOS moderne, le système tourne depuis un **Signed System Volume (SSV)** : un volume système scellé cryptographiquement, dont l'intégrité est vérifiée en continu. Toute modification non autorisée du système le casse, par construction.

À côté du processeur principal, le **Secure Enclave (SEP)** est un coprocesseur isolé avec son propre micro-noyau. Il gère les secrets cryptographiques (clés, biométrie Touch ID / Face ID) sans jamais les exposer au noyau principal. Même un noyau compromis n'accède pas directement aux clés gardées par le SEP.

---

## 7. Mémoire et appels système : comment on entre dans le noyau

### 7.1 La transition utilisateur vers noyau

Une application en mode utilisateur ne peut pas toucher au matériel. Pour demander un service au noyau, elle déclenche une **interruption logicielle** (une instruction spéciale du processeur) qui fait basculer le CPU en mode noyau à un point d'entrée contrôlé. XNU a deux familles d'appels :

- **Les appels système BSD** : les syscalls Unix classiques (numérotés positivement).
- **Les Mach traps** : les appels au cœur Mach (numérotés négativement), pour manipuler ports, tâches et mémoire.

Cette double porte d'entrée est une particularité de XNU et une zone d'audit privilégiée pour un chercheur en sécurité, car chaque point d'entrée qui reçoit des données de l'espace utilisateur est un endroit où une validation peut manquer.

### 7.2 Allocation mémoire noyau

Le noyau gère sa propre mémoire avec un allocateur par **zones** (zalloc) : des objets de même type sont regroupés dans des zones dédiées. Beaucoup de techniques d'exploitation noyau consistent justement à manipuler la disposition de ces zones (heap grooming) pour placer des objets contrôlés à côté d'un objet vulnérable. Apple a durci l'allocateur (zones isolées, gardes) précisément pour casser ces techniques.

---

## 8. Architecture de sécurité : les défenses logicielles

Je détaille ici l'empilement de protections. La logique d'ensemble est la **défense en profondeur** : chaque couche suppose que la précédente peut tomber.

### 8.1 Signature de code et AMFI

Tout code exécutable doit être **signé** cryptographiquement. **AMFI** (AppleMobileFileIntegrity) est le composant noyau qui applique cette politique : il refuse d'exécuter du code non signé ou dont la signature est invalide. Sur iOS, la règle est stricte : pas de code non signé, point. C'est le fondement qui rend le jailbreak nécessaire pour exécuter du code arbitraire.

### 8.2 Les entitlements

Les **entitlements** sont des droits déclarés dans la signature d'un binaire, qui autorisent des capacités précises (accéder à tel service, sortir du sandbox sur tel point). Le noyau et les services vérifient ces entitlements avant d'accorder un accès. C'est une autorisation à granularité fine, ancrée dans la signature donc infalsifiable sans casser la signature.

### 8.3 Le sandbox

Le **sandbox** confine chaque application à un ensemble minimal de ressources (fichiers, réseau, IPC) défini par un profil. Techniquement, il s'appuie sur le **MAC Framework** de BSD : des hooks placés à des points sensibles du noyau interrogent la politique avant d'autoriser une action. Une app compromise reste, en principe, enfermée dans son bac à sable, ce qui limite l'impact d'une faille applicative.

### 8.4 SIP (System Integrity Protection), spécifique macOS

**SIP** (aussi appelé "rootless") protège les fichiers et processus système même de l'utilisateur root. Sur un Mac, être root ne suffit plus à modifier le système : SIP empêche l'écriture dans les zones protégées, le chargement de code non approuvé et l'attachement de débogueur aux processus système. iOS n'a pas besoin d'un SIP nommé car son modèle est verrouillé par défaut, plus restrictif encore.

### 8.5 KASLR

Le **KASLR** (Kernel Address Space Layout Randomization) randomise l'emplacement du noyau en mémoire à chaque démarrage. Un attaquant qui ne connaît pas les adresses ne peut pas viser directement ses cibles. Casser le KASLR (obtenir une fuite d'adresse) est donc une étape quasi obligatoire de toute exploitation noyau moderne.

---

## 9. Les protections matérielles d'Apple Silicon

C'est là qu'Apple a pris une avance notable, en ancrant des protections dans le silicium plutôt que dans le seul logiciel. Un noyau compromis ne peut pas désactiver ce que le matériel impose.

### 9.1 PAC (Pointer Authentication Codes)

**PAC** signe cryptographiquement les pointeurs sensibles (adresses de retour, pointeurs de fonction) avec des clés secrètes de 128 bits gérées par le matériel. Avant d'utiliser un pointeur, le processeur vérifie sa signature. Conséquence directe : un attaquant qui écrase un pointeur ne peut plus le remplacer par une valeur arbitraire valide, ce qui neutralise une large classe d'attaques par corruption mémoire (ROP, détournement de flux de contrôle).

### 9.2 De KTRR/KPP à PPL, puis SPTM et TXM

Apple a fait évoluer la protection de l'intégrité du code et des tables de pages noyau par générations successives :

- **KPP** (Kernel Patch Protection) puis **KTRR** (Kernel Text Read-only Region) : rendent le code du noyau en lecture seule après le boot. Un noyau ne peut plus se modifier lui-même. Un "KTRR bypass" vise précisément à rerendre cette mémoire inscriptible.
- **PPL** (Page Protection Layer) : une couche logicielle plus privilégiée que le noyau, qui contrôle les tables de pages pour garantir que seul du code signé reste exécutable, même si le noyau tombe.
- **SPTM** (Secure Page Table Monitor) et **TXM** (Trusted Execution Monitor) : sur les SoC A15 et M2 et plus récents, ils remplacent PPL. Ils s'appuient sur de nouvelles primitives silicium et offrent une surface d'attaque plus petite, sans dépendre de la confiance dans le noyau, y compris pendant le boot précoce. Ils protègent l'intégrité des tables de pages et des régions de code protégées contre un noyau compromis.

### 9.3 Exclaves

Évolution récente : les **exclaves** sont des environnements d'exécution isolés du noyau principal, conçus pour que même un noyau totalement compromis n'accède pas à certaines ressources critiques. C'est la continuation de la même idée directrice : ne plus faire du noyau le sommet unique de la confiance, mais le surveiller depuis une couche encore plus privilégiée.

### 9.4 Secure Enclave, rappel

Le SEP (section 6) complète l'ensemble côté secrets. La philosophie générale d'Apple Silicon est claire : compartimenter, et placer les protections les plus fortes hors de portée du noyau.

---

## 10. macOS contre iOS : les différences clés

Le noyau est commun, mais la politique de sécurité diffère selon la plateforme.

| Aspect | macOS | iOS |
|---|---|---|
| Modèle d'ouverture | Plus ouvert, l'utilisateur peut abaisser certaines protections | Verrouillé par défaut, pas de réglage utilisateur |
| Code non signé | Possible avec autorisation (Gatekeeper, notarisation) | Interdit, sauf jailbreak |
| Pilotes tiers | Kexts (en voie de disparition) puis DriverKit | Aucun pilote tiers |
| SIP | Présent et désactivable en Recovery | Modèle équivalent intégré, non désactivable |
| Volume système | Signed System Volume scellé | Scellé également |
| Niveau de sécurité au boot | Réglable (Full / Reduced / Permissive) | Non réglable |

La logique : macOS est un poste de travail, il doit laisser une marge à l'utilisateur avancé (développeur, administrateur), d'où des protections désactivables au prix d'avertissements. iOS est un appareil grand public verrouillé, où aucune dérogation utilisateur n'est prévue, ce qui explique pourquoi y exécuter du code arbitraire passe nécessairement par l'exploitation (jailbreak).

---

## 11. Surface d'attaque et exploitation (mon axe cyber)

### 11.1 Pourquoi le noyau est la cible ultime

Le noyau s'exécute en ring 0. Le compromettre, c'est obtenir le contrôle total : lire et écrire toute la mémoire, contourner le sandbox, désactiver les protections logicielles. En sécurité offensive comme défensive, l'élévation de privilège vers le noyau (kernel LPE) est le Graal, souvent le second étage d'une chaîne après une compromission applicative.

### 11.2 Les principaux vecteurs

- **Drivers IOKit** : les user clients exposent une grande surface appelable depuis l'espace utilisateur. Historiquement la première source de CVE noyau.
- **Mach IPC** : les bugs dans la gestion des ports et des messages (confusion de droits, use-after-free sur des objets Mach) sont une voie classique, notamment l'obtention illégitime d'un task port.
- **Appels système** : tout point d'entrée (BSD syscall ou Mach trap) qui valide mal une entrée utilisateur (taille, pointeur, état).
- **Corruption mémoire** : use-after-free, débordement de tas dans les zones noyau, manipulés par heap grooming.

### 11.3 Comment les mitigations changent le jeu

Chaque protection de ce cours est une barrière à franchir pour exploiter. Le KASLR force à obtenir une fuite d'adresse. PAC casse le détournement de pointeurs. SPTM et KTRR empêchent de patcher le noyau même après l'avoir compromis. SIP et le sandbox limitent ce qu'on atteint depuis une app. Résultat concret : une exploitation noyau fiable sur Apple Silicon récent demande aujourd'hui d'enchaîner plusieurs vulnérabilités (une fuite d'info, une corruption, un contournement de mitigation), ce qui élève fortement le coût pour l'attaquant. C'est exactement l'objectif de la défense en profondeur.

---

## 12. Étudier XNU concrètement

Pour aller au-delà de la théorie, les points d'entrée que je note :

- **Le code source** : Apple publie XNU sur ses dépôts open-source (apple-oss-distributions/xnu). Lire le vrai code est le meilleur moyen de comprendre Mach et BSD.
- **Le débogage** : lldb pour inspecter, et l'analyse des kernelcache (l'image noyau préliée) pour les plateformes verrouillées.
- **La documentation sécurité d'Apple** : le guide "Apple Platform Security" décrit officiellement le boot, le SEP, SPTM et les mitigations.

---

## 13. Glossaire

**XNU** : noyau hybride d'Apple (Mach + BSD + IOKit).

**Darwin** : OS open-source à la base de macOS et iOS, dont XNU est le noyau.

**Mach** : composant bas niveau (tâches, threads, ports IPC, mémoire virtuelle).

**Port Mach** : canal de communication noyau, sécurisé par des droits (capabilities).

**Task / thread** : conteneur de ressources (task) et unité d'exécution (thread).

**BSD layer** : couche Unix de XNU (POSIX, processus, VFS, réseau, MAC).

**IOKit** : framework C++ des pilotes ; kext = pilote en noyau, DriverKit = pilote en espace utilisateur.

**AMFI** : composant qui impose la signature du code exécuté.

**Sandbox** : confinement d'un processus via le MAC Framework.

**SIP** : System Integrity Protection, protège le système même de root (macOS).

**KASLR** : randomisation de l'adresse du noyau en mémoire.

**PAC** : signature cryptographique des pointeurs (Apple Silicon).

**KTRR / KPP** : mise en lecture seule du code noyau après boot.

**PPL / SPTM / TXM** : couches plus privilégiées que le noyau, garantes de l'intégrité des tables de pages et du code (SPTM/TXM sur A15/M2 et plus récents).

**SEP (Secure Enclave)** : coprocesseur isolé gérant les secrets et la biométrie.

**SSV** : Signed System Volume, volume système scellé et vérifié.

**Kernel LPE** : élévation de privilège vers le noyau, objectif d'exploitation.

---

## 14. Sources

- [XNU (Wikipedia)](https://en.wikipedia.org/wiki/XNU)
- [Darwin operating system (Wikipedia)](https://en.wikipedia.org/wiki/Darwin_(operating_system))
- [Apple's Darwin OS and XNU Kernel: Evolution and Architecture (Tansanrao)](https://tansanrao.com/blog/2025/04/xnu-kernel-and-darwin-evolution-and-architecture/)
- [macOS System Architecture (Red Canary mac-monitor wiki)](https://github.com/redcanaryco/mac-monitor/wiki/3.-macOS-System-Architecture)
- [macOS Kernel & System Extensions (HackTricks)](https://hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/mac-os-architecture/index.html)
- [Operating system integrity (Apple Support)](https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web)
- [A Reverse Engineer's Anatomy of the macOS Boot Chain & Security Architecture (stack.int.mov)](https://stack.int.mov/a-reverse-engineers-anatomy-of-the-macos-boot-chain-security-architecture/)
- [KTRR bypass FAQ (iDownloadBlog)](https://www.idownloadblog.com/2023/12/27/ktrr-bypass-faq/)
- [XNU source (apple-oss-distributions)](https://github.com/apple-oss-distributions/xnu)
