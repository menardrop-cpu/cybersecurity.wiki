# Windows Security : Outils d'administration et fondamentaux

> Mes notes de cours sur l'administration et la sécurisation de Windows. Objectif : comprendre le système assez bien pour l'administrer, l'auditer et le défendre.

## Sommaire

1. Système de fichiers Windows (NTFS)
2. Le dossier Windows et ses sous-dossiers sensibles
3. Extensions de fichiers à connaître
4. DLL hijacking
5. Commandes d'information système
6. Surveillance des processus et services
7. Configuration et surveillance réseau
8. Boîte à outils d'administration Windows
9. Utilisateurs et groupes
10. Stockage et permissions NTFS
11. Task Scheduler (tâches planifiées)

---

## 1. Système de fichiers Windows (NTFS)

Windows utilise NTFS (New Technology File System) comme système de fichiers principal. Je peux le constater directement sur le lecteur `C:\`, ou via PowerShell :

```powershell
cd /
dir
```

Sortie type à la racine du disque :

```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          4/1/2024   9:26 AM                PerfLogs
d-r---          4/2/2025   1:40 AM                Program Files
d-r---          4/1/2024  10:31 AM                Program Files (x86)
d-r---          4/1/2025   5:25 PM                Users
d-----          4/1/2025  11:55 PM                Windows
d-----          4/2/2025   2:39 AM                Windows.old
```

Ce que je retiens sur ces dossiers racine :

- **PerfLogs** : journaux de performance système (utilisés par Performance Monitor).
- **Program Files** : emplacement par défaut des applications 64 bits.
- **Program Files (x86)** : emplacement par défaut des applications 32 bits sur un Windows 64 bits.
- **Users** : profils utilisateurs et données personnelles. Un utilisateur ne voit pas le dossier d'un autre, sauf s'il est administrateur.
- **Windows** : l'installation de l'OS elle-même.
- **Windows.old** : sauvegarde de l'installation précédente, utilisée pour un rollback après mise à jour.

Attention : je ne supprime rien dans le dossier `Windows`, sous peine de casser l'OS.

---

## 2. Le dossier Windows et ses sous-dossiers sensibles

Le dossier `Windows` est le moins lisible de tous. En tant qu'admin ou futur expert cyber, voici les sous-dossiers dont je dois connaître le rôle.

| Dossier | Description | Pourquoi ça compte (admin / cyber) |
|---|---|---|
| System32 | Coeur de l'OS : exécutables (.exe), librairies (.dll), drivers (.sys), services | Héberge `cmd.exe`, `taskmgr.exe`, `powershell.exe`. Critique pour l'analyse de malware et l'escalade de privilèges |
| WinSxS | Stockage "Side-by-Side" de toutes les versions de composants Windows | Essentiel pour le patch management et la compréhension du DLL hijacking |
| SystemApps | Applications modernes intégrées (Settings, etc.) | Utile pour le debloat et la compréhension de l'architecture des apps modernes |
| assembly | Global Assembly Cache (GAC), héberge les assemblies .NET | Important pour analyser le malware .NET, le sideloading, les attaques LOLBAS |
| Logs | Journaux OS (CBS.log, WindowsUpdate.log) | Utilisé en troubleshooting, diagnostic d'échec de mise à jour, forensic |
| INF | Fichiers .inf qui définissent l'installation des drivers | Clé pour détecter un malware basé driver ou une persistance via driver |
| Tasks / System32\Tasks | Définitions des tâches planifiées | Souvent détourné par les attaquants pour la persistance |
| Temp / %TEMP% | Fichiers temporaires (installs, updates, runtime) | Cible fréquente pour le drop de payload et le staging |
| Fonts | Polices système (.ttf, .otf) | Peut servir à du DLL hijacking ou des exploits font-based (rare) |
| Resources | Ressources d'interface (thèmes, sons, fonds d'écran) | Rarement ciblé, utile pour le hardening de l'apparence |
| PolicyDefinitions | Modèles ADMX de Group Policy | Essentiel pour gérer les GPO et les baselines de sécurité |
| Prefetch | Métadonnées d'exécution pour accélérer le lancement des apps | Très précieux en forensic pour tracer l'historique d'exécution |

Beaucoup de ces dossiers sont cachés ou protégés par défaut. J'ai besoin de droits admin ou d'outils dédiés (FTK Imager, Sysinternals) pour les explorer. Les outils comme Autoruns, Procmon et `Get-Acl` sont en or pour fouiller ces dossiers.

---

## 3. Extensions de fichiers à connaître

| Extension | Description | Pourquoi ça compte |
|---|---|---|
| .exe | Programme exécutable | Cible principale des malwares |
| .dll | Dynamic Link Library | Librairies partagées, clé dans le DLL hijacking |
| .sys | Driver système | Mode noyau, détourné pour rootkits et persistance bas niveau |
| .msc | Snap-in Microsoft Management Console | Lance des outils comme `eventvwr.msc`, `gpedit.msc` |
| .bat | Script batch | Automatisation simple, aussi exploité par le malware |
| .cmd | Autre format de script batch | Proche du .bat, syntaxe légèrement différente |
| .ps1 | Script PowerShell | Automatisation puissante, très exploitée par les attaquants |
| .reg | Fichier de registre | Import/export de clés, exploité pour la persistance |
| .vbs | VBScript | Moteur de script legacy, utilisé par le malware |
| .lnk | Raccourci | Peut être armé pour lancer un payload de façon invisible |
| .inf | Script d'installation/driver | Modifiable pour la persistance |
| .log | Fichier journal | Utile en forensic et troubleshooting |
| .iso | Image disque | Peut contenir des scripts malveillants ou outils bootables |
| .cab | Archive Cabinet | Fichier d'installation, parfois exploité pour du fileless malware |

---

## 4. DLL hijacking

Le DLL hijacking est une technique où l'attaquant pousse une application légitime à charger une DLL malveillante à la place de la vraie.

Exemple avec Internet Explorer (`C:\Program Files\Internet Explorer\`) :

```
-a----          9/6/2024   6:02 AM          73728 hmmapi.dll
-a----          4/1/2025   5:09 PM         434176 IEShims.dll
-a----          4/1/2025   5:09 PM         845392 iexplore.exe
```

`IEShims.dll` et `hmmapi.dll` sont utilisées par IE pour fonctionner. Si quelqu'un remplace le contenu de `IEShims.dll` par du code malveillant, IE l'exécute à chaque ouverture de l'application.

Les contre-mesures principales :

- Signature de code et validation des DLL
- Utilisation de chemins complets (fully qualified paths) pour charger les DLL
- DLL SafeSearch mode (fonctionnalité Windows)
- Surveillance des chargements de DLL avec Sysmon ou ProcMon

---

## 5. Commandes d'information système

Quand j'audite une machine, la première étape est toujours de récupérer ses informations de base.

`systeminfo` est la commande la plus complète : nom et version de l'OS, architecture (32 ou 64 bits), processeur, RAM, configuration réseau, correctifs installés, heure de démarrage.

```
Host Name:                 DESKTOP-ABC123
OS Name:                   Microsoft Windows 11 Pro
OS Version:                10.0.22621 N/A Build 22621
System Type:               x64-based PC
Total Physical Memory:     16,384 MB
Hotfix(s):                 12 Hotfix(s) Installed.
```

Pourquoi c'est utile en audit de sécurité : le niveau de patch (moins de hotfix = plus vulnérable), la version de l'OS (encore supportée ou non), et l'heure du dernier démarrage.

Pour aller plus vite :

- `ver` donne juste la version de Windows.
- `hostname` donne juste le nom de la machine, pratique quand je gère plusieurs postes.

---

## 6. Surveillance des processus et services

`Get-Process` affiche tous les processus en cours :

```
 NPM(K)    PM(M)      WS(M)     CPU(s)      Id  SI ProcessName
 ------    -----      -----     ------      --  -- -----------
     24    15.23      25.67       2.45    1234   1 chrome
     15     8.45      12.34       0.89    5678   1 explorer
     10     5.67       8.90       0.12    9012   0 svchost
```

Les colonnes : NPM(K), PM(M), WS(M) sont des types de mémoire ; CPU(s) le temps CPU ; Id le PID ; SI le Session ID ; ProcessName le nom.

Filtrage et tri :

```powershell
Get-Process | Sort-Object CPU -Descending
Get-Process | Sort-Object WS -Descending
Get-Process | Where-Object {$_.ProcessName -like "*chrome*"}
```

Les services sont des processus d'arrière-plan. `net start` liste ceux qui tournent :

```
These Windows services are started:
   Background Intelligent Transfer Service
   Base Filtering Engine
   DNS Client
   Windows Defender Antivirus Service
   Windows Firewall
   Windows Update
```

Différence processus / service : un processus est tout programme en cours d'exécution. Un service est un processus particulier qui tourne en arrière-plan, démarre souvent automatiquement au boot, ne nécessite pas d'interaction utilisateur, et tourne souvent avec des privilèges élevés (compte SYSTEM). Exemple : `chrome.exe` est un processus lancé par l'utilisateur, Windows Firewall est un service lancé automatiquement.

---

## 7. Configuration et surveillance réseau

`ipconfig /all` affiche la configuration réseau détaillée :

```
   Host Name . . . . . . . . . . . . : DESKTOP-ABC123
   IPv4 Address. . . . . . . . . . . : 192.168.1.100
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . . : 8.8.8.8
                                       8.8.4.4
```

Les infos clés : adresse IPv4 (mon IP sur le réseau), masque de sous-réseau (plage du réseau), passerelle par défaut (IP du routeur), serveurs DNS. Pour la version courte, `ipconfig`.

`netstat -ano` liste les connexions actives et ports en écoute :

```
  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       704
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:3389           0.0.0.0:0              LISTENING       1024
  TCP    192.168.1.100:49234    142.250.185.46:443     ESTABLISHED     5678
```

États des connexions :

- **LISTENING** : port ouvert, en attente de connexions entrantes
- **ESTABLISHED** : connexion active avec une autre machine
- **TIME_WAIT** : connexion récemment fermée, en attente de nettoyage

`net share` affiche les partages :

```
Share name   Resource                        Remark
C$           C:\                             Default share
IPC$                                         Remote IPC
ADMIN$       C:\Windows                      Remote Admin
```

Partages par défaut : `C$`, `D$` (partages administratifs par lecteur, accessibles uniquement aux admins), `ADMIN$` (pointe vers le dossier Windows), `IPC$` (communication inter-processus, utilisé pour l'administration distante).

---

## 8. Boîte à outils d'administration Windows

Contrairement à Linux, Windows est très orienté GUI, avec beaucoup d'outils. Je les classe par catégorie :

- **Gestion des utilisateurs** : création, suppression, mise à jour des utilisateurs et groupes, via `lusrmgr.msc` (partie de la Microsoft Management Console).
- **Stockage** : gestion de l'espace disque, fichiers et dossiers, via l'Explorateur de fichiers ou Disk Management.
- **Automatisation** : création de tâches automatiques (l'équivalent de Cron sous Linux), via le Task Scheduler.
- **Surveillance système** : CPU, RAM, logs, via le Gestionnaire des tâches, l'Observateur d'événements, System Information, la console Services.
- **Configuration** : personnalisation de Windows, via Settings, le Panneau de configuration ou le Registre.

Deux outils servent de "wrappers" pour plusieurs de ces fonctions :

- **Computer Management** : interface GUI regroupant utilisateurs et groupes locaux, Task Scheduler, Services, Disk Management, Observateur d'événements.
- **PowerShell** : fait à peu près tout ce que les outils ci-dessus font individuellement. C'est basé script, donc plus intimidant au départ, mais bien plus efficace pour automatiser.

Note sur `cmd` : c'est un autre terminal, plus ancien, conservé pour des tâches legacy. Aujourd'hui je peux pratiquement tout faire dans PowerShell.

Ces applications sont stockées dans `C:\Windows` ou `C:\Windows\System32\`.

---

## 9. Utilisateurs et groupes

> Ce qui suit concerne les utilisateurs locaux. L'Active Directory (utilisateurs de domaine, multi-machines) est un sujet distinct que je traiterai plus tard.

### Via Computer Management

Le plus simple est d'utiliser Computer Management ou `lusrmgr.msc` directement pour créer des utilisateurs, des groupes et assigner des utilisateurs à des groupes.

En production, je ne décoche pas "Change user password at next logon" : sinon l'admin connaît le mot de passe de l'employé, ce qui n'est pas recommandé. La bonne pratique est que seul l'employé connaisse son mot de passe.

### Utilisateurs intégrés

- **Administrator** : contrôle total du système. Dangereux, à utiliser seulement si nécessaire.
- **Guest** : accès limité pour utilisateurs temporaires, désactivé par défaut.
- **DefaultAccount** : compte géré par le système pour le provisioning, pas pour se connecter.
- **WDAGUtilityAccount** : utilisé par Windows Defender Application Guard pour isoler les sessions navigateur.

### Groupes intégrés

- **Administrators** : contrôle total du système.
- **Users** : utilisateurs standard à privilèges limités.
- **Guests** : groupe très restreint, accès temporaire en lecture seule.
- **Power Users** : groupe legacy, quasi obsolète sur Windows moderne.
- **Remote Desktop Users** : connexion à distance via RDP, sans droits locaux supplémentaires.
- **Backup Operators** : peut outrepasser les permissions de fichiers pour sauvegarder et restaurer.
- **Network Configuration Operators** : peut modifier les paramètres TCP/IP sans droits admin complets.
- **Replicator** : support de la réplication de fichiers, pas pour usage manuel.
- **Everyone** : tous les utilisateurs (authentifiés ou non).
- **Authenticated Users** : tous les utilisateurs ayant ouvert une session.
- **SYSTEM** : pas un groupe mais un compte au plus haut privilège.

### Bonnes pratiques

1. Minimiser l'appartenance au groupe Administrators (principe du moindre privilège). Utiliser un compte admin séparé du compte quotidien.
2. Désactiver ou renommer le compte Administrator intégré (cible fréquente de brute-force).
3. Désactiver le compte Guest et éviter le groupe Guests.
4. Ne pas utiliser le groupe Power Users (déprécié, comportement imprévisible).
5. Restreindre Remote Desktop Users aux utilisateurs de confiance, combiné à des règles firewall, du MFA et de la segmentation réseau.
6. Limiter Backup Operators (ce groupe peut contourner les permissions de fichiers).
7. Utiliser les Group Policy (Restricted Groups) pour gérer l'appartenance aux groupes de façon centralisée.
8. Auditer régulièrement les appartenances. Envisager LAPS ou l'admin Just-In-Time pour l'élévation temporaire.
9. Ne pas assigner de permissions à `Everyone`. Préférer `Authenticated Users`.
10. Laisser tranquilles `WDAGUtilityAccount` et `DefaultAccount` (comptes gérés par le système).
11. Mettre en place du RBAC (Role-Based Access Control) avec des groupes personnalisés mappés aux rôles (HelpDesk, DevOps, Finance).

### Gestion via PowerShell

Utilisateurs :

```powershell
net user USERNAME * /add        # Créer un utilisateur et demander un mot de passe
net user USERNAME /delete       # Supprimer un utilisateur
net user USERNAME /active:no    # Désactiver (ou /active:yes pour activer)
```

Politiques de compte :

```powershell
net accounts                      # Lister les politiques
net accounts /FORCELOGOFF:minutes # Déconnexion auto après inactivité
net accounts /MINPWLEN:length     # Longueur minimale du mot de passe
net accounts /MAXPWAGE:days       # Âge maximal du mot de passe
net accounts /MINPWAGE:days       # Âge minimal du mot de passe
net accounts /UNIQUEPW:number     # Historique de mots de passe uniques
```

Groupes :

```powershell
net localgroup GROUPNAME              # Lister les membres
net localgroup GROUPNAME /add         # Créer un groupe
net localgroup GROUPNAME USERNAME /add # Ajouter un utilisateur
net localgroup GROUPNAME USERNAME /del # Retirer un utilisateur
```

### User Account Control (UAC)

L'UAC est une couche de sécurité qui empêche une activité malveillante d'exécuter des tâches administrateur silencieusement en arrière-plan. Même connecté en administrateur, je lance tous les programmes en utilisateur normal ; quand des privilèges admin sont réellement nécessaires, l'UAC me les demande explicitement. Si un programme tente d'élever ses privilèges en douce, la fenêtre UAC apparaît et doit m'alerter. Il se gère via le Panneau de configuration.

---

## 10. Stockage et permissions NTFS

### Les systèmes de fichiers Windows

NTFS est le système par défaut sur Windows moderne, robuste et riche en fonctionnalités de permissions. Mais ce n'est pas le seul.

| Système | Taille fichier max | Usage idéal | Permissions | Bootable |
|---|---|---|---|---|
| NTFS | 16 To+ | Disques système, HDD internes | Oui | Oui |
| FAT32 | 4 Go | Petites clés USB, legacy | Non | Oui |
| exFAT | 16 Eo | Stockage flash, grosses cartes SD | Non | Parfois |
| ReFS | Très grande | Stockage serveur, volumes de données | Partiel | Non |
| FAT16 | 2 Go | Legacy ou embarqué | Non | Oui |
| CDFS | N/A | CD | Lecture seule | Non |
| UDF | 2 To+ | DVD/Blu-ray, écriture ISO | Surtout RO | Non |
| ISO 9660 | N/A | Images bootables | Lecture seule | Oui |

À part ReFS, ce sont des versions plutôt legacy. FAT32 reste utilisé car c'est le plus compatible entre OS, d'où sa présence sur les clés USB.

Pour vérifier le système de fichiers :

```powershell
Get-Volume | Select-Object DriveLetter, FileSystem, FileSystemLabel, Size, SizeRemaining
```

### Permissions NTFS

L'intérêt majeur de NTFS est sa gestion fine des permissions par utilisateur ou groupe.

Création d'un fichier de test :

```powershell
cd C:\Users\jedha-student\Desktop\
new-item hello.txt
notepad .\hello.txt   # éditer le contenu
cat .\hello.txt       # afficher le contenu
```

Les niveaux de permission :

| Permission | Ce qu'elle autorise |
|---|---|
| Full Control | Tout : lire, écrire, modifier, supprimer, changer les permissions, prendre possession |
| Modify | Lire, écrire, modifier, supprimer le contenu, mais pas changer les permissions ni le propriétaire |
| Read & Execute | Voir le contenu et exécuter, sans rien modifier |
| List Folder Contents | Voir les noms de fichiers/dossiers (dossier uniquement) |
| Read | Ouvrir et voir le contenu, sans modifier ni exécuter |
| Write | Créer ou modifier des fichiers/dossiers, sans lire l'existant ni supprimer |

### Gestion des permissions via PowerShell

J'utilise le module `NTFSSecurity` (plus propre que `icacls`). Installation si besoin :

```powershell
Install-Module -Name NTFSSecurity -Scope CurrentUser
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Lister les permissions :

```powershell
Get-NTFSAccess -Path "C:\Users\jedha-student\Desktop\hello.txt"
```

```
Account                             Access Rights  Applies to       Type   IsInherited
-------                             -------------  ----------       ----   -----------
NT AUTHORITY\SYSTEM                 FullControl    ThisFolderOnly   Allow  True
BUILTIN\Administrators              FullControl    ThisFolderOnly   Allow  True
WIN11\jedha-student                 FullControl    ThisFolderOnly   Allow  True
```

Ajouter une permission :

```powershell
Add-NTFSAccess -Path "C:\Users\jedha-student\Desktop\hello.txt" -Account "WIN11\Finance" -AccessRights Modify
```

Supprimer une permission :

```powershell
Remove-NTFSAccess -Path "C:\Users\jedha-student\Desktop\hello.txt" -Account "WIN11\Finance" -AccessRights Modify
```

`WIN11` est ici le nom de la machine (visible dans Settings > System).

---

## 11. Task Scheduler (tâches planifiées)

Le Task Scheduler fonctionne comme les Cron jobs sous Linux. Il sert à exécuter des tâches répétitives automatiquement : nettoyage des dossiers `Temp`, sauvegardes périodiques, etc.

### PowerShell ISE

Pour écrire des scripts plus complexes, j'utilise PowerShell ISE plutôt que la console. C'est un IDE dédié à PowerShell, plus confortable dès qu'il y a plusieurs lignes.

### Script d'exemple : nettoyage des dossiers Temp

```powershell
# Définit les dossiers à nettoyer
$tempFolders = @(
    "$env:TEMP",
    "$env:windir\Temp",
    "C:\Windows\Prefetch"
)

# Ajoute les dossiers Temp de chaque profil utilisateur (nécessite admin)
$userTemp = Get-ChildItem -Path "C:\Users" -Directory | ForEach-Object {
    "$($_.FullName)\AppData\Local\Temp"
}
$tempFolders += $userTemp

# Supprime les fichiers de plus de 7 jours
foreach ($folder in $tempFolders) {
    if (Test-Path $folder) {
        Get-ChildItem -Path $folder -Recurse -Force -ErrorAction SilentlyContinue |
        Where-Object { !$_.PSIsContainer -and $_.LastWriteTime -lt (Get-Date).AddDays(-7) } |
        Remove-Item -Force -ErrorAction SilentlyContinue
    }
}

# Journalise l'exécution
$logPath = "C:\Scripts\temp-cleanup-log.txt"
Add-Content -Path $logPath -Value "Temp cleanup run at $(Get-Date)"
```

Je sauvegarde ce script sous `C:\Users\jedha-student\Desktop\temp-cleanup.ps1`.

### Créer une tâche planifiée via PowerShell

Trois étapes : définir un trigger (condition de déclenchement), définir une action (le script), enregistrer la tâche (nom, description).

```powershell
# Trigger : tous les dimanches à 3h du matin
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 3am

# Action : lancer PowerShell sur le script
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File 'C:\Users\jedha-student\Desktop\temp-cleanup.ps1'"

# Enregistrement
Register-ScheduledTask -TaskName "WeeklyTempCleanup" -Trigger $trigger -Action $action -Description "Weekly cleanup of temp files"
```

### Paramètres utiles

Pour `New-ScheduledTaskTrigger` : `-Daily`, `-Weekly`, `-Once`, `-AtStartup`, `-AtLogOn`, `-AtTaskCreation`, `-DaysOfWeek`, `-At`. Je peux définir plusieurs triggers pour une même tâche.

Pour `New-ScheduledTaskAction` : `-Execute` (programme à lancer), `-Argument` (arguments en ligne de commande), `-WorkingDirectory` (répertoire de départ optionnel).

Pour `Register-ScheduledTask` : `-TaskName`, `-Action`, `-Trigger`, `-Principal` (qui exécute la tâche), `-Settings`, `-Description`, `-TaskPath`.

### Personnalisations avancées

`New-ScheduledTaskPrincipal` définit qui exécute la tâche :

```powershell
New-ScheduledTaskPrincipal -UserId "DOMAIN\Username" -LogonType Password -RunLevel Highest
```

- `-LogonType` : `Password` (credentials stockés), `S4U` (sans mot de passe), `ServiceAccount` (pour SYSTEM, LOCAL SERVICE).
- `-RunLevel` : `Highest` (privilèges admin) ou `Limited` (utilisateur standard).

`New-ScheduledTaskSettingsSet` définit les réglages additionnels :

```powershell
New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries `
  -DontStopIfGoingOnBatteries -RestartCount 3 `
  -RestartInterval (New-TimeSpan -Minutes 5) `
  -ExecutionTimeLimit (New-TimeSpan -Minutes 30)
```

### Gérer les tâches existantes

```powershell
Get-ScheduledTask                                          # Lister
Unregister-ScheduledTask -TaskName "MyTask" -Confirm:$false # Supprimer
Set-ScheduledTask                                          # Modifier
Disable-ScheduledTask / Enable-ScheduledTask               # Désactiver / activer
Get-ScheduledTaskInfo -TaskName "MyTask"                   # Statut, dernier/prochain run
```

L'équivalent GUI de toutes ces commandes est l'outil Task Scheduler.

---

## Ressources

- Operating System Market Share Worldwide
- Local Accounts (Microsoft Learn)
- Windows Fundamentals (séries d'introduction)
- Managing Windows permissions with CLI (icacls)
- FAT32 vs exFAT vs NTFS
- Scheduled Tasks in PowerShell
