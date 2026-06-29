# L'économie du cybercrime

> Page wiki personnelle. Synthèse rédigée dans le cadre de ma reconversion cybersécurité. Objectif : raisonner sur le cybercrime comme sur une industrie, avec une grille de lecture business et GRC.

---

## 1. Le cybercrime est une industrie

Le cybercrime n'est plus l'affaire de génies isolés dans une cave. C'est une économie structurée, avec division du travail, spécialisation, sous traitance, places de marché, systèmes de réputation et même support client. C'est le point de bascule mental que je dois intégrer : derrière une attaque, il y a une chaîne de valeur et des acteurs qui cherchent un retour sur investissement.

Ordre de grandeur souvent cité : le coût mondial du cybercrime se compte en milliers de milliards de dollars par an. Les chiffres exacts varient selon les méthodes, mais l'ampleur est celle d'une économie souterraine majeure.

La conséquence directe : un attaquant raisonne en coût, gain et risque. Je peux donc l'analyser avec les mêmes outils qu'un marché légal (offre, demande, prix, marges, barrières à l'entrée).

---

## 2. La division du travail

La force du modèle, c'est la spécialisation. Personne ne fait tout. Chaque fonction est une compétence vendue ou louée aux autres.

Les rôles principaux :

* développeurs de malware : conçoivent et maintiennent le code malveillant.
* courtiers d'accès initiaux (Initial Access Brokers) : vendent des accès déjà obtenus à des réseaux d'entreprises.
* opérateurs de ransomware : pilotent la marque, l'infrastructure et la négociation.
* affiliés : louent l'outil et mènent les attaques contre un partage des gains.
* blanchisseurs et mules financières : transforment le butin en argent utilisable.
* bulletproof hosters : fournissent un hébergement qui ignore volontairement les demandes de retrait.
* vendeurs d'exploits et de vulnérabilités jour zéro (zero day).
* opérateurs de phishing et de spam.
* crypters : rendent un malware indétectable par les antivirus.

Cette spécialisation abaisse la barrière à l'entrée. Un acteur sans compétence technique peut acheter chaque brique séparément et monter une attaque.

---

## 3. Le modèle "as a service"

Le cybercrime a copié le modèle économique du cloud : louer une capacité plutôt que la posséder. Tout se décline en service.

* Ransomware as a Service (RaaS) : l'opérateur fournit le rançongiciel et l'infrastructure, l'affilié mène l'attaque.
* Malware as a Service (MaaS) : location de chevaux de Troie, infostealers, botnets.
* Phishing as a Service (PhaaS) : kits de phishing clés en main avec pages clonées.
* Access as a Service : revente d'accès réseau prêts à l'emploi.
* DDoS for hire (booters et stressers) : attaques par déni de service à la demande.
* loaders et droppers : on paie pour faire installer son malware sur des machines déjà compromises.

Le mécanisme clé du RaaS est le partage des revenus. L'affilié encaisse la majeure partie de la rançon (souvent entre 70 et 80 pour cent), l'opérateur prélève le reste pour l'outil et le service.

---

## 4. Le ransomware comme modèle d'affaires phare

Le rançongiciel est devenu le produit le plus rentable parce qu'il monétise directement et rapidement.

La chaîne type :

1. acquisition d'un accès initial (acheté à un courtier ou obtenu par phishing).
2. déplacement latéral et élévation de privilèges dans le réseau.
3. exfiltration des données sensibles avant tout chiffrement.
4. chiffrement des systèmes.
5. demande de rançon et négociation.

L'évolution de la pression sur la victime :

* simple extorsion : chiffrer et exiger le paiement de la clé.
* double extorsion : chiffrer plus menacer de publier les données volées. La sauvegarde ne suffit plus à se protéger.
* triple extorsion : ajouter du DDoS ou le harcèlement direct des clients et partenaires de la victime.

L'industrialisation va jusqu'au détail :

* sites de fuite (leak sites) où la victime est nommée pour accentuer la pression.
* négociation structurée, parfois avec un véritable support client et des remises.
* tableaux de bord pour les affiliés, exactement comme un logiciel commercial.

---

## 5. Les places de marché

L'écosystème a besoin d'un lieu d'échange et de mécanismes de confiance, puisque les parties sont anonymes et malhonnêtes par nature.

* forums spécialisés : annonces de vente, recrutement, réputation des membres.
* marketplaces sur le dark web : catalogue de produits et services illégaux.
* systèmes d'escrow (séquestre) : un tiers retient le paiement jusqu'à livraison, pour limiter l'arnaque entre criminels.
* systèmes de notation des vendeurs : la réputation est un actif, elle se construit et se vend.
* messageries chiffrées : une partie du trafic s'est déplacée vers des canaux type Telegram, plus accessibles que les forums historiques.

Le paradoxe que je retiens : ce milieu fondé sur la fraude reproduit des institutions de confiance (séquestre, notation, arbitrage) pour pouvoir fonctionner.

---

## 6. Les marchandises échangées

Ce qui se vend sur ce marché, classé du plus courant au plus cher.

* identifiants volés (credentials) et listes combinées identifiant mot de passe.
* dossiers d'identité complets (fullz) : état civil, numéros, données bancaires.
* données de cartes bancaires (dumps de pistes, numéros avec cryptogramme).
* accès réseau (RDP, VPN, webshells) prêts à exploiter.
* logs d'infostealers : données aspirées sur des machines infectées (cookies de session, mots de passe enregistrés).
* bases de données entières issues de fuites.
* exploits et vulnérabilités jour zéro, le haut du marché en valeur unitaire.

Le cookie de session mérite une attention particulière : volé, il permet de contourner l'authentification multifacteur en rejouant une session déjà ouverte.

---

## 7. La chaîne de monétisation et le blanchiment

Voler n'est que la moitié du travail. Le vrai défi de l'attaquant est de transformer le butin en argent propre et utilisable. C'est souvent là que la chaîne casse, et donc là que la défense peut frapper.

* cash out : conversion du vol en valeur (achats, retraits, reventes).
* mules financières : personnes recrutées, parfois sans le savoir, pour faire transiter les fonds.
* blanchiment crypto : passage par des mixers et tumblers pour brouiller la traçabilité, chain hopping d'une chaîne à l'autre, conversion vers des actifs plus opaques comme le Monero.
* plateformes complaisantes et nested exchanges : services qui ferment les yeux sur l'origine des fonds.

Côté défense, le KYC, la travel rule et le traçage on chain introduisent une friction réelle dans cette étape. C'est le point de contact direct avec ma page sur la cryptomonnaie.

---

## 8. L'économie des prix (indicatif)

Les prix fluctuent fortement, mais les ordres de grandeur donnent une idée des marges. Valeurs indicatives, à ne pas prendre pour des références figées.

* identifiants volés simples : de quelques centimes à quelques euros l'unité en lot.
* carte bancaire avec données complètes : de quelques euros à quelques dizaines d'euros.
* accès RDP à une machine d'entreprise : de quelques euros à plusieurs dizaines d'euros.
* accès à un réseau d'entreprise vendu par un courtier : de quelques centaines à plusieurs milliers d'euros selon la cible.
* exploit jour zéro sur un logiciel répandu : de plusieurs dizaines de milliers à plusieurs millions selon la criticité.

Ce que ces prix révèlent : un accès initial coûte peu au regard de la rançon qu'il permet de réclamer. Le rapport coût gain est l'explication économique du phénomène.

---

## 9. La gouvernance interne des groupes

Les groupes les plus structurés fonctionnent comme des entreprises, avec leur organisation et leurs tensions.

* organigramme : direction, équipe de développement, ressources humaines, support, finance.
* recrutement actif sur les forums, avec fiches de poste et tests techniques.
* règles internes, par exemple éviter de viser certaines zones géographiques pour ne pas s'exposer à des poursuites locales.
* fuites internes et trahisons : des conflits entre membres ont déjà exposé le fonctionnement complet de groupes entiers.
* rebranding : sous la pression policière, un groupe se dissout puis renaît sous un autre nom avec les mêmes acteurs.

Comprendre cette structure m'aide à anticiper le comportement d'un adversaire et à interpréter le renseignement sur la menace.

---

## 10. Pourquoi le modèle fonctionne

Quelques facteurs économiques expliquent la croissance du phénomène.

* asymétrie coût gain : l'investissement de l'attaquant est faible face au gain potentiel.
* faible risque d'arrestation, renforcé par des juridictions refuges peu coopératives.
* cryptomonnaie qui facilite l'encaissement et le blanchiment.
* professionnalisation et modèle as a service qui ouvrent le marché aux non techniciens.
* résilience : les démantèlements (takedowns) ralentissent sans éteindre, le rebranding reconstitue l'offre.

---

## 11. Angle GRC et défense

C'est ici que ma double casquette technique et commerciale prend tout son sens.

* renseignement sur la menace (threat intelligence) : connaître le marché permet de prioriser les défenses sur les actifs réellement convoités.
* modélisation de la menace : identifier qui me cible, pour quel gain, avec quels moyens accessibles sur le marché.
* la question du paiement de rançon : enjeu juridique (risque de sanctions type OFAC si le groupe est listé), éthique et opérationnel. Les autorités déconseillent largement de payer.
* cyberassurance : elle structure désormais la décision face à un incident, couverture, exclusions, rôle dans la négociation.
* conformité : la traçabilité et la déclaration d'incident imposées par NIS2 et DORA s'inscrivent dans cette lutte.

Questions d'audit que je me pose face à une organisation :

* mes accès distants (RDP, VPN) sont ils exposés et correctement protégés, sachant qu'ils se revendent sur le marché ?
* l'authentification multifacteur résiste elle au vol de session par infostealer ?
* ai je un plan de réponse qui anticipe la double extorsion, donc l'exfiltration et pas seulement le chiffrement ?
* ma position sur le paiement de rançon est elle décidée à froid et documentée ?
* mes sauvegardes sont elles hors ligne et testées ?

---

## Glossaire express

* Initial Access Broker (IAB) : courtier qui revend des accès déjà obtenus.
* RaaS : location d'un rançongiciel avec partage des gains.
* infostealer : malware qui aspire identifiants, cookies et données locales.
* double extorsion : chiffrement plus menace de publication des données.
* leak site : site où les victimes sont nommées pour accentuer la pression.
* mule : intermédiaire qui fait transiter les fonds volés.
* mixer ou tumbler : service qui brouille la traçabilité des cryptoactifs.
* bulletproof hosting : hébergement qui ignore volontairement les demandes de retrait.
* rebranding : renaissance d'un groupe sous un nouveau nom après pression.

---

## Liens utiles

* ENISA Threat Landscape : https://www.enisa.europa.eu
* Europol IOCTA (Internet Organised Crime Threat Assessment) : https://www.europol.europa.eu
* ANSSI, état de la menace rançongiciel : https://www.cert.ssi.gouv.fr
* Chainalysis Crypto Crime Report : https://www.chainalysis.com
* MITRE ATT&CK : https://attack.mitre.org
