# Wiki — Sécurité macOS : Architecture, Isolation et Threat Model

> Focus : GRC + Technique | Angle : Défensif + Offensif 

---

## Table des matières

1. [Vue d'ensemble du modèle de sécurité macOS](#1-vue-densemble)
2. [Architecture de sécurité du système](#2-architecture-de-sécurité)
   - 2.1 System Integrity Protection (SIP)
   - 2.2 Gatekeeper & Notarisation
   - 2.3 Secure Enclave & T2/M-series
   - 2.4 Secure Boot & FileVault
3. [Isolation des applications](#3-isolation-des-applications)
   - 3.1 App Sandbox
   - 3.2 Entitlements
   - 3.3 TCC (Transparency, Consent & Control)
   - 3.4 Hardened Runtime
4. [Gestion des secrets](#4-gestion-des-secrets)
   - 4.1 Keychain
   - 4.2 Passwords.app (macOS 14+)
   - 4.3 Secure Enclave et clés cryptographiques
5. [Threat Model macOS](#5-threat-model)
   - 5.1 Surface d'attaque
   - 5.2 Techniques d'attaque connues
   - 5.3 Mécanismes de détection natifs
6. [Matrice GRC — Contrôles et conformité](#6-matrice-grc)
7. [Commandes de diagnostic et d'audit](#7-commandes-de-diagnostic)
8. [Références](#8-références)

---

## 1. Vue d'ensemble

Je documente ici l'architecture de sécurité de macOS dans une logique d'assimilation et de montée en compétence sur les systèmes Apple. macOS repose sur une conception en **défense en profondeur** : plusieurs couches de sécurité indépendantes, conçues pour que la compromission d'une couche ne suffise pas à compromettre l'ensemble du système.

Le modèle de sécurité s'articule autour de quatre piliers :

| Pilier | Mécanisme principal | Objectif |
|--------|--------------------|----|
| Intégrité du système | SIP, SSV | Empêcher la modification de l'OS |
| Contrôle des exécutables | Gatekeeper, Notarisation | Bloquer les logiciels malveillants à l'exécution |
| Isolation des processus | Sandbox, Entitlements, TCC | Limiter les capacités de chaque app |
| Protection des secrets | Keychain, Secure Enclave | Protéger les clés et credentials |

macOS est basé sur **Darwin** (noyau XNU = Mach + BSD), ce qui implique une séparation entre l'espace noyau et l'espace utilisateur. L'architecture Apple Silicon (M1/M2/M3+) renforce ces garanties par du matériel dédié.

---

## 2. Architecture de sécurité

### 2.1 System Integrity Protection (SIP)

**Introduit avec** : OS X El Capitan (2015)
**Identifiant technique** : `com.apple.rootless`

SIP est un mécanisme de contrôle d'accès au niveau du noyau qui restreint les actions effectuables même par root. Il protège :

- `/System`, `/usr`, `/bin`, `/sbin` (lecture seule pour tout le monde)
- Les processus système contre le débogage ou l'injection de code
- Les extensions noyau non signées

**Ce que SIP bloque concrètement :**

```bash
# Ces commandes échouent même en sudo avec SIP actif
sudo rm -rf /System/Library/...        # Permission denied
sudo dtrace -n 'syscall:::entry'       # Restreint
lldb -p $(pgrep Safari)                # Injection impossible
```

**Vérification du statut SIP :**

```bash
csrutil status
# System Integrity Protection status: enabled.
```

**SIP peut être partiellement désactivé** depuis le Recovery Mode (`csrutil disable`), ce qui représente un vecteur d'attaque si un attaquant a un accès physique.

**Architecture interne :** SIP s'appuie sur le flag `SF_RESTRICTED` dans les métadonnées du filesystem APFS et sur le module `Sandbox.kext` dans le noyau XNU. Chaque syscall d'écriture sur les zones protégées passe par une vérification de politique dans le Mandatory Access Control (MAC) framework de BSD.

---

### 2.2 Gatekeeper & Notarisation

**Gatekeeper** est le mécanisme de contrôle à l'exécution des applications téléchargées. Il vérifie :

1. La **signature de code** (certificat développeur Apple valide)
2. Le **ticket de notarisation** (soumission préalable à Apple pour scan automatique)
3. L'attribut de quarantaine (`com.apple.quarantine`)

**Flux d'exécution d'une app téléchargée :**

```
Téléchargement
     ↓
Attribut com.apple.quarantine ajouté par le navigateur
     ↓
Premier lancement → Gatekeeper interroge OCSP Apple (révocation)
     ↓
Vérification ticket notarisation (stapling APFS ou réseau)
     ↓
Dialog utilisateur si quarantaine → Autorisation explicite
     ↓
Exécution autorisée + flag quarantaine retiré
```

**Vérifier la signature d'une app :**

```bash
codesign -dv --verbose=4 /Applications/Firefox.app
spctl --assess --verbose /Applications/Firefox.app
# source=Notarized Developer ID
```

**Supprimer manuellement la quarantaine** (utilisé légitimement mais aussi par des attaquants) :

```bash
xattr -d com.apple.quarantine /Applications/MonApp.app
```

**Notarisation vs Signature :**

| | Signature de code | Notarisation |
|--|--|--|
| Qui signe | Le développeur | Apple (après scan automatique) |
| Quand | Lors du build | Avant la distribution |
| Révocable | Oui (certificat) | Oui (ticket) |
| Requis depuis | macOS 10.15 | macOS 10.15 |

---

### 2.3 Secure Enclave & Puce T2 / Apple Silicon

Le **Secure Enclave** est un coprocesseur de sécurité isolé du CPU principal, présent sur tous les Mac avec puce T2 (Intel 2018+) et Apple Silicon (M1/M2/M3).

**Caractéristiques :**

- Processeur ARM dédié avec son propre OS (sepOS)
- Mémoire chiffrée séparée, inaccessible au CPU principal
- Ne communique avec le reste du système que via une **mailbox** à débit limité
- Génère et stocke les clés sans jamais les exposer hors du coprocesseur

**Ce que gère le Secure Enclave :**

| Fonction | Mécanisme |
|--|--|
| Touch ID / Face ID | Templates biométriques stockés localement, jamais envoyés à Apple |
| Chiffrement FileVault | Clé UID dérivée au boot, liée au matériel |
| Clés iCloud Keychain | Dérivation locale avant synchronisation |
| Secure Boot | Vérification chaîne de confiance du bootloader |
| Apple Pay | Tokens de paiement |

**Implication sécurité :** Un attaquant ayant accès root au système ne peut pas extraire les clés stockées dans le Secure Enclave. L'extraction nécessiterait une attaque physique sur le silicium (hors de portée pour la quasi-totalité des threat actors).

---

### 2.4 Secure Boot & FileVault

**Secure Boot** (Apple Silicon) vérifie à chaque démarrage que :

1. Le firmware Apple est authentique (clé publique Apple gravée dans le silicium)
2. L'OS chargé est signé par Apple ou par un développeur de confiance (MDM)
3. Aucune modification du volume système scellé (SSV) n'a eu lieu

**Signed System Volume (SSV)** : depuis macOS Big Sur, le volume système est un snapshot APFS en lecture seule, signé cryptographiquement. Le hash de chaque fichier est vérifié au montage. Toute modification invalide la signature et bloque le boot.

**FileVault 2** chiffre l'intégralité du volume de données avec AES-XTS 256 bits. La clé de déchiffrement est protégée par :

- Le mot de passe utilisateur (via dérivation PBKDF2)
- Le Secure Enclave (lié au matériel, UID unique par appareil)
- Une clé de récupération de secours (stockable dans iCloud ou notée offline)

```bash
# Vérifier le statut FileVault
fdesetup status
# FileVault is On.

# Obtenir la clé de récupération institutionnelle (MDM)
fdesetup changerecovery -institutional
```

---

## 3. Isolation des applications

### 3.1 App Sandbox

L'App Sandbox est un mécanisme de contrôle d'accès obligatoire (MAC) basé sur les profils Sandbox du noyau. Toute app distribuée via le Mac App Store est **obligatoirement sandboxée**.

**Principe :** une app sandboxée s'exécute dans un conteneur isolé. Par défaut, elle n'a accès à rien en dehors de son container (`~/Library/Containers/<bundle-id>/`).

**Architecture technique :**

```
App Process
    ↓ syscall (ex: open /Users/pierre/Documents/secret.pdf)
Kernel MAC Hook (Sandbox.kext)
    ↓ consultation du profil sandbox de l'app
Décision : ALLOW / DENY
    ↓
Résultat retourné au processus
```

**Structure d'un container sandbox :**

```
~/Library/Containers/com.exemple.monapp/
├── Data/
│   ├── Library/
│   │   ├── Application Support/
│   │   ├── Caches/
│   │   └── Preferences/
│   ├── Documents/
│   └── tmp/
```

**Conséquence directe :** si une app sandboxée est compromise, l'attaquant est confiné dans ce container. Il ne peut ni accéder aux fichiers utilisateur, ni aux données d'autres apps, ni écrire dans les répertoires système, sans escalade de privilèges supplémentaire.

---

### 3.2 Entitlements

Les **entitlements** sont des déclarations de capacités signées cryptographiquement, intégrées dans le binaire ou le bundle de l'app. Ils définissent ce que l'app est autorisée à demander au système.

**Format :** plist XML signé dans le code signature du binaire.

```xml
<!-- Exemple d'entitlements d'une app de messagerie -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" ...>
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.network.client</key>
    <true/>
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>
    <key>com.apple.security.keychain-access-groups</key>
    <array>
        <string>com.exemple.monapp</string>
    </array>
</dict>
</plist>
```

**Visualiser les entitlements d'une app :**

```bash
codesign -d --entitlements :- /Applications/Safari.app
# ou
codesign -d --entitlements - /Applications/Safari.app 2>&1
```

**Entitlements sensibles à surveiller :**

| Entitlement | Risque |
|--|--|
| `com.apple.security.app-sandbox` absent | App non sandboxée, accès libre |
| `com.apple.private.*` | Entitlements réservés Apple, présence suspecte dans une app tierce |
| `com.apple.security.cs.disable-library-validation` | Peut permettre l'injection de bibliothèques |
| `com.apple.security.cs.allow-unsigned-executable-memory` | Permet l'exécution de code non signé en mémoire |

---

### 3.3 TCC — Transparency, Consent & Control

TCC est la couche de gestion des permissions d'accès aux ressources sensibles. Elle gère les autorisations d'accès à :

- Appareil photo, micro
- Localisation
- Contacts, Calendrier, Rappels, Photos
- Dossiers sensibles (Bureau, Documents, Téléchargements)
- Accessibilité et automatisation (AppleScript)
- Disque complet (Full Disk Access)

**Base de données TCC :**

```bash
# Base TCC utilisateur (sandboxée, accès restreint)
~/Library/Application Support/com.apple.TCC/TCC.db

# Base TCC système (protégée par SIP)
/Library/Application Support/com.apple.TCC/TCC.db
```

**Consulter les autorisations accordées :**

```bash
# Avec Full Disk Access ou en root
sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db \
  "SELECT client, service, auth_value FROM access;"
```

**Flux d'autorisation TCC :**

```
App demande accès micro
    ↓
tccd (TCC daemon) vérifie la base
    ↓ (si pas d'entrée)
Dialog système présenté à l'utilisateur
    ↓ (accepté)
Entrée créée : auth_value = 2 (allowed)
    ↓
Accès accordé via XPC à l'app
```

**Vecteur d'attaque TCC :** la base TCC utilisateur a historiquement été une cible d'attaque (injection SQL, remplacement de base). Apple a renforcé les protections avec SIP et la signature des entrées TCC depuis macOS 12+.

---

### 3.4 Hardened Runtime

Le **Hardened Runtime** est un mode d'exécution renforcé qui protège contre l'injection de code, la manipulation de mémoire et le DLL hijacking. Il est requis pour la notarisation.

**Protections activées par défaut :**

| Protection | Effet |
|--|--|
| Library validation | Seules les bibliothèques signées par le même équipe ID peuvent être chargées |
| DYLD environment variable restrictions | Les variables `DYLD_INSERT_LIBRARIES` et similaires sont ignorées |
| JIT restrictions | La mémoire ne peut pas être à la fois writable et exécutable (W^X) |
| Debugging restrictions | `ptrace()` et attachement de débogueur bloqués sauf entitlement explicite |

```bash
# Vérifier si Hardened Runtime est activé sur un binaire
codesign -dv /usr/bin/ssh 2>&1 | grep flags
# flags=0x10000(runtime)  → Hardened Runtime actif
```

---

## 4. Gestion des secrets

### 4.1 Keychain

Le Keychain est le gestionnaire de secrets natif de macOS. Il stocke de manière chiffrée :

- Mots de passe (web, Wi-Fi, apps)
- Clés privées et certificats
- Tokens OAuth et clés API

**Types de Keychains :**

| Keychain | Emplacement | Usage |
|--|--|--|
| Login Keychain | `~/Library/Keychains/login.keychain-db` | Secrets personnels de l'utilisateur, déverrouillé à la connexion |
| System Keychain | `/Library/Keychains/System.keychain` | Secrets partagés système (ex : certificats Wi-Fi enterprise) |
| iCloud Keychain | Synchronisé via iCloud | Synchronisation multi-appareils Apple |
| Local Items Keychain | `~/Library/Keychains/` (opaque) | Secrets locaux liés au Secure Enclave sur T2/M-series |

**Chiffrement du Login Keychain :**

La base est chiffrée avec une clé dérivée du mot de passe de session via PBKDF2. À la connexion de l'utilisateur, macOS déchiffre le Keychain en mémoire. Il reste accessible (verrouillable manuellement) jusqu'à la déconnexion.

**Accès programmatique :**

```bash
# Lister tous les items (demande autorisation utilisateur)
security list-keychains
security find-internet-password -s "github.com" -w

# Dump complet (nécessite accès explicite item par item)
security dump-keychain -d login.keychain-db
```

**Modèle de contrôle d'accès (ACL) :**

Chaque item du Keychain possède une ACL qui définit quelles apps peuvent y accéder sans dialog de confirmation. Une app non listée dans l'ACL déclenche un dialog "X veut utiliser vos informations confidentielles".

**Surface d'attaque Keychain :**

- Vol du fichier `login.keychain-db` + brute force offline du mot de passe de session
- Accès via une app avec les entitlements keychain appropriés et déjà autorisée
- Exploitation d'une vulnérabilité dans `securityd` (daemon Keychain)

---

### 4.2 Passwords.app (macOS 15+)

Depuis macOS Sequoia (2024), Apple a séparé la gestion des mots de passe dans une application dédiée : **Passwords.app**. Il s'agit d'un frontend sur l'iCloud Keychain avec des fonctionnalités supplémentaires.

**Fonctionnalités :**

- Gestionnaire de mots de passe intégré avec autofill
- Génération de mots de passe forts
- Gestion des passkeys (FIDO2)
- Alertes de compromission (via HIBP en mode privé, hachage k-anonymat)
- Partage de mots de passe (famille / contacts)
- Codes 2FA TOTP intégrés

**Stockage :** les données sont stockées dans iCloud Keychain (chiffrement de bout en bout avec clé dérivée localement). Apple ne peut techniquement pas déchiffrer le contenu.

**Passkeys :** Passwords.app gère les passkeys, qui sont des paires de clés asymétriques (clé privée dans le Secure Enclave, clé publique chez le service). L'authentification ne transmet jamais de secret, ce qui élimine le phishing de mot de passe.

---

### 4.3 Secure Enclave et gestion des clés cryptographiques

Le Secure Enclave expose aux développeurs une API (`SecKey`) pour créer et utiliser des clés sans jamais les exporter.

**Création d'une clé dans le Secure Enclave (Swift) :**

```swift
let access = SecAccessControlCreateWithFlags(
    nil,
    kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    [.privateKeyUsage, .biometryCurrentSet],
    nil
)!

let attributes: [String: Any] = [
    kSecAttrKeyType as String: kSecAttrKeyTypeECSECPrimeRandom,
    kSecAttrKeySizeInBits as String: 256,
    kSecAttrTokenID as String: kSecAttrTokenIDSecureEnclave,
    kSecPrivateKeyAttrs as String: [
        kSecAttrIsPermanent as String: true,
        kSecAttrAccessControl as String: access
    ]
]

var error: Unmanaged<CFError>?
let privateKey = SecKeyCreateRandomKey(attributes as CFDictionary, &error)
// La clé privée ne quitte jamais le Secure Enclave
```

**Flags d'accessibilité importants :**

| Flag | Comportement |
|--|--|
| `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` | Accessible uniquement quand l'appareil est déverrouillé, non exportable, non synchronisable |
| `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` | Accessible après premier déverrouillage post-boot (pour apps background) |
| `kSecAttrAccessibleAlways` | Accessible même verrouillé (déprécié, déconseillé) |

---

## 5. Threat Model macOS

### 5.1 Surface d'attaque

```
┌─────────────────────────────────────────────────────────────────┐
│                    SURFACE D'ATTAQUE macOS                      │
├─────────────────┬───────────────────┬───────────────────────────┤
│   Réseau        │   Logiciel        │   Physique / Matériel     │
├─────────────────┼───────────────────┼───────────────────────────┤
│ - mDNS/Bonjour  │ - Apps MAS        │ - Accès Recovery Mode     │
│ - Partage de    │ - DMG tiers       │ - DMA attacks (Thunderbolt)│
│   fichiers SMB  │ - Extensions      │ - Cold boot attack        │
│ - AirDrop       │   navigateur      │ - Evil maid (EFI)         │
│ - iCloud sync   │ - Frameworks      │ - JTAG / SWD (rare)       │
│ - Remote Login  │   système (0-day) │                           │
│   (SSH)         │ - Scripts         │                           │
│                 │   Python/Ruby/    │                           │
│                 │   AppleScript     │                           │
└─────────────────┴───────────────────┴───────────────────────────┘
```

### 5.2 Techniques d'attaque connues

#### Privilege Escalation

**LPE via vulnérabilités SIP bypass :**
Des CVE historiques ont exploité des failles dans les outils légitimes bénéficiant d'une exception SIP (ex : `system_installd`, `softwareupdate`) pour écrire dans des zones protégées.

```
Exemple de chaîne d'exploitation :
App malveillante (user space)
    → exploitation d'un service système avec SIP exception
    → écriture dans /Library/Extensions (kext)
    → chargement au prochain boot
    → kernel code execution
```

#### TCC Bypass

Techniques documentées (maintenant patchées pour la plupart) :

- **Injection dans une app avec Full Disk Access** (ex : Terminal, Finder) via dylib hijacking si Hardened Runtime désactivé
- **Manipulation directe de la base TCC.db** avant que SIP ne la protège pleinement
- **Exploitation de la confiance implicite** : une app AppleScript peut piloter une autre app qui a les permissions TCC

#### Dylib Hijacking

Sans Hardened Runtime ou sans Library Validation, une app charge les bibliothèques dynamiques via `DYLD` en suivant un ordre de recherche :

```
1. DYLD_INSERT_LIBRARIES (bloqué par Hardened Runtime)
2. @rpath (configurable dans le binaire)
3. @executable_path
4. /usr/local/lib
5. /usr/lib
```

Un attaquant peut placer une dylib malveillante dans un chemin prioritaire si l'app ne valide pas les bibliothèques.

```bash
# Vérifier les rpaths d'un binaire
otool -l /Applications/MonApp.app/Contents/MacOS/MonApp | grep -A3 RPATH
```

#### OPSEC de l'attaquant : LOLBins macOS

Binaires légitimes utilisés pour des actions malveillantes (Living off the Land) :

| Binaire | Usage offensif |
|--|--|
| `osascript` | Exécution AppleScript, accès aux apps TCC |
| `curl` / `python3` | Download de payloads |
| `launchctl` | Persistence via LaunchAgents |
| `defaults` | Modification de plist (config apps) |
| `security` | Accès au Keychain |
| `screencapture` | Capture écran silencieuse |
| `dscl` | Gestion des utilisateurs locaux |

#### Persistence sur macOS

Mécanismes de persistence courants :

```bash
# LaunchAgents (user) - démarre à la connexion
~/Library/LaunchAgents/com.malware.plist

# LaunchDaemons (système) - démarre au boot
/Library/LaunchDaemons/com.malware.plist

# Login Items (visible dans Préférences Système)
~/Library/Application Support/com.apple.backgroundtaskmanagementagent/...

# Cron (déprécié mais fonctionnel)
crontab -l

# Zsh rc files
~/.zshrc, ~/.zprofile, ~/.zlogin
```

---

### 5.3 Mécanismes de détection natifs

#### XProtect

Antimalware signature-based intégré dans macOS. Les définitions sont mises à jour silencieusement en arrière-plan. Fonctionne à deux niveaux :

- **XProtect** : vérifie les fichiers en quarantaine
- **XProtect Remediator** (macOS 12.3+) : scan actif et remédiation automatique

```bash
# Localisation des signatures XProtect
/Library/Apple/System/Library/CoreServices/XProtect.bundle/Contents/Resources/
```

#### Endpoint Security Framework (ESF)

API noyau (depuis macOS 10.15) permettant aux solutions EDR tierces de s'abonner aux événements système : exec, fork, open, mmap, connexions réseau, etc.

```swift
// Abonnement aux événements de création de processus
let client = try ESClient()
try client.subscribe([.procCheck, .exec, .fork]) { message in
    // Analyse de l'événement
}
```

Les solutions EDR comme CrowdStrike, SentinelOne, Microsoft Defender utilisent ESF pour la télémétrie sur macOS.

#### macOS Audit Framework

```bash
# Activer l'audit et consulter les logs
sudo praudit -l /dev/auditpipe

# Consulter les logs d'audit existants
sudo praudit /var/audit/current
```

---

## 6. Matrice GRC — Contrôles et conformité

| Contrôle | Mécanisme macOS | Norme associée | Statut par défaut |
|--|--|--|--|
| Chiffrement au repos | FileVault 2 (AES-XTS 256) | ISO 27001 A.10, CIS Control 3 | Désactivé (à activer) |
| Démarrage sécurisé | Secure Boot (Full Security) | NIST SP 800-147 | Activé (Apple Silicon) |
| Intégrité système | SIP + SSV | CIS Control 2 | Activé |
| MFA / Biométrie | Touch ID + Secure Enclave | ISO 27001 A.9 | Optionnel |
| Gestion des apps | Gatekeeper + Notarisation | CIS Control 2 | Activé |
| Isolation des processus | App Sandbox + TCC | CIS Control 4 | Partiel (App Store only) |
| Logs / Audit | Unified Log + Audit Framework | ISO 27001 A.12 | Activé (Unified Log) |
| Gestion des accès distants | SSH avec clés + FW applicatif | CIS Control 12 | SSH désactivé par défaut |
| Mise à jour automatique | Software Update (SU) | CIS Control 7 | Activé |
| Protection mémoire | KASLR, Stack canaries, W^X | NIST SP 800-53 SI-16 | Activé |

**Recommandations hardening CIS macOS Benchmark (niveau 1) :**

```bash
# 1. Activer FileVault
sudo fdesetup enable

# 2. Activer le firewall applicatif
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on

# 3. Désactiver les services de partage non utilisés
sudo launchctl disable system/com.apple.smbd  # Partage de fichiers SMB
sudo launchctl disable system/com.apple.screensharing

# 4. Vérifier SIP
csrutil status

# 5. Activer les mises à jour automatiques
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true

# 6. Vérifier les LaunchAgents suspects
ls ~/Library/LaunchAgents/
ls /Library/LaunchAgents/
ls /Library/LaunchDaemons/
```

---

## 7. Commandes de diagnostic et d'audit

### Inventaire de sécurité rapide

```bash
# État général de sécurité
system_profiler SPSoftwareDataType | grep -E "Version|Kernel"
csrutil status
fdesetup status
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# Apps avec Full Disk Access (risque TCC)
sqlite3 /Library/Application\ Support/com.apple.TCC/TCC.db \
  "SELECT client FROM access WHERE service='kTCCServiceSystemPolicyAllFiles' AND auth_value=2;"

# LaunchAgents et Daemons actifs
launchctl list | grep -v apple | grep -v com.apple

# Connexions réseau établies
lsof -i -n -P | grep ESTABLISHED

# Processus sans sandbox
# (nécessite un outil tiers comme TaskExplorer ou Objective-See Process Monitor)

# Logs d'authentification récents
log show --predicate 'eventMessage contains "authentication"' --last 1h

# Vérifier la signature de tous les apps dans /Applications
for app in /Applications/*.app; do
    echo -n "$app : "
    codesign -v "$app" 2>&1 | tail -1
done
```

### Outils de sécurité recommandés (Objective-See)

| Outil | Fonction |
|--|--|
| **LuLu** | Firewall sortant open source |
| **BlockBlock** | Détection de persistence (LaunchAgents/Daemons) |
| **KnockKnock** | Inventaire des mécanismes de persistence |
| **TaskExplorer** | Inspection des processus et bibliothèques chargées |
| **RansomWhere?** | Détection de chiffrement de masse de fichiers |
| **OverSight** | Alerte activation micro/caméra |

---

## 8. Références

- [Apple Platform Security Guide](https://support.apple.com/guide/security/welcome/web) — documentation officielle Apple
- [CIS Apple macOS Benchmarks](https://www.cisecurity.org/benchmark/apple_os) — guides de hardening
- [Objective-See Blog](https://objective-see.org/blog.html) — recherche en sécurité macOS (Patrick Wardle)
- [MITRE ATT&CK — macOS](https://attack.mitre.org/matrices/enterprise/macos/) — tactiques et techniques documentées
- [NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — référentiel de contrôles
- [Jonathan Levin — *\*OS Internals*](http://newosxbook.com/) — internals Darwin/XNU approfondis
