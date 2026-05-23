# Scaling et Docker Swarm : orchestrer des applications distribuées

> Notes personnelles — Module Web Security (Jedha Fullstack)

---

## La logique globale avant tout

Quand une application reçoit soudain dix fois plus de trafic que prévu, deux chemins s'offrent à moi :

**Vertical scaling (monter en puissance)** : remplacer le serveur par un plus puissant. Plus de CPU, plus de RAM. Simple en théorie, mais il y a une limite physique : pas de serveur infini dans le datacentre.

**Horizontal scaling (augmenter le nombre de machines)** : au lieu d'une grosse machine, utiliser plusieurs petites machines qui partagent le travail. Conceptuellement sans limite : je peux toujours rajouter des serveurs.

Le problème c'est que distribuer une application sur plusieurs machines crée de nouveaux défis. C'est là qu'intervient l'orchestration.

---

## Les trois défis fondamentaux du scaling

### Défi 1 : état et synchronisation

Quand une requête arrive sur le serveur 1 et une autre sur le serveur 2, comment partagent-elles les données ?

**Services stateless** (sans état) : chaque requête est indépendante. Exemple, un serveur Nginx qui sert une page HTML. Peu importe quel serveur traite la requête, la réponse est la même. Ces services sont faciles à scaler horizontalement.

**Services stateful** (avec état) : l'historique des requêtes précédentes compte. Exemple, une base de données Redis. Si je fais deux requêtes sur deux serveurs différents, comment gardent-elles la même vue des données ? Là c'est compliqué. Scaler horizontalement une base de données est un problème difficile que je ne résous pas avec du bricolage.

**La bonne pratique :** faire mes services applicatifs stateless, mettre l'état dans une base de données centralisée, et scaler la base de données de manière spécialisée.

### Défi 2 : haute disponibilité et résilience

**Haute disponibilité** : si un serveur crash, mon application continue de fonctionner avec les autres serveurs.

**Résilience** : l'application non seulement continue, mais se *répare automatiquement*. Un serveur tombe ? L'orchestrateur le remplace automatiquement.

Sans orchestration, si un serveur tombe, quelqu'un doit s'en apercevoir, redémarrer le service, vérifier que tout marche. Plusieurs minutes d'indisponibilité.

Avec une bonne orchestration, ça prend secondes et c'est automatique.

### Défi 3 : découverte de services et load balancing

Quand j'ai 3 serveurs web, comment le trafic est-il réparti entre eux ? Comment un service sait-il comment parler à un autre si les adresses IP changent constamment (à cause du scaling, des défaillances) ?

L'orchestrateur gère ça : il crée un nom DNS interne pour chaque service, et route automatiquement le trafic vers les instances qui fonctionnent.

---

## Le choix de l'orchestrateur : Swarm vs Kubernetes

Je dois faire un choix. Les deux outils résoudent les mêmes problèmes mais avec des philosophies différentes.

### Kubernetes (la symphonie complète)

Kubernetes est *très* puissant et *très* complet. C'est comme une orchestre symphonique : il y a un outil spécialisé pour chaque cas d'usage. Mais apprendre à le maîtriser prend du temps.

**Forces :**
* Peut scaler à des centaines de milliers de conteneurs
* Écosystème gigantesque (ingress, service mesh, operators...)
* Standard de l'industrie pour les gros déploiements

**Faiblesses :**
* Courbe d'apprentissage très raide
* YAML ennuyant à l'excès
* Overkill pour les petites équipes

### Docker Swarm (la chambre à musique)

Swarm est plus petit, plus accessible. C'est une extension naturelle de Docker que je connais déjà.

**Forces :**
* Facile à apprendre si je maîtrise Docker
* Zéro apprentissage de nouvelles commandes (juste `docker service` au lieu de `docker run`)
* Suffisant pour 95% des cas d'usage en startup
* Intégré à Docker, rien à installer

**Faiblesses :**
* Moins de features avancées
* Communauté plus petite que Kubernetes
* Moins adapté aux déploiements massifs

**Pour ma situation :** Swarm c'est parfait. Je comprends Docker, je vais pouvoir montrer à des clients comment orchestrer des conteneurs sans surcharger mon discours avec Kubernetes.

---

## Docker Swarm : les concepts clés

### Le passage de containers à services

Avant Swarm, je pense en conteneurs individuels :
```
docker run -d nginx
```

Avec Swarm, je pense en services (descriptions déclaratives) :
```
docker service create --replicas 3 nginx
```

Je dis "je veux 3 instances de nginx qui tournent quelque part dans mon cluster". Swarm gère lequel, où, comment. Je ne spécifie pas.

### Manager vs Worker

**Nodes** : instances Docker qui participent au cluster

**Manager nodes** : le cerveau du cluster
* Maintiennent l'état du cluster
* Prennent les décisions (scheduling)
* Exposent l'API
* Utilisent l'algorithme Raft pour rester synchronisés même si certains tombent

**Worker nodes** : les muscles
* Exécutent les conteneurs
* Pas de prise de décision
* Reçoivent des ordres des managers

Bonne pratique : avoir 3 ou 5 managers pour la résilience. Si j'en ai 5 et que 2 tombent, les 3 restants continuent de fonctionner. (N/2-1 managers peuvent tomber sans bloquer le cluster.)

### Tasks et replicas

**Task** : l'unité d'exécution. Contient un conteneur et les instructions pour le lancer. Une fois assignée à un nœud, elle y reste (les tasks ne migrent pas).

**Replicas** : le nombre d'instances d'un service que je veux voir tourner. Si j'ai 3 replicas et qu'une task tombe, Swarm la redémarre.

### Overlay networks

Les conteneurs sur un cluster Swarm ne sont pas sur le même réseau physique. Mais Swarm crée un réseau virtuel qui spanning tous les nœuds physiques. Pour les conteneurs, c'est comme s'ils étaient sur le même LAN.

Service discovery : chaque service a un nom DNS interne. Les conteneurs parlent par nom, pas par IP. L'orchestrateur route automatiquement.

### Ingress routing mesh

Quand je publie un port pour un service (ex : port 8000 pour le web), ce port devient accessible sur *tous* les nœuds du cluster, même ceux qui n'exécutent pas le service.

La requête arrive sur n'importe quel nœud, le routing mesh la redirige vers une instance du service qui fonctionne. Load balancing automatique.

---

## Démonstration pratique : le cluster Yodapp

J'ai suivi la démo du cours avec trois VMs (manager1, worker1, worker2) et une app Flask simple qui retourne des citations Yoda stockées dans Redis.

### Setup du cluster

```bash
# Sur manager1 : initialiser le swarm
MANAGER_IP=$(hostname -I | awk '{print $1}')
docker swarm init --advertise-addr $MANAGER_IP

# Sortie : un token pour que les workers rejoignent
# docker swarm join --token SWMTKN-1-... <IP>:2377
```

Sur worker1 et worker2, je copie la commande de join et je l'exécute. Ça les ajoute au cluster.

```bash
# Vérifier l'état du cluster
docker node ls

# Résultat :
# manager1  Ready  Active  Leader
# worker1   Ready  Active  
# worker2   Ready  Active
```

### Créer un registry local

Avec plusieurs nœuds, je dois un moyen de distribuer les images. Un registry local est plus rapide et plus privé que Docker Hub.

```bash
# Sur manager1 : créer un service registry
docker service create --name registry --publish 5000:5000 registry:2

# Ça crée un registre accessible sur localhost:5000 de n'importe quel nœud
```

### Builder et déployer l'app

```bash
# Construire l'image localement
docker compose build

# La pousser vers le registry local
docker compose push

# Déployer en tant que stack (c'est comme docker compose up, mais pour Swarm)
docker stack deploy -c docker-compose.yml wisdom
```

Le fichier compose a quelques additions pour Swarm :
```yaml
services:
  web:
    image: 127.0.0.1:5000/yoda-wisdom
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
```

La section `deploy` dit à Swarm : "je veux 1 replica de ce service, et redémarre-le s'il échoue".

### Scaler l'app

```bash
# Je veux 3 instances du web service
docker service update --replicas=3 wisdom_web

# Swarm lance automatiquement 2 nouvelles instances sur les nœuds disponibles
```

Ensuite je peux voir où elles tournent :
```bash
docker stack ps wisdom

# Résultat :
# wisdom_web.1  worker1  Running
# wisdom_web.2  worker2  Running
# wisdom_web.3  manager1 Running
```

Le load balancing fonctionne : je fais plusieurs requêtes sur port 8000, elles sont distribuées entre les 3 instances.

---

## Les cas de défaillance et l'auto-healing

Swarm est conçu pour la résilience. Voici ce qui se passe quand un nœud tombe :

### Scénario 1 : un worker tombe

Worker1 s'arrête. Ses tasks sont assignées à "Rejected" (plus de nœud pour les exécuter).

Swarm détecte que wisdom_web.1 (qui était sur worker1) n'est plus en état "Desired" donc elle le redéploie sur un autre nœud (worker2 ou manager1).

Résultat : les 3 replicas tournent toujours. Le client ne remarque rien.

### Scénario 2 : un manager tombe

Si j'ai 3 managers et que 1 tombe, les 2 restants continuent de fonctionner. Raft s'assure que les décisions restent cohérentes.

Si j'ai seulement 1 manager et qu'il tombe, le cluster continue d'exécuter les services mais les managers ne peuvent pas en créer de nouveaux ni en modifier. L'orchestration gèle.

### Scénario 3 : un conteneur crash

Un conteneur wisdom_web.1 crash (bug dans le code). Swarm voit que la task est mortes, il en crée une nouvelle du même service.

Grâce à `restart_policy: on-failure`, le conteneur se relance automatiquement.

Je gagne :
* pas de service dégradé pour l'utilisateur
* correction automatique sans intervention humaine
* alertes (qui je configure avec le monitoring)

---

## Les configurations avancées pour la production

### Contraintes de placement

Je peux dire où un service doit tourner :

```bash
# Redis doit toujours tourner sur worker2 (pour avoir des données locales stables)
docker service update --constraint-add "node.hostname==worker2" wisdom_redis

# Les replicas web ne doivent PAS tourner sur worker2 (séparation web/db)
docker service update --constraint-add "node.hostname!=worker2" wisdom_web
```

### Limites de ressources

Empêcher un service de monopoliser les ressources du nœud :

```bash
docker service update \
  --limit-cpu 0.5 \
  --limit-memory 256M \
  --reserve-cpu 0.1 \
  --reserve-memory 128M \
  wisdom_web
```

* `--limit-*` : maximum que ce service peut consommer
* `--reserve-*` : minimum garanti pour ce service

### Health checks

Swarm peut vérifier que mes conteneurs sont vraiment vivants :

```bash
docker service update \
  --health-cmd "curl -f http://localhost:5000 || exit 1" \
  --health-interval 5s \
  --health-retries 3 \
  --health-timeout 2s \
  --health-start-period 5s \
  wisdom_web
```

Si la commande échoue 3 fois de suite, le conteneur est marqué comme unhealthy et Swarm le redémarre.

### Secrets pour les données sensibles

Ne jamais mettre les passwords ou API keys dans les variables d'environnement visibles.

```bash
# Créer un secret
echo "ma_cle_secrete" | docker secret create api_key -

# L'ajouter à un service
docker service update \
  --secret-add source=api_key,target=/run/secrets/api_key \
  wisdom_web
```

Le secret est :
* chiffré au repos
* distribué seulement aux conteneurs qui en ont besoin
* monté dans `/run/secrets/` (accessible mais protégé)
* jamais écrit sur disque

### Zero-downtime updates

Je veux déployer une nouvelle version sans interruption de service :

```bash
# Étape 1 : builder et pousser la nouvelle image
docker compose build
docker compose push

# Étape 2 : mettre à jour le service
docker service update --image 127.0.0.1:5000/yoda-wisdom:v2 wisdom_web
```

Swarm gère automatiquement le rolling update :
1. Arrête un conteneur (wisdom_web.1)
2. Lance un nouveau avec la nouvelle image
3. Attend qu'il soit healthy
4. Passe au suivant (wisdom_web.2, etc.)

À aucun moment tous les conteneurs ne sont arrêtés. L'app reste disponible.

Je peux customiser la stratégie :

```bash
docker service update \
  --update-parallelism 1 \
  --update-delay 30s \
  --update-failure-action rollback \
  --update-order start-first \
  wisdom_web
```

* `--update-parallelism 1` : un seul conteneur à la fois
* `--update-delay 30s` : attendre 30s entre les mises à jour (le temps de vérifier que c'est stable)
* `--update-failure-action rollback` : si ça échoue, revenir à l'ancienne version
* `--update-order start-first` : démarrer le nouveau avant d'arrêter l'ancien (zéro downtime garanti)

---

## Monitoring et observabilité

Swarm n'a pas de monitoring intégré comme Kubernetes. Je dois le mettre en place.

### Logs des services

```bash
# Voir les logs d'un service (toutes les instances)
docker service logs wisdom_web

# Suivre en temps réel
docker service logs --follow wisdom_web

# Les 100 dernières lignes avec timestamp
docker service logs --tail 100 --timestamps wisdom_web
```

### Métriques basiques

```bash
# Voir les stats de tous les conteneurs sur ce nœud
docker stats

# Mais ça ne montre que le nœud local, pas le cluster entier
```

### Stack de monitoring complet

Pour monitorer un cluster entier, je déploie une stack avec :

* **Prometheus** : scrape les métriques et les stocke
* **Node Exporter** : fournit les métriques du nœud (CPU, RAM, disque)
* **cAdvisor** : fournit les métriques des conteneurs
* **Grafana** : dashboard de visualisation

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    deploy:
      placement:
        constraints:
          - node.role == manager

  node-exporter:
    image: prom/node-exporter:latest
    deploy:
      mode: global  # Tourne sur tous les nœuds

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    deploy:
      placement:
        constraints:
          - node.role == manager
```

Déployer la stack :
```bash
docker stack deploy -c monitoring-stack.yaml monitoring
```

Puis accéder à Prometheus sur `http://<manager_ip>:9090` et Grafana sur `http://<manager_ip>:3000`.

---

## Sécuriser le cluster

### Communication chiffrée

Swarm chiffre déjà le trafic du control plane (entre managers) en TLS automatique.

Pour les services, je peux créer des overlay networks chiffrés :

```bash
# Créer un réseau chiffré
docker network create --driver overlay --opt encrypted wisdom-net

# Utiliser ce réseau pour les services
docker service create --network wisdom-net mon-service
```

### Isoler les données sensibles

Utiliser les secrets (déjà couvert plus haut), pas de variables d'environnement.

### Limiter l'accès au Docker daemon

Le socket Docker (`/var/run/docker.sock`) est la clé root du système. Ne jamais l'exposer dans un conteneur sans vraie raison.

```bash
# Dangereux : ne pas faire ça
docker run -v /var/run/docker.sock:/var/run/docker.sock ...
```

### Audit et logging

Activer le logging pour tracker qui fait quoi sur le cluster :

```bash
# Voir les logs du daemon Docker
docker service logs --timestamps wisdom_web
```

---

## Cas d'usage réels et trade-offs

### Quand utiliser Swarm

* Équipe petite à moyenne
* Déploiement simple : 10-100 nœuds max
* Stack homogène (Docker partout)
* Je dois montrer au client que ça marche sans surcharger avec Kubernetes

### Quand penser à Kubernetes

* Besoin de scaler à 100+ nœuds
* Workloads hétérogènes (pas juste Docker)
* Besoin de service mesh (Istio), d'ingress sophistiqué
* Organisation déjà sur Kubernetes
* Temps disponible pour l'apprentissage

**Mon position pour le GRC/pre-sales :** connaître Swarm c'est intelligent. Ça montre que je peux orchestrer, que je comprends les concepts distribués, mais que j'évalue les vrais besoins du client plutôt que de proposer Kubernetes par défaut. C'est exactement le profil GRC.

---

## Commandes essentielles (aide-mémoire)

### Gestion du cluster

```bash
docker swarm init --advertise-addr <IP>         # Initialiser
docker swarm join --token <TOKEN> <IP>:2377     # Rejoindre
docker node ls                                  # Lister les nœuds
docker node inspect <NODE>                      # Détails d'un nœud
docker swarm leave                              # Quitter (worker)
docker swarm leave --force                      # Quitter (manager)
```

### Services

```bash
docker service create --name <NAME> <IMAGE>           # Créer
docker service ls                                     # Lister
docker service ps <SERVICE>                           # Voir les tasks
docker service logs <SERVICE>                         # Logs
docker service update --replicas <N> <SERVICE>        # Scaler
docker service update --image <NEW_IMAGE> <SERVICE>   # Update
docker service rm <SERVICE>                           # Supprimer
```

### Stacks

```bash
docker stack deploy -c docker-compose.yml <STACK_NAME>  # Déployer
docker stack ls                                         # Lister
docker stack ps <STACK>                                 # Voir les tasks
docker stack services <STACK>                           # Lister les services
docker stack rm <STACK>                                 # Supprimer
```

### Secrets

```bash
echo "secret" | docker secret create <NAME> -          # Créer
docker secret ls                                       # Lister
docker secret rm <NAME>                                # Supprimer
docker service update --secret-add source=<NAME> ... # Ajouter à un service
```

### Networks

```bash
docker network create --driver overlay <NAME>          # Créer overlay
docker network ls                                      # Lister
docker network inspect <NAME>                          # Détails
```

---

## Ce qu'il faut retenir

**Scaling horizontalement** : au lieu d'une grosse machine, plusieurs petites. Ça demande une orchestration.

**Haute disponibilité + résilience** : Swarm remplace les conteneurs morts automatiquement, sans que j'intervienne.

**Services stateless** : faciles à scaler horizontalement. L'état va dans une base de données.

**Swarm vs Kubernetes** : Swarm pour 80% des startups. Kubernetes quand tu as 100+ nœuds ou des besoins très spécialisés.

**Manager nodes** : le cerveau. 3 ou 5 pour la résilience.

**Worker nodes** : les muscles. Tournent les conteneurs.

**Overlay networks** : abstraient le réseau physique. Les services parlent par nom DNS interne.

**Ingress routing mesh** : distribue le trafic automatiquement à toutes les instances d'un service.

**Rolling updates** : déployer une nouvelle version sans downtime. Swarm gère l'orchestration.

**Secrets** : pour les passwords et clés API. Chiffrés et distribués.

**Monitoring** : Prometheus + Grafana pour une visibilité complète du cluster.

---

## Ressources

### Documentation officielle

* [Docker Swarm Documentation](https://docs.docker.com/engine/swarm/) — référence complète
* [Docker Stack Deploy](https://docs.docker.com/engine/reference/commandline/stack_deploy/) — déployer des stacks
* [Docker Service Update](https://docs.docker.com/engine/reference/commandline/service_update/) — mettre à jour des services
* [Secrets Documentation](https://docs.docker.com/engine/swarm/secrets/) — gestion des secrets

### Apprentissage et pratique

* [TryHackMe — Docker and Kubernetes](https://tryhackme.com/room/dockerandkubernetes) — pratique en contexte
* [Play with Docker Swarm](https://labs.play-with-docker.com) — environnement gratuit pour tester
* [Docker Swarm Tutorial](https://docs.docker.com/engine/swarm/swarm-tutorial/) — guide complet avec démonstration

### Monitoring

* [Prometheus Documentation](https://prometheus.io/docs/) — scraping et stockage de métriques
* [Grafana Documentation](https://grafana.com/docs/) — dashboards et alertes
* [Node Exporter](https://github.com/prometheus/node_exporter) — métriques système

### Comparaisons et décisions

* [Kubernetes vs Docker Swarm](https://kubernetes.io/docs/setup/production-environment/) — guide officiel Kubernetes
* [When to use Docker Swarm vs Kubernetes](https://www.docker.com/blog/docker-swarm-vs-kubernetes/) — analyse des trade-offs
* [Docker Swarm for Small Teams](https://github.com/awesome-docker/awesome-docker#container-orchestration) — ressources communautaires

### Infrastructure as Code

* [Docker Compose for Swarm](https://docs.docker.com/compose/compose-file/compose-file-v3/) — structure des compose files pour Swarm
* [SwarmKit](https://github.com/moby/swarmkit) — la couche d'orchestration sous-jacente

### Sécurité

* [OWASP Container Security](https://owasp.org/www-project-container-security/) — bonnes pratiques
* [Docker Security Best Practices](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) — cheat sheet OWASP
* [Secrets Management](https://docs.docker.com/engine/swarm/secrets/) — sécuriser les données sensibles

### Cas d'usage réels

* [Running Stateful Applications in Docker Swarm](https://docs.docker.com/engine/swarm/services/) — architectures avec état
* [High Availability with Docker Swarm](https://github.com/awesome-docker/awesome-docker) — patterns HA
* [Monitoring Docker Swarm](https://docs.docker.com/engine/swarm/how-swarm-mode-works/pki/) — observabilité complète

---

*Notes personnelles — Jedha Fullstack Cybersécurité — Module Scaling & Docker Swarm*
*Sources : cours Jedha, Docker Documentation officielle, expériences de déploiement*
