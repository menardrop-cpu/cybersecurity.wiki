# Wiki Git — Version Control & Collaboration

> Guide complet de Git pour le développement et l'automatisation.

---

## Table des matières

1. [Git : les fondamentaux](#1-git--les-fondamentaux)
2. [Configuration initiale](#2-configuration-initiale)
3. [Workflow local : commit, branch, merge](#3-workflow-local--commit-branch-merge)
4. [Workflow distant : push, pull, fetch](#4-workflow-distant--push-pull-fetch)
5. [Gestion des branches](#5-gestion-des-branches)
6. [Fusion et résolution de conflits](#6-fusion-et-résolution-de-conflits)
7. [Histoire et nettoyage](#7-histoire-et-nettoyage)
8. [Git avancé : rebase, stash, cherry-pick](#8-git-avancé--rebase-stash-cherry-pick)
9. [Sécurité Git](#9-sécurité-git)
10. [Commandes essentielles (cheatsheet)](#10-commandes-essentielles-cheatsheet)
11. [Glossaire](#11-glossaire)

---

## 1. Git : les fondamentaux

### Qu'est-ce que Git ?

Git est un **système de contrôle de version décentralisé**. Il enregistre chaque changement dans mon code, me permet de revenir à n'importe quelle version antérieure, et facilite la collaboration en équipe.

**Contrairement aux systèmes centralisés (SVN) :**
* Git n'a pas de serveur central obligatoire
* Chaque développeur a une copie complète de l'historique
* Je peux travailler hors ligne et synchroniser plus tard

### Trois zones clés dans Git

```
Working Directory → Staging Area → Repository (local) → Remote
```

| Zone | Contenu | Commande pour passer à la suivante |
|------|---------|-----------------------------------|
| **Working Directory** | Fichiers modifiés sur mon disque | `git add` |
| **Staging Area (Index)** | Changements prêts à être commités | `git commit` |
| **Repository local** | Historique complet des commits | `git push` |
| **Remote (GitHub/GitLab)** | Copie serveur synchronisée | — |

### Concept clé : le commit

Un **commit** est un snapshot de mon code à un instant T. Il contient :
* Les changements (diff)
* L'auteur et la date
* Un message décrivant les changements
* Un hash unique (SHA-1) identifiant le commit

```
commit 7a1f3e8a9b2c4d5e6f7g8h9i0j1k2l3m
Author: Pierre Menard <pierre@example.com>
Date:   Wed May 28 14:32:00 2026 +0200

    Ajouter validation input sur login form
    
    - Vérifier longueur du username
    - Vérifier format email
    - Ajouter message d'erreur
```

### Branches

Une **branche** est une ligne de développement indépendante. Je peux avoir plusieurs branches parallèles qui divergent et convergent.

```
main    : o---o---o---o---o (production)
          \       \
feature1   o---o---o (feature en cours)
                \
feature2         o---o (autre feature)
```

La branche `main` (ou `master`) est généralement la branche stable, prête pour la production.

---

## 2. Configuration initiale

### Installer Git

```bash
# Linux/Mac
brew install git              # macOS
apt-get install git           # Ubuntu/Debian
pacman -S git                 # Arch

# Windows
# Télécharger depuis https://git-scm.com/download/win
```

### Configuration globale (première fois)

```bash
# Configurer ton identité (obligatoire)
git config --global user.name "Pierre Menard"
git config --global user.email "pierre@example.com"

# Configurer l'éditeur par défaut
git config --global core.editor "vim"
# ou "nano", "code", "gedit", etc.

# Configurer les retours à la ligne (important pour cross-platform)
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # macOS/Linux

# Configurer l'alias pour "status" → "st"
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit

# Afficher la configuration actuelle
git config --list
git config --global --list
```

### Configuration par projet (overrides global)

```bash
cd mon-projet
git config user.name "Pierre (Project Override)"
git config user.email "pierre-project@example.com"
```

---

## 3. Workflow local : commit, branch, merge

### Initialiser un repo

```bash
# Créer un nouveau repo local
git init

# Cloner un repo existant
git clone https://github.com/user/repo.git
git clone https://github.com/user/repo.git mon-dossier    # avec nom custom
```

### Vérifier l'état

```bash
# Voir les fichiers modifiés, stagés, non trackés
git status

# Version courte (plus lisible)
git status -s
# M  = Modified
# A  = Added
# D  = Deleted
# ?? = Untracked
```

### Ajouter des changements (staging)

```bash
# Ajouter un fichier spécifique
git add fichier.txt

# Ajouter tous les fichiers modifiés
git add .
git add -A          # Inclut aussi les suppressions

# Ajouter interactivement (par chunk)
git add -p
# Permet de choisir quels changements ajouter

# Ajouter tous les fichiers d'un dossier
git add dossier/

# Voir les changements à ajouter (avant staging)
git diff
git diff --stat                          # Résumé des changements
git diff fichier.txt                     # Changements d'un fichier spécifique

# Voir les changements déjà stagés
git diff --staged
```

### Commiter les changements

```bash
# Commiter avec un message
git commit -m "Ajouter authentification utilisateur"

# Commiter avec message multi-ligne
git commit -m "Ajouter authentification

- Implémenter login form
- Ajouter validation input
- Intégrer JWT tokens"

# Ajouter ET commiter en une seule commande (fichiers trackés seulement)
git commit -am "Corriger bug de validation"

# Amender le dernier commit (ajouter des changements)
git commit --amend                      # Réouvre l'éditeur
git commit --amend --no-edit            # Préserve le message

# Voir le dernier commit
git show
git show commit_hash
git show HEAD                           # Le commit courant
git show HEAD~1                         # Le commit précédent
```

### Créer et naviguer entre branches

```bash
# Créer une branche
git branch feature-login

# Créer ET basculer sur une nouvelle branche
git checkout -b feature-login
git switch -b feature-login             # Syntaxe plus récente

# Lister les branches locales
git branch

# Lister TOUTES les branches (locale + remote)
git branch -a

# Supprimer une branche
git branch -d feature-login             # Safe (refuse si pas mergée)
git branch -D feature-login             # Force

# Renommer une branche
git branch -m ancien-nom nouveau-nom
git branch -m nouveau-nom               # Renomme la branche courante

# Basculer sur une branche
git checkout main
git switch main                         # Syntaxe plus récente
```

---

## 4. Workflow distant : push, pull, fetch

### Ajouter un remote

```bash
# Voir les remotes configurés
git remote
git remote -v                           # Avec les URLs

# Ajouter un remote
git remote add origin https://github.com/user/repo.git

# Changer l'URL d'un remote
git remote set-url origin https://github.com/user/new-repo.git

# Supprimer un remote
git remote remove origin
```

### Pousser vers le serveur (push)

```bash
# Pousser la branche courante
git push

# Pousser vers un remote spécifique
git push origin main

# Pousser une branche locale vers un remote avec un nom différent
git push origin feature-login:develop

# Pousser toutes les branches
git push --all

# Pousser et définir le upstream (tracking)
git push -u origin feature-login
# La prochaine fois: git push sans arguments fonctionne

# Pousser avec force (attention | écrase l'historique distant)
git push --force                        # Dangereux
git push --force-with-lease             # Plus sûr, refuse si quelqu'un a pushé
```

### Récupérer depuis le serveur (fetch)

```bash
# Récupérer les changements distants (SANS fusionner)
git fetch

# Récupérer depuis un remote spécifique
git fetch origin

# Voir les changements distants sans fusionner
git log origin/main..main               # Commits locaux non pushés
git log main..origin/main               # Commits distants non pullés
```

### Fusionner depuis le serveur (pull)

```bash
# Récupérer ET fusionner en une seule commande
git pull                                # = git fetch + git merge

# Pull avec rebase au lieu de merge
git pull --rebase
# = git fetch + git rebase

# Pull d'une branche spécifique
git pull origin develop
```

### Synchronisation typique

```bash
# Workflow standard :
git fetch                               # Voir les changements distants
git log main..origin/main               # Vérifier qu'on veut les intégrer
git pull                                # Fusionner les changements distants
git push                                # Envoyer nos changements locaux
```

---

## 5. Gestion des branches

### Stratégies de branchage

**Git Flow (complexe, multi-branches) :**
```
main        : releases en production
develop     : branche d'intégration principale
feature/*   : développement de features
release/*   : préparation de release
hotfix/*    : corrections urgentes
```

**GitHub Flow (simple, main + features) :**
```
main        : production, stable, deployable
feature/*   : chaque feature dans sa branche
```

**Trunk-Based (CI/CD, très court terme) :**
```
main        : seule branche permanente
features mergées dans main chaque jour, deployées immédiatement
```

### Branche de tracking (upstream)

```bash
# Créer une branche locale qui suit une branche distante
git checkout --track origin/develop
git switch --track origin/develop      # Syntaxe récente

# Voir les branches avec leur upstream
git branch -v
git branch -vv                         # Plus de détails

# Définir l'upstream d'une branche existante
git branch -u origin/develop
git branch --set-upstream-to=origin/develop

# Retirer l'upstream
git branch --unset-upstream
```

---

## 6. Fusion et résolution de conflits

### Fusionner deux branches (merge)

```bash
# Fusionner une branche dans la branche courante
git checkout main
git merge feature-login

# Fusionner sans créer de commit de merge (fast-forward)
git merge --ff-only feature-login

# Fusionner et créer un commit de merge (même si FF possible)
git merge --no-ff feature-login

# Fusionner avec message custom
git merge -m "Merge feature-login" feature-login

# Avorter une fusion en cours
git merge --abort
```

### Conflits de fusion

Un **conflit** survient quand Git ne peut pas fusionner automatiquement deux changements.

```bash
# Voir l'état des conflits
git status

# Voir les conflits détaillés
git diff
```

**Fichier en conflit :**
```python
<<<<<<< HEAD
print("Version actuelle (main)")
=======
print("Version à fusionner (feature-login)")
>>>>>>> feature-login
```

**Résoudre le conflit :**

```bash
# Option 1 : Garder la version actuelle (HEAD)
git checkout --ours fichier.py

# Option 2 : Prendre la version entrante
git checkout --theirs fichier.py

# Option 3 : Éditer manuellement le fichier, puis stage
vim fichier.py
git add fichier.py

# Finaliser la fusion après résolution
git commit
```

### Résoudre avec outil graphique

```bash
git mergetool
# Lance un outil graphique pour résoudre les conflits (VS Code, Kdiff3, Meld, etc.)
```

---

## 7. Histoire et nettoyage

### Voir l'historique

```bash
# Afficher l'historique complet
git log

# Format court (une ligne par commit)
git log --oneline

# Limiter le nombre de commits
git log -5                              # Les 5 derniers
git log --oneline -10

# Afficher les changements (diff) avec chaque commit
git log -p
git log -p -2                           # Avec diffs, 2 derniers commits

# Statistiques de changement
git log --stat
git log --shortstat

# Afficher l'historique graphiquement
git log --graph --oneline --all

# Afficher par auteur
git log --author="Pierre"

# Afficher par date
git log --since="2 weeks ago"
git log --until="2026-05-20"

# Afficher par message
git log --grep="bug fix"
git log --grep="auth" --oneline

# Afficher les commits qui ont changé un fichier
git log -- fichier.py
git log -p -- fichier.py                # Avec les diffs

# Voir qui a modifié chaque ligne d'un fichier
git blame fichier.py
git blame -L 10,20 fichier.py           # Lignes 10-20 seulement

# Voir les changements de la branche courante vs main
git log main..                          # Commits locaux pas en main
git log ..origin/main                   # Commits distants pas localement
```

### Défaire des changements

```bash
# Défaire les modifications d'un fichier (restaurer depuis HEAD)
git checkout -- fichier.py
git restore fichier.py                  # Syntaxe plus récente

# Restaurer un fichier depuis un commit spécifique
git checkout commit_hash -- fichier.py

# Retirer un fichier du staging (sans supprimer)
git reset fichier.py
git restore --staged fichier.py         # Syntaxe récente

# Annuler les derniers commits (en gardant les changements)
git reset --soft HEAD~1                 # Commit annulé, changements stagés
git reset --mixed HEAD~1                # Commit annulé, changements en WD
git reset --hard HEAD~1                 # Commit + changements supprimés

# Annuler un commit en le inversant (safe, crée un nouveau commit)
git revert commit_hash
# Crée un nouveau commit qui défait les changements du commit_hash

# Récupérer un fichier supprimé
git restore fichier.py                  # Si juste modifié
git checkout HEAD -- fichier.py         # Si supprimé du WD
git log -- fichier.py                   # Trouver quand il a été supprimé
git checkout commit_avant_suppression -- fichier.py
```

### Nettoyer les branches locales

```bash
# Supprimer les branches locales qui ont été supprimées en remote
git fetch --prune
git remote prune origin

# Afficher les branches fusionnées (safe à supprimer)
git branch --merged

# Supprimer toutes les branches fusionnées
git branch --merged | xargs git branch -d
```

---

## 8. Git avancé : rebase, stash, cherry-pick

### Rebase : réécrire l'historique

Le **rebase** "rejoue" les commits d'une branche sur une autre. Contrairement au merge, il ne crée pas de commit de fusion.

```bash
# Rebase la branche courante sur main
git rebase main
# Rejoue mes commits sur la branche main

# Rebase interactif (réorganiser, squash, éditer commits)
git rebase -i HEAD~3
# Permet de modifier les 3 derniers commits

# Rebase d'une branche spécifique
git rebase main feature-login
# Rejoue feature-login sur main

# Aborter un rebase en cours
git rebase --abort

# Continuer après résolution de conflits
git rebase --continue
```

**Rebase vs Merge :**
```
Merge :
  A---B---C---D  (main)
       \       \
        E---F---G---H (feature)
            |
            Résultat : commit de fusion

Rebase :
  A---B---C---D  (main)
            E'--F'--G'  (feature, rejoué)
            Résultat : historique linéaire
```

### Stash : sauvegarder temporairement

Le **stash** sauvegarde mes changements non committés dans un espace temporaire.

```bash
# Sauvegarder les changements courants
git stash
git stash save "Message descriptif"

# Lister les stashes
git stash list

# Récupérer le dernier stash
git stash pop                           # = apply + drop
git stash apply                         # Garde le stash

# Récupérer un stash spécifique
git stash apply stash@{2}

# Voir le contenu d'un stash
git stash show
git stash show stash@{1} -p

# Supprimer un stash
git stash drop stash@{0}
git stash clear                         # Supprimer TOUS les stashes
```

### Cherry-pick : prendre un commit ailleurs

**Cherry-pick** applique un commit spécifique d'une branche à une autre, sans fusionner toute la branche.

```bash
# Appliquer un commit de feature-login sur main
git checkout main
git cherry-pick abc123def              # abc123def = hash du commit

# Cherry-pick plusieurs commits
git cherry-pick abc123..def456         # De abc123 à def456 (inclus)

# Cherry-pick avec édition avant d'appliquer
git cherry-pick -e abc123

# Aborter un cherry-pick
git cherry-pick --abort
```

---

## 9. Sécurité Git

### Signer les commits avec GPG

Les commits signés prouvent que j'en suis l'auteur (authentification cryptographique).

```bash
# Générer une clé GPG
gpg --gen-key
# Remplir : nom, email, passphrase

# Lister mes clés
gpg --list-keys
gpg --list-secret-keys                  # Clés privées

# Configurer Git pour signer automatiquement
git config --global user.signingkey KEY_ID
git config --global commit.gpgsign true

# Signer un commit manuellement
git commit -S -m "Commit signé"
git commit --gpg-sign -m "Commit signé"

# Vérifier les signatures
git log --show-signature
git show --show-signature

# Signer une branche (tag)
git tag -s v1.0 -m "Release 1.0"
```

### Secrets : ne JAMAIS commiter les credentials

```bash
# ❌ À ÉVITER : credentials en clair
db_password = "super_secret_123"
aws_access_key = "AKIAIOSFODNN7EXAMPLE"
api_token = "ghp_xxxxxxxxxxxxx"

# ✅ À FAIRE : utiliser des variables d'env
db_password = ${DB_PASSWORD}
aws_access_key = ${AWS_ACCESS_KEY}
api_token = ${GITHUB_TOKEN}

# Variables d'env en .env (LOCAL ONLY)
# .env (dans .gitignore)
DB_PASSWORD=super_secret_123
AWS_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
```

**.gitignore pour les secrets :**

```bash
# Fichiers de config locale (secrets, credentials)
.env
.env.local
.env.*.local
secrets/
credentials/

# IDE
.vscode/
.idea/

# Dépendances
node_modules/
venv/
__pycache__/

# Fichiers OS
.DS_Store
Thumbs.db

# Build artifacts
dist/
build/
*.pyc
```

**Si j'ai accidentellement commité un secret :**

```bash
# URGENT : invalider le token/clé sur le service (GitHub, AWS, etc.)

# Retirer du dernier commit (si pas encore pushé)
git reset --soft HEAD~1
# Éditer le fichier, retirer le secret
git add fichier.py
git commit -m "Retirer credential accidentelle"

# Si déjà pushé : utiliser git-filter-branch ou BFG
# (Advanced topic, lire la doc officielle)
```

### Audit et intégrité

```bash
# Vérifier l'intégrité du repo
git fsck                                # File system check
git fsck --full

# Voir les objets "dangling" (commits inaccessibles)
git fsck --lost-found
git reflog                              # Log des mouvements HEAD

# Vérifier les permissions/propriété des fichiers
git ls-files --stage                    # Mode d'accès de chaque fichier
```

---

## 10. Commandes essentielles (cheatsheet)

### Setup initial

```bash
git init                                # Créer un repo
git clone URL                           # Cloner un repo
git config user.name "Name"             # Configurer identité
git config user.email "email@example"   # Configurer email
```

### Quotidien

```bash
git status                              # État actuel
git add fichier                         # Stager un fichier
git add .                               # Stager tous les fichiers
git commit -m "message"                 # Créer un commit
git push                                # Envoyer au serveur
git pull                                # Récupérer du serveur
git branch -b feature                   # Créer une branche
git checkout main                       # Basculer de branche
git merge feature                       # Fusionner une branche
```

### Historique

```bash
git log                                 # Voir l'historique
git log --oneline -5                    # 5 derniers commits
git log --graph --all --oneline         # Vue graphique
git show commit_hash                    # Voir un commit
git blame fichier                       # Qui a changé quoi
```

### Défaire / Corriger

```bash
git restore fichier                     # Restaurer un fichier
git reset --soft HEAD~1                 # Annuler dernier commit
git revert commit_hash                  # Inverser un commit
git checkout -- fichier                 # Discarder les changements
```

### Avancé

```bash
git rebase main                         # Rebase sur main
git stash                               # Sauvegarder temporairement
git cherry-pick commit_hash             # Appliquer un commit
git tag v1.0                            # Créer une version
git log -p -- fichier                   # Histoire d'un fichier
```

---

## 11. Glossaire

| Terme | Définition |
|-------|-----------|
| **Commit** | Snapshot du code à un instant T, avec hash unique |
| **Branch** | Ligne de développement indépendante |
| **Merge** | Fusionner deux branches (crée un commit de fusion) |
| **Rebase** | Rejouer les commits d'une branche sur une autre (réécrit l'historique) |
| **Push** | Envoyer mes commits au serveur (remote) |
| **Pull** | Récupérer les changements du serveur ET fusionner |
| **Fetch** | Récupérer les changements du serveur SANS fusionner |
| **Stash** | Sauvegarder temporairement les changements non committés |
| **Cherry-pick** | Appliquer un commit spécifique d'une autre branche |
| **Conflict** | Situation où Git ne peut pas fusionner automatiquement |
| **HEAD** | Pointeur vers le commit courant |
| **Remote** | Serveur distant (GitHub, GitLab, etc.) |
| **Upstream** | Branche distante que ma branche locale suit |
| **Fast-forward** | Fusion simple quand aucun commit de fusion n'est nécessaire |
| **Tag** | Marque un commit spécifique (ex: version release) |
| **Revert** | Créer un nouveau commit qui annule un ancien commit |
| **Reset** | Revenir à un état antérieur (réécrit l'historique local) |
| **Blame** | Voir qui a écrit chaque ligne d'un fichier |
| **Reflog** | Log des mouvements du pointeur HEAD |

---

*Dernière mise à jour : mai 2026. Basé sur Git 2.40+.*
