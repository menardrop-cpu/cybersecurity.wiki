# Wiki : Automatisation IA et n8n

> Ma fiche de référence. Objectif : comprendre l'automatisation IA, maîtriser n8n comme outil central, situer la concurrence, et exploiter ces plateformes dans un contexte cybersécurité (SecOps, SOAR, durcissement).

Dernière mise à jour : 30 juin 2026.

---

## 1. Pourquoi je m'y intéresse

L'automatisation, c'est faire exécuter par une machine une suite de tâches que je ferais à la main : récupérer une donnée, la transformer, déclencher une action ailleurs. L'automatisation "IA" ajoute une couche de décision : au lieu de règles figées (si X alors Y), un modèle de langage interprète, classe, résume ou raisonne sur la donnée avant d'agir.

En cybersécurité, l'intérêt est direct. Un analyste SOC passe une part énorme de son temps sur des tâches répétitives : trier des alertes, enrichir une IP avec de la threat intel, vérifier une URL de phishing, ouvrir un ticket. Ces tâches sont mécaniques, donc automatisables. Automatiser libère du temps analytique et réduit le délai de réaction (le fameux MTTR, Mean Time To Respond).

Je note tout de suite la tension centrale de ce wiki : un outil d'automatisation est aussi une surface d'attaque. Il concentre des accès à de nombreux systèmes. Je le traite donc à la fois comme un outil défensif et comme une cible à protéger.

---

## 2. Concepts fondamentaux

Avant n8n, je fixe le vocabulaire commun à toutes ces plateformes.

**Workflow (ou scénario)** : la suite logique d'étapes automatisées. C'est l'unité de travail.

**Trigger (déclencheur)** : ce qui démarre le workflow. Trois familles principales : un événement reçu (webhook), une exécution planifiée (cron, toutes les 5 minutes), ou une scrutation (polling : je vérifie périodiquement si une boîte mail a un nouveau message).

**Node (nœud)** : une brique unitaire du workflow. Un nœud fait une chose : appeler une API, filtrer des données, envoyer un email, interroger un LLM. Je connecte les nœuds entre eux par des liens qui transportent la donnée.

**Connexion / data flow** : la donnée circule de nœud en nœud, généralement sous forme d'objets JSON. Chaque nœud reçoit la sortie du précédent et produit une nouvelle sortie.

**Execution** : une exécution complète du workflow, du trigger jusqu'au dernier nœud. Cette notion est centrale pour le coût, j'y reviens dans le comparatif.

**Automatisation vs orchestration** : automatiser, c'est exécuter une tâche sans intervention. Orchestrer, c'est coordonner plusieurs systèmes et plusieurs automatisations entre eux, avec gestion d'état, de conditions et d'erreurs. Les plateformes SOAR sont des orchestrateurs spécialisés sécurité.

---

## 3. n8n en profondeur

### 3.1 Ce que c'est

n8n est une plateforme d'automatisation de workflows open-source, dite "fair-code", avec des capacités IA natives. Je peux la self-héberger gratuitement avec exécutions illimitées, ou utiliser leur cloud. Elle revendique plus de 400 intégrations et plus de 70 nœuds dédiés à l'IA.

Sa particularité face à Zapier ou Make : je combine une construction visuelle (glisser-déposer de nœuds) avec du code custom (JavaScript ou Python dans un nœud Code). C'est l'outil que je choisis quand je veux la puissance d'un développeur sans repartir de zéro à chaque projet.

### 3.2 Architecture

Un workflow n8n se lit de gauche à droite. À gauche, un nœud trigger. À droite, une chaîne de nœuds d'action et de logique. Entre les deux, la donnée transite en JSON. Les nœuds clés que je manipule :

- **Trigger nodes** : Webhook, Schedule, ou triggers spécifiques (nouveau message Gmail, nouvelle ligne dans une base).
- **Action nodes** : appellent un service externe (HTTP Request est le plus polyvalent, il parle à n'importe quelle API REST).
- **Logic nodes** : IF, Switch, Merge, Filter, Loop. Ils orientent et transforment le flux.
- **Code node** : j'écris du JavaScript ou du Python quand aucun nœud ne fait ce que je veux.

### 3.3 Les capacités IA

C'est le cœur de l'argument de n8n en 2026. Le bloc central est le **AI Agent node**, qui encapsule les primitives de LangChain (outils, mémoire, parseurs de sortie) directement sur le canevas visuel.

Le nœud Agent fonctionne comme une couche d'orchestration : il utilise un raisonnement piloté par LLM pour décider quelles actions entreprendre selon l'entrée reçue. Autour de lui, je branche des sous-nœuds :

- **Chat Model** : le LLM lui-même. Fournisseurs supportés en mai 2026 : OpenAI, Anthropic, Mistral, Google Vertex AI, Ollama (modèles locaux), et tout endpoint compatible OpenAI.
- **Memory** : pour conserver le contexte entre les échanges (mémoire conversationnelle).
- **Tools** : les capacités externes que l'agent peut invoquer (appeler une API, lire une base, exécuter une recherche).

n8n embarque aussi tout le nécessaire pour du RAG (Retrieval Augmented Generation) : nœuds d'embeddings, connexions aux bases vectorielles, parseurs. Je peux donc construire un agent qui interroge mes propres documents sans écrire de Python ni gérer une infrastructure séparée.

Point fort différenciant : aucune autre plateforme d'automatisation open-source n'offre une telle largeur de nœuds IA. Pour un projet où l'IA est centrale, n8n est en 2026 l'option open-source la plus complète.

### 3.4 Self-hosting vs Cloud

Deux modes de déploiement.

**Cloud n8n** : géré par l'éditeur, je paie un abonnement, je ne gère pas l'infrastructure. Rapide à démarrer, mais mes données transitent par leurs serveurs.

**Self-hosted** : je déploie n8n sur mon propre serveur (Docker le plus souvent). Gratuit, exécutions illimitées, contrôle total des données. C'est le mode pertinent en cyber, parce que je garde la main sur les credentials et la donnée sensible. En contrepartie, la sécurité de l'instance devient ma responsabilité (voir section 7).

### 3.5 La licence : Sustainable Use License

n8n n'est pas sous licence open-source classique (type MIT). Il utilise la **Sustainable Use License**, une licence "fair-code" créée par n8n en 2022. Elle m'autorise gratuitement à utiliser, modifier, créer des dérivés et redistribuer, avec trois limites :

1. Usage uniquement pour mes besoins internes professionnels, ou un usage non commercial ou personnel.
2. Redistribution autorisée seulement à titre gratuit et pour un usage non commercial.
3. Pas de revente du produit en tant que service concurrent.

Concrètement, pour de l'usage interne (y compris en entreprise), je suis libre. Ce qui est interdit, c'est de revendre n8n hébergé comme un SaaS concurrent. À distinguer d'Activepieces, qui est lui en MIT pur, sans restriction commerciale.

---

## 4. Comparatif des outils d'automatisation

Je place n8n au centre et je situe les trois alternatives que je croise le plus.

| Critère | n8n | Make | Zapier | Activepieces |
|---|---|---|---|---|
| Modèle | Fair-code, self-host ou cloud | Cloud propriétaire | Cloud propriétaire | Open-source MIT, self-host ou cloud |
| Public cible | Technique, équipes dev/ops | Intermédiaire, visuel | Non technique, métier | Technique, alternative légère à n8n |
| Intégrations | 400+ | Large catalogue | 8000+ (le plus large) | 100+ |
| Capacités IA | Très fortes (70+ nœuds, AI Agent LangChain) | Bonnes, en croissance | Bonnes, orientées no-code | En développement |
| Code custom | Oui (JS / Python) | Limité | Très limité | Oui (TypeScript) |
| Modèle de coût | Par exécution (un run = un coût, quel que soit le nombre d'étapes) | Par opération (chaque étape compte) | Par task (chaque action compte) | Tâches illimitées à prix fixe |
| Self-hosting | Oui, gratuit, illimité | Non | Non | Oui, gratuit |

### Lecture du comparatif

**Le modèle de coût est le facteur décisif.** n8n facture à l'exécution : un workflow de 20 étapes coûte autant qu'un workflow de 2 étapes. Zapier et Make facturent à la task ou à l'opération : chaque étape consomme du quota. Pour des automatisations complexes et volumineuses, n8n devient nettement moins cher, surtout en self-host où le coût marginal tend vers zéro.

**Zapier** reste le plus simple et le plus large en intégrations (8000+). C'est le choix d'une équipe non technique qui veut automatiser vite, simple à modérément complexe.

**Make** se positionne entre la simplicité de Zapier et la puissance de n8n. Interface visuelle riche, basé en Europe, free tier généreux (1000 opérations/mois, 2 scénarios actifs).

**Activepieces** est l'alternative open-source la plus légère à n8n. Licence MIT (donc plus permissive), UI réputée plus intuitive, tâches illimitées à prix fixe. Catalogue d'intégrations plus restreint pour l'instant.

Mon raccourci de décision : non technique et budget pour la simplicité, Zapier. Visuel et équilibré, Make. Technique, IA, contrôle des données et coût maîtrisé, n8n. Alternative open-source sans contrainte de licence, Activepieces.

---

## 5. Angle cybersécurité : l'automatisation de la sécurité

### 5.1 Le SOAR

**SOAR** signifie Security Orchestration, Automation and Response. C'est la catégorie d'outils qui coordonne et automatise les opérations de sécurité : tri des alertes, enrichissement par threat intelligence, playbooks de réponse à incident, gestion de cas (case management). L'objectif est de standardiser les workflows et de réduire l'effort manuel d'un SOC.

Un SOC traite des flux à fort volume et sensibles au temps : tri d'alertes, réponse au phishing, suivi de vulnérabilités, enrichissement de renseignement sur la menace. Ce sont exactement les tâches qu'un outil d'automatisation absorbe bien.

### 5.2 n8n en SecOps

n8n est utilisé en contexte SecOps pour automatiser détection, réponse et enrichissement à travers les SIEM et les plateformes de threat intelligence. Exemples de workflows réels que je peux construire :

- **Triage de phishing** : un email signalé déclenche un workflow qui extrait l'URL, l'envoie à un service d'analyse (VirusTotal, urlscan), demande à un LLM de classer le verdict, et ouvre un ticket si la menace est confirmée.
- **Enrichissement d'IOC** : une IP ou un hash issu d'une alerte SIEM est croisé automatiquement avec des bases de réputation, puis le résultat est réinjecté dans l'alerte.
- **Threat intelligence automatisée** : collecte de flux de renseignement, déduplication, résumé par IA, diffusion à l'équipe.

### 5.3 La limite : n8n n'est pas un vrai SOAR

C'est un point que je dois garder clair. n8n est une plateforme d'automatisation généraliste. Il lui manque des fonctions natives de SOAR : pas de case management intégré, pas de corrélation d'alertes native, pas de profilage comportemental d'entités (UEBA).

Face à lui, deux outils orientés sécurité :

- **Tines** : plateforme no-code purpose-built pour les équipes sécurité. Fonctions natives de triage d'alertes, playbooks de réponse à incident, intégrations SIEM/EDR/threat intel. Meilleur choix quand je veux un vrai SOAR clé en main.
- **Shuffle** : SOAR open-source. Il automatise les tâches répétitives de sécurité, orchestre les workflows de réponse, et intègre les outils de sécurité pour accélérer détection et remédiation.

Mon arbitrage : pour de l'enrichissement et de l'automatisation flexible à moindre coût, n8n. Pour un SOC structuré qui a besoin de case management et de playbooks normalisés, un SOAR dédié (Tines en commercial, Shuffle en open-source).

---

## 6. Builder : anatomie d'un workflow de triage de phishing

Pour ancrer la théorie, je décris un workflow type, étape par étape, tel que je le monterais dans n8n.

1. **Trigger Webhook** : une boîte mail de signalement (phishing@monentreprise) transmet l'email à une URL n8n. Le webhook démarre le workflow.
2. **Node Code / Extract** : je parse l'email, j'extrais les URLs, les pièces jointes et l'expéditeur.
3. **Node HTTP Request vers urlscan/VirusTotal** : j'envoie chaque URL à analyser et je récupère un score de réputation.
4. **Node AI Agent** : je passe le contexte (expéditeur, contenu, scores) à un LLM avec une consigne de classification : légitime, suspect, malveillant. L'IA gère les cas ambigus que des règles figées rateraient.
5. **Node IF** : si le verdict est malveillant, je continue la branche de réponse. Sinon, j'archive.
6. **Node Action** : ouverture d'un ticket (Jira, TheHive), notification de l'équipe (Slack), et éventuellement mise en quarantaine via l'API de la messagerie.

Ce qui rend ce workflow intéressant en cyber : l'IA n'est pas décorative. Elle absorbe la zone grise du triage, là où un simple filtre de règles génère trop de faux positifs ou de faux négatifs.

---

## 7. Sécuriser n8n lui-même (durcissement)

Section critique pour moi. Quand j'automatise la sécurité, l'outil d'automatisation devient une cible de très haute valeur.

### 7.1 La menace : n8n est un agrégateur de credentials

Par conception, n8n stocke du matériel d'authentification pour chaque service connecté : clés API, tokens OAuth, chaînes de connexion à des bases, identifiants SMTP, secrets de webhook. Une instance qui fait tourner 20 workflows peut détenir les credentials de Stripe, HubSpot, PostgreSQL, SendGrid, Slack, Google et une douzaine d'autres. Si je compromets l'instance n8n, j'obtiens les clés de tous ces systèmes d'un coup.

Cela fait de n8n une cible à fort effet de levier. Le durcissement n'est pas optionnel.

### 7.2 La checklist de durcissement

**Clé de chiffrement (le piège le plus courant)** : je dois définir une variable `N8N_ENCRYPTION_KEY` stable et la stocker en lieu sûr. Si je déploie n8n sans la fixer, n8n utilise une clé par défaut publiquement connue. Mes credentials sont alors chiffrés avec une valeur connue de tous, ce qui équivaut à une absence de chiffrement. Correctif : fixer une vraie clé, puis ressaisir tous les credentials dans l'UI pour les rechiffrer.

**Reverse proxy et HTTPS** : je place n8n derrière un reverse proxy (Caddy, Traefik ou Nginx), je n'expose que les ports 80 et 443, et j'impose HTTPS via Let's Encrypt. Aucune raison légitime de faire tourner n8n en HTTP non chiffré en production. Caddy gère les certificats automatiquement, c'est le plus simple pour un petit setup.

**Sécurité des webhooks** : une URL de webhook est publique par nature. J'impose HTTPS (beaucoup de services comme Stripe ou GitHub refusent d'envoyer vers du HTTP). Je vérifie systématiquement la signature des requêtes pour ne traiter que les sources de confiance. Je rejette toute charge utile qui échoue la validation avant qu'elle n'atteigne le workflow. J'ajoute du rate limiting (un point de départ raisonnable : 60 requêtes par minute par IP sur les chemins de webhook).

**Gestion des credentials** : quand le service le permet, je préfère OAuth2 aux clés API statiques. Les tokens OAuth sont scopés (je n'accorde que les permissions nécessaires), limités dans le temps (expiration et refresh automatiques) et révocables. Principe transversal : least privilege, je n'accorde à chaque workflow que les permissions strictement requises.

**Isolation réseau** : l'instance n8n ne devrait pas être joignable librement depuis Internet au-delà de ce qui est nécessaire. Authentification forte sur l'UI, segmentation réseau, journalisation des accès.

### 7.3 Le double regard

Je retiens cette dualité comme grille de lecture permanente : la même plateforme me sert d'arme défensive (j'automatise la réponse) et de surface d'attaque (elle concentre des accès). En tant qu'apprenant cyber, savoir construire le workflow ne suffit pas. Je dois aussi savoir l'attaquer mentalement pour le défendre.

---

## 8. Bonnes pratiques et pièges

**Idempotence** : je conçois mes workflows pour qu'une réexécution ne crée pas de doublons ni d'effets de bord. Un workflow rejoué doit produire un état cohérent.

**Gestion d'erreur** : je branche des error workflows. Une automatisation qui échoue en silence est pire qu'une absence d'automatisation, parce que je crois être couvert.

**Secrets hors du workflow** : je ne mets jamais une clé API en dur dans un nœud. J'utilise le système de credentials chiffrés.

**Observabilité** : je veux des logs d'exécution et des alertes sur échec. En cyber, l'audit trail est aussi une exigence de conformité.

**Coût caché du LLM** : chaque appel à un modèle a un coût en argent et en latence. Je n'invoque l'IA que là où la décision est réellement ambiguë, pas pour ce qu'une règle simple traite.

**Ne pas confondre démo et production** : un workflow qui marche sur un cas de test n'est pas durci. Gestion d'erreur, sécurité, idempotence et observabilité font la différence.

---

## 9. Glossaire

**Fair-code** : modèle de licence ni totalement open-source ni totalement propriétaire, qui autorise un usage interne libre mais restreint la revente.

**LangChain** : framework de construction d'applications à base de LLM (agents, mémoire, outils, RAG). n8n l'encapsule dans ses nœuds IA.

**RAG (Retrieval Augmented Generation)** : technique qui injecte des documents récupérés (souvent via une base vectorielle) dans le prompt d'un LLM pour ancrer ses réponses sur mes données.

**Agent IA** : système où un LLM décide lui-même des actions à enchaîner en utilisant des outils, plutôt que de suivre un script figé.

**SOAR** : Security Orchestration, Automation and Response. Catégorie d'outils d'orchestration de la sécurité.

**SIEM** : Security Information and Event Management. Plateforme de centralisation et corrélation des logs de sécurité.

**IOC** : Indicator of Compromise. Donnée observable (IP, hash, domaine) signalant une compromission possible.

**MTTR** : Mean Time To Respond. Délai moyen de réponse à un incident, métrique clé qu'on cherche à réduire.

**Webhook** : URL qui reçoit des événements poussés par un service externe, et déclenche un workflow.

**Idempotence** : propriété d'une opération qui produit le même résultat qu'elle soit exécutée une ou plusieurs fois.

---

## 10. Sources

- [n8n AI Agent node documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/)
- [n8n Advanced AI Documentation](https://docs.n8n.io/advanced-ai/)
- [n8n GitHub (fair-code, 400+ intégrations)](https://github.com/n8n-io/n8n)
- [Build AI Agents with n8n: Complete 2026 Guide (Strapi)](https://strapi.io/blog/build-ai-agents-n8n)
- [n8n 70+ AI Nodes (Digital Applied)](https://www.digitalapplied.com/blog/n8n-70-ai-nodes-langchain-agent-workflows-open-source)
- [n8n vs Make vs Zapier (Digidop)](https://www.digidop.com/blog/n8n-vs-make-vs-zapier)
- [n8n Alternatives (IntuitionLabs)](https://intuitionlabs.ai/articles/n8n-alternatives-workflow-automation)
- [Sustainable Use License (n8n Docs)](https://docs.n8n.io/sustainable-use-license/)
- [n8n Security Hardening Checklist (MassiveGRID)](https://massivegrid.com/blog/n8n-security-hardening-checklist/)
- [Best Practices for Self-Hosting n8n 2026 (Sliplane)](https://sliplane.io/blog/best-practices-for-self-hosting-n8n)
- [n8n vs Tines (Lowcode Agency)](https://www.lowcode.agency/blog/n8n-vs-tines)
- [SOC-CERT: Automated Threat Intelligence with n8n & AI (DEV)](https://dev.to/joupify/soc-cert-automated-threat-intelligence-system-with-n8n-ai-5722)
- [Security automation guide for SOC teams (Tines)](https://www.tines.com/blog/security-automation/)
- [Top Open Source SOAR Tools (AIMultiple)](https://aimultiple.com/open-source-soar)
- [What is SOAR? (Microsoft Security)](https://www.microsoft.com/en-us/security/business/security-101/what-is-soar)
