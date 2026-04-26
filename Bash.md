<html><head></head><body><h1>Bash : Wiki personnel</h1>
<blockquote>
<p>Mes notes de référence sur Bash. Pas un cours exhaustif, un endroit où je reviens quand j'ai un trou de mémoire ou quand je découvre quelque chose de nouveau.</p>
</blockquote>
<h2>Sommaire</h2>
<ol>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#cest-quoi-bash-">C'est quoi Bash ?</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#lire-le-prompt">Lire le prompt</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#naviguer-dans-le-syst%C3%A8me-de-fichiers">Naviguer dans le système de fichiers</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#op%C3%A9rations-sur-les-fichiers-et-dossiers">Opérations sur les fichiers et dossiers</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#travailler-avec-le-texte">Travailler avec le texte</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#ex%C3%A9cuter-un-script-bash">Exécuter un script Bash</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#cheatsheet-rapide">Cheatsheet rapide</a></li>
</ol>
<hr>
<h2>C'est quoi Bash ?</h2>
<p><strong>Bash</strong> = <em>Bourne-Again SHell</em>. C'est un interpréteur de commandes, sorti en 1989, créé par Brian Fox pour le projet GNU.</p>
<p>En gros : c'est le programme qui lit ce que je tape dans un terminal et qui l'exécute. Il est basé sur le shell original (<code>sh</code>) et a récupéré des fonctionnalités du Korn shell (<code>ksh</code>) et du C shell (<code>csh</code>).</p>
<p>Aujourd'hui c'est le shell par défaut sur la quasi-totalité des distributions Linux, et il est dispo sur macOS aussi. En cybersécurité, je vais l'utiliser en permanence. Autant le maîtriser tôt.</p>
<hr>
<h2>Lire le prompt</h2>
<p>Quand j'ouvre un terminal, je vois quelque chose comme ça :</p>
<pre><code>pierre@machine:~$
</code></pre>
<p>Décodage :</p>
<ul>
<li><code>pierre</code> = mon nom d'utilisateur</li>
<li><code>machine</code> = le nom de la machine (hostname)</li>
<li><code>~</code> = mon répertoire courant (<code>~</code> = raccourci pour mon dossier home)</li>
<li><code>$</code> = je suis un utilisateur normal (si c'était <code>#</code>, je serais root)</li>
</ul>
<p>Le prompt change dynamiquement quand je navigue. Si je vais dans <code>/etc</code>, il devient :</p>
<pre><code>pierre@machine:/etc$
</code></pre>
<hr>
<h2>Naviguer dans le système de fichiers</h2>
<h3><code>pwd</code> : où suis-je ?</h3>
<p><em>Print Working Directory</em>. Affiche le chemin complet du répertoire où je me trouve.</p>
<pre><code class="language-bash">$ pwd
/home/pierre
</code></pre>
<p>Je l'utilise souvent quand je me perds dans une arborescence profonde.</p>
<h3><code>ls</code> : qu'est-ce qu'il y a ici ?</h3>
<p><em>List</em>. Liste le contenu du répertoire courant.</p>
<pre><code class="language-bash">$ ls
Documents  Downloads  Desktop  projets
</code></pre>
<p>Options utiles :</p>
<pre><code class="language-bash">ls -l       # Format détaillé (permissions, taille, date)
ls -a       # Affiche aussi les fichiers cachés (qui commencent par .)
ls -la      # Les deux en même temps
ls /etc     # Lister un dossier spécifique sans s'y déplacer
</code></pre>
<h3><code>cd</code> : se déplacer</h3>
<p><em>Change Directory</em>. Me permet de naviguer dans l'arborescence.</p>
<pre><code class="language-bash">$ cd Documents
$ pwd
/home/pierre/Documents
</code></pre>
<p>Raccourcis à retenir :</p>
<pre><code class="language-bash">cd ~        # Retour au home
cd ..       # Remonter d'un niveau
cd -        # Retour au répertoire précédent (très pratique)
cd /        # Racine du système
</code></pre>
<hr>
<h2>Opérations sur les fichiers et dossiers</h2>
<h3><code>mkdir</code> : créer un dossier</h3>
<p><em>Make Directory</em>.</p>
<pre><code class="language-bash">$ mkdir mon-projet
$ mkdir -p projets/cyber/notes    # Crée tous les dossiers intermédiaires si besoin
</code></pre>
<h3><code>touch</code> : créer un fichier vide</h3>
<pre><code class="language-bash">$ touch notes.txt
$ touch projets/cyber/recon.md
</code></pre>
<p><code>touch</code> sert aussi à mettre à jour l'horodatage d'un fichier existant, mais en pratique je l'utilise surtout pour créer des fichiers vides rapidement.</p>
<h3><code>cp</code> : copier</h3>
<p><em>Copy</em>.</p>
<pre><code class="language-bash">$ cp fichier.txt copie.txt                  # Copie dans le même dossier
$ cp fichier.txt /home/pierre/Documents/    # Copie ailleurs
$ cp -r dossier/ dossier-copie/             # Copie récursive d'un dossier entier
</code></pre>
<p>L'option <code>-r</code> (récursif) est obligatoire pour copier un dossier et tout son contenu.</p>
<h3><code>mv</code> : déplacer ou renommer</h3>
<p><em>Move</em>. Fonctionne pour déplacer ET pour renommer (même commande, logique différente).</p>
<pre><code class="language-bash">$ mv fichier.txt /home/pierre/Documents/    # Déplacer
$ mv ancien-nom.txt nouveau-nom.txt         # Renommer
</code></pre>
<h3><code>rm</code> : supprimer</h3>
<p><em>Remove</em>. <strong>Attention : pas de corbeille, c'est définitif.</strong></p>
<pre><code class="language-bash">$ rm fichier.txt                # Supprime un fichier
$ rm -r dossier/                # Supprime un dossier et tout son contenu
$ rm -rf dossier/               # Idem, sans demander de confirmation (dangereux)
</code></pre>
<p>Je fais attention avec <code>-rf</code>. Sur un serveur en prod, <code>rm -rf /</code> ou <code>rm -rf /*</code> c'est la catastrophe. Ce n'est pas une blague.</p>
<hr>
<h2>Travailler avec le texte</h2>
<h3><code>cat</code> : afficher le contenu d'un fichier</h3>
<p><em>Concatenate</em>. Affiche tout le fichier d'un coup dans le terminal.</p>
<pre><code class="language-bash">$ cat notes.txt
Contenu de mon fichier ici.
</code></pre>
<p>Pratique pour les petits fichiers. Pour les gros, je préfère <code>less</code> (qui pagine) :</p>
<pre><code class="language-bash">$ less fichier-long.txt     # Navigation avec les flèches, quitter avec q
</code></pre>
<h3><code>echo</code> : afficher du texte</h3>
<p>Affiche un message dans le terminal. Utile aussi dans les scripts pour afficher des variables ou des messages.</p>
<pre><code class="language-bash">$ echo "Hello world"
Hello world

$ echo "Mon IP est : $(hostname -I)"    # Avec une commande imbriquée
</code></pre>
<h3><code>grep</code> : chercher dans un fichier</h3>
<p><em>Global Regular Expression Print</em>. Cherche une chaîne ou un pattern dans un fichier.</p>
<pre><code class="language-bash">$ grep "erreur" logs.txt                # Cherche "erreur" dans logs.txt
$ grep -i "erreur" logs.txt             # Sans distinction majuscules/minuscules
$ grep -r "password" /etc/              # Cherche récursivement dans un dossier
$ grep -n "erreur" logs.txt             # Affiche aussi le numéro de ligne
</code></pre>
<p>En sécu, <code>grep</code> est mon meilleur ami pour fouiller des logs et trouver des trucs précis dans des fichiers énormes.</p>
<h3><code>sed</code> : transformer du texte</h3>
<p><em>Stream Editor</em>. Modifie du texte à la volée, sans ouvrir de fichier dans un éditeur.</p>
<pre><code class="language-bash"># Remplacer un mot par un autre
$ echo "Je déteste les bugs" | sed 's/déteste/adore/'
Je adore les bugs

# Le 'g' à la fin remplace toutes les occurrences (pas seulement la première)
$ echo "bug bug bug" | sed 's/bug/fix/g'
fix fix fix

# Modifier directement un fichier (option -i)
$ sed -i 's/ancien/nouveau/g' fichier.txt
</code></pre>
<p>Le pattern de base : <code>sed 's/CHERCHE/REMPLACE/g'</code></p>
<hr>
<h2>Exécuter un script Bash</h2>
<p>Un script Bash c'est juste un fichier texte qui contient une suite de commandes. Extension conventionnelle : <code>.sh</code>.</p>
<p>Deux façons de l'exécuter :</p>
<pre><code class="language-bash">$ bash mon-script.sh        # Façon explicite
$ ./mon-script.sh           # Façon directe (nécessite les droits d'exécution)
</code></pre>
<p>Pour la deuxième façon, il faut d'abord rendre le fichier exécutable :</p>
<pre><code class="language-bash">$ chmod +x mon-script.sh
</code></pre>
<p>Et idéalement, commencer le fichier par un <strong>shebang</strong> qui indique quel interpréteur utiliser :</p>
<pre><code class="language-bash">#!/bin/bash
echo "Ce script tourne avec Bash"
</code></pre>
<hr>
<h2>Cheatsheet rapide</h2>

Commande | Action
-- | --
pwd | Afficher le répertoire courant
ls | Lister le contenu d'un dossier
ls -la | Lister avec détails + fichiers cachés
cd dossier | Aller dans un dossier
cd .. | Remonter d'un niveau
cd ~ | Retour au home
mkdir nom | Créer un dossier
touch nom | Créer un fichier vide
cp src dest | Copier un fichier
cp -r src dest | Copier un dossier
mv src dest | Déplacer ou renommer
rm fichier | Supprimer un fichier
rm -r dossier | Supprimer un dossier
cat fichier | Afficher le contenu
less fichier | Afficher avec pagination
echo "texte" | Afficher du texte
grep "pattern" fichier | Chercher dans un fichier
sed 's/A/B/g' fichier | Remplacer A par B
bash script.sh | Exécuter un script
chmod +x script.sh | Rendre un script exécutable

</body></html># Bash : Wiki personnel

> Mes notes de référence sur Bash. Pas un cours exhaustif, un endroit où je reviens quand j'ai un trou de mémoire ou quand je découvre quelque chose de nouveau.

## Sommaire

1. [[C'est quoi Bash ?](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#cest-quoi-bash-)](#cest-quoi-bash-)
2. [[Lire le prompt](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#lire-le-prompt)](#lire-le-prompt)
3. [[Naviguer dans le système de fichiers](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#naviguer-dans-le-syst%C3%A8me-de-fichiers)](#naviguer-dans-le-système-de-fichiers)
4. [[Opérations sur les fichiers et dossiers](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#op%C3%A9rations-sur-les-fichiers-et-dossiers)](#opérations-sur-les-fichiers-et-dossiers)
5. [[Travailler avec le texte](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#travailler-avec-le-texte)](#travailler-avec-le-texte)
6. [[Exécuter un script Bash](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#ex%C3%A9cuter-un-script-bash)](#exécuter-un-script-bash)
7. [[Cheatsheet rapide](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#cheatsheet-rapide)](#cheatsheet-rapide)

---

## C'est quoi Bash ?

**Bash** = *Bourne-Again SHell*. C'est un interpréteur de commandes, sorti en 1989, créé par Brian Fox pour le projet GNU.

En gros : c'est le programme qui lit ce que je tape dans un terminal et qui l'exécute. Il est basé sur le shell original (`sh`) et a récupéré des fonctionnalités du Korn shell (`ksh`) et du C shell (`csh`).

Aujourd'hui c'est le shell par défaut sur la quasi-totalité des distributions Linux, et il est dispo sur macOS aussi. En cybersécurité, je vais l'utiliser en permanence. Autant le maîtriser tôt.

---

## Lire le prompt

Quand j'ouvre un terminal, je vois quelque chose comme ça :

```
pierre@machine:~$
```

Décodage :
* `pierre` = mon nom d'utilisateur
* `machine` = le nom de la machine (hostname)
* `~` = mon répertoire courant (`~` = raccourci pour mon dossier home)
* `$` = je suis un utilisateur normal (si c'était `#`, je serais root)

Le prompt change dynamiquement quand je navigue. Si je vais dans `/etc`, il devient :
```
pierre@machine:/etc$
```

---

## Naviguer dans le système de fichiers

### `pwd` : où suis-je ?

*Print Working Directory*. Affiche le chemin complet du répertoire où je me trouve.

```bash
$ pwd
/home/pierre
```

Je l'utilise souvent quand je me perds dans une arborescence profonde.

### `ls` : qu'est-ce qu'il y a ici ?

*List*. Liste le contenu du répertoire courant.

```bash
$ ls
Documents  Downloads  Desktop  projets
```

Options utiles :
```bash
ls -l       # Format détaillé (permissions, taille, date)
ls -a       # Affiche aussi les fichiers cachés (qui commencent par .)
ls -la      # Les deux en même temps
ls /etc     # Lister un dossier spécifique sans s'y déplacer
```

### `cd` : se déplacer

*Change Directory*. Me permet de naviguer dans l'arborescence.

```bash
$ cd Documents
$ pwd
/home/pierre/Documents
```

Raccourcis à retenir :
```bash
cd ~        # Retour au home
cd ..       # Remonter d'un niveau
cd -        # Retour au répertoire précédent (très pratique)
cd /        # Racine du système
```

---

## Opérations sur les fichiers et dossiers

### `mkdir` : créer un dossier

*Make Directory*.

```bash
$ mkdir mon-projet
$ mkdir -p projets/cyber/notes    # Crée tous les dossiers intermédiaires si besoin
```

### `touch` : créer un fichier vide

```bash
$ touch notes.txt
$ touch projets/cyber/recon.md
```

`touch` sert aussi à mettre à jour l'horodatage d'un fichier existant, mais en pratique je l'utilise surtout pour créer des fichiers vides rapidement.

### `cp` : copier

*Copy*.

```bash
$ cp fichier.txt copie.txt                  # Copie dans le même dossier
$ cp fichier.txt /home/pierre/Documents/    # Copie ailleurs
$ cp -r dossier/ dossier-copie/             # Copie récursive d'un dossier entier
```

L'option `-r` (récursif) est obligatoire pour copier un dossier et tout son contenu.

### `mv` : déplacer ou renommer

*Move*. Fonctionne pour déplacer ET pour renommer (même commande, logique différente).

```bash
$ mv fichier.txt /home/pierre/Documents/    # Déplacer
$ mv ancien-nom.txt nouveau-nom.txt         # Renommer
```

### `rm` : supprimer

*Remove*. **Attention : pas de corbeille, c'est définitif.**

```bash
$ rm fichier.txt                # Supprime un fichier
$ rm -r dossier/                # Supprime un dossier et tout son contenu
$ rm -rf dossier/               # Idem, sans demander de confirmation (dangereux)
```

Je fais attention avec `-rf`. Sur un serveur en prod, `rm -rf /` ou `rm -rf /*` c'est la catastrophe. Ce n'est pas une blague.

---

## Travailler avec le texte

### `cat` : afficher le contenu d'un fichier

*Concatenate*. Affiche tout le fichier d'un coup dans le terminal.

```bash
$ cat notes.txt
Contenu de mon fichier ici.
```

Pratique pour les petits fichiers. Pour les gros, je préfère `less` (qui pagine) :
```bash
$ less fichier-long.txt     # Navigation avec les flèches, quitter avec q
```

### `echo` : afficher du texte

Affiche un message dans le terminal. Utile aussi dans les scripts pour afficher des variables ou des messages.

```bash
$ echo "Hello world"
Hello world

$ echo "Mon IP est : $(hostname -I)"    # Avec une commande imbriquée
```

### `grep` : chercher dans un fichier

*Global Regular Expression Print*. Cherche une chaîne ou un pattern dans un fichier.

```bash
$ grep "erreur" logs.txt                # Cherche "erreur" dans logs.txt
$ grep -i "erreur" logs.txt             # Sans distinction majuscules/minuscules
$ grep -r "password" /etc/              # Cherche récursivement dans un dossier
$ grep -n "erreur" logs.txt             # Affiche aussi le numéro de ligne
```

En sécu, `grep` est mon meilleur ami pour fouiller des logs et trouver des trucs précis dans des fichiers énormes.

### `sed` : transformer du texte

*Stream Editor*. Modifie du texte à la volée, sans ouvrir de fichier dans un éditeur.

```bash
# Remplacer un mot par un autre
$ echo "Je déteste les bugs" | sed 's/déteste/adore/'
Je adore les bugs

# Le 'g' à la fin remplace toutes les occurrences (pas seulement la première)
$ echo "bug bug bug" | sed 's/bug/fix/g'
fix fix fix

# Modifier directement un fichier (option -i)
$ sed -i 's/ancien/nouveau/g' fichier.txt
```

Le pattern de base : `sed 's/CHERCHE/REMPLACE/g'`

---

## Exécuter un script Bash

Un script Bash c'est juste un fichier texte qui contient une suite de commandes. Extension conventionnelle : `.sh`.

Deux façons de l'exécuter :

```bash
$ bash mon-script.sh        # Façon explicite
$ ./mon-script.sh           # Façon directe (nécessite les droits d'exécution)
```

Pour la deuxième façon, il faut d'abord rendre le fichier exécutable :
```bash
$ chmod +x mon-script.sh
```

Et idéalement, commencer le fichier par un **shebang** qui indique quel interpréteur utiliser :
```bash
#!/bin/bash
echo "Ce script tourne avec Bash"
```

---

## Cheatsheet rapide

| Commande | Action |
|----------|--------|
| `pwd` | Afficher le répertoire courant |
| `ls` | Lister le contenu d'un dossier |
| `ls -la` | Lister avec détails + fichiers cachés |
| `cd dossier` | Aller dans un dossier |
| `cd ..` | Remonter d'un niveau |
| `cd ~` | Retour au home |
| `mkdir nom` | Créer un dossier |
| `touch nom` | Créer un fichier vide |
| `cp src dest` | Copier un fichier |
| `cp -r src dest` | Copier un dossier |
| `mv src dest` | Déplacer ou renommer |
| `rm fichier` | Supprimer un fichier |
| `rm -r dossier` | Supprimer un dossier |
| `cat fichier` | Afficher le contenu |
| `less fichier` | Afficher avec pagination |
| `echo "texte"` | Afficher du texte |
| `grep "pattern" fichier` | Chercher dans un fichier |
| `sed 's/A/B/g' fichier` | Remplacer A par B |
| `bash script.sh` | Exécuter un script |
| `chmod +x script.sh` | Rendre un script exécutable |