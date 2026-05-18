# Email security wiki. 
Analyse du phishing et durcissement

**Domaine**: Sécurité des emails  
**Durée d'apprentissage**: ~180 minutes (3 modules)  
**Objectif**: Détecter, analyser et atténuer les attaques de phishing

---

## Introduction

Le phishing est devenu l'une des menaces les plus sophistiquées en cybersécurité. Avec l'aide de l'IA générative, les attaquants créent désormais des emails, des messages et même des deepfakes extrêmement convaincants. Comprendre les techniques de phishing, savoir les analyser et mettre en place des défenses est essentiel pour tout expert en cybersécurité.

---

# Partie 1: Techniques de phishing

Les attaquants utilisent plusieurs techniques pour rendre leurs emails de phishing convaincants.

## Usurpation d'identité

L'une des techniques les plus puissantes. Les attaquants se font passer pour une personne ou organisation de confiance pour manipuler les victimes et les forcer à prendre des mesures néfastes.

### Usurpation de cadres supérieurs (CEO fraud / BEC)

Les attaquants se font passer pour des executives (PDG, CFO, etc.) pour faire pression sur les employés et les forcer à effectuer des transferts d'argent urgents ou à divulguer des informations sensibles.

**Exemple réel**: "Je suis occupé en réunion. Peux-tu virer 50 000€ sur ce compte? C'est urgent."

### Escroqueries au support technique

Les pirates se font passer pour le support Microsoft, l'équipe informatique ou d'autres services de support pour inciter les utilisateurs à installer des logiciels malveillants ou à révéler des identifiants.

### Comment se protéger

La détection de l'usurpation d'identité nécessite du scepticisme et de la vérification. Vérifiez toujours les coordonnées de l'expéditeur (adresse email complète, pas juste le nom). En cas de doute, contactez l'expéditeur supposé via un canal de communication différent.

---

## Hyperliens malveillants

L'un des éléments les plus dangereux d'un email de phishing. Les attaquants déguisent les liens malveillants en liens légitimes, menant généralement à de fausses pages de connexion conçues pour voler les identifiants.

### Exemple courant

Vous recevez un email disant: "Votre compte Amazon a été verrouillé. Connectez-vous immédiatement ici"

Le lien semble être: `https://amazon.com-secure-login.com`

À première vue, ça semble réel. Mais un examen approfondi révèle que le véritable domaine est `com-secure-login.com`, non `amazon.com`.

### Techniques pour masquer les liens

**Raccourcisseurs d'URL**: Les attaquants utilisent des services comme Bit.ly ou TinyURL pour masquer la destination réelle. Les URLs raccourcies rendent difficile la vérification avant de cliquer.

**Redirections ouvertes**: Les attaquants redirigent les victimes vers des sites malveillants après une action sur un site légitime.

Exemple:
```
https://www.example.com/login?redirectURL=https://example.phishing.com
```

L'utilisateur va sur example.com, essaie de se connecter, puis est redirigé vers le site phishing.

### Comment se protéger

Passez la souris sur les liens pour voir la vraie destination. Utilisez les outils d'extension d'URL pour révéler l'adresse réelle. N'utilisez jamais des raccourcisseurs d'URL dans des contextes sensibles.

---

## Typosquattage et homographes

Les emails de phishing n'ont pas toujours besoin de provenir de faux comptes. Ils s'appuient sur des astuces de domaine subtiles.

### Typosquattage

Exploit des fautes d'orthographe courantes. Exemples:
- `paypa1.com` (avec un 1 au lieu de l)
- `micros0ft.com` (avec un zéro au lieu d'un o)
- `gogle.com` au lieu de `google.com`

Ces petites différences peuvent facilement tromper quelqu'un qui ne fait pas attention.

### Homographes (attaques homographiques)

Utilise des caractères internationaux qui apparaissent identiques aux lettres ordinaires.

Exemple: Un attaquant enregistre `ɢoogle.com` avec un gamma grec (ɢ) au lieu d'un G majuscule ordinaire. À l'œil nu, la différence est imperceptible.

### Comment se protéger

Inspectez toujours attentivement les URLs avant de cliquer. Utilisez un gestionnaire de mots de passe (qui ne se remplira pas automatiquement sur les faux sites). Saisissez manuellement les adresses Web sensibles.

**Note**: Les registraires de domaines modernes (OVH, GoDaddy) empêchent l'enregistrement de domaines avec une seule lettre différente d'un domaine populaire.

---

## Usurpation d'identité de l'expéditeur

Ce n'est pas parce qu'un email semble provenir d'une source légitime qu'il l'est réellement.

### Comment ça fonctionne

Les attaquants manipulent le champ "From" pour faire apparaître un email comme s'il provenait d'une source fiable (banque, RH, support informatique).

Exemple: Un email semble venir de `support@yourbank.com` mais le véritable expéditeur est `hacker@fraudulentbank.com`.

Un coup d'œil rapide au nom d'affichage ne révélera pas la tromperie. Il faut vérifier l'adresse email complète ou les en-têtes pour exposer la fraude.

### Techniques utilisées

**Sosies de domaine**: `yourbaank.com` au lieu de `yourbank.com`

**Comptes réels compromis**: L'attaquant compromet un compte légitime et l'utilise pour envoyer des emails de phishing.

### Comment se protéger

Les organisations utilisent des protocoles d'authentification par email:
- **SPF**: Vérifie les adresses IP autorisées
- **DKIM**: Vérifie la signature du contenu
- **DMARC**: Définit la politique en cas d'échec

Ces protocoles vérifient si un email provient réellement du domaine auquel il prétend provenir.

---

## Style HTML

Les attaquants manipulent la structure visuelle des emails pour les rendre plus convaincants. En modifiant HTML et CSS, ils peuvent dissimuler des liens malveillants.

### Techniques courantes

**Masquage de liens**: Affiche une URL d'apparence légitime (ex: `https://microsoft.com`) mais la lie à une page de phishing malveillante.

```html
<a href="https://phishing-site.com">https://microsoft.com</a>
```

**Texte invisible**: Les messages d'avertissement importants sont masqués avec du texte blanc sur fond blanc, empêchant les utilisateurs de remarquer les signaux d'alarme.

```html
<span style="color: white; background-color: white;">
  DO NOT CLICK THIS LINK
</span>
```

### Comment se protéger

Passez toujours la souris sur les liens avant de cliquer. Méfiez-vous des problèmes de formatage inattendus. Utilisez un client email qui affiche le HTML en texte brut.

---

## Pièces jointes malveillantes

Les emails de phishing contiennent souvent des pièces jointes qui exécutent des logiciels malveillants. Elles peuvent ressembler à des factures inoffensives, des offres d'emploi ou des mises à jour de sécurité.

### Types de fichiers malveillants

**Fichiers légitimes avec liens malveillants**: Les PDFs peuvent inclure des liens cachés ou du JavaScript qui redirigent vers un site de phishing.

**Fichiers légitimes avec macros**: Les documents Microsoft Office peuvent héberger des macros (code spécifique). Les attaquants écrivent des macros malveillantes qui téléchargent automatiquement des malwares lors de l'activation.

**Fichiers déguisés**: Les attaquants modifient l'extension du fichier (de `.exe` à `.docx`). Ils peuvent aussi:
- Utiliser des fichiers compressés (`.zip`, `.rar`) pour échapper à la détection antivirus
- Utiliser la **stéganographie**: Masquer un exécutable complet à l'intérieur d'une image ordinaire

### Comment se protéger

N'ouvrez jamais de pièces jointes inattendues, même si elles semblent provenir d'une source fiable. Vérifiez toujours les fichiers avec des outils de sécurité:
- VirusTotal
- Hybrid Analysis
- Environnements sandbox

---

## Abus d'hébergement de fichiers

Pour contourner les filtres de sécurité, les attaquants utilisent des services de stockage cloud légitimes comme Google Drive, Dropbox ou OneDrive pour distribuer des malwares.

Puisque ces plateformes sont fiables, les emails liés à ces services contournent souvent les filtres de sécurité.

### Comment se protéger

Vérifiez toujours les liens avant de télécharger des fichiers à partir de services cloud. Soyez prudent si quelqu'un vous demande de télécharger un fichier depuis un service cloud non-professionnel.

---

# Partie 2: Analyse des emails de phishing

## Artefacts à collecter

Un artefact en cybersécurité est toute donnée, fichier ou trace qui fournit la preuve d'un événement ou d'une activité. Pour les emails de phishing, collecter les artefacts suivants:

**Informations sur l'expéditeur**: L'adresse email complète (utile même si elle a été usurpée pour tracer la source).

**Ligne d'objet**: Utile pour rechercher l'email via plusieurs adresses de destinataires.

**Destinataires**: Identifier qui a reçu l'email.

**Date et heure**: Utile pour retracer l'email jusqu'à une campagne de phishing donnée.

**Adresse IP de l'expéditeur**: Extrêmement utile pour identifier le serveur expéditeur et vérifier s'il a été usurpé.

**Adresse "Répondre à"**: Vérifie que l'adresse est contrôlée par l'attaquant.

---

## Comment collecter les artefacts

### Format .eml

La meilleure façon de collecter les artefacts est de télécharger l'email sous format `.eml`.

**Pour Gmail**: Ouvrir l'email → Cliquer sur les trois points → "Télécharger le message"

**Pour Outlook**: Ouvrir l'email → Cliquer sur "Actions" → "Télécharger"

**Pour ProtonMail**: Ouvrir l'email → Cliquer sur les trois points → "Télécharger"

### Outils d'analyse: PhishTool

Une fois vos emails téléchargés, utilisez **PhishTool**, un outil excellent pour analyser les emails de phishing.

**Versions disponibles**:
- Entreprise (payante)
- Communauté (gratuite)

**Comment utiliser PhishTool**:
1. Créer un compte sur https://phishtool.com/
2. Se connecter au tableau de bord
3. Télécharger le fichier `.eml`
4. L'outil analysera automatiquement les artefacts
5. Générer un rapport complet

### Autres outils d'analyse

**UrlScan**: Analyser les liens malveillants

**VirusTotal**: Analyser les URLs, fichiers, domaines malveillants

**Hybrid Analysis**: Exécuter les malwares dans un environnement compartimenté sécurisé

---

## Rédiger un rapport de phishing

Une fois votre enquête terminée, rédiger un rapport complet contenant:

### Artefacts d'email

- Expéditeur (adresse email complète)
- Destinataires
- Date et heure
- Ligne d'objet
- Adresse IP de l'expéditeur
- Adresse "Répondre à"

### Contenu de l'email

Le corps du message analysé.

### URLs désinfectées

Pour éviter que votre lecteur ne clique involontairement sur une URL malveillante, vous devez l'assainir. Cela signifie remplacer les caractères:

**Méthodes courantes**:
- Remplacer le protocole: `hxxp://malicious.com`
- Points de domaine entre crochets: `hxxp://malicious[.]com`
- Utiliser [point] au lieu de .: `hxxp://malicious[dot]com`
- Obscurcir les chemins: `hxxps://bad[.]com/malware[.]exe`
- Casser l'URL avec des espaces: `hxxps:// malicious[.]com /attack`

### Pièces jointes hachées

Créer des hashes uniques (identifiants) pour chaque pièce jointe.

**Algorithmes courants**:
- **MD5**: Ancien, plus rapide mais vulnérable à la collision
- **SHA256**: Moderne, plus sûr, recommandé

**Commandes Linux**:
```bash
# MD5 hash
md5sum fichier.exe

# SHA256 hash
sha256sum fichier.exe
```

**Règle générale**: Utiliser SHA256 (plus moderne et plus sûr). MD5 est plus rapide mais deux fichiers différents pourraient théoriquement avoir le même hash.

### Rapport généré automatiquement

PhishTool dispose d'un générateur de rapports intégré qui automatise la plupart de ces étapes.

---

# Partie 3: Durcissement des emails

## Défauts des serveurs SMTP

Les serveurs SMTP ont été créés dans les années 1980 et n'étaient pas conçus avec un mécanisme d'authentification intégré. Par conséquent:

N'importe qui peut envoyer un email falsifié en utilisant un service SMTP sans aucune configuration de sécurité. C'est l'une des raisons principales de l'usurpation d'identité en email.

## Enregistrements DNS anti-usurpation d'identité

Une ligne de défense efficace contre l'usurpation d'identité consiste à ajouter des enregistrements DNS supplémentaires. Il y a trois enregistrements clés:

### SPF (Sender Policy Framework)

**Objectif**: Répertorier toutes les adresses IP autorisées pouvant envoyer des emails au nom de votre domaine.

**Exemple d'enregistrement**:
```
v=spf1 ip4:192.168.1.100 ip4:203.0.113.50 -all
```

**Explication**:
- `v=spf1`: Version SPF (toujours v1)
- `ip4:192.168.1.100`: Adresse IPv4 autorisée
- `ip4:203.0.113.50`: Autre adresse IPv4 autorisée
- `-all`: Tous les autres IPs sont rejetées

**Mécanismes courants**:

`ip4` et `ip6`: Spécifie les adresses IPv4/IPv6 autorisées

`a`: Autorise les serveurs de messagerie dans l'enregistrement A du domaine
```
v=spf1 a -all
```

`mx`: Autorise les serveurs de messagerie dans l'enregistrement MX du domaine
```
v=spf1 mx -all
```

`include`: Inclut l'enregistrement SPF d'un autre domaine (très utile pour Gmail, Office365, etc.)
```
v=spf1 include:_spf.google.com -all
```

`all`: Définit comment traiter les emails non-correspondants

**Qualificatifs**:
- `+` (Pass): Expéditeur autorisé
- `-` (Fail): Non autorisé, rejeter l'email
- `~` (SoftFail): Non recommandé mais accepté, marqué comme spam
- `?` (Neutral): Pas de politique forte, test uniquement

**Important**: Ne jamais utiliser `+all`. Cela signifierait que n'importe qui peut envoyer des emails depuis n'importe quelle IP.

### DKIM (DomainKeys Identified Mail)

SPF ne suffit pas car il fonctionne au niveau IP seulement. DKIM ajoute une vérification du contenu via une signature hachée.

**Exemple d'enregistrement DNS**:
```
Type: TXT
Nom: selector1._domainkey.example.com
Valeur: v=DKIM1; k=rsa; p=MIIBIjANBgkqG9...
```

**Explication**:
- `selector1`: Valeur réservée (dépend du fournisseur)
  - Gmail utilise `google`
  - Outlook utilise `selector1`
- `_domainkey`: Valeur fixe, pas de signification particulière
- `example.com`: Votre nom de domaine

**Comment DKIM fonctionne**:

1. Partie du contenu de l'email (adresse expéditeur, corps) est hachée
2. Ce hachage est chiffré avec une **clé privée**
3. L'email est envoyé au serveur de messagerie récepteur
4. Le serveur récepteur cherche la **clé publique** dans les zones DNS
5. Il décrypte le hachage
6. Il recrée une signature hachée avec le même algorithme
7. Si les deux signatures correspondent → DKIM valide → email fiable

---

### DMARC (Domain-based Message Authentication Reporting & Conformance)

DMARC indique à votre serveur de messagerie quoi faire avec les emails qui échouent SPF et DKIM.

**Exemple d'enregistrement**:
```
v=DMARC1; p=reject; rua=mailto:dmarc-reports@jedha.co; ruf=mailto:forensic-reports@jedha.co; pct=100;
```

**Explication**:
- `v=DMARC1`: Version DMARC (toujours DMARC1)
- `p=reject`: Rejeter les emails qui échouent SPF et DKIM (le plus strict)
  - Alternative: `p=none` (l'email sera livré)
  - Alternative: `p=quarantine` (l'email sera mis en quarantaine)
- `rua=mailto:dmarc-reports@jedha.co`: Rapports agrégés envoyés ici (résumé de l'activité)
- `ruf=mailto:forensic-reports@jedha.co`: Rapports médico-légaux (journaux détaillés des échecs)
- `pct=100`: Appliquer cette politique à 100% des emails
  - Vous pouvez réduire ce nombre pour tester (ex: 10% pendant la phase pilote)

---

## Sensibilisation au phishing

Le deuxième pilier de la prévention est la sensibilisation. L'idée est d'informer et former les employés sur le phishing.

### GoPhish pour simuler des campagnes

**GoPhish** est un outil permettant de simuler des campagnes de phishing par email. Cela aide à:
- Tester la résilience des employés
- Identifier les faiblesses
- Former les utilisateurs à reconnaître le phishing

### Bonnes pratiques courantes

**Pour les responsables IT/sécurité**:
- Mettre en place SPF, DKIM, DMARC
- Utiliser des filtres de spam avancés
- Bloquer les extensions dangereuses
- Mettre à jour les logiciels de sécurité

**Pour les utilisateurs**:
- Vérifier l'adresse email complète de l'expéditeur
- Passer la souris sur les liens avant de cliquer
- Ne pas ouvrir les pièces jointes inattendues
- Signaler les emails suspects
- Utiliser un gestionnaire de mots de passe
- Activer l'authentification multi-facteur

---

# Résumé: Stratégie de défense complète

Une stratégie complète contre le phishing combine:

**Technique**:
- SPF, DKIM, DMARC
- Filtres email avancés
- Sandbox pour les pièces jointes
- Blocage des extensions dangereuses

**Organisationnelle**:
- Campagnes de sensibilisation
- Simulations GoPhish
- Politique de signalement des incidents
- Formation continue

**Comportementale**:
- Scepticisme face aux emails urgents
- Vérification des adresses email
- Vérification des liens
- Méfiance envers les pièces jointes

---