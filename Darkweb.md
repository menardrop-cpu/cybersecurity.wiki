# Le dark web

> Page wiki personnelle. Synthèse rédigée dans le cadre de ma reconversion cybersécurité. Objectif : comprendre l'architecture technique du dark web et son intérêt comme source de renseignement, sans tomber dans le folklore.

---

## 1. Surface web, deep web, dark web

Trois couches à ne jamais confondre. La confusion entre les deux dernières est l'erreur la plus fréquente.

* surface web : la partie indexée par les moteurs de recherche classiques. C'est une fraction du total.
* deep web : tout ce qui n'est pas indexé mais reste accessible avec un navigateur normal. Boîtes mail, espaces bancaires, intranets, bases de données, contenus derrière authentification. C'est massif et parfaitement légal.
* dark web : un sous ensemble du deep web accessible uniquement via des réseaux dédiés (Tor, I2P) et des logiciels spécifiques. L'accès et l'adressage y sont conçus pour l'anonymat.

L'image de l'iceberg est trompeuse. Le deep web n'est pas un repaire criminel, c'est surtout mon webmail. Le dark web, lui, est petit en volume mais qualitativement particulier par son anonymat.

---

## 2. Le routage en oignon (Tor)

Tor (The Onion Router) est le réseau dominant du dark web. Le principe est de dissocier l'identité de l'expéditeur du contenu de la communication, en faisant transiter le trafic par plusieurs relais avec un chiffrement par couches.

Le mécanisme du circuit :

* mon client construit un circuit de trois relais choisis dans le réseau.
* relais d'entrée (guard) : il connaît mon adresse IP mais pas ma destination.
* relais intermédiaire (middle) : il ne connaît ni mon IP ni la destination, il ne fait que relayer.
* relais de sortie (exit) : il connaît la destination mais pas mon IP réelle.

Le chiffrement en oignon :

* mon message est enveloppé dans plusieurs couches de chiffrement, une par relais.
* chaque relais retire sa couche et découvre uniquement le relais suivant.
* aucun relais seul ne connaît à la fois la source et la destination.

C'est cette séparation des connaissances qui crée l'anonymat. Aucun maillon ne détient l'information complète.

---

## 3. Les services onion

Au delà de naviguer anonymement vers le web classique, Tor héberge des services internes, les services onion (adresses en .onion).

* l'adresse .onion n'est pas un nom de domaine classique, c'est dérivé d'une clé cryptographique du service.
* la connexion ne passe pas par un relais de sortie. Le trafic reste à l'intérieur du réseau Tor de bout en bout.
* le client et le service se rejoignent via un point de rendez vous, sans que l'un connaisse l'adresse IP de l'autre.

Conséquences que je retiens :

* l'hébergeur du service est lui aussi anonyme, pas seulement le visiteur.
* l'absence de relais de sortie supprime un point d'écoute, ce qui rend ces services plus difficiles à surveiller.
* l'adresse étant dérivée d'une clé, elle est illisible et doit être obtenue par un annuaire ou un lien direct.

---

## 4. Les autres réseaux

Tor n'est pas seul, même s'il domine.

* I2P (Invisible Internet Project) : réseau pair à pair optimisé pour les services internes (eepsites) plutôt que pour sortir vers le web classique. Routage en ail, variante du routage en oignon.
* Hyphanet (anciennement Freenet) : stockage distribué et résistant à la censure, logique très différente d'un simple proxy d'anonymat.

Je retiens surtout Tor, car c'est lui que je croiserai en renseignement et en réponse à incident.

---

## 5. Ce qu'on y trouve réellement

Le dark web n'est ni un mythe criminel total, ni un espace neutre. C'est un outil dont l'usage dépend de l'acteur.

Usages légitimes :

* journalistes et lanceurs d'alerte qui protègent leurs sources.
* populations sous régime de censure qui contournent le filtrage.
* communication protégée pour des activités sensibles mais légales.

Usages illégitimes :

* places de marché de produits illégaux.
* forums et marketplaces de cybercrime (accès, données volées, malwares).
* contenus criminels graves.

Le point d'équilibre à tenir : la technologie est neutre, l'anonymat sert autant la protection légitime que la criminalité. C'est un débat d'usage, pas de technique.

---

## 6. L'écosystème criminel

C'est le prolongement direct de ma page sur l'économie du cybercrime. Le dark web est l'une des infrastructures de marché de cette économie.

* marketplaces avec catalogue, panier, notation des vendeurs et séquestre (escrow).
* forums de réputation où se recrutent affiliés et se vendent les accès.
* déplacement d'une partie du trafic vers des messageries chiffrées plus accessibles, qui complètent ou concurrencent les forums historiques.
* paiement quasi exclusivement en cryptomonnaie, d'où le lien avec le blanchiment et les mixers.

Le dark web n'est donc pas le cybercrime à lui seul. C'est un canal de distribution et de confiance pour ce marché.

---

## 7. Les limites de l'anonymat

Point capital pour ma posture défensive et d'investigation : Tor protège fort, mais ne rend pas invincible. La plupart des désanonymisations n'attaquent pas le chiffrement, elles exploitent l'humain et les couches périphériques.

* erreurs d'opsec : réutilisation d'un pseudonyme, d'une adresse mail ou d'une habitude qui relie l'identité cachée à l'identité réelle.
* attaques par corrélation de trafic : un adversaire qui observe à la fois l'entrée et la sortie peut corréler les flux par le volume et le timing.
* écoute sur le relais de sortie : le trafic non chiffré au delà de l'exit (sans HTTPS) est lisible par le relais de sortie.
* exploitation du navigateur : une faille du navigateur ou un script actif peut révéler l'adresse IP réelle.
* fuites applicatives : un logiciel mal configuré qui se connecte hors du tunnel Tor trahit l'utilisateur.

Ce que ça m'apprend : l'anonymat est une discipline globale, pas une case à cocher. Une seule erreur de comportement annule la protection cryptographique.

---

## 8. Le dark web comme source de renseignement

Pour un défenseur, le dark web n'est pas qu'une menace, c'est un terrain de renseignement sur la menace (Cyber Threat Intelligence).

* détection de fuites : repérer si des identifiants, données ou accès de mon organisation sont en vente.
* surveillance de marque : détecter l'usurpation, les faux domaines, les mentions ciblant l'organisation.
* veille sur les groupes : suivre les sites de fuite de ransomware pour savoir qui est visé et anticiper.
* préparation à incident : comprendre les tactiques vendues permet de prioriser les défenses.

Cette surveillance se fait via des plateformes de CTI spécialisées plutôt qu'en navigation manuelle, pour des raisons de sécurité, de légalité et d'efficacité.

---

## 9. Angle GRC et défense

C'est là que je relie technique, conformité et valeur business.

* cadre légal : accéder au réseau Tor est légal dans la plupart des pays, c'est l'usage qui peut être illégal. Une surveillance d'entreprise doit rester dans un cadre défini et documenté.
* gestion du risque de fuite : la détection précoce d'identifiants compromis sur le dark web alimente directement la réponse à incident et la réinitialisation des accès.
* déclaration et conformité : la connaissance d'une fuite peut déclencher des obligations (notification RGPD à la CNIL, déclaration d'incident NIS2).
* assurance et reporting : la veille dark web nourrit l'évaluation du risque et les indicateurs présentés à la direction.

Questions d'audit que je me pose :

* mon organisation surveille elle activement la fuite de ses identifiants et données sur ces canaux ?
* existe il un processus pour réagir si un accès interne est trouvé en vente ?
* la veille est elle encadrée juridiquement pour éviter tout dérapage ?
* les comptes à privilèges sont ils protégés contre la réutilisation d'identifiants fuités ?

---

## Glossaire express

* Tor : réseau d'anonymat fondé sur le routage en oignon.
* relais : nœud du réseau Tor qui fait transiter le trafic (entrée, intermédiaire, sortie).
* service onion : service hébergé dans Tor, adressé en .onion, sans relais de sortie.
* I2P : réseau pair à pair orienté services internes.
* opsec : sécurité opérationnelle, discipline de comportement qui évite de trahir son identité.
* attaque par corrélation : recoupement des flux d'entrée et de sortie pour désanonymiser.
* CTI : Cyber Threat Intelligence, renseignement sur la menace.
* leak site : site où un groupe de ransomware publie ses victimes.

---

## Liens utiles

* projet Tor, documentation : https://www.torproject.org
* I2P : https://geti2p.net
* ENISA Threat Landscape : https://www.enisa.europa.eu
* Europol IOCTA : https://www.europol.europa.eu
* ANSSI, état de la menace : https://www.cert.ssi.gouv.fr
