# Wiki Windows | Architecture, Sécurité & Forensics

> Windows est le système d'exploitation dominant des postes de travail en entreprise et une cible majeure des attaquants. Comprendre son architecture de sécurité est indispensable pour le pentest, l'audit Active Directory, le hardening et la réponse à incident.

---

## Table des matières

1. [Architecture Windows : les couches fondamentales](#1-architecture-windows--les-couches-fondamentales)
2. [Système de fichiers NTFS : structure et chemins clés](#2-système-de-fichiers-ntfs--structure-et-chemins-clés)
3. [Registre Windows](#3-registre-windows)
4. [Mécanismes de sécurité natifs](#4-mécanismes-de-sécurité-natifs)
5. [Gestion des processus et services](#5-gestion-des-processus-et-services)
6. [Réseau : pile, protocoles et services](#6-réseau--pile-protocoles-et-services)
7. [Authentification et identité Windows](#7-authentification-et-identité-windows)
8. [Active Directory : fondamentaux](#8-active-directory--fondamentaux)
9. [Logs et Event IDs](#9-logs-et-event-ids)
10. [Forensics Windows : artefacts clés](#10-forensics-windows--artefacts-clés)
11. [Hardening et durcissement](#11-hardening-et-durcissement)
12. [Vecteurs d'attaque et détection](#12-vecteurs-dattaque-et-détection)
13. [Commandes essentielles](#13-commandes-essentielles)
14. [Glossaire](#14-glossaire)

---

## 1. Architecture Windows : les couches fondamentales

### La pile logicielle

```
┌────────────────────────────────────────────────────────────┐
│     Applications (Win32, .NET, UWP, WSL)                   │  ← User mode apps
├────────────────────────────────────────────────────────────┤
│     Subsystems (Win32, POSIX, WOW64)                       │  ← Couches de compatibilité
├────────────────────────────────────────────────────────────┤
│     Windows API (Win32 API / WinRT)                        │  ← Interface programmation
├────────────────────────────────────────────────────────────┤
│     NTDLL.DLL (Native API, syscall stubs)                  │  ← Frontière user/kernel
├────────────────────────────────────────────────────────────┤
│ ══════════════════ Kernel boundary ══════════════════════  │
├────────────────────────────────────────────────────────────┤
│     NT Kernel (ntoskrnl.exe)                               │  ← Noyau
│     ├── Executive (gestionnaires : I/O, MM, PS, OB...)     │
│     ├── Kernel (scheduling, interruptions, synchronisation)│
│     ├── HAL (Hardware Abstraction Layer)                   │
│     └── Drivers (NTFS, TCP/IP, HID, GPU...)                │
├────────────────────────────────────────────────────────────┤
│     Hardware (CPU, RAM, disques, réseau)                   │  ← Matériel
└────────────────────────────────────────────────────────────┘
```

### Kernel mode vs User mode

```
User Mode (Ring 3) :
  → Processus isolés dans leur propre espace d'adressage virtuel
  → Accès matériel interdit sans passer par le kernel
  → Crash d'un processus = pas de crash système
  → Communique avec le kernel via les syscalls (NtXxx / ZwXxx)
  → Composants : applications, services, NTDLL.DLL

Kernel Mode (Ring 0) :
  → Accès complet à la mémoire physique et au matériel
  → Un crash provoque un BSOD (Blue Screen Of Death)
  → Composants : ntoskrnl.exe, hal.dll, drivers
  → Cible privilégiée des rootkits

Transition user → kernel :
  → Appel à une fonction NTDLL.DLL (ex: NtCreateFile)
  → NTDLL met le numéro de syscall dans EAX
  → Instruction SYSCALL/SYSENTER → bascule en kernel mode
  → Le kernel traite la requête, retourne en user mode
```

### Composants clés et leurs fichiers

| Composant | Fichier | Rôle |
|-----------|---------|------|
| Noyau NT | `ntoskrnl.exe` | Cœur du système, Executive + Kernel |
| HAL | `hal.dll` | Abstraction matérielle |
| NTDLL | `ntdll.dll` | Interface user/kernel (Native API) |
| Win32 subsystem | `win32k.sys` | IHM, GDI, gestion fenêtres (kernel) |
| Session Manager | `smss.exe` | Premier processus user mode |
| Client/Server Runtime | `csrss.exe` | Sous-système Win32 (user mode) |
| Services Controller | `services.exe` | Gestionnaire de services |
| Local Security Auth | `lsass.exe` | Authentification, Kerberos, NTLM |
| Winlogon | `winlogon.exe` | Gestion de la session de login |
| Explorer | `explorer.exe` | Shell utilisateur (bureau, taskbar) |

```powershell
# Voir les processus système critiques
Get-Process smss, csrss, lsass, services, winlogon, explorer
# Plusieurs instances de csrss.exe sont normales (une par session)
# UNE SEULE instance de lsass.exe est normale → double = suspect

# Voir la version Windows
[System.Environment]::OSVersion
Get-ComputerInfo | Select-Object OsName, OsVersion, OsBuildNumber
winver        # Interface graphique
```

### Versions Windows et numéros de build

```
Windows 10 / Server 2019 : 10.0.17763
Windows 10 21H2           : 10.0.19044
Windows 11 22H2           : 10.0.22621
Windows 11 23H2           : 10.0.22631
Windows Server 2022       : 10.0.20348
Windows Server 2025       : 10.0.26100

Commandes pour identifier la version :
  ver                    # CMD : version simple
  systeminfo             # Infos complètes (build, patches)
  Get-ComputerInfo       # PowerShell
  (Get-Item "C:\Windows\System32\ntoskrnl.exe").VersionInfo
```

---

## 2. Système de fichiers NTFS : structure et chemins clés

### NTFS : fonctionnalités de sécurité

**NTFS (New Technology File System)** est le système de fichiers principal de Windows depuis NT 3.1 (1993).

```
Fonctionnalités de sécurité NTFS :
  ACLs granulaires     → Permissions par utilisateur/groupe sur chaque fichier
  Journalisation       → Journal des transactions ($LogFile, $UsnJrnl)
  Chiffrement EFS      → Encrypting File System (clé liée au compte utilisateur)
  Compression         → Transparente pour les applications
  Alternate Data Streams (ADS) → Données cachées dans des flux nommés
  Symbolic links       → Liens symboliques (mklink)
  Hard links           → Liens physiques vers les mêmes données
  Sparse files         → Fichiers avec des trous (économie espace)
  Quotas               → Limites d'espace par utilisateur
  Self-healing         → Réparation automatique en arrière-plan
```

### Alternate Data Streams (ADS) : vecteur furtif

Les ADS permettent de cacher des données dans un fichier sans que la taille visible change.

```powershell
# Créer un ADS (données cachées)
echo "données cachées" > fichier.txt:cachée

# Lire un ADS
more < fichier.txt:cachée
Get-Content fichier.txt:cachée

# Lister les ADS d'un fichier
Get-Item fichier.txt -Stream *

# Zone.Identifier : ADS créé par Windows pour les fichiers téléchargés
# Même principe que com.apple.quarantine sur macOS
Get-Content fichier.exe -Stream Zone.Identifier
# [ZoneTransfer]
# ZoneId=3          → 3 = Internet (téléchargé depuis internet)

# Chercher des ADS suspects dans un dossier
Get-ChildItem -Recurse | ForEach-Object {
  Get-Item $_.FullName -Stream * | Where-Object Stream -ne ':$DATA'
}

# Cacher un exécutable dans un ADS (technique malware)
cmd.exe /c type payload.exe > innocent.txt:payload
cmd.exe /c wscript.exe innocent.txt:payload   # Exécuter l'ADS caché
```

### Arborescence et chemins critiques

```
C:\                            → Volume système principal
├── Windows\                   → Système d'exploitation
│   ├── System32\              → Binaires système 64 bits
│   │   ├── drivers\           → Drivers kernel (.sys)
│   │   ├── config\            → Ruches du registre (SAM, SYSTEM, SECURITY...)
│   │   ├── winevt\Logs\       → Event logs (.evtx)
│   │   └── LogFiles\          → Logs supplémentaires
│   ├── SysWOW64\              → Binaires 32 bits (WOW64)
│   ├── Temp\                  → Temporaire système
│   └── Prefetch\              → Fichiers prefetch (traçabilité exécution)
├── Users\                     → Profils utilisateurs
│   ├── [Username]\
│   │   ├── AppData\           → Données applications (souvent cachée)
│   │   │   ├── Roaming\       → Données synchronisées sur le réseau
│   │   │   ├── Local\         → Données locales uniquement
│   │   │   └── LocalLow\      → Données avec intégrité basse
│   │   ├── Desktop\           → Bureau
│   │   ├── Documents\         → Documents
│   │   └── Downloads\         → Téléchargements
│   └── Public\                → Partagé entre utilisateurs
├── Program Files\             → Applications 64 bits
├── Program Files (x86)\       → Applications 32 bits
├── ProgramData\               → Données applications (tous utilisateurs)
└── Temp\  (C:\Windows\Temp)   → Temporaire global
```

### Chemins forensiques prioritaires

```
Persistance (malware) :
  C:\Users\[user]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\
  C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\
  C:\Windows\System32\Tasks\         → Tâches planifiées (XML)
  C:\Windows\Tasks\                  → Anciennes tâches planifiées
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run     → Registre
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run     → Registre

Authentification et credentials :
  C:\Windows\System32\config\SAM     → Base de données des comptes locaux
  C:\Windows\System32\config\SYSTEM  → Clé de déchiffrement SAM
  C:\Windows\NTDS\ntds.dit           → Base AD (sur les DCs)
  C:\Users\[user]\AppData\Local\Microsoft\Credentials\   → Credentials cachés
  %LocalAppData%\Microsoft\Vault\    → Windows Vault

Traces d'activité :
  C:\Windows\Prefetch\               → Empreinte d'exécution des programmes
  C:\Windows\System32\winevt\Logs\   → Event logs (.evtx)
  C:\Users\[user]\AppData\Roaming\Microsoft\Windows\Recent\ → Fichiers récents
  %LocalAppData%\ConnectedDevicesPlatform\   → Activités récentes
  %AppData%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt → Historique PS

Logs et diagnostics :
  C:\Windows\System32\winevt\Logs\Security.evtx
  C:\Windows\System32\winevt\Logs\System.evtx
  C:\Windows\System32\winevt\Logs\Application.evtx
  C:\Windows\System32\winevt\Logs\Microsoft-Windows-PowerShell%4Operational.evtx
  C:\Windows\System32\winevt\Logs\Microsoft-Windows-Sysmon%4Operational.evtx
```

---

## 3. Registre Windows

### Structure du registre

Le **registre** est une base de données hiérarchique centralisée stockant la configuration du système et des applications.

```
Ruches principales (hives) :

HKEY_LOCAL_MACHINE (HKLM)
  → Configuration du système, indépendante des utilisateurs
  → SOFTWARE, SYSTEM, SECURITY, SAM, HARDWARE
  → Fichiers sur disque : C:\Windows\System32\config\

HKEY_CURRENT_USER (HKCU)
  → Configuration de l'utilisateur connecté
  → Alias vers HKEY_USERS\[SID de l'utilisateur]
  → Fichier sur disque : C:\Users\[user]\NTUSER.DAT

HKEY_USERS (HKU)
  → Contient le profil de chaque utilisateur chargé
  → HKU\.DEFAULT → profil par défaut
  → HKU\[SID] → profil de l'utilisateur [SID]

HKEY_CLASSES_ROOT (HKCR)
  → Types de fichiers, extensions, associations
  → Fusion de HKLM\SOFTWARE\Classes et HKCU\SOFTWARE\Classes

HKEY_CURRENT_CONFIG (HKCC)
  → Configuration matérielle courante (profil matériel actif)
```

### Clés de registre critiques pour la sécurité

```
Persistance (Run keys) :
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
  HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
  HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run
  HKLM\SYSTEM\CurrentControlSet\Services   → Services Windows (démarrent au boot)

Services et drivers :
  HKLM\SYSTEM\CurrentControlSet\Services\[nom_service]\
    ImagePath    → Chemin vers l'exécutable
    Start        → 0=boot, 1=system, 2=auto, 3=demand, 4=disabled
    Type         → 1=driver, 16=service own process, 32=service shared

Sécurité et politiques :
  HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
    → Userinit, Shell (si modifié = backdoor)
  HKLM\SYSTEM\CurrentControlSet\Control\Lsa
    → Packages d'authentification (NTLM, Kerberos)
    → RunAsPPL (protection de lsass)
  HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate
    → Configuration des mises à jour
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    → UAC, politiques système

AppCompatFlags (technique de hijacking) :
  HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Custom
  HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Custom
```

```powershell
# Lire une clé de registre
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

# Voir les valeurs de démarrage automatique (autorun)
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" | Select-Object *
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" | Select-Object *

# Lister les services du registre
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\*" |
  Select-Object PSChildName, ImagePath, Start, Type |
  Where-Object Start -le 2   # Boot et system drivers

# Vérifier Winlogon (backdoor possible)
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" |
  Select-Object Userinit, Shell
# Valeurs normales :
# Userinit = C:\Windows\system32\userinit.exe,
# Shell     = explorer.exe

# CMD : exporter une clé
reg query "HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
reg export "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" C:\run_keys.reg

# Autorunsc (Sysinternals) : voir TOUS les points de démarrage automatique
autorunsc.exe -a -c -h > autorun_output.csv
```

### Fichiers des ruches (hives)

```
Sur disque (C:\Windows\System32\config\) :
  SAM         → Security Account Manager (comptes locaux et leurs hashes)
  SYSTEM      → Config système, BootKey (clé de chiffrement du SAM)
  SECURITY    → Politiques de sécurité locales, LSA secrets
  SOFTWARE    → Configuration applications et système
  DEFAULT     → Profil par défaut (utilisé avant login)
  HARDWARE    → Détecté dynamiquement au boot, pas de fichier fixe

SAM est verrouillé pendant que Windows tourne.
Extraction offline possible (live system via shadow copy, ou mount depuis live USB).
```

---

## 4. Mécanismes de sécurité natifs

### UAC (User Account Control)

**UAC** est le mécanisme d'élévation de privilèges introduit dans Vista. Il demande confirmation avant d'exécuter des actions administratives.

```
Fonctionnement :
  Même les admins ont deux tokens :
    Token filtré (Standard User) → utilisé par défaut
    Token complet (Administrator) → utilisé après confirmation UAC

Niveaux UAC (de 0 à 3) :
  0 = Jamais notifier      → Désactivé complètement (dangereux)
  1 = Notifier uniquement les apps  → Notifie si app demande admin
  2 = Notifier (défaut)    → Notifie si app demande admin ou si paramètre Windows change
  3 = Toujours notifier    → Notifie même pour les changements de paramètres Windows

Registre UAC :
  HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    EnableLUA         = 1 (activé) ou 0 (désactivé)
    ConsentPromptBehaviorAdmin = 2 (défaut), 0 = pas de prompt
    PromptOnSecureDesktop = 1 (bureau sécurisé isolé)
```

```powershell
# Vérifier le niveau UAC
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" |
  Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop

# UAC désactivé = EnableLUA = 0 → alerte de sécurité
```

### Windows Defender et Antimalware Scan Interface (AMSI)

```
Windows Defender (Microsoft Defender Antivirus) :
  → Antivirus intégré depuis Windows 8
  → Moteur : MsMpEng.exe
  → Signatures : C:\ProgramData\Microsoft\Windows Defender\Definition Updates\
  → Logs : Event Viewer → Microsoft → Windows → Windows Defender

AMSI (Antimalware Scan Interface) :
  → API permettant aux AV de scanner le contenu avant exécution
  → Scanne les scripts PowerShell, VBScript, JScript en mémoire
  → Bypass AMSI = objectif courant des malwares (patch AMSI en mémoire)
  → Providers AMSI enregistrés dans le registre :
    HKLM\SOFTWARE\Microsoft\AMSI\Providers\
```

```powershell
# Voir l'état de Defender
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntispywareEnabled,
  AntivirusEnabled, RealTimeProtectionEnabled, IoavProtectionEnabled

# Désactiver temporairement (administration légitime)
Set-MpPreference -DisableRealtimeMonitoring $true

# Exclusions définies (souvent abusées par les malwares)
Get-MpPreference | Select-Object ExclusionPath, ExclusionExtension, ExclusionProcess

# Historique des détections
Get-MpThreatDetection

# Voir les providers AMSI (AMSI bypass investigation)
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\AMSI\Providers\"
```

### Windows Firewall

```powershell
# État du pare-feu
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction

# Lister toutes les règles actives
Get-NetFirewallRule | Where-Object Enabled -eq True |
  Select-Object DisplayName, Direction, Action, Profile |
  Format-Table -AutoSize

# Règles autorisant les connexions entrantes
Get-NetFirewallRule | Where-Object {
  $_.Enabled -eq 'True' -and
  $_.Direction -eq 'Inbound' -and
  $_.Action -eq 'Allow'
} | Select-Object DisplayName, Profile

# Voir les ports ouverts par les règles firewall
Get-NetFirewallRule -Direction Inbound -Enabled True |
  Get-NetFirewallPortFilter |
  Select-Object LocalPort, Protocol

# Créer une règle
New-NetFirewallRule -DisplayName "Bloquer port 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block

# CMD équivalent
netsh advfirewall show allprofiles
netsh advfirewall firewall show rule name=all
```

### AppLocker et WDAC

**AppLocker** et **WDAC (Windows Defender Application Control)** contrôlent quelles applications peuvent s'exécuter.

```
AppLocker (Enterprise, requiert Windows 10 Enterprise/Education) :
  → Règles par chemin, hash, ou éditeur (signature)
  → Types de règles : Executable (.exe), Script, MSI, DLL, Packaged apps
  → Modes : Audit (log seulement) ou Enforce (bloquer)
  → Gestion via GPO ou PowerShell
  → Logs dans : Event Viewer → AppLocker

WDAC (successeur d'AppLocker, plus robuste) :
  → Politique de niveau kernel (Device Guard)
  → Résistant aux admins locaux (seul SYSTEM peut modifier)
  → Politiques au format XML déployées via GPO ou MDM
```

```powershell
# Voir les politiques AppLocker actives
Get-AppLockerPolicy -Effective | Format-List

# Tester si un fichier passerait AppLocker
Test-AppLockerPolicy -Path C:\Test\app.exe -User Everyone

# Voir les logs AppLocker (events bloqués)
Get-WinEvent -LogName "Microsoft-Windows-AppLocker/EXE and DLL" |
  Select-Object TimeCreated, Message | Format-List
```

### Credential Guard et Device Guard

```
Credential Guard (Windows 10 Entreprise) :
  → Isole LSASS dans un conteneur virtualisé (VTL 1)
  → Les hashes NTLM et tickets Kerberos NE sont plus en mémoire accessible
  → Rend le Pass-the-Hash et le Mimikatz inefficaces
  → Requiert : Hyper-V, UEFI Secure Boot, virtualisation CPU

Vérification :
  msinfo32 → Sécurité basée sur la virtualisation : Running
  Get-ComputerInfo | Select-Object *DeviceGuard*

Device Guard (Intégrité du code par virtualisation - HVCI) :
  → Vérifie l'intégrité des drivers et du code kernel en VTL 1
  → Un driver non signé est bloqué même si l'attaquant a les droits admin
```

### BitLocker

**BitLocker** est le chiffrement de volumes Windows.

```
Algorithme : AES-XTS 128 ou 256 bits (depuis Windows 10 1511)
Protecteurs de clé :
  TPM seul         → Déverrouillage automatique, moins sécurisé
  TPM + PIN        → Recommandé : TPM valide le boot + PIN à saisir
  TPM + clé USB    → TPM + clé USB au démarrage
  Mot de passe     → Sans TPM, mot de passe à chaque démarrage
  Clé de récupération → 48 chiffres, backup obligatoire (AD, Azure AD, fichier)
```

```powershell
# Voir l'état BitLocker
Get-BitLockerVolume

# Voir le protecteur utilisé
Get-BitLockerVolume C: | Select-Object -ExpandProperty KeyProtector

# Activer BitLocker
Enable-BitLocker -MountPoint "C:" -EncryptionMethod XtsAes256 -TpmProtector

# Sauvegarder la clé de récupération vers AD
Backup-BitLockerKeyProtector -MountPoint "C:" -KeyProtectorId (Get-BitLockerVolume C:).KeyProtector[0].KeyProtectorId

# CMD
manage-bde -status C:
manage-bde -protectors -get C:
```

---

## 5. Gestion des processus et services

### Services Windows (SCM)

Le **Service Control Manager (SCM)** gère les services Windows (équivalent systemd).

```
Types de services :
  Own Process   → Service dans son propre processus (svchost.exe dédié)
  Shared Process → Plusieurs services dans un même svchost.exe (économie RAM)
  Driver        → Pilote kernel (.sys) chargé comme service

Comptes de service (du moins au plus privilégié) :
  NT AUTHORITY\LocalService    → Minimale, accès réseau limité
  NT AUTHORITY\NetworkService  → Réseau autorisé, droits locaux limités
  NT AUTHORITY\LocalSystem     → Équivalent root, accès complet
  NT AUTHORITY\SYSTEM          → Identique LocalSystem

Types de démarrage :
  Boot           → Chargé au démarrage du kernel (drivers critiques)
  System         → Chargé juste après (session manager)
  Automatic      → Démarré automatiquement après Windows
  Automatic (Delayed) → Démarré après les services auto (meilleures perfs boot)
  Manual         → Démarré à la demande
  Disabled       → Ne peut pas démarrer
```

```powershell
# Lister les services
Get-Service
Get-Service | Where-Object Status -eq "Running"

# Services démarrant en SYSTEM (potentiel vecteur PrivEsc)
Get-WmiObject Win32_Service | Where-Object StartName -eq "LocalSystem" |
  Select-Object Name, PathName, StartMode | Format-Table -AutoSize

# Services non-Microsoft en cours
Get-WmiObject Win32_Service |
  Where-Object {$_.PathName -notmatch "system32|SysWOW64|Microsoft"} |
  Select-Object Name, PathName, StartName, State

# Créer un service (persistance ou installation légitime)
sc.exe create MonService binpath="C:\Malware\shell.exe" start=auto
New-Service -Name "MonService" -BinaryPathName "C:\App\service.exe" -StartupType Automatic

# Gestion
Start-Service -Name nginx
Stop-Service -Name nginx
Restart-Service -Name nginx
Set-Service -Name nginx -StartupType Disabled
```

### Tâches planifiées

```powershell
# Lister toutes les tâches planifiées
Get-ScheduledTask | Format-Table TaskName, TaskPath, State

# Tâches non-Microsoft (potentiel persistance)
Get-ScheduledTask | Where-Object {$_.Author -notmatch "Microsoft"} |
  Select-Object TaskName, Author, State, TaskPath

# Détails d'une tâche
Get-ScheduledTask -TaskName "NomTache" | Select-Object -ExpandProperty Actions
Get-ScheduledTaskInfo -TaskName "NomTache"

# Tâches se lançant au login utilisateur
Get-ScheduledTask | Where-Object {
  $_.Triggers | Where-Object {$_.CimClass.CimClassName -eq "MSFT_TaskLogonTrigger"}
}

# Voir les tâches via le registre
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tasks"

# CMD
schtasks /query /fo LIST /v | findstr "Task\|Status\|Run As"

# Créer une tâche (persistance)
schtasks /create /sc onlogon /tn "WindowsUpdate" /tr "C:\payload.exe" /ru SYSTEM
```

### svchost.exe : comprendre les groupes de services

```powershell
# Voir quels services tournent dans chaque instance svchost
tasklist /svc | findstr svchost
Get-Process svchost | ForEach-Object {
  $pid = $_.Id
  "PID $pid :"
  Get-WmiObject Win32_Service | Where-Object ProcessId -eq $pid | Select-Object Name
}

# Un seul service par svchost (depuis Windows 10 1703 avec assez de RAM)
# C'est normal d'avoir beaucoup d'instances svchost

# Vérifier si un svchost.exe est légitime
# Chemin légitime UNIQUEMENT : C:\Windows\System32\svchost.exe
# Toute autre localisation = suspect
Get-Process svchost | Select-Object Id, Path
```

---

## 6. Réseau : pile, protocoles et services

### Configuration réseau

```powershell
# Interfaces réseau
Get-NetAdapter
Get-NetIPAddress
Get-NetIPConfiguration

# Routes
Get-NetRoute
route print

# Connexions actives
Get-NetTCPConnection | Where-Object State -eq "Established"
Get-NetTCPConnection | Where-Object State -eq "Listen"

# Ports en écoute avec processus
Get-NetTCPConnection -State Listen | ForEach-Object {
  $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
  [PSCustomObject]@{
    LocalPort  = $_.LocalPort
    State      = $_.State
    PID        = $_.OwningProcess
    ProcessName= $proc.Name
  }
} | Sort-Object LocalPort | Format-Table

# DNS
Resolve-DnsName google.com
nslookup google.com
ipconfig /displaydns                # Cache DNS local
ipconfig /flushdns                  # Vider le cache DNS

# Voir le fichier hosts (détournement DNS possible)
Get-Content C:\Windows\System32\drivers\etc\hosts
# Entrées non-standard = suspect
```

### Protocoles d'authentification réseau

```
NTLM (NT LAN Manager) - LEGACY :
  → Authentification challenge-response
  → Fonctionne sans AD (comptes locaux, workgroups)
  → NTLMv1 : CASSÉ (ne jamais utiliser)
  → NTLMv2 : encore acceptable mais vulnérable au relay
  → Vulnérabilités : Pass-the-Hash, NTLM Relay, Responder

Kerberos - STANDARD ACTUEL :
  → Protocole d'authentification réseau basé sur des tickets
  → Requiert un KDC (Key Distribution Center) = Domain Controller
  → Plus sûr que NTLM, moins de credentials exposés
  → Vulnérabilités : Kerberoasting, AS-REP Roasting, Golden Ticket, Pass-the-Ticket

SMB (Server Message Block) :
  → Partage de fichiers, imprimantes, named pipes
  → SMBv1 : CASSÉ (EternalBlue MS17-010, WannaCry)
  → SMBv2 : sûr avec patches
  → SMBv3 : chiffrement natif supporté
  → Port 445 TCP

RDP (Remote Desktop Protocol) :
  → Accès bureau à distance
  → Port 3389 TCP
  → Vulnérabilités : BlueKeep (CVE-2019-0708), DejaBlue
  → NLA (Network Level Authentication) doit être activé
```

```powershell
# Vérifier si SMBv1 est activé (DOIT être désactivé)
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
# EnableSMB1Protocol : False ← correct

# Désactiver SMBv1
Set-SmbServerConfiguration -EnableSMB1Protocol $false

# Vérifier NLA pour RDP
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" |
  Select-Object UserAuthentication
# UserAuthentication : 1 = NLA activé ← correct

# Connexions RDP actives
query session
query user

# Partages SMB actifs
Get-SmbShare
Get-SmbSession                      # Sessions ouvertes
Get-SmbOpenFile                     # Fichiers ouverts via SMB
```

---

## 7. Authentification et identité Windows

### SAM : comptes locaux

La **SAM (Security Account Manager)** est la base de données des comptes locaux. Elle stocke les hashes NT des mots de passe.

```
Emplacement : C:\Windows\System32\config\SAM
Chiffrement : la SAM est chiffrée avec le BootKey extrait de la ruche SYSTEM
Hash stocké : NT Hash (MD4 du mot de passe Unicode)
              LM Hash (désactivé par défaut depuis Vista)

Structure :
  SID de la machine (unique par installation)
  Pour chaque compte :
    → Nom d'utilisateur
    → NT Hash du mot de passe
    → Flags (compte actif/désactivé, expiration...)

SID (Security Identifier) :
  Format : S-1-5-21-[sous-autorité1]-[sous-autorité2]-[sous-autorité3]-[RID]
  RID (Relative ID) connus :
    500 → Administrator (built-in)
    501 → Guest
    502 → KRBTGT (Kerberos)
    1000+ → Comptes utilisateurs créés
```

```powershell
# Lister les comptes locaux
Get-LocalUser
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordExpires

# Membres du groupe Administrateurs local
Get-LocalGroupMember -Group "Administrators"

# Voir les SIDs
Get-LocalUser | Select-Object Name, SID
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value  # SID courant

# Chercher le compte Administrator par SID
Get-LocalUser | Where-Object SID -match "-500$"
```

### LSASS : le cœur de l'authentification

**LSASS (Local Security Authority Subsystem Service)** gère toutes les authentifications Windows.

```
Rôle de lsass.exe :
  → Valide les authentifications (NTLM, Kerberos, LDAP, certificats)
  → Stocke les credentials en mémoire (tokens, hashes, tickets Kerberos)
  → Gère les politiques de sécurité locales
  → Crée les tokens d'accès pour les sessions utilisateur

Credentials en mémoire LSASS (cible de Mimikatz) :
  NT Hash          → Hash du mot de passe (utilisé pour PTH)
  Mot de passe en clair → Si WDigest activé (désactivé par défaut W8.1+)
  Tickets Kerberos → TGT et TGS (utilisés pour PTT)
  Certificats      → Certs avec clé privée

Protection de lsass :
  PPL (Protected Process Light) → lsass ne peut pas être lu par les admins
  Credential Guard → Isole lsass dans un conteneur VTL1
  
Vérifier PPL :
  Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" | Select-Object RunAsPPL
  # RunAsPPL = 1 → lsass protégé
```

### Tokens Windows : modèle d'accès

```
Token d'accès = carte d'identité d'un processus / thread

Contenu d'un token :
  SID de l'utilisateur
  SIDs des groupes (Domain Admins, Administrators, Everyone...)
  Privilèges (SeDebugPrivilege, SeImpersonatePrivilege...)
  Niveau d'intégrité (Low, Medium, High, System)

Niveaux d'intégrité (Mandatory Integrity Control) :
  Low      → Processus sandboxés (IE Protected Mode, navigateurs)
  Medium   → Processus utilisateur standard
  High     → Processus avec droits Admin (après élévation UAC)
  System   → SYSTEM, drivers, kernel

Impersonation :
  → Un processus peut utiliser le token d'un autre utilisateur
  → Requiert SeImpersonatePrivilege (accordé aux services IIS, SQL...)
  → Exploitable si l'attaquant compromet un service avec ce droit
  → Voir PrintSpoofer, RoguePotato, JuicyPotato pour les exploits

Commandes token :
  whoami /all              → Token courant avec tous les détails
  whoami /priv             → Privilèges du token courant
  whoami /groups           → Groupes du token courant
```

### Kerberos : tickets et délégation

```
Flux d'authentification Kerberos :

Client          KDC (DC)         Serveur cible
  │                 │                 │
  │ AS-REQ          │                 │
  │──────────────►  │                 │
  │ AS-REP (TGT)    │                 │
  │ ◄────────────── │                 │
  │                 │                 │
  │ TGS-REQ (TGT)   │                 │
  │──────────────►  │                 │
  │ TGS-REP (ST)    │                 │
  │ ◄────────────── │                 │
  │                                   │
  │ AP-REQ (ST)                       │
  │──────────────────────────────────►│
  │ AP-REP (session établie)          │
  │ ◄─────────────────────────────────│

TGT = Ticket-Granting Ticket (preuve d'identité, valable 10h)
ST  = Service Ticket (accès à un service spécifique)
KDC = Key Distribution Center (rôle du Domain Controller)
krbtgt = compte dont le hash chiffre les TGTs (TRÈS sensible)
```

```cmd
# Voir les tickets Kerberos en cache
klist
klist tickets

# Purger les tickets
klist purge

# PowerShell
[System.Security.Principal.WindowsIdentity]::GetCurrent().Claims
```

---

## 8. Active Directory : fondamentaux

### Structure AD

**Active Directory** est le service d'annuaire Microsoft pour les environnements d'entreprise. Il centralise l'authentification, les autorisations, et les politiques.

```
Hiérarchie AD :

Forest (Forêt)
  └── Domain (Domaine)          → entreprise.local
       ├── Organizational Unit (OU)   → Unité organisationnelle
       │    ├── Users             → Comptes utilisateurs
       │    ├── Computers         → Comptes machines
       │    └── Groups            → Groupes de sécurité
       └── Domain Controllers    → Serveurs AD (au moins 2 recommandé)

Objets AD :
  User Account    → Compte utilisateur (SamAccountName, UPN, SID)
  Computer Account → Machine jointe au domaine
  Group           → Security Group (droits) ou Distribution Group (email)
  Group Policy Object (GPO) → Politique appliquée à des OU
  Service Principal Name (SPN) → Identifiant d'un service (cible Kerberoasting)
```

```powershell
# (Requiert RSAT ou être sur un DC)

# Informations sur le domaine
Get-ADDomain

# Lister les utilisateurs AD
Get-ADUser -Filter * | Select-Object SamAccountName, Enabled, PasswordLastSet

# Membres du groupe Domain Admins (groupe le plus sensible)
Get-ADGroupMember "Domain Admins" | Select-Object SamAccountName, ObjectClass

# Membres Enterprise Admins (encore plus sensible)
Get-ADGroupMember "Enterprise Admins" | Select-Object SamAccountName

# Comptes avec password ne expire jamais (mauvaise pratique)
Get-ADUser -Filter {PasswordNeverExpires -eq $true} | Select-Object SamAccountName

# Comptes désactivés
Get-ADUser -Filter {Enabled -eq $false} | Select-Object SamAccountName

# Trouver les SPNs (cibles Kerberoasting)
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName |
  Select-Object SamAccountName, ServicePrincipalName

# Trusts AD
Get-ADTrust -Filter *

# GPOs appliquées à l'OU courant
Get-GPResultantSetOfPolicy -ReportType Html -Path C:\gpo_report.html
gpresult /R /SCOPE COMPUTER
```

### GPO (Group Policy Objects)

```
Les GPO permettent de configurer centralement :
  → Politiques de mots de passe (longueur, complexité, expiration)
  → Restrictions AppLocker/WDAC
  → Configuration du pare-feu
  → Scripts de connexion/déconnexion
  → Paramètres de sécurité (audit, UAC, NTLM...)
  → Déploiement de logiciels
  → Montage de lecteurs réseau

Ordre d'application des GPO (de bas en haut, le dernier gagne) :
  Local Policy    → politique locale de la machine
  Site            → liée à un site AD
  Domain          → liée au domaine entier
  OU              → liée à l'OU de l'objet

GPO de sécurité critiques à auditer :
  Minimum password length ≥ 12
  Password complexity = Enabled
  Account lockout threshold ≤ 5
  Audit policy = Success and Failure pour logon, privilege use, policy change
  Restrict NTLM = Deny ou Audit
  Credential Guard = Enabled
```

---

## 9. Logs et Event IDs

### Canaux de logs Windows

```
Logs classiques :
  Security.evtx    → Authentification, droits, audits de sécurité
  System.evtx      → Événements OS, services, drivers, BSOD
  Application.evtx → Applications et services utilisateur

Logs spécialisés importants :
  Microsoft-Windows-PowerShell%4Operational.evtx   → Commandes PS exécutées
  Microsoft-Windows-Sysmon%4Operational.evtx        → Logs Sysmon enrichis
  Microsoft-Windows-TaskScheduler%4Operational.evtx → Tâches planifiées
  Microsoft-Windows-WinRM%4Operational.evtx          → WinRM (PowerShell remoting)
  Microsoft-Windows-AppLocker%4EXE and DLL.evtx      → AppLocker blocks
  Microsoft-Windows-Bits-Client%4Operational.evtx    → BITS (téléchargements)
  Microsoft-Windows-TerminalServices*               → RDP
```

### Event IDs critiques

**Authentification :**

| ID | Description | Ce que je cherche |
|----|-------------|-------------------|
| **4624** | Connexion réussie | Logon Type (3=réseau, 10=RDP), IP source |
| **4625** | Échec de connexion | Brute force, utilisateurs ciblés, IP source |
| **4634** | Déconnexion | Durée de session |
| **4647** | Déconnexion initiée utilisateur | Fin de session interactive |
| **4648** | Connexion avec credentials explicites | Runas, Pass-the-Hash |
| **4672** | Privilèges spéciaux à la connexion | Connexion compte administrateur |
| **4768** | TGT Kerberos demandé | Énumération AD, AS-REP Roasting |
| **4769** | Service Ticket Kerberos demandé | Kerberoasting |
| **4771** | Échec pré-authentification Kerberos | Brute force AD |
| **4776** | Validation credentials NTLM | Pass-the-Hash NTLM |

**Gestion des comptes :**

| ID | Description | Ce que je cherche |
|----|-------------|-------------------|
| **4720** | Compte créé | Backdoor possible |
| **4722** | Compte activé | Réactivation suspecte |
| **4725** | Compte désactivé | Action administrative |
| **4726** | Compte supprimé | Suppression malveillante |
| **4728** | Ajout groupe global | Domain Admins, Enterprise Admins |
| **4732** | Ajout groupe local | Groupe Administrateurs local |
| **4740** | Compte verrouillé | Brute force ou lockout outil |

**Processus et exécution :**

| ID | Description | Ce que je cherche |
|----|-------------|-------------------|
| **4688** | Processus créé | Commande complète (si audité), process parent |
| **4689** | Processus terminé | Durée d'exécution |
| **4698** | Tâche planifiée créée | Persistance |
| **4702** | Tâche planifiée modifiée | Modification backdoor |
| **4703** | Token modifié | Impersonation |
| **4704** | Privilège assigné | Ajout de privilege à un compte |

**Système et politiques :**

| ID | Description | Ce que je cherche |
|----|-------------|-------------------|
| **1102** | Journal Sécurité effacé | Tentative de couverture de traces |
| **104** | Journal Système effacé | Tentative de couverture |
| **7045** | Service installé | Nouveau service (malware possible) |
| **7036** | État service changé | Service démarré/arrêté |
| **4719** | Politique d'audit modifiée | Désactivation de l'audit |

**PowerShell :**

| ID | Canal | Description |
|----|-------|-------------|
| **4103** | PS/Operational | Module logging : commandes exécutées |
| **4104** | PS/Operational | Script block logging : script complet |
| **4105** | PS/Operational | Début d'exécution script |
| **4106** | PS/Operational | Fin d'exécution script |

```powershell
# Requêtes Event Log

# Échecs de connexion dernière heure
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)}

# Connexions RDP (Logon Type 10)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
  Where-Object {$_.Message -match "Logon Type:\s+10"} |
  Select-Object TimeCreated, @{n='Message';e={$_.Message -replace '\s+', ' '}}

# Créations de compte
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720} |
  Select-Object TimeCreated, Message

# Journal effacé
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102}
Get-WinEvent -FilterHashtable @{LogName='System'; Id=104}

# Nouveaux services
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045} |
  Select-Object TimeCreated, Message

# Scripts PowerShell exécutés (nécessite script block logging activé)
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" |
  Where-Object Id -eq 4104 |
  Select-Object TimeCreated, @{n='Script';e={$_.Properties[2].Value}} |
  Where-Object Script -match "Invoke-|IEX|DownloadString|EncodedCommand"

# Brute force : IPs avec > 10 échecs
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)} |
  ForEach-Object {
    [xml]$xml = $_.ToXml()
    $xml.Event.EventData.Data | Where-Object Name -eq 'IpAddress' | Select-Object '#text'
  } | Group-Object '#text' | Where-Object Count -gt 10 | Sort-Object Count -Descending
```

### Sysmon : logs enrichis

**Sysmon (System Monitor)** de Sysinternals est l'outil de logging le plus puissant pour Windows.

```
Event IDs Sysmon essentiels :

ID 1  : Process Create    → CommandLine complète, hash, parent process, user
ID 2  : File Creation Time Changed → Timestomping (manipulation des timestamps)
ID 3  : Network Connection → IP src/dst, port, processus initiateur
ID 5  : Process Terminated
ID 7  : Image Loaded      → DLL chargée (DLL hijacking)
ID 8  : CreateRemoteThread → Injection de thread dans un autre processus
ID 10 : ProcessAccess     → Accès à la mémoire d'un autre processus (lsass dump !)
ID 11 : FileCreate        → Création de fichier avec hash
ID 12 : RegistryEvent     → Clé créée/supprimée
ID 13 : RegistryValueSet  → Valeur de registre modifiée (Run keys !)
ID 15 : FileCreateStreamHash → ADS créé
ID 17 : PipeEvent         → Named pipe créé (mouvement latéral)
ID 22 : DNSEvent          → Requêtes DNS (C2 communication)
ID 23 : FileDelete        → Fichier supprimé (tentative de couverture)
ID 25 : ProcessTampering  → Tentative d'injection/hollowing détectée
```

```powershell
# Installation Sysmon avec config
sysmon64.exe -accepteula -i sysmonconfig.xml

# Mise à jour de la config
sysmon64.exe -c sysmonconfig.xml

# Voir les logs Sysmon
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" |
  Where-Object Id -eq 1 |   # Process Create
  Select-Object TimeCreated, @{n='Command';e={$_.Properties[10].Value}} |
  Format-Table

# Chercher des connexions réseau suspectes
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" |
  Where-Object Id -eq 3 |   # Network Connection
  ForEach-Object {
    [xml]$xml = $_.ToXml()
    [PSCustomObject]@{
      Time    = $_.TimeCreated
      Process = ($xml.Event.EventData.Data | Where-Object Name -eq 'Image').'#text'
      DestIP  = ($xml.Event.EventData.Data | Where-Object Name -eq 'DestinationIp').'#text'
      DestPort= ($xml.Event.EventData.Data | Where-Object Name -eq 'DestinationPort').'#text'
    }
  } | Where-Object DestPort -notin 80,443,53

# Accès mémoire lsass (ID 10) = tentative de dump
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" |
  Where-Object Id -eq 10 |
  ForEach-Object {
    [xml]$xml = $_.ToXml()
    $target = ($xml.Event.EventData.Data | Where-Object Name -eq 'TargetImage').'#text'
    if ($target -match "lsass") { $_ }
  } | Select-Object TimeCreated, Message
```

---

## 10. Forensics Windows : artefacts clés

### Prefetch : traçabilité des exécutions

Les fichiers **Prefetch** permettent de savoir quel programme a été exécuté et quand.

```
Localisation : C:\Windows\Prefetch\
Format : [NOMEXE]-[HASH].pf
Rétention : 128 fichiers (par défaut)
Activation : activé par défaut sur stations, désactivé sur serveurs

Informations stockées :
  → Nom de l'exécutable
  → Nombre d'exécutions
  → Timestamp de la dernière exécution
  → 7 timestamps des exécutions précédentes (W10+)
  → Fichiers et répertoires accédés lors de l'exécution
```

```powershell
# Lister les fichiers prefetch
Get-ChildItem C:\Windows\Prefetch\ -Filter "*.pf" |
  Sort-Object LastWriteTime -Descending |
  Select-Object Name, LastWriteTime | Format-Table

# Parser les prefetch (avec PECmd de Eric Zimmerman)
PECmd.exe -d C:\Windows\Prefetch\ --csv C:\output\

# Chercher un binaire spécifique dans les prefetch
Get-ChildItem C:\Windows\Prefetch\ | Where-Object Name -match "POWERSHELL"
Get-ChildItem C:\Windows\Prefetch\ | Where-Object Name -match "MIMIKATZ"
Get-ChildItem C:\Windows\Prefetch\ | Where-Object Name -match "PSEXEC"
```

### Windows Registry : artefacts forensiques

```powershell
# Dernières clés de registre accédées
# Via les UserAssist keys (exécutions de programmes)
$userAssistPath = "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist"
Get-ChildItem $userAssistPath -Recurse | Get-ItemProperty |
  Where-Object {$_.PSObject.Properties.Name -match "^{"}

# MRU (Most Recently Used) : fichiers récemment ouverts
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs" |
  Select-Object * -ExcludeProperty PS*

# Applications récemment exécutées
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"

# Réseaux Wi-Fi connus (traçabilité déplacements)
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Signatures\Unmanaged" |
  Get-ItemProperty | Select-Object ProfileName, FirstNetwork, DateLastConnected

# Volumes montés (clés USB, partages)
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Enum\USBSTOR" |
  Get-ChildItem | Get-ChildItem |
  ForEach-Object { Get-ItemProperty $_.PSPath | Select-Object FriendlyName, LocationInformation }

# Derniers fichiers ouverts dans les apps Office
Get-ChildItem "HKCU:\SOFTWARE\Microsoft\Office" -Recurse |
  Where-Object {$_.PSChildName -match "File MRU"} |
  Get-ItemProperty | Select-Object * -ExcludeProperty PS*
```

### Artefacts d'activité utilisateur

```powershell
# Recent Items (fichiers récemment accédés)
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Recent\" |
  Sort-Object LastWriteTime -Descending | Select-Object Name, LastWriteTime | head -30

# Jump Lists (fichiers récents par application)
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Recent\AutomaticDestinations\" |
  Sort-Object LastWriteTime -Descending | Select-Object Name, LastWriteTime

# Activités Windows (Timeline - nécessite ActivitiesCache.db)
$db = "$env:LOCALAPPDATA\ConnectedDevicesPlatform\L.*\ActivitiesCache.db"
# Parser avec outils forensiques (WxTCmd d'Eric Zimmerman)

# Historique PowerShell
$histFile = (Get-PSReadLineOption).HistorySavePath
Get-Content $histFile | Select-Object -Last 100

# Historique CMD
# Pas de fichier, seulement en mémoire pendant la session
# Récupérer via la clé de registre si encore chargée :
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"

# Fichiers temporaires
Get-ChildItem $env:TEMP | Sort-Object LastWriteTime -Descending | head -20
Get-ChildItem "C:\Windows\Temp" | Sort-Object LastWriteTime -Descending | head -20

# Corbeille (fichiers supprimés)
Get-ChildItem "C:\$Recycle.Bin\" -Recurse -Force |
  Select-Object FullName, LastWriteTime | Sort-Object LastWriteTime -Descending
```

### Mémoire : dump et analyse

```powershell
# Créer un dump mémoire de lsass (pour analyse offline)
# ATTENTION : déclenchera les AV, usage forensique uniquement

# Méthode Task Manager (GUI)
# Task Manager → Details → lsass.exe → Create dump file

# Via PowerShell (requiert admin)
$ProcessId = (Get-Process lsass).Id
$outputFile = "C:\lsass.dmp"
Add-Type @"
using System;
using System.Runtime.InteropServices;
public class MiniDump {
  [DllImport("dbghelp.dll")]
  public static extern bool MiniDumpWriteDump(IntPtr hProcess, uint processId,
    IntPtr hFile, uint dumpType, IntPtr expParam, IntPtr userStream, IntPtr callStack);
}
"@

# Analyse avec Mimikatz offline
# mimikatz.exe "sekurlsa::minidump lsass.dmp" "sekurlsa::logonpasswords" exit

# Dump mémoire système complet
# NotMyFault (Sysinternals) ou via WinPmem
NotMyFault64.exe /crash      # Provoque un BSOD + memory dump
# Configure → System Properties → Startup and Recovery → Complete Memory Dump
```

---

## 11. Hardening et durcissement

### CIS Benchmark Windows : priorités

```powershell
# Niveau 1 : Fondamentaux

# 1. BitLocker activé
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, EncryptionMethod

# 2. Windows Defender activé
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled

# 3. Pare-feu activé sur tous les profils
Get-NetFirewallProfile | Select-Object Name, Enabled

# 4. SMBv1 désactivé
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
# Doit être : False

# 5. NLA requis pour RDP
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" |
  Select-Object UserAuthentication
# Doit être : 1

# 6. UAC activé
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" |
  Select-Object EnableLUA
# Doit être : 1

# 7. AutoRun désactivé
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer" |
  Select-Object NoDriveTypeAutoRun
# 255 = désactivé pour tous les types de drives

# 8. Mises à jour automatiques
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" |
  Select-Object NoAutoUpdate, AUOptions
# NoAutoUpdate = 0, AUOptions = 4 (install auto)

# 9. Compte Invité désactivé
Get-LocalUser -Name Guest | Select-Object Enabled
# Doit être : False

# 10. Compte Administrator renommé
Get-LocalUser | Where-Object SID -match "-500$" | Select-Object Name
# Ne doit pas s'appeler "Administrator"
```

### Script d'audit sécurité rapide

```powershell
# Script d'audit basique Windows
Write-Host "=== AUDIT SÉCURITÉ WINDOWS ===" -ForegroundColor Cyan

# Comptes avec privilèges
Write-Host "`n[Administrateurs locaux]"
Get-LocalGroupMember "Administrators" | Select-Object Name, ObjectClass

# Droits de connexion réseau
Write-Host "`n[Comptes sans expiration de MDP]"
Get-LocalUser | Where-Object {$_.PasswordExpires -eq $null -and $_.Enabled} | Select-Object Name

# Services non-Microsoft
Write-Host "`n[Services tiers en auto]"
Get-WmiObject Win32_Service | Where-Object {
  $_.StartMode -eq 'Auto' -and
  $_.PathName -notmatch "system32|SysWOW64" -and
  $_.State -eq 'Running'
} | Select-Object Name, PathName | Format-Table -AutoSize

# Ports en écoute
Write-Host "`n[Ports TCP en écoute]"
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess |
  Sort-Object LocalPort | Format-Table

# SMBv1
Write-Host "`n[SMBv1 (doit être False)]"
(Get-SmbServerConfiguration).EnableSMB1Protocol

# Exclusions Defender (abus possible)
Write-Host "`n[Exclusions Windows Defender]"
(Get-MpPreference).ExclusionPath
(Get-MpPreference).ExclusionProcess

# Run keys registre
Write-Host "`n[Run Keys registre]"
Write-Host "HKLM:"
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" |
  Select-Object * -ExcludeProperty PS*
Write-Host "HKCU:"
Get-ItemProperty "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" |
  Select-Object * -ExcludeProperty PS*

# Tâches planifiées non-Microsoft
Write-Host "`n[Tâches planifiées non-Microsoft]"
Get-ScheduledTask | Where-Object {$_.Author -notmatch "Microsoft"} |
  Select-Object TaskName, Author, State | Format-Table
```

### Paramètres PowerShell

```powershell
# Activer le logging PowerShell (recommandé en prod)
# Via GPO ou directement :

# Script Block Logging
Set-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" `
  -Name EnableScriptBlockLogging -Value 1 -Type DWord -Force

# Module Logging
Set-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging" `
  -Name EnableModuleLogging -Value 1 -Type DWord -Force

# Transcription (log complet dans fichier texte)
Set-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription" `
  -Name EnableTranscripting -Value 1 -Type DWord -Force
Set-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription" `
  -Name OutputDirectory -Value "C:\PSLogs\" -Force

# Execution Policy (ne pas compter sur ça pour la sécurité, facilement bypassable)
Get-ExecutionPolicy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
# RemoteSigned = scripts locaux ok, scripts téléchargés requièrent signature

# Constrained Language Mode (vrai contrôle de sécurité)
$ExecutionContext.SessionState.LanguageMode
# ConstrainedLanguage = mode restreint (AppLocker/WDAC enforced)
# FullLanguage = mode complet
```

---

## 12. Vecteurs d'attaque et détection

### Pass-the-Hash (PtH)

```
Principe :
  NTLM n'a pas besoin du mot de passe en clair, seulement du hash NT.
  Un attaquant avec le hash NT peut s'authentifier sans connaître le MDP.

Prérequis :
  Avoir récupéré le hash NT depuis la SAM, NTDS.dit, ou la mémoire LSASS

Exécution (Impacket) :
  python psexec.py -hashes :NTHash administrator@cible.com

Défenses :
  → Credential Guard (rend le hash inaccessible depuis lsass)
  → Protected Users group (désactive NTLM pour les comptes membres)
  → Restreindre NTLM (GPO : Restrict NTLM → Outgoing)
  → Comptes LAPS (Local Admin Password Solution : MDP unique par machine)

Détection (Event IDs) :
  4624 avec Logon Type 3 + Logon Process = NtLmSsp + Workstation depuis IP inhabituelle
  4776 (NTLM validation) depuis une machine non attendue
```

### Kerberoasting

```
Principe :
  Tout utilisateur AD peut demander un Service Ticket (TGS) pour n'importe quel SPN.
  Le TGS est chiffré avec le hash NTLM du compte de service.
  L'attaquant crack le TGS offline pour obtenir le mot de passe du service.

Prérequis :
  Compte utilisateur AD valide (même peu privilégié)

Identification des cibles :
  Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName

Exécution :
  Rubeus.exe kerberoast /outfile:hashes.txt
  python GetUserSPNs.py -request -dc-ip DC_IP domain/user:password

Crack offline :
  hashcat -a 0 -m 13100 hashes.txt wordlist.txt

Défenses :
  → Mots de passe longs (+25 chars) sur les comptes de service
  → Managed Service Accounts (MSA) ou Group MSA (mots de passe auto 240 chars)
  → Désactiver les SPNs inutiles
  → AES uniquement pour Kerberos (éviter RC4)

Détection :
  4769 : nombreux TGS pour des comptes de service depuis un même utilisateur
  SamAccountName du requérant ≠ nom de l'hôte
```

### AS-REP Roasting

```
Principe :
  Si un compte AD a l'option "Do not require Kerberos preauthentication",
  n'importe qui peut demander un AS-REP pour ce compte sans s'authentifier.
  L'AS-REP contient des données chiffrées avec le hash du compte.
  Crackable offline.

Identification des cibles :
  Get-ADUser -Filter {DoesNotRequirePreAuth -eq $True} -Properties DoesNotRequirePreAuth

Exécution :
  Rubeus.exe asreproast /format:hashcat /outfile:asrep_hashes.txt
  python GetNPUsers.py domain/ -usersfile users.txt -format hashcat -dc-ip DC_IP

Crack :
  hashcat -a 0 -m 18200 asrep_hashes.txt wordlist.txt

Défense :
  Activer la pré-auth Kerberos sur TOUS les comptes sans exception
```

### DCSync

```
Principe :
  Les DCs répliquent les changements AD entre eux via le protocole MS-DRSR.
  Si un compte a les droits "Replicating Directory Changes" (souvent Domain Admins),
  il peut simuler un DC et demander la réplication de TOUS les hashes NTLM.
  Résultat : dump complet de l'annuaire sans accès physique au DC.

Prérequis :
  → Domain Admin, ou
  → Droits "Replicating Directory Changes" et "Replicating Directory Changes All"

Exécution (Mimikatz) :
  lsadump::dcsync /user:krbtgt                    # Hash du compte krbtgt
  lsadump::dcsync /all /csv                       # TOUS les comptes

Impacket (pas besoin de Mimikatz) :
  python secretsdump.py -just-dc domain/admin:password@DC_IP

Défense :
  → Surveiller les droits "Replicating Directory Changes" (seulement DCs)
  → Activer Privileged Access Workstations (PAW)
  → Credential Guard
  → Monitorer DRSUAPI calls depuis des IPs non-DC

Détection :
  4662 : accès objet AD avec droits de réplication
  Depuis une machine qui n'est PAS un DC
  Sur les propriétés msDS-NCReplChangedAtAllDCs
```

### Golden Ticket et Silver Ticket

```
Golden Ticket :
  → Faux TGT forgé avec le hash du compte krbtgt
  → Valide pour N'IMPORTE quel service, TOUT utilisateur
  → Durée de validité configurable par l'attaquant (10 ans)
  → Persiste même après changement de MDP utilisateur
    (valable jusqu'à double rotation du hash krbtgt)

  Prérequis : hash NTLM du compte krbtgt (via DCSync ou DC compromise)

  Mimikatz :
  kerberos::golden /user:AdministratorFalsifié /domain:corp.local
    /sid:S-1-5-21-... /krbtgt:HASH /ptt

  Défense :
  → Rotation du hash krbtgt DEUX fois (invalide les golden tickets)
  → Surveiller les tickets avec des durées anormalement longues
  → Protected Users group (limite les tickets Kerberos)

Silver Ticket :
  → Faux Service Ticket forgé pour un service spécifique
  → Avec le hash du compte de service (pas besoin du krbtgt)
  → Plus furtif (ne passe pas par le KDC)
  → Limité à un seul service

  Détection : 
  → Difficile (pas de trace sur le DC)
  → PAC validation forcée (KDC PAC Validation)
```

### Pass-the-Ticket (PtT)

```
Principe :
  Voler un ticket Kerberos TGT ou TGS de la mémoire LSASS
  et le réutiliser dans sa propre session.

Exécution :
  klist                                           # Voir les tickets en cache
  Rubeus.exe dump /service:krbtgt /nowrap         # Extraire les TGTs
  Rubeus.exe ptt /ticket:BASE64_TICKET             # Injecter un ticket

Défense :
  → Credential Guard (protège les tickets en mémoire)
  → Protected Users group (tickets avec TTL court, pas de délégation)
  → Surveiller les klist anormaux
```

### Mimikatz : l'outil de référence

```
Mimikatz est l'outil d'extraction de credentials Windows le plus connu.

Commandes clés :
  sekurlsa::logonpasswords  → Hashes et mots de passe en clair depuis LSASS
  sekurlsa::wdigest         → Mots de passe WDigest (si activé)
  sekurlsa::kerberos        → Tickets Kerberos
  lsadump::sam              → Dump de la SAM (comptes locaux)
  lsadump::lsa /patch       → LSA secrets
  lsadump::dcsync /all      → DCSync (tous les hashes AD)
  privilege::debug          → Demande SeDebugPrivilege
  token::elevate            → Impersonate SYSTEM

Défenses contre Mimikatz :
  → Credential Guard (rend les hashes inaccessibles depuis lsass)
  → RunAsPPL pour lsass (protège lsass contre l'injection)
  → AV/EDR avec protection mémoire lsass
  → Désactiver WDigest : HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest UseLogonCredential = 0

Détection :
  Sysmon ID 10 : ProcessAccess sur lsass.exe
  Windows Defender : détecte les signatures Mimikatz
  Event 4656 : tentative d'accès à un objet protégé
```

---

## 13. Commandes essentielles

### Informations système (CMD et PowerShell)

```cmd
:: CMD
systeminfo                           :: Infos système complètes
ver                                  :: Version Windows
hostname                             :: Nom de la machine
ipconfig /all                        :: Config réseau
whoami /all                          :: Token courant complet
net user                             :: Utilisateurs locaux
net localgroup                       :: Groupes locaux
net localgroup administrators        :: Membres du groupe Admins
tasklist                             :: Processus
tasklist /svc                        :: Processus avec services
netstat -tulnp                       :: Connexions réseau
netstat -ano                         :: Connexions avec PID
sc query                             :: Services en cours
schtasks /query /fo LIST             :: Tâches planifiées
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run  :: Run keys
```

```powershell
# PowerShell
Get-ComputerInfo                                              # Infos complètes
$env:COMPUTERNAME                                             # Nom machine
Get-LocalUser                                                 # Utilisateurs
Get-LocalGroupMember Administrators                           # Admins locaux
Get-Process                                                   # Processus
Get-Service | Where Status -eq Running                        # Services actifs
Get-NetTCPConnection -State Listen                            # Ports en écoute
Get-ScheduledTask                                             # Tâches planifiées
Get-ItemProperty HKLM:\...\Run                                # Run keys registre
whoami /all                                                   # Token complet
whoami /priv                                                  # Privilèges
```

### Audit et investigation

```powershell
# Connexions actives RDP
query session
query user

# Dernier login des utilisateurs
Get-LocalUser | Select-Object Name, LastLogon | Sort-Object LastLogon -Descending

# Comptes avec UID admin (RID 500)
Get-LocalUser | Where-Object SID -match "-500$"

# Partages réseau actifs
Get-SmbShare
net share

# Fichiers ouverts via SMB
Get-SmbOpenFile

# Modules kernel (drivers)
Get-WmiObject Win32_SystemDriver | Where-Object State -eq "Running" |
  Select-Object Name, PathName | Sort-Object Name

# Connexions réseau établies avec processus
Get-NetTCPConnection -State Established | ForEach-Object {
  $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
  [PSCustomObject]@{
    LocalPort  = $_.LocalPort
    RemoteAddr = $_.RemoteAddress
    RemotePort = $_.RemotePort
    PID        = $_.OwningProcess
    Process    = $proc.Name
    Path       = $proc.Path
  }
} | Format-Table

# Variables d'environnement
Get-ChildItem Env:
[System.Environment]::GetEnvironmentVariables()
```

---

## 14. Glossaire

| Terme | Définition |
|-------|-----------|
| **ACL** | Access Control List, liste de permissions sur un objet Windows |
| **AMSI** | Antimalware Scan Interface, API permettant aux AV de scanner les scripts |
| **AppLocker** | Contrôle applicatif Windows basé sur des règles de chemin, hash ou éditeur |
| **AS-REP Roasting** | Attaque exploitant les comptes sans pré-auth Kerberos |
| **BitLocker** | Chiffrement de volumes Windows basé sur AES-XTS |
| **DACL** | Discretionary ACL, liste des permissions d'accès à un objet |
| **DCSync** | Attaque simulant la réplication AD pour extraire tous les hashes |
| **Golden Ticket** | Faux TGT forgé avec le hash du compte krbtgt, valide pour tout |
| **HVCI** | Hypervisor-Protected Code Integrity, intégrité du code kernel via VTL1 |
| **Kerberoasting** | Crack offline d'un TGS demandé pour un SPN |
| **krbtgt** | Compte AD dont le hash chiffre les TGTs, cible du Golden Ticket |
| **LAPS** | Local Administrator Password Solution, mots de passe admin locaux uniques |
| **LSASS** | Local Security Authority Subsystem Service, gère les authentifications |
| **Mimikatz** | Outil d'extraction de credentials depuis la mémoire Windows |
| **NTLM** | Protocole d'authentification challenge-response de Microsoft |
| **Pass-the-Hash** | Authentification avec un hash NT sans connaître le mot de passe |
| **Pass-the-Ticket** | Réutilisation d'un ticket Kerberos volé |
| **PAC** | Privilege Attribute Certificate, données d'autorisation dans les tickets Kerberos |
| **PPL** | Protected Process Light, protection de lsass contre l'injection |
| **Prefetch** | Fichiers traçant l'exécution de programmes sur Windows |
| **RID** | Relative Identifier, partie finale d'un SID identifiant un compte |
| **SAM** | Security Account Manager, base de données des comptes locaux |
| **SCM** | Service Control Manager, gestionnaire des services Windows |
| **SID** | Security Identifier, identifiant unique d'un utilisateur ou groupe |
| **Silver Ticket** | Faux Service Ticket forgé pour un service spécifique |
| **SPN** | Service Principal Name, identifiant d'un service dans Kerberos |
| **Sysmon** | System Monitor de Sysinternals, logging avancé des événements Windows |
| **TGT** | Ticket-Granting Ticket, preuve d'identité Kerberos valable 10h |
| **TGS / ST** | Service Ticket, accès à un service spécifique en Kerberos |
| **Token** | Carte d'identité d'un processus contenant SID, groupes et privilèges |
| **UAC** | User Account Control, élévation de privilèges avec confirmation |
| **WDAC** | Windows Defender Application Control, successeur d'AppLocker |
| **WDigest** | Protocole stockant les mots de passe en clair dans LSASS (désactivé W8.1+) |
| **WMI** | Windows Management Instrumentation, interface de gestion système |
| **NTDS.dit** | Base de données Active Directory stockant tous les comptes et hashes |
