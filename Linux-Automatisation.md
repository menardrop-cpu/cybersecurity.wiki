# Wiki Identity and Automation

> Module : **Linux System Security**
> Suite de : *Linux Foundations*, *Processes and Execution*, *Linux Storage*, *Linux Kernel*, *Container Security*, *Exposed Services and Firewalls*
> Objectif : passer de la sécurisation d'une seule machine à celle d'un parc entier. Identité centralisée avec LDAP, et automatisation de la sécurité à grande échelle avec Ansible.

Dernier jour du module Linux. Jusqu'ici je gérais des comptes locaux et je sécurisais une machine à la fois. En production, avec des centaines ou des milliers d'utilisateurs et de serveurs, ça ne passe plus à l'échelle. Cette page couvre les trois cours : LDAP (la gestion centralisée des identités), la sécurité de LDAP (chiffrement et injections), et Ansible (automatiser et imposer les politiques de sécurité à grande échelle).

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour : la sécurité ne se gère pas machine par machine à la main, ça ne tient pas et ça dérive. Une source de vérité unique pour les identités (LDAP), et de la configuration en tant que code rejouable et auditable (Ansible), voilà ce qui rend la sécurité cohérente, traçable et maintenable sur tout un parc.

---

## Sommaire

1. [LDAP](#1-ldap)
   - [Qu'est-ce que LDAP](#quest-ce-que-ldap)
   - [Le modèle hiérarchique](#le-modèle-hiérarchique)
   - [Comment LDAP fonctionne](#comment-ldap-fonctionne)
   - [Schéma, object classes et LDIF](#schéma-object-classes-et-ldif)
   - [Démo OpenLDAP en ligne de commande](#démo-openldap-en-ligne-de-commande)
   - [LDAP et Active Directory](#ldap-et-active-directory)
2. [La Sécurité de LDAP](#2-la-sécurité-de-ldap)
   - [Méthodes d'authentification](#méthodes-dauthentification)
   - [Chiffrement : LDAPS et StartTLS](#chiffrement--ldaps-et-starttls)
   - [Contrôle d'accès et accès anonyme](#contrôle-daccès-et-accès-anonyme)
   - [L'injection LDAP](#linjection-ldap)
3. [Ansible pour la Sécurité Linux](#3-ansible-pour-la-sécurité-linux)
   - [Pourquoi Ansible](#pourquoi-ansible)
   - [Comment utiliser Ansible](#comment-utiliser-ansible)
   - [Écrire et lancer des playbooks](#écrire-et-lancer-des-playbooks)
   - [Ansible Vault pour les secrets](#ansible-vault-pour-les-secrets)
   - [Bonnes pratiques de sécurité](#bonnes-pratiques-de-sécurité)
4. [Ressources](#4-ressources)

---

## 1. LDAP

### Qu'est-ce que LDAP

**LDAP (Lightweight Directory Access Protocol)** est un protocole pour accéder et maintenir des annuaires d'informations sur un réseau IP. Ces annuaires sont des bases spécialisées, optimisées pour les opérations en **lecture intensive**. Contrairement aux bases traditionnelles qui privilégient les mises à jour rapides ou les requêtes complexes, les annuaires LDAP sont taillés pour des **lookups rapides**, dans des environnements qui doivent vérifier des identités ou récupérer des données utilisateur en permanence.

L'usage type est l'**authentification centralisée**. Au lieu de gérer les identifiants séparément sur chaque serveur, LDAP offre une **source de vérité unique** pour les utilisateurs, groupes et permissions. Les applications interrogent cet annuaire pour authentifier les utilisateurs ou déterminer leurs droits.

> **LDAP n'est pas une base de données généraliste.** Je ne l'utilise pas pour des factures, des logs ou un catalogue produit. Il stocke des données liées à l'**identité**, optimisées pour des lookups rapides, des requêtes simples et une organisation hiérarchique. C'est l'épine dorsale des réseaux d'entreprise, des systèmes de single sign-on et des contrôles d'accès internes.

> **Quand on dit "LDAP", de quoi parle-t-on ?** Techniquement, LDAP est juste le **protocole**. En pratique, on désigne souvent par "LDAP" soit le serveur d'annuaire (OpenLDAP, le service LDAP d'Active Directory), soit toute l'infrastructure (protocole + logiciel serveur + données). Le contexte sous-entend généralement le serveur et le protocole ensemble.

### Le modèle hiérarchique

LDAP stocke l'information dans une structure en **arbre**. La racine représente l'organisation, et chaque branche ou feuille est une **entrée** (entry) : utilisateur, groupe, machine, etc. Chaque entrée est identifiée par un **DN (Distinguished Name)** unique :

```text
cn=alice,ou=users,dc=example,dc=com
```

Ce DN dit que l'objet `alice` est un **common name** (`cn`), situé dans l'unité organisationnelle (`ou`) `users`, dans le composant de domaine (`dc`) `example.com`. Chaque entrée contient des **attributs** (nom, email, téléphone, ID employé), et le **schéma** définit quels attributs sont autorisés et leurs types.

**L'arbre s'appelle le DIT (Directory Information Tree).** Chaque nœud a un DN qui trace son chemin de la racine jusqu'à lui. Exemple conceptuel :

```text
dc=funkyllama,dc=com
├── ou=People
│   ├── uid=aglow (cn=Alex Glow)
│   ├── uid=jbot  (cn=Jamie Bot)
│   └── uid=tcode (cn=Taylor Code)
├── ou=Groups
│   ├── cn=Marketing
│   └── cn=Engineering
└── ou=Devices
    ├── cn=Server01
    └── cn=Printer-NorthWing
```

Le DN complet d'Alex Glow serait `cn=Alex Glow,ou=People,dc=funkyllama,dc=com`.

> **Le DIT n'est pas l'appartenance aux groupes.** On pourrait s'étonner que les gens ne soient pas rangés dans les groupes dans l'arbre. Le DIT sert avant tout à l'**organisation et l'efficacité de lookup**, pas aux relations : les utilisateurs vivent sous `ou=People`, les groupes sous `ou=Groups`. L'appartenance est gérée par des **attributs dans les entrées de groupe**. D'où la flexibilité : un utilisateur appartient à plusieurs groupes sans bouger dans l'arbre, et un groupe peut inclure n'importe quelles entrées.

### Comment LDAP fonctionne

LDAP suit un modèle **client-serveur**. Le client envoie des requêtes, le serveur répond. Le serveur écoute sur le port **389** (LDAP) ou **636** (LDAPS, LDAP over SSL) et traite des opérations : search, bind, add, modify, delete. Les deux plus courantes : **search** (localiser des entrées qui matchent un critère) et **bind** (authentifier un utilisateur contre l'annuaire).

> **Le processus d'authentification LDAP :**
> 1. Un utilisateur se connecte avec identifiant et mot de passe (machine Linux, app web, mail).
> 2. Le système est configuré pour utiliser LDAP : il contacte le serveur LDAP au lieu de la base locale, via **PAM** (qui détermine *comment* on authentifie) et **NSS (Name Service Switch)** (qui détermine *où* chercher les infos de compte).
> 3. Le système interroge l'annuaire pour récupérer le DN de l'utilisateur, puis tente un **bind** avec ce DN et le mot de passe fourni.
> 4. Si le bind réussit, le mot de passe est correct et l'accès est accordé. Sinon, refusé.

**Le protocole** est défini par l'IETF. Les messages sont encodés en **BER (Basic Encoding Rules)**, partie du standard **ASN.1**, donc **binaires, pas en texte clair**. Là où je peux lire une requête HTTP (`GET /index.html`), un message LDAP ressemble à un flux hexadécimal (`0x30 0x82 0x01 0x0A...`). Avantages : messages plus petits, parsing plus rapide pour les machines. Inconvénient : plus dur à debugger, il faut des outils comme Wireshark avec décodeurs.

**Les opérations** : `Bind` (authentifie le client), `Search` (cherche selon un filtre), `Compare` (vérifie qu'une entrée a une valeur d'attribut), `Add`/`Delete`, `Modify`. La recherche est la plus courante et très optimisée : je précise un **base DN** (d'où partir), un **scope** (base, un niveau, ou tout le sous-arbre), un **filtre** (`(uid=jdoe)`), et les attributs à retourner.

### Schéma, object classes et LDIF

Le **schéma** définit quels types d'objets peuvent exister et quels attributs ils ont. Chaque entrée doit se conformer à une **object class**, qui agit comme un modèle définissant les attributs requis et autorisés. Par exemple, une object class `person` peut exiger `cn` (common name) et `sn` (surname), et autoriser optionnellement `telephoneNumber` et `mail`. Les serveurs comme OpenLDAP fournissent des schémas intégrés (`core.schema`, `inetorgperson.schema`). Le schéma garantit la **cohérence des données** : sans lui, des entrées imprévisibles et des attributs manquants.

**LDIF (LDAP Data Interchange Format)** est un format texte pour représenter les entrées, utilisé pour importer/exporter ou créer des entrées en masse. Chaque entrée s'écrit en lignes `attribut: valeur` :

```text
dn: cn=Alex Glow,ou=People,dc=funkyllama,dc=com
objectClass: inetOrgPerson
cn: Alex Glow
sn: Glow
uid: aglow
mail: alex.glow@funkyllama.com
```

Cette entrée déclare un DN, utilise l'object class intégrée `inetOrgPerson` (courante pour les utilisateurs), et liste des attributs typiques. J'utilise LDIF avec `ldapadd` et `ldapmodify`.

### Démo OpenLDAP en ligne de commande

J'utilise **OpenLDAP**, implémentation libre du protocole, qui fournit le serveur et les outils clients (`ldapsearch`, `ldapadd`, `ldapmodify`). Je lance un serveur minimal avec Docker :

```bash
$ docker run -d --name openldap -p 389:389 \
  -e LDAP_DOMAIN="funkyllama.com" \
  -e LDAP_ADMIN_PASSWORD="adminpassword" \
  osixia/openldap
```

Puis je requête l'annuaire :

```bash
$ ldapsearch -x -H ldap://localhost -D "cn=admin,dc=funkyllama,dc=com" -w adminpassword -b "dc=funkyllama,dc=com"
```

Les paramètres : `-x` authentification simple (sans SSL), `-H` l'adresse du serveur, `-D` le **bind DN** (le DN sous lequel je m'authentifie, ici l'admin), `-w` son mot de passe, `-b` le **base DN** d'où partir. Pour ajouter des entrées, je crée un fichier LDIF et j'utilise `ldapadd` :

```bash
$ ldapadd -x -H ldap://localhost -D "cn=admin,dc=funkyllama,dc=com" -w adminpassword -f people.ldif
```

Puis je fais des recherches filtrées, par object class ou par identifiant :

```bash
$ ldapsearch -x -H ldap://localhost -D "cn=admin,dc=funkyllama,dc=com" -w adminpassword \
  -b "dc=funkyllama,dc=com" "(objectClass=inetOrgPerson)"
$ ldapsearch ... "(uid=aglow)"
```

En pratique, peu de gens gèrent LDAP avec `ldapadd` et des LDIF bruts au quotidien : on utilise souvent une interface web comme **phpLDAPadmin** (navigation visuelle, création d'entrées facile), ou des outils de plus haut niveau. Attention, phpLDAPadmin a une config faible par défaut (certificats auto-signés, stockage du mot de passe admin en mémoire) : bon pour l'expérimentation, mais en production je regarde plutôt **FreeIPA** ou **Apache Directory Studio**.

### LDAP et Active Directory

**Active Directory (AD)** est le service d'annuaire de Microsoft, **construit sur LDAP** mais avec des composants supplémentaires. LDAP est le protocole ; AD est une suite complète qui l'utilise, aux côtés de **Kerberos** (authentification) et **DNS** (localisation des services), plus des extensions Microsoft (object classes, attributs, comportements custom). Différences clés : avec OpenLDAP je gère via `ldapadd` ou des interfaces web, avec AD via des outils GUI (Active Directory Users and Computers) ou PowerShell. La sécurité est plus intégrée dans AD (Kerberos out-of-the-box, permissions à tous les niveaux) ; LDAP peut être tout aussi sûr mais demande plus de configuration manuelle (activer LDAPS, configurer les ACL, gérer les mots de passe).

---

## 2. La Sécurité de LDAP

LDAP n'a pas été conçu à l'origine avec les attentes de sécurité modernes. Quand l'annuaire sert en production à l'authentification, l'autorisation et la gestion de données sensibles, le durcir est indispensable.

### Méthodes d'authentification

**Simple Bind.** La forme la plus simple : le client envoie un DN et un mot de passe **en clair**. C'est ce que je fais dans la démo. Facile à configurer, supporté universellement, mais **non sécurisé** sauf si une couche externe comme TLS le chiffre, car le mot de passe transite en clair sur le réseau.

```bash
$ ldapwhoami -x -D "cn=admin,dc=funkyllama,dc=com" -W
```

`-x` force l'authentification simple, `-D` le bind DN, `-W` demande le mot de passe. Si j'écoute la loopback avec **Wireshark**, je vois le mot de passe en clair. D'où la nécessité absolue d'une couche de chiffrement.

**SASL (Simple Authentication and Security Layer).** Pour une sécurité plus forte, LDAP peut utiliser SASL, un framework supportant des mécanismes comme **GSSAPI (Kerberos)**, DIGEST-MD5 et **EXTERNAL**. Plus complexe à mettre en place, mais il permet des identifiants chiffrés, l'authentification mutuelle et l'intégration au SSO existant.

| Méthode | Type d'auth | Mot de passe ? | TLS ? | Confiance basée sur |
|---|---|---|---|---|
| Simple Bind + StartTLS | mot de passe | oui | oui | mot de passe sur TLS |
| SASL/EXTERNAL | certificat | non | oui | certificat TLS client |
| SASL/GSSAPI (Kerberos) | ticket | non | optionnel | ticket Kerberos (via SSO) |

La recommandation : soit **Simple Bind avec StartTLS** (et un mot de passe fort), soit **SASL** avec Kerberos ou EXTERNAL (DIGEST-MD5 est déprécié).

### Chiffrement : LDAPS et StartTLS

Comme le simple bind transmet les identifiants en clair, le chiffrement est obligatoire en conditions réelles. Deux méthodes :

**LDAPS (LDAP over SSL)** fait tourner LDAP directement sur le port **636** avec SSL/TLS dès le début de la connexion. Le chiffrement précède tout échange de données. Mais LDAPS est considéré comme **legacy** et peut ne pas être supporté dans les setups récents (inflexibilité pour mettre à jour les certificats).

**StartTLS** opère sur le port standard **389** et **upgrade** la connexion vers TLS après la connexion en clair initiale. Plus moderne, aligné sur les bonnes pratiques d'autres protocoles (SMTP, IMAP). Préféré dans beaucoup de déploiements, mais nécessite le support du client et une bonne gestion des certificats. J'ajoute l'option `-ZZ` à mes requêtes, sinon la communication reste en clair :

```bash
$ ldapwhoami -x -H ldap://localhost -D "cn=admin,dc=funkyllama,dc=com" -W -ZZ
# Pour accepter temporairement un certificat auto-signé en démo
$ export LDAPTLS_REQCERT=allow
```

Dans Wireshark, les messages apparaissent alors chiffrés. En production, j'utilise un certificat correctement signé ou je configure le client pour faire confiance à mon CA auto-signé.

### Contrôle d'accès et accès anonyme

Le mécanisme d'ACL de LDAP permet des permissions fines selon le DN, l'appartenance à un groupe, l'IP, etc. Une config de base peut autoriser la **lecture à tous** mais restreindre l'**écriture aux administrateurs**. L'**accès anonyme** (clients non authentifiés) doit être **désactivé** sauf besoin explicite (lookups d'annuaire public). Dans OpenLDAP, ça se contrôle via les ACL dans `slapd.conf` ou l'attribut `olcAccess` de la configuration dynamique.

> **Les overlays** sont des plugins qui étendent OpenLDAP. L'overlay `memberof`, pertinent en sécurité, ajoute automatiquement un attribut `memberOf` aux entrées utilisateur quand elles appartiennent à un groupe, ce qui simplifie les décisions de contrôle d'accès. D'autres overlays maintiennent des attributs dérivés, imposent des politiques (expiration de mot de passe via `ppolicy`), journalisent les changements pour l'audit (`auditlog`, `accesslog`). Ils se configurent dynamiquement sous `cn=config`.

### L'injection LDAP

L'**injection LDAP** survient quand une entrée utilisateur non assainie est insérée dans une requête LDAP. C'est l'analogue de l'injection SQL, mais visant les services d'annuaire. Un attaquant manipule la requête pour contourner l'authentification ou récupérer des données non autorisées. Le risque est surtout dans les applications custom : formulaires de login web, scripts d'admin avec `ldapsearch` interpolé, API exposant des lookups LDAP.

Si un filtre de login est construit ainsi :

```text
(&(uid={input})(userPassword={pass}))
```

et que l'attaquant met `input` à `*)(uid=*)`, la requête devient :

```text
(&(uid=*)(uid=*)(userPassword=...))
```

Cela peut matcher **tous les utilisateurs** et contourner la logique prévue.

> **Côté défense :** toujours **assainir et échapper** les entrées, utiliser des **bibliothèques LDAP paramétrées** quand c'est possible, et éviter de construire des filtres LDAP bruts à partir de chaînes contrôlées par l'utilisateur. C'est exactement le même principe défensif que contre l'injection SQL : ne jamais faire confiance à l'entrée utilisateur dans la construction d'une requête.

---

## 3. Ansible pour la Sécurité Linux

Après avoir centralisé les identités, j'automatise la sécurité sur tout le parc. **Ansible** est un outil d'automatisation IT open source pour la gestion de systèmes, le déploiement, la configuration et l'orchestration. Comment garantir la cohérence, éviter la dérive (drift) et appliquer des patches critiques sans me connecter à chaque serveur à la main ? En traduisant les tâches manuelles en **playbooks rejouables**.

> **Les caractéristiques clés d'Ansible :**
> - **Agentless** : aucun logiciel agent à installer sur les nœuds gérés, il utilise SSH. Setup et maintenance simplifiés, ce qui convient aux environnements sécurisés.
> - **Playbooks lisibles** : les tâches sont décrites en YAML, facile à lire et écrire.
> - **Idempotent (repeatable)** : rejouer le même playbook ne change plus l'état après le premier succès. Automatisation prévisible et fiable.
> - **Multi-plateforme et scalable** : Linux, Unix, Windows, cloud, réseau, de quelques nœuds à des milliers.

Le **control node** est la machine où Ansible est installé (mon poste, un runner CI/CD, un serveur dédié). C'est le cerveau, mais rien de spécial. Il communique avec les **managed nodes** (les serveurs cibles) **par SSH** : il s'y connecte, pousse de petits scripts Python pour exécuter les tâches, collecte les résultats et les journalise localement.

### Pourquoi Ansible

La sécurité Linux, c'est plus qu'installer des paquets : imposer des contrôles d'accès, maintenir des configs cohérentes, appliquer des patches à temps, auditer les changements, tout en minimisant l'erreur humaine. Les processus manuels sont lents, incohérents et durs à vérifier. Ansible permet de définir la sécurité **as code**, l'appliquer partout, et tracer ce qui a changé, quand et pourquoi. Exemple parlant : désactiver l'auth par mot de passe SSH. Au lieu d'éditer chaque `/etc/ssh/sshd_config` à la main, le module `lineinfile` impose `PasswordAuthentication no` sur tous les serveurs, ce qui garantit la conformité et empêche la dérive.

Les usages en sécurité couvrent : le **durcissement système** (configs SSH, services désactivés, permissions, paramètres kernel), le **contrôle d'accès** (utilisateurs, sudoers, rotation de mots de passe), les **règles firewall** (ufw/firewalld/iptables), l'**audit** (auditd, AIDE), la **gestion des patches** (unattended-upgrades), la **prévention d'intrusion** (fail2ban), et la **gestion des secrets** (ansible-vault).

### Comment utiliser Ansible

Chaque playbook cible un **inventory** : un ensemble d'hôtes groupés logiquement par fonction (`webservers`, `dbservers`) ou environnement (`staging`, `prod`). Ainsi j'impose des politiques différentes selon le contexte (firewall plus strict en prod qu'en dev).

Les playbooks s'organisent au mieux en **roles**, qui regroupent tâches et variables liées. Un role de sécurité peut inclure des handlers (redémarrer un service après changement de config), des templates (règles d'audit) et des tâches (installation de paquets). Les **tags** permettent de ne lancer qu'un sous-ensemble (`ansible-playbook site.yml --tags hardening`). Structure type :

```text
.
├── inventory/        # hôtes groupés par fonction
│   ├── production
│   └── staging
├── hardening.yml     # playbook de durcissement
├── updates.yml
└── roles/            # composants modulaires
    ├── ssh_config/
    │   ├── tasks/main.yml
    │   ├── files/
    │   └── templates/
    ├── firewall/
    └── users/
```

Le playbook `hardening.yml` appelle alors les roles voulus :

```yaml
- name: Apply system hardening policies
  hosts: all
  become: true
  roles:
    - ssh_config
    - firewall
    - users
```

### Écrire et lancer des playbooks

Un playbook est un fichier YAML fait d'un ou plusieurs **plays**. Chaque play cible un groupe d'hôtes et définit des **tasks** :

```yaml
- name: Secure SSH configuration
  hosts: all
  become: true                       # exécuter avec sudo
  tasks:
    - name: Ensure SSH root login is disabled
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "^PermitRootLogin"
        line: "PermitRootLogin no"

    - name: Restart SSH
      ansible.builtin.service:
        name: sshd
        state: restarted
```

Les sections : `name` (titre lisible), `hosts` (cible depuis l'inventory), `become` (sudo), `vars` (optionnel), `tasks` (actions dans l'ordre). Chaque task a un nom, un **module** (`package`, `user`, `lineinfile`, `file`, `service`) et ses paramètres. Chaque task doit faire **une seule chose** et être sûre à rejouer.

```bash
# Vérifier la communication avec les nœuds
$ ansible -i inventory all -m ping

# Lancer un playbook sur la prod
$ ansible-playbook install.yml -i inventory/production

# Cibler un hôte précis et un tag précis
$ ansible-playbook install.yml -i inventory/ --limit nodedev --tags testfile
```

Le **PLAY RECAP** en fin d'exécution résume `ok`, `changed`, `unreachable`, `failed` par hôte. L'idempotence se lit ici : un `changed=0` au second run signifie que l'état était déjà conforme.

### Ansible Vault pour les secrets

Quand un playbook contient des données sensibles (mots de passe, clés privées, tokens), je les chiffre avec **Ansible Vault** :

```bash
$ ansible-vault encrypt group_vars/secrets.yml
# Le fichier devient un blob chiffré AES256
$ ansible-playbook -i inventory/development vault_test.yml --ask-vault-pass
```

Je peux aussi fournir la clé via `--vault-password-file` (plus courant en pratique) : cela permet de **séparer les accès** (les développeurs voient les playbooks, les administrateurs voient les secrets), et en CI/CD le mot de passe peut être injecté de façon sécurisée au runtime.

### Bonnes pratiques de sécurité

La façon d'écrire, stocker et lancer mes playbooks compte autant que ce qu'ils font.

**Moindre privilège.** Éviter de lancer Ansible en root sauf nécessité. Créer un utilisateur `ansible` dédié avec juste les permissions utiles, utiliser `become: true` quand l'élévation est nécessaire. Je peux le définir centralement dans la config (`ansible_user`, `ansible_become`, `ansible_become_method`).

**Tracer chaque changement.** L'idempotence fait d'Ansible un bon outil d'auditabilité. `--diff` montre exactement quelles lignes ont changé, et `log_path` dans la config journalise tous les runs (parfois exigé comme preuve de conformité).

**Tester avant d'appliquer.** Jamais de déploiement direct en prod sans test. `--check` simule les changements (dry-run), un environnement de staging mime la prod, et `ansible-lint` attrape les erreurs de logique ou de syntaxe.

**Rendre les tâches rejouables.** Éviter les commandes shell brutes pour éditer des fichiers ou redémarrer des services. Utiliser `lineinfile`, `template`, `service`, conçus pour produire le même résultat à chaque fois.

```yaml
# À éviter : un sed brut, non idempotent et fragile
- shell: sed -i 's/#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

# À préférer : lineinfile, idempotent
- lineinfile:
    path: /etc/ssh/sshd_config
    regexp: "^PermitRootLogin"
    line: "PermitRootLogin no"
```

> **Pièges classiques des playbooks mal configurés :** écraser un fichier critique comme `/etc/sudoers` sans validation (toujours valider avec `visudo`), des secrets en clair dans les playbooks ou le versioning (utiliser `ansible-vault`), exécuter des scripts shell non vérifiés depuis `/tmp` (préférer les modules Ansible), un accès sudo non restreint (`NOPASSWD: ALL` donne tout si le compte est compromis), des fichiers d'inventory exposant IP et identifiants en clair (chiffrer les variables sensibles, sécuriser les répertoires Ansible).

---

## 4. Ressources

**LDAP**
- What is LDAP Authentication (Red Hat) : https://www.redhat.com/en/topics/security/what-is-ldap-authentication
- Introduction to LDAP in Linux (Jevon Braun) : https://www.linuxjournaldigital.com/ldap-configuration-in-linux/

**La Sécurité de LDAP**
- Mastering LDAP Implementations (Nelson Cicchitto)
- A Pentester Guide to LDAP Bind Method Vulnerabilities (Gisela Hinojosa)

**Ansible pour la Sécurité Linux**
- Playbooks Best Practices (Ansible Documentation) : https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html
- Good Practices for Ansible (Red Hat CoP) : https://redhat-cop.github.io/automation-good-practices/
- Ansible Collection devsec.hardening : https://github.com/dev-sec/ansible-collection-hardening
- 5 ways to harden a new system with Ansible (Red Hat) : https://www.redhat.com/en/blog/harden-new-system-ansible

---

> Fiche de révision personnelle, module Linux System Security, jour 7 et dernier (Cybersécurité Fullstack, Jedha). Ce wiki clôt le module : des fondations Linux jusqu'à la sécurisation et l'automatisation d'un parc entier. Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après les six wikis précédents du module.
