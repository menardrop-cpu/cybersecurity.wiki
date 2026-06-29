# Cryptomonnaie

> Page wiki personnelle. Synthèse rédigée dans le cadre de ma reconversion cybersécurité, orientée compréhension technique et angle GRC.

---

## 1. Définition et principe

Une cryptomonnaie est une unité de valeur numérique qui circule sans autorité centrale (pas de banque, pas d'État émetteur). La confiance n'est pas portée par une institution mais par un protocole cryptographique et un réseau distribué de machines.

Les trois propriétés qui définissent une cryptomonnaie :

* décentralisation : aucun acteur unique ne contrôle l'émission ni la validation.
* registre distribué : l'historique des transactions est répliqué sur des milliers de nœuds.
* immutabilité : une fois inscrite et confirmée, une transaction ne peut plus être modifiée ni effacée.

La nuance importante : "crypto" ne veut pas dire "anonyme". La plupart des chaînes sont pseudonymes. Les adresses ne portent pas mon nom, mais toutes mes transactions sont publiques et traçables.

---

## 2. La blockchain comme registre

La blockchain est le registre comptable partagé. C'est une liste chaînée de blocs, chaque bloc contenant un lot de transactions plus l'empreinte cryptographique du bloc précédent.

Le chaînage fonctionne ainsi :

* chaque bloc possède un identifiant unique qui est le hash de son contenu.
* ce hash inclut le hash du bloc précédent.
* modifier une transaction ancienne change son hash, donc le hash du bloc, donc tous les blocs suivants deviennent invalides.

C'est ce qui rend la falsification détectable instantanément : la chaîne se casse mathématiquement dès qu'on touche à un maillon.

---

## 3. Les fondations cryptographiques

La cryptomonnaie repose sur trois primitives cryptographiques que je retrouve partout en cybersécurité. C'est le cœur du sujet.

### Le hachage

* fonction à sens unique (SHA-256 pour Bitcoin).
* entrée de taille quelconque, sortie de taille fixe.
* déterministe (même entrée, même sortie) mais non réversible.
* effet avalanche : changer un seul bit de l'entrée change radicalement la sortie.

C'est ce qui garantit l'intégrité du registre et qui sert de base à la preuve de travail.

### La cryptographie asymétrique

* chaque utilisateur détient une paire clé privée et clé publique (courbe elliptique, ECDSA secp256k1 pour Bitcoin).
* la clé publique sert à recevoir des fonds (elle dérive l'adresse).
* la clé privée sert à signer les dépenses. Elle ne quitte jamais le portefeuille.

### La signature numérique

* je signe une transaction avec ma clé privée.
* n'importe quel nœud vérifie la signature avec ma clé publique.
* la signature prouve que je possède bien la clé privée associée à l'adresse, sans jamais révéler cette clé privée.

### L'arbre de Merkle

* toutes les transactions d'un bloc sont hachées par paires successives jusqu'à obtenir une racine unique (Merkle root).
* cette racine résume l'intégralité du bloc en une seule empreinte.
* elle permet de vérifier qu'une transaction appartient à un bloc sans télécharger tout le bloc.

---

## 4. Le mécanisme de consensus

Comme il n'y a pas d'autorité centrale, le réseau doit se mettre d'accord sur la version unique de la vérité. C'est le rôle du consensus.

### Preuve de travail (Proof of Work)

* les mineurs cherchent un nombre (nonce) tel que le hash du bloc commence par un certain nombre de zéros.
* ce calcul est coûteux en énergie et impossible à prédire, mais trivial à vérifier.
* le premier mineur qui trouve la solution propose le bloc et touche la récompense.

La sécurité vient du coût : réécrire l'histoire imposerait de refaire tout le travail de calcul plus vite que le réseau honnête.

### Preuve d'enjeu (Proof of Stake)

* les validateurs immobilisent (stake) une quantité de cryptomonnaie en garantie.
* le protocole désigne un validateur pour proposer le bloc.
* un comportement malveillant entraîne la confiscation de la mise (slashing).

La sécurité vient du capital en jeu, pas de la dépense énergétique. C'est le modèle d'Ethereum depuis 2022.

---

## 5. Les portefeuilles et les clés

Un portefeuille (wallet) ne stocke pas d'argent. Il stocke des clés privées. Les fonds restent sur la blockchain, le wallet ne fait que prouver que j'en suis le propriétaire.

Hiérarchie à ne jamais confondre :

* seed phrase (12 ou 24 mots) : la graine maîtresse qui régénère toutes mes clés. Qui détient la seed détient tout.
* clé privée : dérivée de la seed, signe les transactions.
* clé publique : dérivée de la clé privée.
* adresse : dérivée de la clé publique, c'est ce que je communique pour recevoir.

Typologie des wallets :

* hot wallet : connecté à internet (application, exchange). Pratique, exposé.
* cold wallet : hors ligne (hardware wallet type Ledger, paper wallet). Sécurisé, contraignant.

Le principe de sécurité fondamental : *not your keys, not your coins*. Si mes fonds sont sur un exchange, c'est l'exchange qui détient les clés, pas moi.

---

## 6. Le cycle de vie d'une transaction

Une transaction suit toujours les mêmes étapes, du clic à la confirmation.

1. je crée la transaction (destinataire, montant, frais).
2. je la signe avec ma clé privée.
3. je la diffuse sur le réseau pair à pair.
4. les nœuds vérifient la signature et la validité (fonds disponibles, pas de double dépense).
5. la transaction attend dans la mempool (file d'attente).
6. un mineur ou validateur l'inclut dans un bloc.
7. le bloc est ajouté à la chaîne. Les blocs suivants la confirment.

Une transaction n'est considérée comme définitive qu'après plusieurs confirmations (six blocs de convention sur Bitcoin).

---

## 7. Les grandes familles

Toutes les cryptomonnaies ne servent pas le même but.

* Bitcoin (BTC) : la réserve de valeur originelle, preuve de travail, offre plafonnée à 21 millions d'unités.
* Ethereum (ETH) : plateforme de contrats intelligents (smart contracts), preuve d'enjeu, support de la finance décentralisée.
* stablecoins (USDT, USDC) : indexés sur une monnaie fiduciaire (souvent le dollar) pour limiter la volatilité.
* altcoins : toute crypto autre que Bitcoin, qualité très variable.

---

## 8. La surface d'attaque

Les attaques visent rarement la cryptographie elle-même (robuste) mais l'humain, le code applicatif et la gestion des clés.

### Attaques sur le protocole

* attaque des 51 % : un acteur qui contrôle la majorité de la puissance de calcul peut réorganiser la chaîne et réaliser une double dépense.
* double dépense : dépenser deux fois les mêmes fonds en exploitant une faille de confirmation.

### Attaques sur l'utilisateur et l'applicatif

* phishing : faux site d'exchange ou faux wallet pour capturer la seed phrase.
* clipboard hijacking : un malware remplace l'adresse copiée par celle de l'attaquant au moment du collage.
* dusting attack : envoi de micro montants pour tenter de désanonymiser une adresse en suivant ses mouvements.
* rug pull : les développeurs d'un projet vident la liquidité et disparaissent.
* exploit de smart contract : faille dans le code d'un contrat (reentrancy, mauvaise gestion des droits) exploitée pour drainer les fonds.
* compromission d'exchange : vol des clés détenues par une plateforme centralisée (cas Mt. Gox, FTX).

### Le lien avec mon métier

La cryptomonnaie est le moyen de paiement de référence des rançongiciels (ransomware). Comprendre le traçage on chain est devenu une compétence d'investigation et de réponse à incident.

---

## 9. Angle GRC et conformité

La cryptomonnaie n'est plus un angle mort réglementaire. C'est mon différenciateur GRC de bien maîtriser ce volet.

* AML et KYC : les plateformes doivent identifier leurs clients (Know Your Customer) et lutter contre le blanchiment (Anti Money Laundering).
* FATF travel rule : obligation de transmettre les informations sur l'émetteur et le bénéficiaire au dessus d'un certain seuil.
* MiCA : règlement européen Markets in Crypto Assets, cadre harmonisé pour les prestataires de services sur crypto actifs.
* TRACFIN : la cellule française de renseignement financier reçoit les déclarations de soupçon.
* DORA : la résilience opérationnelle numérique concerne aussi les acteurs crypto régulés.

Questions d'audit que je me pose face à un acteur crypto :

* l'acteur est il enregistré ou agréé auprès du régulateur compétent ?
* les procédures KYC et AML sont elles documentées et appliquées ?
* la gestion des clés cryptographiques fait elle l'objet d'une politique formelle (HSM, séparation des rôles) ?
* existe il un plan de réponse en cas de compromission des wallets ?

---

## 10. Bonnes pratiques défensives

La sécurité d'un actif crypto se joue à 90 % sur la gestion des clés.

* stocker la seed phrase hors ligne, jamais en photo ni en fichier texte.
* utiliser un hardware wallet pour les montants conséquents.
* vérifier chaque adresse de destination caractère par caractère.
* activer l'authentification multifacteur sur les exchanges, de préférence par application et non par SMS.
* se méfier de tout rendement garanti et de toute urgence (leviers classiques de l'ingénierie sociale).
* ne jamais saisir sa seed phrase sur un site web. Aucun service légitime ne la demande.

---

## Glossaire express

* blockchain : registre distribué et chaîné de transactions.
* hash : empreinte numérique de taille fixe et irréversible.
* nœud : machine qui détient une copie du registre et valide les transactions.
* mineur : nœud qui produit des blocs en preuve de travail.
* validateur : équivalent du mineur en preuve d'enjeu.
* mempool : file d'attente des transactions non confirmées.
* smart contract : programme exécuté sur la blockchain.
* gas : frais de calcul sur Ethereum.

---

## Liens utiles

* documentation Bitcoin : https://developer.bitcoin.org
* documentation Ethereum : https://ethereum.org/developers
* règlement MiCA : https://eur-lex.europa.eu
* recommandations FATF : https://www.fatf-gafi.org
* OWASP smart contract top 10 : https://owasp.org
