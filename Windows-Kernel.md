# Windows Kernel : Processus, Services, Object Manager et ACL

> Mes notes sur les acteurs qui tournent réellement sur la machine (processus, threads, services) et sur la façon dont le noyau Windows décide ce que chacun a le droit de faire. C'est le socle pour comprendre l'escalade de privilèges, le contrôle d'accès et l'abus de services.

## Sommaire

1. Processus et threads
2. Processus parent / enfant
3. Dynamic Link Libraries (DLL)
4. Services et svchost.exe
5. Object Manager
6. Handles et chemins natifs
7. Access Control Lists (ACL, DACL, SACL)
8. Lecture d'une ACL avec icacls et Get-Acl
9. Configurer l'audit (SACL) et les permissions (DACL)

---

## 1. Processus et threads

Quand je lance un programme (Excel, Chrome, Discord), un processus est créé. Un processus est le conteneur qui rassemble tout ce dont le programme a besoin pour tourner :

- le code source réel
- la mémoire allouée
- les librairies externes à charger pour que le code fonctionne
- les access tokens, qui aident le noyau à décider ce que le processus a le droit de faire

Ce n'est pas une liste exhaustive, juste les composants clés à retenir pour l'instant.

Un processus contient aussi des **threads**. Un thread est la plus petite unité de calcul que le CPU traite à un instant donné. Les threads sont définis dans le code par les développeurs. Par exemple, Excel pourrait avoir un thread pour charger l'interface graphique, un thread pour calculer les formules, et un thread pour la sauvegarde automatique.

Un CPU traite autant de threads simultanés qu'il a de coeurs. Un CPU 8 coeurs traite 8 threads à la fois. Certains CPU modernes gèrent 2 threads par coeur (hyper-threading), d'où un 8 coeurs affiché en 16 threads.

---

## 2. Processus parent / enfant

En théorie : 1 programme = 1 processus = plusieurs threads.

En pratique, les développeurs s'en écartent pour les programmes complexes (comme Edge) et utilisent plusieurs processus. Ce design consomme plus de ressources mais il est plus stable et plus sécurisé (isolation entre composants).

D'où la relation parent / enfant fréquente aujourd'hui. Exemple avec Edge :

- `msedge.exe` (parent) lance :
  - `msedge.exe` (onglets, plugins)
  - `msedgewebview2.exe` (rendu web)

Le Gestionnaire des tâches montre mal cette arborescence. Process Explorer (Sysinternals) la montre bien :

```powershell
$home\Desktop\procexp.exe
```

---

## 3. Dynamic Link Libraries (DLL)

Une DLL est un fichier qui contient du code compilé réutilisable, partageable entre plusieurs programmes sans avoir à l'inclure dans chacun. Au lieu de copier/coller le même code et de le recompiler pour chaque programme, on a un seul fichier compilé commun.

Avantages : moins de redondance, économie de mémoire, et possibilité de mettre à jour une fonctionnalité partagée sans modifier chaque application qui l'utilise.

Les DLL portent l'extension `.dll` et sont chargées au besoin, soit au démarrage du programme, soit à la demande (c'est le côté "dynamique").

On en trouve partout. Dans `C:\Program Files\Internet Explorer` : `hmmapi.dll`, `IEShims.dll`. Autre exemple clé : `C:\Windows\System32\ntdll.dll`, le fichier où vit la fonction `syscall` (celle qui fait basculer le CPU en mode noyau).

---

## 4. Services et svchost.exe

La plupart des malwares et attaquants ne ciblent pas Word ou Chrome, ils ciblent les services Windows.

Un **service** est un processus d'arrière-plan géré par Windows qui exécute des tâches système. Il tourne même quand aucun utilisateur n'est connecté. Exemples :

- Sécurité et authentification : `WinDefend` (moteur antivirus), `CredentialManager` (stockage des credentials)
- Réseau : DHCP, DNSCache
- EventLog
- Power

Les services sont lancés et gérés par le **Service Control Manager (SCM)**, un composant du noyau Windows. Ils sont souvent hébergés dans un processus générique, `svchost.exe`, stocké dans `C:\Windows\System32`.

Pour lister les services en cours : `services.msc`, le Gestionnaire des tâches, ou Process Explorer (outil externe à installer).

Risque de sécurité à retenir : beaucoup de services tournent dans le même contexte de sécurité (par exemple LocalSystem) et peuvent être regroupés sous un même processus. Si un service dans `svchost.exe` est vulnérable, l'attaquant peut potentiellement atteindre tous les autres services du même processus.

---

## 5. Object Manager

Sous Windows, presque tout est un **objet** : fichiers, dossiers, processus, clés de registre, événements, services, et même des sections de mémoire. L'Object Manager est le composant de l'Executive (noyau) qui les gère.

Chaque objet :

- a un nom (par exemple `\Device\HarddiskVolume1\Windows`)
- a une access control list (ACL)
- peut être transformé en handle utilisable par les processus

Quand un processus dit "je veux ouvrir ce fichier" ou "accéder à cette clé de registre", l'Object Manager résout le nom vers un objet, vérifie qu'il existe, demande à un autre composant du noyau (le Security Reference Monitor, SRM) si l'accès est autorisé, puis renvoie un handle si c'est le cas.

### Exemple : sauvegarder un document Word (CTRL+S)

1. Word veut sauvegarder `C:\Users\Antoine\Documents\Report.docx`.
2. Word appelle une API Windows comme `CreateFile()`, un appel système qui demande l'accès à un objet fichier.
3. La requête passe par l'Object Manager, qui parse le chemin natif `\Device\HarddiskVolume1\Users\Antoine\Documents\Report.docx` et vérifie si l'objet existe déjà (sinon, il le crée).
4. L'Object Manager demande au SRM : "Word, exécuté en tant qu'Antoine, peut-il accéder à cet objet en écriture ?"
5. Le SRM vérifie l'ACL de l'objet fichier.
6. Si l'accès est accordé, l'Object Manager donne à Word un handle vers le fichier.
7. Word utilise le handle pour écrire le contenu.

### La couche Win32 (le détail honnête)

Il y a des couches intermédiaires en mode utilisateur avant d'atteindre `syscall`. Quand Word doit descendre vers le noyau, il appelle en réalité **Win32**, un ensemble de fonctions réparties dans plusieurs fichiers de `C:\Windows\System32`, qui font ensuite l'appel à `syscall` (lequel vit dans `ntdll.dll`, également dans `System32`).

Pourquoi cette couche en plus : `ntdll.dll` n'est accessible qu'aux développeurs Windows. Les développeurs tiers ont quand même besoin d'accéder au noyau pour leurs applications, d'où Win32 comme interface publique. Le point à retenir : il y a des étapes intermédiaires entre Word et `syscall`.

---

## 6. Handles et chemins natifs

Un **handle** est comme un reçu : la preuve que l'action demandée par l'application a bien été réalisée dans le noyau. Le processus s'en sert ensuite pour manipuler l'objet.

Le **chemin natif** (`\Device\HarddiskVolume1\...`) est le chemin de niveau noyau compris par l'Object Manager, pas par les utilisateurs normaux. Quand je vois `C:\Users\Antoine\Documents\Report.docx`, Windows le traduit en interne. La lettre `C:` est un mapping défini en espace utilisateur par commodité ; sous le capot, `C:` est un lien symbolique vers un véritable objet device, par exemple `C: -> \Device\HarddiskVolume1`. Cette traduction est faite par l'Object Manager, et c'est ainsi que le système suit les devices et volumes au niveau noyau.

---

## 7. Access Control Lists (ACL, DACL, SACL)

L'ACL est le "comment" l'Object Manager sait qui peut accéder à un objet.

Chaque objet géré par l'Object Manager contient un **Security Descriptor**. À l'intérieur :

- **DACL** (Discretionary Access Control List) : définit qui peut accéder et avec quelles permissions.
- **SACL** (System Access Control List) : définit quelles actions doivent être auditées (par exemple, journaliser chaque accès).

Une DACL est composée d'**ACE** (Access Control Entries). Chaque ACE définit un **SID** (utilisateur ou groupe) et les permissions associées (read, write, delete, full control).

---

## 8. Lecture d'une ACL avec icacls et Get-Acl

### Voir la DACL

```powershell
icacls C:\Windows\System32\notepad.exe
```

```
C:\Windows\System32\notepad.exe NT SERVICE\TrustedInstaller:(F)
                                BUILTIN\Administrators:(RX)
                                NT AUTHORITY\SYSTEM:(RX)
                                BUILTIN\Users:(RX)
                                APPLICATION PACKAGE AUTHORITY\ALL APPLICATION PACKAGES:(RX)
                                APPLICATION PACKAGE AUTHORITY\ALL RESTRICTED APPLICATION PACKAGES:(RX)
```

Décodage :

- `NT SERVICE\TrustedInstaller:(F)` : service système propriétaire de nombreux fichiers système, en Full Control (read, write, delete, modifier les permissions). TrustedInstaller possède ces fichiers pour les protéger d'une modification accidentelle ou malveillante.
- `BUILTIN\Administrators:(RX)` : les administrateurs ont Read + Execute. Ils ne peuvent pas modifier ou supprimer le fichier sans en prendre possession ou élever leurs droits.
- `NT AUTHORITY\SYSTEM:(RX)` : le compte SYSTEM, Read + Execute.
- `BUILTIN\Users:(RX)` : tous les comptes standard peuvent lire et exécuter Notepad, mais pas le modifier ni le supprimer.
- `ALL APPLICATION PACKAGES` / `ALL RESTRICTED APPLICATION PACKAGES:(RX)` : applications sandboxées du Microsoft Store (UWP), accès read + execute limité.

### Table des flags de permission

| Symbole | Signification |
|---|---|
| F | Full Control (tous droits, y compris changer les permissions) |
| M | Modify (read, write, delete) |
| RX | Read and Execute |
| R | Read |
| W | Write |
| D | Delete |
| N | No access (deny explicite) |

Permissions granulaires : `RD` (read data / list dir), `WD` (write data / add file), `AD` (append data), `X` (execute / traverse), `DC` (delete child), `RA`/`WA` (read/write attributes), `RC` (read permissions), `WDAC` (write DAC, changer les permissions), `WO` (write owner, prendre possession), `S` (synchronize).

Flags d'héritage (dossiers) : `OI` (object inherit, s'applique aux fichiers), `CI` (container inherit, s'applique aux sous-dossiers), `IO` (inherit only), `I` (inherited, ACE héritée du parent).

Exemples d'ACE : `BUILTIN\Administrators:(OI)(CI)(F)` (full control sur le dossier et ses sous-éléments), `Everyone:(N)` (deny total explicite).

### Voir la SACL

`icacls` ne montre que la DACL. Pour la SACL :

```powershell
Get-Acl C:\Windows\System32\notepad.exe | Format-List
```

```
Owner  : NT SERVICE\TrustedInstaller
Group  : NT SERVICE\TrustedInstaller
Access : NT AUTHORITY\SYSTEM Allow  ReadAndExecute, Synchronize
         BUILTIN\Administrators Allow  ReadAndExecute, Synchronize
         BUILTIN\Users Allow  ReadAndExecute, Synchronize
         NT SERVICE\TrustedInstaller Allow  FullControl
Audit  :
Sddl   : O:S-1-5-80-...G:S-1-5-80-...D:P(A;;0x1200a9;;;SY)(A;;FA;;;...)...
```

Le champ `Audit` est la SACL (audit). Ici il est vide, donc aucun audit n'est configuré sur ce fichier.

### Lire le SDDL

Le `Sddl` est la chaîne brute et compacte utilisée par Windows en interne pour stocker tout le paramétrage de permissions. Décomposition : `O:` (SID du propriétaire), `G:` (SID du groupe), `D:` (DACL), `S:` (SACL, absente ici). Chaque bloc dans `D:` comme `(A;;0x1200a9;;;SY)` est une ACE : `A` (Allow), `0x1200a9` (représentation hexadécimale des permissions, par exemple Read + Execute + Synchronize), `SY` (alias SID pour SYSTEM). Pas besoin d'interpréter ça à la main sauf en scripting très bas niveau.

---

## 9. Configurer l'audit (SACL) et les permissions (DACL)

À faire dans une PowerShell ouverte en Administrateur.

### Audit SACL

D'abord activer l'audit de fichiers au niveau système :

```powershell
auditpol /set /subcategory:"File System" /success:enable /failure:enable
```

Voir l'état des sous-catégories Object Access :

```powershell
auditpol /get /category:"Object Access"
```

Cela active l'audit dès qu'un objet du système de fichiers est accédé, avec succès ou échec. Pour appliquer un audit sur un fichier précis (`secret.txt`) :

```powershell
# Fichier cible
$path = Join-Path -Path $home -ChildPath "Desktop\secret.txt"
# Récupérer l'ACL
$acl = Get-Acl $path
# Règle SACL : auditer les lectures réussies
$rule = New-Object System.Security.AccessControl.FileSystemAuditRule(
    "Users",      # Identité
    "ReadData",   # Action auditée
    "None",       # Héritage
    "None",       # Propagation
    "Success"     # Auditer succès, échec ou les deux
)
# Ajouter et appliquer
$acl.AddAuditRule($rule)
Set-Acl -Path $path -AclObject $acl
```

Désormais, chaque lecture réussie de `secret.txt` génère un log dans le Windows Security Log.

### Permissions DACL

La DACL est exactement la même chose que les permissions NTFS, donc c'est déjà couvert. Une autre façon de la définir par script :

```powershell
$path = Join-Path -Path $HOME -ChildPath "Desktop\secret.txt"
$acl = Get-Acl -Path $path
# Nouvelle règle DACL : autoriser 'Users' à écrire
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "Users",   # Identité
    "Write",   # Droits : Read, Write, Modify, FullControl...
    "Allow"    # Type : Allow ou Deny
)
$acl.AddAccessRule($rule)
Set-Acl -Path $path -AclObject $acl
```

C'est l'équivalent exact d'aller dans l'onglet Security du GUI et de cocher "Allow Write" pour Users.

---

## Ressources

- Windows Security Architecture (Microsoft Learn)
- Process Explorer (Sysinternals)
- Object Manager Explained (Geoff Chappell)
- Windows Security Internals
- Windows Internals
