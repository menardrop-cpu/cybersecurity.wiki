# CI/CD et sécurité automatisée : GitHub Actions et Trivy

> Notes personnelles — Module Web Security (Jedha Fullstack)

---

## La logique globale avant tout

Avant le CI/CD, le cycle de vie d'un patch de sécurité ressemblait à ça :

```
Détection vulnérabilité → ticket → assignation → planification maintenance → patch → vérification
                                                                    ↑
                                                              Plusieurs semaines
```

Avec un pipeline CI/CD, le même cycle peut prendre quelques heures.

**Exemple réel qui m'a frappé :** La faille Equifax en 2017 a exposé les données personnelles de 147 millions d'Américains. Un patch était disponible deux mois avant l'attaque. Deux mois sans déploiement, parce que le processus était manuel et lent. Avec un CI/CD bien configuré, ce patch aurait pu être testé et déployé en quelques jours.

---

## CI/CD : les bases

### CI = Continuous Integration

À chaque fois que je pousse du code, une série de vérifications automatiques se déclenche :
* les tests tournent
* le code est analysé
* les dépendances sont scannées pour des vulnérabilités

Si quelque chose échoue, je le sais immédiatement. Je ne découvre pas le problème trois semaines plus tard en prod.

### CD = Continuous Deployment

Si toutes les vérifications passent, le code est automatiquement déployé en production. Pas d'intervention manuelle, pas d'oubli.

**La sécurité dans ce contexte :** le CI/CD permet de passer d'une posture réactive (je corrige quand c'est cassé) à une posture proactive (je détecte avant que ce soit cassé).

---

## GitHub Actions

### Ce que c'est

GitHub Actions est le moteur d'automatisation intégré à GitHub. Je définis des règles du type "quand X se passe, exécuter Y". Tout est stocké dans des fichiers YAML dans `.github/workflows/`.

### Le vocabulaire essentiel

| Terme | Analogie | Ce que c'est concrètement |
|---|---|---|
| **Workflow** | La recette complète | Le fichier YAML qui décrit toute l'automatisation |
| **Trigger** | Le minuteur de four | L'événement qui déclenche le workflow (push, PR...) |
| **Job** | Une grande étape de la recette | Un groupe de tâches qui s'exécute sur une machine |
| **Step** | Une instruction de la recette | Une commande ou une action précise |
| **Runner** | La cuisine | La machine virtuelle qui exécute le job (Ubuntu, Windows, macOS) |
| **Action** | Un ustensile pré-fait | Un bloc réutilisable créé par la communauté |

### Structure d'un workflow

```yaml
# Nom du workflow (affiché dans l'onglet Actions de GitHub)
name: Mon premier workflow

# Triggers : quand ce workflow se déclenche
on:
  push:
    branches: [main]           # À chaque push sur main
  pull_request:
    branches: [main]           # À chaque PR vers main
  workflow_dispatch:           # Déclenchement manuel depuis l'interface GitHub

# Permissions du workflow (principe de least privilege !)
permissions:
  contents: read               # Lire le code du repo
  security-events: write       # Écrire dans l'onglet sécurité GitHub

# Les jobs à exécuter
jobs:
  mon-job:
    runs-on: ubuntu-latest     # Machine virtuelle Ubuntu

    steps:
      - name: Récupérer le code
        uses: actions/checkout@v4    # Action communautaire

      - name: Exécuter une commande
        run: echo "Hello depuis le CI !"

      - name: Étape conditionnelle
        if: ${{ github.event_name == 'push' }}
        run: echo "Ce step ne tourne que sur un push"
```

### Les expressions et le contexte

GitHub Actions expose des variables contextuelles accessibles via `${{ }}` :

```yaml
# Exemples de variables contextuelles utiles
${{ github.event_name }}              # push, pull_request, etc.
${{ github.repository }}              # owner/repo-name
${{ github.sha }}                     # Hash du commit courant
${{ github.actor }}                   # Utilisateur qui a déclenché le workflow
${{ github.event.pull_request.number }} # Numéro de la PR
```

Exemple pratique :
```yaml
- name: Tagger l'image Docker avec le hash du commit
  run: docker build -t mon-app:${{ github.sha }} .
```

### Le GITHUB_TOKEN

Chaque workflow dispose automatiquement d'un token d'authentification. Par défaut ses permissions sont très limitées. Je les déclare explicitement dans le fichier YAML.

```yaml
permissions:
  contents: read        # Lire le code
  pages: write          # Déployer sur GitHub Pages
  id-token: write       # Token d'identité (requis par certaines actions)
  security-events: write # Uploader des résultats de sécurité
  pull-requests: write  # Commenter les PRs
  actions: none         # Pas d'accès aux autres workflows
```

**Pourquoi c'est important en sécurité :** un workflow compromis (via une action malveillante dans la supply chain) ne pourra faire que ce que ses permissions lui autorisent. C'est le principe du least privilege appliqué aux pipelines CI/CD.

### Exemple : déployer un site statique sur GitHub Pages

```yaml
name: Deploy static content to Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

# Évite les déploiements simultanés qui pourraient se marcher dessus
concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'          # Déployer tout le repo

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Ce workflow se lit comme ça :
1. À chaque push sur `main`, je récupère le code
2. Je prépare l'environnement GitHub Pages
3. J'uploade les fichiers
4. Je déploie

Résultat : chaque fois que je modifie mon code et que je pousse, le site est mis à jour automatiquement sans aucune action manuelle de ma part.

### Supply chain attacks et bonnes pratiques

Une **supply chain attack** sur un pipeline CI/CD, c'est quand un attaquant compromet une action communautaire que j'utilise. Si cette action a des permissions larges, l'attaquant peut exfiltrer mes secrets, modifier mon code, etc.

**Bonne pratique :** épingler les actions à un hash de commit précis plutôt qu'à une version :

```yaml
# Risqué : une nouvelle version peut contenir du code malveillant
uses: aquasecurity/trivy-action@v0.20.0

# Sécurisé : je suis exactement lié à ce commit
uses: aquasecurity/trivy-action@b3dafe507ffa004210975439a1e6156b8ebb3f50
```

---

## Trivy : scanner de vulnérabilités

### Ce que c'est et pourquoi j'en ai besoin

Une application moderne peut avoir des centaines de dépendances, chacune avec ses propres dépendances. Il m'est impossible de vérifier manuellement chaque CVE dans chaque package. Trivy fait ça automatiquement.

**Exemple réel qui illustre l'enjeu :** un développeur de notre équipe a accidentellement commité des credentials AWS dans un repo public. En quelques minutes, ces credentials ont été utilisés pour miner de la cryptomonnaie sur notre infrastructure cloud. Résultat : des milliers d'euros de coûts non autorisés. Trivy scanne les secrets exposés dans le code et aurait détecté ça avant le push.

### Ce que Trivy peut scanner

| Type | Ce qu'il cherche |
|---|---|
| Code source (filesystem) | Vulnérabilités dans les dépendances, secrets hardcodés |
| Images Docker | CVE dans les packages OS, dépendances applicatives |
| Repos Git | Historique de commits pour trouver des secrets exposés |
| Infrastructure as Code | Misconfigurations Kubernetes, Terraform, etc. |
| Kubernetes | Configurations dangereuses dans les manifests |

### Installation et utilisation locale

```bash
# Installation macOS
brew install trivy

# Scanner le code source dans le répertoire courant
trivy fs .

# Scanner une image Docker
trivy image mon-app:latest

# Scanner seulement les vulnérabilités critiques et hautes
trivy image --severity HIGH,CRITICAL mon-app:latest

# Scanner et exporter en JSON
trivy fs --format json --output results.json .

# Scanner et bloquer le build si une HIGH ou CRITICAL est trouvée
# exit-code 1 = le processus échoue, ce qui bloque le pipeline CI/CD
trivy image --exit-code 1 --severity HIGH,CRITICAL mon-app:latest
```

### Exemple de code vulnérable que Trivy détecte

```python
import subprocess
from flask import Flask, request

app = Flask(__name__)

# Trivy détecte ça : credentials hardcodés dans le code
HARDCODED_PASSWORD = "super_secret_password123"
API_KEY = "sk_live_51HV9qZGQLm3uY2aPkiLQJLhVDabC457y"

@app.route('/execute', methods=['POST'])
def execute_command():
    # Injection de commande : l'utilisateur contrôle ce qui s'exécute sur le serveur
    command = request.form.get('command')
    result = subprocess.run(command, shell=True, capture_output=True)
    return result.stdout.decode()

@app.route('/file', methods=['GET'])
def read_file():
    # Path traversal : l'utilisateur peut lire n'importe quel fichier du serveur
    filename = request.args.get('filename')
    with open(filename, 'r') as file:
        return file.read()

if __name__ == '__main__':
    # debug=True en prod = exposition d'infos sensibles si une erreur survient
    app.run(debug=True, host='0.0.0.0')
```

Trivy identifie dans ce code :
* les credentials hardcodés (`HARDCODED_PASSWORD`, `API_KEY`)
* l'injection de commande (`subprocess.run(command, shell=True)`)
* le path traversal (`open(filename)` sans validation)
* le mode debug activé en production

### Intégration dans GitHub Actions

```yaml
name: Security Scan with Trivy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read
  security-events: write    # Pour uploader dans l'onglet sécurité GitHub

jobs:
  trivy-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      # Scan 1 : scanner le code source (dépendances + secrets)
      - name: Trivy scan filesystem
        uses: aquasecurity/trivy-action@b3dafe507ffa004210975439a1e6156b8ebb3f50
        with:
          scan-type: "fs"
          scan-ref: "."
          format: "table"
          severity: "CRITICAL,HIGH"

      # Construire l'image Docker pour la scanner
      - name: Build Docker image
        run: docker build -t mon-app:${{ github.sha }} .

      # Scan 2 : scanner l'image Docker (CVE dans les packages OS)
      - name: Trivy scan Docker image
        uses: aquasecurity/trivy-action@b3dafe507ffa004210975439a1e6156b8ebb3f50
        with:
          image-ref: "mon-app:${{ github.sha }}"
          format: "sarif"              # Format standardisé pour les outils de sécurité
          output: "trivy-results.sarif"
          severity: "CRITICAL,HIGH,MEDIUM"

      # Uploader les résultats dans l'onglet Security de GitHub
      - name: Upload results to GitHub Security tab
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: "trivy-results.sarif"
```

**SARIF** (Static Analysis Results Interchange Format) : format JSON standardisé qui permet à différents outils de sécurité de communiquer leurs résultats de la même façon. GitHub le comprend nativement et l'affiche dans l'onglet Security.

### Lire les résultats dans l'onglet Security

Après l'exécution du workflow, je retrouve les alertes dans GitHub :

```
Repo → Security → Code scanning alerts
```

Chaque alerte contient :
* le fichier et la ligne concernée
* la sévérité (CRITICAL, HIGH, MEDIUM, LOW)
* une description de la vulnérabilité
* des recommandations de correction

**Modèle de responsabilité partagée :** quand Trivy trouve une vuln dans le code d'un développeur, je crée un ticket pour que ce développeur le corrige. Je suis responsable de l'infrastructure et du pipeline, les développeurs sont responsables de leur code.

### SAST vs DAST (pour la culture)

| | SAST | DAST |
|---|---|---|
| Signification | Static Application Security Testing | Dynamic Application Security Testing |
| Quand | Analyse le code au repos | Analyse l'app en train de tourner |
| Analogie | Relire un contrat avant de le signer | Tester une voiture sur circuit |
| Exemple d'outil | Trivy, Semgrep, SonarQube | OWASP ZAP, GitGuardian |
| Ce qu'il détecte | Credentials hardcodés, dépendances vulnérables | Failles d'injection, XSS, comportements anormaux |

Trivy est principalement un outil SAST.

---

## Pipeline de sécurité complet

En combinant tout ce que j'ai vu, voici à quoi ressemble un pipeline de sécurité réaliste :

```yaml
name: Full Security Pipeline

on:
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Étape 1 : scan du code et des dépendances
      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@b3dafe507ffa004210975439a1e6156b8ebb3f50
        with:
          scan-type: fs
          scan-ref: .
          severity: CRITICAL,HIGH
          exit-code: 1           # Bloque le pipeline si critique trouvée

      # Étape 2 : build
      - name: Build image
        run: docker build -t mon-app:${{ github.sha }} .

      # Étape 3 : scan de l'image
      - name: Trivy image scan
        uses: aquasecurity/trivy-action@b3dafe507ffa004210975439a1e6156b8ebb3f50
        with:
          image-ref: mon-app:${{ github.sha }}
          format: sarif
          output: trivy-results.sarif
          severity: CRITICAL,HIGH,MEDIUM

      # Étape 4 : publication des résultats
      - name: Upload to Security tab
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy-results.sarif

  deploy:
    needs: security          # Deploy ne tourne que si security passe
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "Déploiement uniquement si le scan sécurité est OK"
```

Le `needs: security` est clé : si le job `security` échoue (parce que Trivy a trouvé une vulnérabilité critique), le job `deploy` ne s'exécute pas. Le pipeline bloque automatiquement avant de pousser du code vulnérable en prod.

---

## Les défis réels du CI/CD en sécurité

Je retiens ces trois obstacles que le cours m'a présentés :

**Le changement culturel** : les équipes sécurité habituées aux processus manuels résistent souvent à l'automatisation. Pas forcément par inertie, mais parce que les erreurs en sécurité ont des conséquences graves. L'automatisation demande un niveau de confiance dans le pipeline qui se construit progressivement.

**Le skills gap** : un analyste SOC moderne doit comprendre l'infrastructure as code, Git, les pipelines CI/CD... il devient en partie développeur. C'est exactement la jonction que je suis en train de construire avec mon background commercial + la cyber.

**La complexité des tests de sécurité** : les tests fonctionnels ont des critères clairs (ça passe ou ça ne passe pas). La sécurité deal avec des probabilités, des edge cases, des faux positifs. Calibrer le bon niveau de sensibilité est un vrai travail.

---

## Alternatives à Trivy selon le besoin

| Outil | Type | Open source | Usage |
|---|---|---|---|
| Semgrep | SAST | Oui | Analyse statique du code, règles customisables |
| SonarQube | SAST | Partiellement | Qualité + sécurité du code, dashboard complet |
| Snyk | SAST | Partiellement | Dépendances et containers, très intégré GitHub |
| OWASP ZAP | DAST | Oui | Scanner l'app en runtime, tests d'intrusion automatisés |
| GitGuardian | SAST/DAST | Partiellement | Détection de secrets exposés dans Git |
| Grype | Image scanning | Oui | Alternative à Trivy pour les images Docker |
| Checkov | IaC security | Oui | Misconfigurations Terraform, Kubernetes, Docker |

---

## Ce qu'il faut retenir

**CI/CD** : à chaque push, des vérifications automatiques se déclenchent. Si quelque chose échoue, le déploiement est bloqué. Je passe d'un cycle de patch en semaines à un cycle en heures.

**GitHub Actions** : les workflows sont des fichiers YAML dans `.github/workflows/`. Structure : trigger → jobs → steps. Je limite les permissions au strict nécessaire.

**Supply chain attacks** : je dois épingler les actions communautaires à un hash de commit précis, pas juste un numéro de version.

**Trivy** : scanne le code, les images Docker, les dépendances et les secrets exposés. Je l'intègre dans le pipeline avec `exit-code: 1` sur les critiques pour bloquer le déploiement automatiquement.

**SARIF** : format standardisé pour exporter les résultats de scan dans l'onglet Security de GitHub.

---

## Ressources

### Documentation officielle

* [GitHub Actions Documentation](https://docs.github.com/en/actions) — référence complète
* [GitHub Actions Marketplace](https://github.com/marketplace?type=actions) — catalogue d'actions communautaires
* [Trivy Documentation](https://trivy.dev) — guide complet
* [Trivy GitHub Action](https://github.com/aquasecurity/trivy-action) — intégration officielle GitHub Actions

### Apprentissage

* [GitHub Actions Starter Workflows](https://github.com/actions/starter-workflows) — templates officiels à copier
* [TryHackMe — CI/CD and Build Security](https://tryhackme.com/room/cicdandbuildsecurity) — pratique en contexte sécu
* [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) — les 10 risques principaux dans un pipeline

### Outils à explorer

* [Trivy](https://trivy.dev) — scanner principal
* [Semgrep](https://semgrep.dev) — SAST avec règles de sécurité
* [OWASP ZAP](https://www.zaproxy.org) — DAST open source
* [GitGuardian](https://www.gitguardian.com) — détection de secrets exposés
* [Checkov](https://www.checkov.io) — sécurité Infrastructure as Code
* [act](https://github.com/nektos/act) — tester les GitHub Actions en local sans pousser sur GitHub

### Formats et standards

* [SARIF Specification](https://sarifweb.azurewebsites.net) — format standardisé des résultats de scan
* [CVE Database](https://cve.mitre.org) — base de données des vulnérabilités connues
* [CVSS Calculator](https://www.first.org/cvss/calculator/3.1) — calculer le score de sévérité d'une CVE

---

*Notes personnelles — Jedha Fullstack Cybersécurité — Module CI/CD & Security Automation*
*Sources : cours Jedha, GitHub Actions Documentation, Trivy Documentation*
