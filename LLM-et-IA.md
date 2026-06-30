# Wiki : L'intelligence artificielle, fonctionnement technique

> Ma fiche de référence pour comprendre comment l'IA marche réellement, de l'intérieur. Centrée sur le mécanisme : neurones, apprentissage, transformers, LLM, architectures récentes, trajectoire technique.

Dernière mise à jour : 30 juin 2026.

---

## 1. Cadrage : de quoi je parle

L'intelligence artificielle est un champ qui cherche à faire exécuter par une machine des tâches qui demandent normalement de l'intelligence : reconnaître, classer, prédire, générer, décider. Le terme est large, je le découpe en couches emboîtées.

- **IA** : le champ entier, depuis 1956.
- **Machine Learning (apprentissage automatique)** : un sous-ensemble où la machine n'est pas programmée avec des règles explicites, mais apprend des régularités à partir de données.
- **Deep Learning (apprentissage profond)** : un sous-ensemble du ML qui utilise des réseaux de neurones à nombreuses couches.
- **IA générative** : des modèles de deep learning capables de produire du contenu nouveau (texte, image, son, code), dont les LLM font partie.

L'idée centrale du ML, que je garde en tête tout le wiki : au lieu d'écrire les règles, je fournis des exemples et je laisse un algorithme ajuster ses paramètres jusqu'à reproduire le comportement voulu. Le programme final n'est pas écrit par un humain, il est appris.

---

## 2. Taxonomie technique

### 2.1 IA symbolique vs apprentissage statistique

L'**IA symbolique** (l'approche historique, jusqu'aux années 1990) encode des règles logiques explicites écrites par des experts (systèmes experts, arbres de décision manuels). Elle est lisible mais rigide et ne généralise pas.

L'**apprentissage statistique** (l'approche dominante aujourd'hui) déduit des régularités à partir de données. Il généralise bien mais reste opaque : je sais qu'il marche, je ne lis pas directement pourquoi.

### 2.2 Les trois régimes d'apprentissage

**Apprentissage supervisé** : j'entraîne le modèle sur des données étiquetées (entrée + réponse attendue). Exemple : 10 000 emails marqués spam ou non-spam. Le modèle apprend la correspondance entrée vers sortie. C'est le régime le plus courant pour la classification et la régression.

**Apprentissage non supervisé** : les données n'ont pas d'étiquette. Le modèle cherche lui-même une structure (regroupement, clustering, réduction de dimension). Utile pour la détection d'anomalie, où je n'ai pas d'exemples de toutes les attaques possibles.

**Apprentissage par renforcement (RL)** : un agent agit dans un environnement et reçoit une récompense ou une pénalité. Il optimise sa stratégie pour maximiser la récompense cumulée. C'est le mécanisme derrière les IA de jeu et derrière l'alignement des LLM (j'y reviens en section 7).

### 2.3 IA étroite vs IA générale

Toute IA en production aujourd'hui est une **IA étroite** (narrow AI) : performante sur une tâche ou un domaine. L'**IA générale** (AGI), capable de transférer son intelligence à n'importe quel problème comme un humain, reste un objectif de recherche, pas une réalité. Quand un modèle paraît polyvalent (un LLM qui code, traduit et résume), il reste statistiquement étroit : il prédit du texte, et cette tâche unique couvre par effet de bord beaucoup d'usages.

---

## 3. Le neurone artificiel et les réseaux de neurones

### 3.1 Le neurone formel

L'unité de base est le neurone artificiel. Son fonctionnement est simple : il reçoit plusieurs entrées numériques, multiplie chacune par un **poids** (weight), additionne le tout, ajoute un **biais** (bias), puis passe le résultat dans une **fonction d'activation** non linéaire.

Formellement : sortie = activation( somme(entrée_i x poids_i) + biais ).

Les poids sont les paramètres que l'apprentissage va ajuster. Un poids élevé signifie que l'entrée correspondante compte beaucoup dans la décision.

### 3.2 La fonction d'activation

Sans elle, empiler des neurones reviendrait à une simple combinaison linéaire, incapable de modéliser des relations complexes. La fonction d'activation introduit la **non-linéarité** qui permet au réseau d'apprendre des frontières de décision courbes. Les plus courantes : ReLU (met à zéro les valeurs négatives, très utilisée car efficace), sigmoïde, tanh.

### 3.3 Le réseau en couches

J'empile les neurones en couches : une couche d'entrée, une ou plusieurs **couches cachées**, une couche de sortie. Chaque couche transforme la représentation de la précédente. Plus le réseau est profond (beaucoup de couches), plus il construit des abstractions hiérarchiques : les premières couches captent des motifs simples, les dernières des concepts complexes. C'est tout le sens du mot "deep" dans deep learning.

---

## 4. Comment un réseau apprend

C'est le mécanisme central. Je le détaille parce que tout le reste en découle.

### 4.1 Initialisation

Au départ, tous les poids sont initialisés au hasard. Le réseau produit donc n'importe quoi. L'apprentissage consiste à corriger progressivement ces poids.

### 4.2 La passe avant (forward pass)

Je présente une entrée, elle traverse le réseau couche par couche, et j'obtiens une prédiction. Je compare cette prédiction à la réponse attendue.

### 4.3 La fonction de perte (loss)

La **fonction de perte** mesure l'écart entre la prédiction et la vérité. Plus la perte est élevée, plus le réseau se trompe. L'objectif de l'apprentissage est de minimiser cette perte sur l'ensemble des données.

### 4.4 La rétropropagation et la descente de gradient

Le moteur de l'apprentissage tient en deux idées.

La **descente de gradient** : pour minimiser la perte, je calcule dans quelle direction modifier chaque poids pour la faire baisser (le gradient, c'est la pente), et je fais un petit pas dans cette direction. Je répète des millions de fois. L'amplitude du pas est le **taux d'apprentissage** (learning rate).

La **rétropropagation** (backpropagation) : c'est l'algorithme qui calcule efficacement, pour chaque poids du réseau, sa contribution à l'erreur. Il propage l'erreur de la sortie vers l'entrée en utilisant la règle de dérivation en chaîne. Sans backprop, entraîner un réseau profond serait calculatoirement impraticable.

En résumé du cycle : forward pass, calcul de la perte, backprop pour obtenir les gradients, mise à jour des poids, on recommence. Ce cycle répété sur d'immenses volumes de données est tout ce qu'il y a sous le capot.

---

## 5. Du réseau simple au deep learning

Le deep learning ne désigne pas une technologie unique mais une famille d'architectures profondes spécialisées selon le type de donnée.

**CNN (réseaux convolutifs)** : conçus pour l'image. Une convolution fait glisser des petits filtres sur l'image pour détecter des motifs locaux (bords, textures), puis des motifs de motifs. Ils ont dominé la vision par ordinateur dans les années 2010.

**RNN et LSTM (réseaux récurrents)** : conçus pour les séquences (texte, séries temporelles). Ils traitent la donnée pas à pas en gardant une mémoire interne. Leur limite : ils traitent les mots séquentiellement, donc lentement, et oublient le contexte lointain. C'est précisément cette limite que le Transformer a fait sauter.

---

## 6. Le Transformer, l'architecture qui a tout changé

Introduit en 2017 (article "Attention is All You Need"), le Transformer est l'architecture qui sous-tend tous les grands modèles de langage actuels. Je détaille ses briques.

### 6.1 Tokenisation

Le modèle ne lit pas des mots, il lit des **tokens** : des fragments de mots issus d'un vocabulaire fixe (souvent 100 000 à 200 000 tokens). "automatisation" peut être découpé en plusieurs tokens. Chaque token reçoit un identifiant numérique.

### 6.2 Embeddings

Chaque token est converti en un **vecteur** de plusieurs centaines ou milliers de dimensions, l'**embedding**. Ce vecteur encode le sens du token dans un espace géométrique où les concepts proches sont proches. C'est ce qui permet au modèle de manipuler du sens sous forme de nombres.

### 6.3 L'attention (self-attention), le cœur du mécanisme

C'est l'innovation décisive. Le mécanisme d'**attention** permet à chaque token de regarder tous les autres tokens de la séquence simultanément et de pondérer leur importance pour interpréter le contexte.

Concrètement, pour chaque token, le modèle calcule trois vecteurs : une requête (query), une clé (key) et une valeur (value). Il compare la requête de chaque token aux clés de tous les autres pour décider à qui prêter attention, puis agrège les valeurs en conséquence. Dans la phrase "la banque était fermée", l'attention permet de relier "banque" au reste pour lever l'ambiguïté.

Rupture par rapport aux RNN : l'attention traite toute la séquence d'un coup, en parallèle, au lieu de mot après mot. Cela débloque l'entraînement à très grande échelle sur GPU et la compréhension du contexte long.

### 6.4 Attention multi-tête

Le modèle ne fait pas une seule attention mais plusieurs en parallèle, les **têtes** (heads). Chaque tête regarde la phrase sous un angle différent : une tête peut suivre la grammaire, une autre la sémantique, une autre les coréférences. Leurs résultats sont combinés.

### 6.5 Encodage positionnel

Comme l'attention traite les tokens en parallèle, elle perd l'ordre des mots. L'**encodage positionnel** réinjecte l'information de position dans les embeddings, pour que le modèle distingue "le chat mange la souris" de "la souris mange le chat".

### 6.6 L'empilement de blocs

Un bloc Transformer combine une couche d'attention et un petit réseau de neurones (feed-forward), avec des connexions résiduelles et de la normalisation. Un grand modèle empile des dizaines à plusieurs centaines de ces blocs. Plus la pile est profonde, plus les abstractions construites sont riches.

---

## 7. Les grands modèles de langage (LLM)

Un LLM est un Transformer géant entraîné à une seule tâche apparente : **prédire le prochain token**. Toute sa puissance émerge de cette tâche répétée à l'échelle.

### 7.1 Le pré-entraînement

Le modèle est exposé à des quantités massives de texte (des milliers de milliards de tokens) et apprend, à chaque position, à prédire le token suivant. À titre de repère, un modèle ouvert comme Llama 3.1 405B compte 405 milliards de paramètres et a été entraîné sur environ 15 téraoctets de texte, avec un vocabulaire de 128 000 tokens. En ajustant ses milliards de poids pour minimiser l'erreur de prédiction, le modèle internalise grammaire, faits, styles et raisonnements implicites présents dans les données.

Point clé à comprendre : un LLM est fondamentalement une **machine statistique de prédiction du mot suivant**. Il ne consulte pas une base de connaissances, il génère le token le plus probable compte tenu du contexte. Cela explique à la fois sa fluidité et ses erreurs (voir hallucinations).

### 7.2 Le fine-tuning et l'alignement

Le modèle brut sait compléter du texte mais pas dialoguer utilement. On le raffine en deux temps.

**Fine-tuning supervisé** : on l'entraîne sur des exemples de bonnes réponses à des instructions, pour qu'il adopte un format d'assistant.

**RLHF (apprentissage par renforcement à partir de retours humains)** : des humains classent plusieurs réponses du modèle, on entraîne un modèle de récompense sur ces préférences, puis on optimise le LLM par renforcement pour maximiser cette récompense. C'est ce qui aligne le modèle sur l'utilité et l'innocuité. C'est aussi le levier principal de la sécurité comportementale d'un modèle.

### 7.3 L'inférence et la génération

À l'usage (inférence), le modèle génère token par token : il prédit le suivant, l'ajoute au contexte, recommence. Des paramètres comme la **température** contrôlent l'aléa : basse pour des réponses déterministes, haute pour de la créativité.

### 7.4 La fenêtre de contexte

La **fenêtre de contexte** est la quantité maximale de tokens que le modèle peut traiter d'un coup (prompt plus réponse). Elle a explosé, passant de quelques milliers à des centaines de milliers, voire des millions de tokens en 2026. Plus elle est large, plus le modèle peut raisonner sur de longs documents, mais le coût de calcul de l'attention augmente avec la longueur.

---

## 8. Au-delà du texte : multimodal et génération d'images

**Modèles multimodaux** : ils traitent plusieurs types d'entrée (texte, image, audio, vidéo) dans un même espace de représentation. Une image est découpée en patches transformés en tokens visuels, puis traités par le même type de mécanisme d'attention que le texte. En 2026, les modèles frontières sont nativement multimodaux.

**Modèles de diffusion** (génération d'images) : ils suivent une logique différente du Transformer textuel. On apprend au modèle à débruiter une image. À la génération, on part d'un bruit aléatoire pur et on le débruite progressivement, étape par étape, guidé par un prompt texte, jusqu'à obtenir une image cohérente. C'est le principe derrière les générateurs d'images actuels.

---

## 9. Les architectures de pointe en 2026

### 9.1 Mixture of Experts (MoE)

C'est l'évolution structurante du moment. Dans un modèle dense classique, chaque requête active tout le réseau, ce qui est coûteux. Un modèle **MoE** divise le réseau en sous-réseaux spécialisés, les **experts**, et un **routeur** envoie chaque token vers un petit sous-ensemble d'experts pertinents.

Bénéfice : je peux gonfler le nombre total de paramètres (donc la capacité) sans payer le coût de calcul de tout le réseau à chaque requête, puisque seule une fraction s'active. C'est ce qui permet d'annoncer des modèles à plusieurs milliers de milliards de paramètres tout en gardant l'inférence soutenable.

### 9.2 Les modèles de raisonnement (reasoning / thinking)

Nouvelle famille dominante en 2026 : les modèles qui produisent une chaîne de raisonnement interne avant de répondre. Au lieu de répondre directement, le modèle "réfléchit" en générant des étapes intermédiaires, ce qui améliore nettement les tâches complexes (mathématiques, code, planification). Certains modèles exposent un budget de réflexion contrôlable : je peux demander plus ou moins de raisonnement selon la difficulté.

### 9.3 Les agents

Un **agent IA** est un LLM placé dans une boucle où il peut décider d'actions, utiliser des outils externes (recherche, exécution de code, appels d'API) et observer les résultats avant de continuer. L'IA passe ainsi de la génération de texte à l'accomplissement de tâches en plusieurs étapes. L'agentique est la direction majeure des releases de 2026.

### 9.4 État de l'art : le paysage des acteurs

Le frontier en 2026 se répartit entre laboratoires fermés et modèles ouverts. Côté fermé, les grandes familles propriétaires se disputent les benchmarks (OpenAI avec la série GPT-5, Anthropic avec Claude Opus, Google avec Gemini, xAI avec Grok). Côté ouvert, des modèles comme Llama, Qwen, Mistral et DeepSeek réduisent l'écart, souvent en MoE et optimisés pour l'agentique. La tendance de fond : convergence vers du raisonnement agentique plus intelligent, maturité de l'open source, et amélioration spectaculaire du rapport coût/performance.

Je reste prudent sur les numéros de version exacts et les classements : ils changent quasiment chaque mois et les annonces marketing devancent souvent les disponibilités réelles.

---

## 10. Limites et failles techniques

Comprendre le mécanisme, c'est aussi comprendre où il casse.

**Hallucinations** : comme le modèle prédit le token statistiquement le plus probable, il peut générer un énoncé fluide mais faux avec une assurance totale. Il ne distingue pas nativement le vrai du plausible. C'est une conséquence directe de l'objectif de prédiction, pas un bug ponctuel.

**Biais** : le modèle reproduit les biais présents dans ses données d'entraînement. Si le corpus est déséquilibré, la sortie l'est aussi.

**Opacité** : les milliards de paramètres ne sont pas directement interprétables. Le champ de l'interprétabilité cherche à ouvrir cette boîte noire, mais elle reste largement opaque.

**Coût et énergie** : l'entraînement d'un modèle frontière mobilise des milliers de processeurs spécialisés et une énergie considérable. L'inférence à grande échelle a aussi un coût récurrent.

**Surface d'attaque (lien avec ma reconversion)** : un LLM introduit des vulnérabilités spécifiques. L'**injection de prompt** consiste à glisser dans une entrée des instructions qui détournent le modèle de sa consigne. L'**empoisonnement de données** corrompt le corpus d'entraînement pour implanter un comportement malveillant. L'**exfiltration** vise à faire recracher au modèle des données sensibles vues à l'entraînement. Ces vecteurs sont propres au paradigme statistique et n'ont pas d'équivalent dans le logiciel classique.

---

## 11. L'avenir : la trajectoire technique

Je raisonne en tendances techniques observables plutôt qu'en prédictions spectaculaires.

**Efficience plutôt que taille brute** : la course aux paramètres laisse place à la course au rapport intelligence/coût. MoE, distillation (transférer un gros modèle dans un petit) et quantification (réduire la précision numérique des poids) rendent des modèles très capables exécutables sur du matériel modeste, jusque sur l'appareil local.

**Raisonnement et agentique** : la trajectoire va vers des modèles qui planifient, utilisent des outils et accomplissent des tâches longues de façon autonome, et non plus seulement répondent.

**Multimodalité native** : texte, image, audio et vidéo traités dans un même modèle deviennent le standard, pas une option.

**Open source en rattrapage** : l'écart entre modèles ouverts et fermés se resserre, ce qui change l'accessibilité, la souveraineté des données et la possibilité de self-héberger un modèle puissant.

**Questions ouvertes** : la fiabilité (réduire les hallucinations), l'interprétabilité (comprendre les décisions), l'alignement (garder le contrôle de systèmes plus autonomes) et la consommation énergétique restent les verrous techniques majeurs. L'AGI demeure un horizon discuté, sans consensus sur sa proximité ni sa définition.

---

## 12. Glossaire

**Paramètre / poids** : valeur numérique ajustée pendant l'apprentissage. La "taille" d'un modèle se mesure en nombre de paramètres (millions à milliers de milliards).

**Token** : fragment de texte (sous-mot) qui est l'unité élémentaire traitée par un LLM.

**Embedding** : représentation vectorielle d'un token ou d'une donnée, qui encode son sens dans un espace géométrique.

**Attention / self-attention** : mécanisme par lequel chaque token pondère l'importance des autres tokens pour interpréter le contexte.

**Transformer** : architecture de réseau de neurones basée sur l'attention, fondement des LLM (2017).

**Backpropagation** : algorithme qui calcule la contribution de chaque poids à l'erreur, pour permettre la correction.

**Descente de gradient** : méthode d'optimisation qui ajuste les poids pas à pas pour minimiser la perte.

**Fonction de perte (loss)** : mesure de l'écart entre prédiction et vérité, que l'apprentissage minimise.

**RLHF** : apprentissage par renforcement à partir de retours humains, utilisé pour aligner les LLM.

**MoE (Mixture of Experts)** : architecture qui n'active qu'une fraction du réseau par requête, pour scaler la capacité à coût maîtrisé.

**Fenêtre de contexte** : quantité maximale de tokens traitée en une fois.

**Hallucination** : génération d'une information fausse mais plausible, conséquence de l'objectif de prédiction.

**Inférence** : phase d'utilisation du modèle (génération), par opposition à l'entraînement.

---

## 13. Sources

- [Transformer Architecture Explained (Tetrate)](https://tetrate.io/learn/ai/transformer-architecture-explained)
- [How Transformers Work (DataCamp)](https://www.datacamp.com/tutorial/how-transformers-work)
- [What Are Large Language Models (IBM)](https://www.ibm.com/think/topics/large-language-models)
- [LLM Architecture: How LLMs Work (testRigor)](https://testrigor.com/blog/llm-architecture/)
- [Demystifying Transformer Architecture (TrueFoundry)](https://www.truefoundry.com/blog/transformer-architecture)
- [Best AI Models in 2026 (Pluralsight)](https://www.pluralsight.com/resources/blog/ai-and-data/best-ai-models-2026-list)
- [Top LLM Models 2026 (AI/ML API)](https://aimlapi.com/blog/top-llm-models-in-2026-the-best-ai-models-for-reasoning-coding-multimodal-tasks)
- [AI Model Releases 2026: Agentic, Open, Efficient (Frontier Wisdom)](https://frontierwisdom.com/ai-updates-2026-agentic-open-models/)
- [Top Multimodal AI Models 2026 (EnlightLab)](https://enlightlab.com/top-6-multimodal-ai-models-leading-innovation-in-2026/)
- [Capacity-Aware Inference for Mixture of Experts (arXiv)](https://arxiv.org/pdf/2503.05066)
