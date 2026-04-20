---
layout: section
---

# Bloc 14
## Diagnostic et tolérance de panne

<!--
CONTEXTE ET INTRODUCTION À RACONTER :

Nous arrivons au bloc final, celui qui révèle la vraie valeur d'un orchestrateur. Jusqu'ici on a construit, déployé, configuré. Maintenant on va CASSER, volontairement, pour voir ce qui se passe. C'est contre-intuitif pédagogiquement, mais c'est la meilleure manière de comprendre la résilience.

Histoire à raconter pour introduire :
"En 2011, Netflix a publié un outil appelé Chaos Monkey. Son rôle ? Tuer aléatoirement des serveurs en production, en plein jour ouvré. L'idée est radicale : si ton système ne survit pas à une panne planifiée, il ne survivra pas à une panne réelle qui, elle, arrivera toujours à 3h du matin un dimanche. Aujourd'hui on va faire notre mini Chaos Monkey sur notre cluster Swarm."

Pourquoi ce bloc est crucial :
- Un cluster qui n'a jamais été cassé n'est pas un cluster fiable.
- En entretien d'embauche, savoir DIAGNOSTIQUER vaut plus que savoir déployer. Tout le monde sait déployer avec une doc, peu savent débugger une prod qui brûle.
- Le réflexe "je regarde les logs et les tasks" doit devenir automatique.

Objectifs de ce bloc (à annoncer) :
- Connaître le panel des commandes de diagnostic.
- Lire et filtrer des logs agrégés.
- Provoquer une panne et observer le comportement du cluster.
- Comprendre ce que Swarm fait, et ce qu'il NE fait PAS automatiquement.

Acronymes à définir dès le début :
- Swarm = mode d'orchestration natif de Docker (ici on parle du mode "Swarm classique" intégré à Docker Engine depuis 1.12).
- VM = Virtual Machine, machine virtuelle (ici nos nœuds manager, worker1, worker2 tournent sur Multipass).
- Task = instance concrète d'un service (un conteneur tournant, associé à un service).

Minutage de la slide de section : 30 secondes.
Durée totale estimée du bloc : 35 minutes.

-->

---

# Commandes de diagnostic essentielles

| Commande                              | Usage                              |
|---------------------------------------|------------------------------------|
| `docker node ls`                      | Santé des nœuds                    |
| `docker service ls`                   | Liste des services                 |
| `docker service ps <svc>`             | Tasks d'un service                 |
| `docker service logs <svc>`           | Logs agrégés                       |
| `docker service inspect <svc>`        | Config complète                    |
| `docker stack ps <stack>`             | Tasks d'une stack                  |

<!--
CONTEXTE À RACONTER (au-delà de la lecture du tableau) :

Ces six commandes couvrent 90% du diagnostic quotidien. Les apprendre par cœur est un investissement rentable : dans une crise de production, on n'a pas le temps de relire la doc. L'ordre de consultation mentale d'un admin expérimenté est quasi toujours le même :

1. "Mes nœuds sont-ils vivants ?" → docker node ls
2. "Mes services tournent-ils tous ?" → docker service ls
3. "Les tasks sont-elles bien placées ?" → docker service ps
4. "Que dit l'application ?" → docker service logs
5. "Ma config est-elle correcte ?" → docker service inspect
6. "Vue d'ensemble de ma stack ?" → docker stack ps

Acronymes :
- CLI = Command Line Interface, interface en ligne de commande.
- svc = abréviation de "service", utilisée comme placeholder dans les exemples.
- ls = "list", convention Unix pour "lister".
- ps = "process status", liste les processus (ici les tasks).

Raccourcis et astuces indispensables :
- --no-trunc : affiche les messages complets. Par défaut, Docker tronque à ~50 caractères, et la VRAIE erreur est souvent dans la partie coupée.
- --filter ou -f : filtrer (ex: -f desired-state=running pour ne voir que les tasks actives).
- --format : sortie personnalisée avec des templates Go (utile pour scripter).

Analogie : c'est la "trousse à outils" de l'admin. Comme un mécanicien a ses clés, un admin Swarm a ses commandes. Un mécanicien qui cherche sa clé de 12 pendant qu'un moteur fume, c'est un moteur perdu. Pareil en prod : on ne cherche pas ses commandes pendant la crise.

Anecdote vécue à partager : un dev passait 2 heures à ne pas comprendre pourquoi son service "redémarrait tout le temps". En fait, la vraie erreur disait "image pull rate limit exceeded" mais elle était tronquée à "image pull rate limi". Avec --no-trunc, diagnostic en 30 secondes.

Erreur fréquente : confondre "docker ps" (tasks du nœud local seulement) et "docker service ps" (toutes les tasks du cluster). Sur un manager, "docker ps" ne montre PAS les conteneurs qui tournent sur les workers.

Questions à poser à l'oral (AVEC RÉPONSES) :
- Q : "Comment voir les logs des 5 dernières minutes seulement ?"
  R : docker service logs --since 5m <svc>
- Q : "Comment filtrer les tasks échouées d'un service ?"
  R : docker service ps <svc> -f desired-state=shutdown (ou --filter)
- Q : "Quelle différence entre 'docker service ls' et 'docker stack ps' ?"
  R : service ls = liste les services (vue par service), stack ps = liste les tasks d'une stack (vue par conteneur).

Minutage : 5 minutes.
-->

---

# `docker service logs` en détail

```bash
# Logs agrégés du service (toutes les tasks)
docker service logs infra_whoami

# Suivi en direct
docker service logs -f infra_whoami

# Depuis 10 minutes
docker service logs --since 10m infra_whoami

# Les 50 dernières lignes
docker service logs --tail 50 infra_whoami
```

<!--
CONTEXTE À RACONTER :

Raconter cette histoire pour introduire : "En développement local, on lit les logs en regardant son terminal. En production avec 3 nœuds et 5 réplicas du même service, les logs sont éparpillés sur 5 conteneurs différents, sur 3 machines différentes. Sans agrégation, il faudrait se connecter en SSH sur chaque nœud, trouver le bon conteneur, tailer le bon fichier. Impossible. docker service logs règle ce problème en une seule commande : il va chercher les logs sur tous les nœuds et les affiche de manière unifiée."

C'est magique, mais ça a un coût : la commande parle à tous les daemons Docker du cluster via l'API. Sur un gros cluster, elle peut être lente. D'où l'intérêt de --tail et --since pour ne pas tout ramener.

Explication ligne par ligne :
- Ligne 2 : logs de toutes les tasks du service, préfixés par l'ID du conteneur. Chaque ligne commence par quelque chose comme "infra_whoami.1.abc123@worker2 | ...", ce qui permet d'identifier la source.
- Ligne 5 : option -f pour "follow", équivalent du "tail -f" Unix. Le terminal reste ouvert et affiche les nouvelles lignes en temps réel. Ctrl+C pour quitter.
- Ligne 8 : --since accepte des durées (10m, 2h, 3d) ou des timestamps ISO (2026-04-19T10:00:00). Très utile pour cibler une fenêtre d'incident.
- Ligne 11 : --tail 50 = les 50 dernières lignes. Peut se combiner avec -f pour démarrer depuis les 50 dernières puis suivre.

Combinaisons fréquentes à montrer :
- docker service logs -f --tail 20 infra_whoami
  → "Montre-moi les 20 dernières lignes et reste en suivi"
- docker service logs --since 1h --tail 100 infra_whoami
  → "Les 100 dernières lignes, mais pas plus vieilles qu'une heure"

Points d'attention :
- Les logs sont agrégés mais préfixés : on peut distinguer quelle task a écrit quoi (utile pour voir si UNE seule task plante ou TOUTES).
- En production, les logs sont centralisés par un agent (Fluentd, Filebeat, Vector) qui les pousse vers un système d'indexation (Elasticsearch, Loki, Splunk). docker service logs reste une solution de dépannage "à chaud" mais pas une solution de monitoring long terme.
- Les logs rotatent selon le driver de log Docker (json-file par défaut, avec max-size et max-file à configurer pour éviter de remplir le disque).

Acronymes à définir :
- tail = "queue" en anglais, désigne les dernières lignes d'un fichier par convention Unix.
- ELK = Elasticsearch + Logstash + Kibana, stack classique d'agrégation de logs.
- Loki = système d'agrégation de logs de Grafana Labs, plus léger qu'ELK.

Analogie concrète : docker service logs, c'est comme brancher un seul micro sur un orchestre entier plutôt que poser un micro devant chaque musicien. On entend tout, chaque instrument est identifiable au timbre (préfixe task), mais on n'a qu'un seul câble à gérer.

Erreur fréquente 1 : utiliser "docker logs <container_id>" au lieu de "docker service logs <service>". La commande "docker logs" ne marche que pour les conteneurs LOCAUX au nœud sur lequel on l'exécute. Si on est sur le manager et que la task tourne sur worker2, "docker logs" échoue. "docker service logs" utilise l'API Swarm et fonctionne depuis n'importe où.

Erreur fréquente 2 : oublier que les logs d'une task DISPARAISSENT quand la task est recréée ailleurs (après une panne, une mise à jour, un scale). D'où l'importance de la centralisation en production.

Questions à poser à l'oral (AVEC RÉPONSES) :
- Q : "Où sont physiquement stockés les logs ?"
  R : Sur le nœud qui héberge la task, dans /var/lib/docker/containers/<id>/<id>-json.log. Le manager va les chercher via l'API quand on lance docker service logs.
- Q : "Comment garder les logs après l'arrêt d'un service ?"
  R : Il faut une solution externe : driver de log syslog/fluentd/gelf, ou un agent (Filebeat, Promtail) qui lit les logs en continu et les pousse ailleurs. Docker ne conserve rien après suppression du conteneur.
- Q : "Que fait le flag -f ?"
  R : Follow, suivi en direct, comme tail -f. Le terminal reste ouvert et affiche les nouvelles lignes au fur et à mesure.

Minutage : 5 minutes.
-->

---

# Simuler une panne

```bash
# Arrêter worker2 brutalement (depuis l'hôte)
multipass stop worker2

# Observer la réaction du cluster (depuis le manager)
docker node ls
# → worker2 apparaît en Down

docker service ps infra_whoami
# → les tasks qui étaient sur worker2 sont recréées ailleurs
```

<!--
CONTEXTE À RACONTER : LE MOMENT DE VÉRITÉ

Histoire pour introduire : "Vous vous souvenez du Chaos Monkey de Netflix ? On va faire la même chose en version artisanale. On va tuer un nœud sans prévenir, comme si quelqu'un arrachait le câble réseau d'un serveur. Et on va regarder ce que Swarm fait TOUT SEUL pour sauver la situation. C'est le moment où vous allez voir pourquoi on s'embête avec l'orchestration depuis 14 blocs : parce qu'une panne qui aurait signifié 'appeler l'ops à 3h du mat' devient une panne qui se répare toute seule en 30 secondes."

Pourquoi on fait ça en formation et pas "juste expliquer" :
Parce que tant qu'on n'a pas vu un cluster se réparer tout seul sous ses yeux, on n'y croit pas vraiment. C'est un effet "wow" qui ancre définitivement la compréhension de l'orchestration.

Explication ligne par ligne :
- Ligne 2 : "multipass stop worker2" arrête la VM proprement côté Multipass, mais brutalement du point de vue de Docker : Docker ne reçoit aucun signal, le nœud disparaît juste du réseau. C'est bien plus représentatif d'une panne réelle qu'un "docker node update --availability drain" qui, lui, préviendrait Swarm.
- Ligne 5 : "docker node ls" liste tous les nœuds du cluster avec leur état (Status) et leur disponibilité (Availability). worker2 va passer de "Ready/Active" à "Down/Active" après ~15-30 secondes.
- Ligne 9 : "docker service ps" montre l'état des tasks. On va voir apparaître des tasks "Shutdown" (les anciennes sur worker2) et des tasks "Preparing" puis "Running" sur d'autres nœuds.

Chronologie précise à commenter pendant la démo :
- T+0s : on coupe worker2.
- T+0 à T+15s : rien ne se passe visible. Swarm attend avant de déclarer le nœud mort (évite les faux positifs sur simple lag réseau).
- T+15 à T+30s : Swarm marque le nœud Down. Les tasks sur ce nœud passent en "Unknown" puis "Shutdown".
- T+30s : Swarm ordonne la recréation des tasks manquantes sur les nœuds encore sains (manager et worker1).
- T+35 à T+45s : les nouvelles tasks démarrent (pull d'image si besoin, initialisation).
- T+45 à T+60s : les nouvelles tasks sont Running. Traefik les détecte via l'API Docker et réajuste son routage.
- T+60s : retour à la normale complète.

Ce qui se passe en profondeur (à raconter comme une histoire) :
1. Sur chaque nœud tourne un daemon Docker qui envoie un "heartbeat" au manager toutes les 5 secondes.
2. Quand le manager rate 3 heartbeats consécutifs, il considère le nœud comme suspect, puis mort.
3. Le scheduler Swarm regarde alors les services qui avaient des tasks sur ce nœud mort.
4. Pour chaque task perdue, il cherche un autre nœud compatible (respect des constraints, placement, ressources).
5. Il crée de nouvelles tasks sur les nœuds élus.
6. Traefik, qui écoute l'API Docker en permanence, voit les nouveaux endpoints et met à jour ses règles de routage.

Acronymes à définir :
- Heartbeat = "battement de cœur", signal périodique qu'un composant envoie pour prouver qu'il est vivant.
- Failover = "basculement automatique en cas de panne".
- Stateless = "sans état", un service stateless peut être recréé n'importe où sans perdre d'information (ex : whoami, API REST sans cache local).
- Stateful = "avec état", un service stateful garde des données locales (ex : base de données, cache) et ne peut pas être simplement recréé ailleurs.

Points d'attention critiques :
- Le failover n'est PAS instantané. Prévoir 30 à 60 secondes d'indisponibilité partielle. Si votre SLA exige mieux, il faut des réplicas multiples ET un load balancer qui retire vite les backends morts.
- Les tasks stateless se recréent facilement n'importe où.
- Les tasks avec contrainte de placement (ex : "node.hostname==worker1" pour la base de données) ne peuvent PAS bouger. Si le nœud qui héberge la contrainte meurt, le service reste down jusqu'au retour du nœud.

Analogie : un membre de l'équipe tombe malade en plein projet. Le chef d'équipe réassigne ses tâches aux collègues disponibles. Si la personne malade était la seule à avoir la clé du coffre (contrainte unique), les tâches liées au coffre attendent son retour.

Erreur fréquente : s'attendre à un failover instantané et conclure "ça marche pas, il y a eu des erreurs 502". Non, c'est normal, 30-60 secondes de trou, c'est le prix du mode "cluster sans pré-planification". Pour du 100% sans interruption, il faut du blue/green avec basculement DNS ou un vrai load balancer externe.

Questions à poser à l'oral (AVEC RÉPONSES) :
- Q : "Que se passerait-il si je coupais worker1 au lieu de worker2 (sachant que worker1 héberge les bases de données via une contrainte) ?"
  R : Les bases de données deviendraient indisponibles et resteraient indisponibles tant que worker1 n'est pas revenu, car la contrainte de placement les cloue à ce nœud. Tous les services applicatifs qui dépendent des bases tomberaient aussi (erreurs de connexion DB). Les services stateless comme whoami continueraient à tourner sur les nœuds restants. Moralité : attention aux single points of failure dans les services stateful.
- Q : "Combien de temps faut-il pour la détection d'une panne ?"
  R : Environ 15 à 30 secondes (paramétrable via --dispatcher-heartbeat côté manager, 5s par défaut, avec 3 ratés avant déclaration de mort). Plus le délai est court, plus on détecte vite mais plus on risque de faux positifs sur des lags réseau.
- Q : "Que serait-il arrivé si on avait eu 1 seul réplica de whoami au lieu de plusieurs ?"
  R : Le service aurait été complètement indisponible pendant toute la durée du failover (30-60s), au lieu d'être partiellement dégradé.

Minutage : 10 minutes (prévoir du temps pour laisser vivre la démo et observer ensemble).
-->

---

# Récupération de la panne

```bash
# Redémarrer worker2
multipass start worker2

# Attendre quelques secondes puis vérifier
docker node ls
# → worker2 Ready

docker service ps infra_whoami
# → les tasks restent là où elles ont été recréées
```

<v-click>

Swarm ne "rapatrie" pas automatiquement les tasks vers les nœuds qui reviennent.

</v-click>

<!--
CONTEXTE À RACONTER :

Histoire d'introduction : "Vous voyez ce comportement 'Swarm ne rééquilibre pas tout seul' ? Ça surprend tout le monde la première fois. On se dit 'mais c'est moche, mon cluster est déséquilibré !' En réalité, c'est un choix de conception intelligent. Laissez-moi vous raconter pourquoi."

Pourquoi Swarm ne rééquilibre pas automatiquement (le vrai fond) :
Imaginez un cluster de 10 nœuds et 50 services. Si on rééquilibrait à chaque retour de nœud, on déplacerait des dizaines de conteneurs toutes les 5 minutes (car dans la vraie vie, les nœuds font des yoyo : maintenance, reboot, panne réseau transitoire). Chaque déplacement = une micro-coupure du service. On passerait plus de temps à "bouger pour rééquilibrer" qu'à servir des requêtes. C'est exactement le problème qu'a eu Kubernetes à ses débuts et qui a conduit à la création du concept de "drain" volontaire.

Le principe général : Swarm préfère la stabilité à la symétrie. Un service qui tourne là où il tourne, sans être dérangé, est un service qui sert ses utilisateurs sans coupure. Un service parfaitement équilibré mais qui bouge sans arrêt, c'est une illusion de propreté.

Explication ligne par ligne :
- Ligne 2 : "multipass start worker2" redémarre la VM. Docker démarre au boot (service systemd), rejoint automatiquement le cluster grâce à son état local sauvegardé.
- Ligne 5 : docker node ls montre worker2 de nouveau "Ready". À ce stade, il est prêt à recevoir des tasks MAIS il n'en reçoit pas tant qu'il n'y a pas de nouveaux besoins.
- Ligne 9 : docker service ps montre que les tasks qui ont été déplacées lors de la panne sont toujours là où elles ont été placées. worker2 est "vide" (ou presque, selon les tasks qui peuvent y être recréées lors d'un prochain redémarrage de service).

Comportement par défaut :
- Swarm ne rééquilibre PAS automatiquement pour éviter les déplacements inutiles.
- Pour forcer la redistribution : "`docker service update --force [service]`". Cela recrée toutes les tasks du service (effet rolling update), ce qui donne au scheduler une nouvelle chance de bien les répartir.
- Des outils tiers existent (docker-swarm-rebalancer, belassi/swarm-autobalance) pour automatiser le rééquilibrage, mais ils sont peu utilisés car le besoin est rare.

Acronymes à définir :
- Failback = "retour à la normale après un failover". À distinguer du failover (passage en mode dégradé).
- Rolling update = mise à jour progressive où les tasks sont recréées une par une pour éviter une coupure totale.

Analogie : quand un collègue revient de congés, on ne lui reprend pas de force les dossiers qu'on avait repris pendant son absence pour les lui rendre. On attend qu'il ait besoin de charge ou qu'une nouvelle mission arrive. Lui rendre ses dossiers en plein milieu d'un travail créerait plus de désordre que d'ordre.

Autre analogie utile : un restaurant où un serveur est absent. Les clients sont répartis entre les serveurs restants. Quand le serveur revient, on ne prend pas 2 clients de chaque table pour les lui donner, on lui assigne les nouvelles tables qui arrivent.

Erreur fréquente : paniquer en voyant "worker2 a 0 tasks" après la reprise. C'est normal et sain. Le déséquilibre s'atténuera naturellement à la prochaine mise à jour, au prochain scale, ou au prochain déploiement. Si ça gêne vraiment, on force avec --force.

Question de culture à poser : "Kubernetes, lui, rééquilibre-t-il automatiquement ?"
Réponse : Par défaut non plus (pour les mêmes raisons), mais il existe un composant optionnel "descheduler" qui peut être installé pour ça. La philosophie est la même chez tous les orchestrateurs modernes : priorité à la stabilité.

Questions à poser à l'oral (AVEC RÉPONSES) :
- Q : "Pourquoi Swarm ne rééquilibre-t-il pas automatiquement ?"
  R : Pour éviter l'effet "yoyo" : les nœuds peuvent redémarrer fréquemment (reboots, maintenance, pannes transitoires). Rééquilibrer à chaque retour provoquerait des déplacements de tasks constants, donc des micro-coupures de service. La stabilité prime sur la symétrie.
- Q : "Quand est-il utile de faire 'docker service update --force' ?"
  R : Quand on veut explicitement redistribuer les tasks (par exemple après avoir ajouté un nouveau nœud puissant qu'on veut exploiter), ou après une période prolongée d'asymétrie. À utiliser avec parcimonie en production car cela recrée toutes les tasks (même si en rolling update).
- Q : "Que se passerait-il si on scale le service à 6 réplicas après le retour de worker2 ?"
  R : Swarm placerait les nouvelles tasks en essayant d'équilibrer, donc probablement sur worker2 (qui est "vide"). C'est une façon naturelle de rééquilibrer sans forcer.

Minutage : 5 minutes.

-->

---

# Exercice : tolérance de panne

<v-clicks>

**Scénario :**

1. Vérifier que l'application répond sur whoami.local
2. Arrêter worker2 (`multipass stop worker2`)
3. Tester à nouveau : l'application répond-elle ?
4. Observer les logs et les tasks
5. Redémarrer worker2
6. Décrire ce qui s'est passé en termes simples

</v-clicks>

<v-click>

**Durée : 20 minutes**

</v-click>

<!--
CONTEXTE À RACONTER :

Histoire d'introduction : "Maintenant, à vous. Je vous ai montré, mais tant que vous ne l'avez pas fait VOUS, ça reste abstrait. Et c'est le genre de truc qu'on ne peut pas bachoter : il faut le vivre. Petit conseil : gardez une boucle 'watch' sur docker service ps dans un terminal, et un 'curl' en boucle sur whoami.local dans un autre. Vous allez voir la panne arriver, puis se réparer, en temps réel. C'est un spectacle."

Dispositif recommandé à mettre en place AVANT le top départ :
Sur le manager, ouvrir 3 terminaux :
- Terminal 1 : watch -n 1 'docker node ls'
- Terminal 2 : watch -n 1 'docker service ps infra_whoami --no-trunc'
- Terminal 3 : while true; do curl -s http://whoami.local; sleep 1; done

Comme ça, pendant toute la durée de la panne, les 3 terminaux affichent l'évolution en direct. C'est beaucoup plus parlant qu'une commande manuelle toutes les 10 secondes.

CORRECTION COMPLÈTE DE L'EXERCICE :

Étape 1 : Vérifier que l'application répond

```
curl http://whoami.local
```
Résultat attendu : une réponse textuelle contenant "Hostname: xxxxxx" (où xxx est le conteneur qui a servi la requête). En refaisant plusieurs fois curl, on voit le hostname CHANGER : c'est le load balancing qui alterne entre les réplicas.

Étape 2 : Arrêter worker2

```
multipass stop worker2
```
La commande prend quelques secondes car elle arrête proprement la VM côté Multipass. Mais du point de vue de Swarm, c'est brutal : aucune notification.

Étape 3 : Tester pendant la panne

```
curl http://whoami.local
```
Résultats possibles selon le moment :
- Pendant les 15 premières secondes : 1 à 2 requêtes sur 3 échouent avec erreur (timeout, Bad Gateway 502). Les autres passent car Traefik a encore d'autres backends.
- Entre 15 et 45 secondes : peut-être 1 requête sur 5 échoue, selon la vitesse de mise à jour de Traefik.
- Au-delà de 60 secondes : tout est revenu à la normale, réponses 100% OK.

Étape 4 : Observer les logs et les tasks

```
docker node ls
```
Résultat attendu : worker2 en "Down" (ou "Unknown" pendant une brève fenêtre).

```
docker service ps infra_whoami
```
Résultat attendu : on voit des anciennes tasks en état "Shutdown" avec comme nœud worker2, et de nouvelles tasks en "Running" sur manager ou worker1.

```
docker service logs --tail 20 infra_whoami
```
Résultat attendu : on voit les logs de démarrage des nouvelles tasks (lignes du type "Starting server on :80").

Étape 5 : Redémarrer worker2

```
multipass start worker2
```

Attendre 15-30 secondes, puis :

```
docker node ls
```
Résultat attendu : worker2 repasse en "Ready".

```
docker service ps infra_whoami
```

Résultat attendu : les tasks sont toujours sur leurs nouveaux emplacements (manager/worker1). worker2 n'héberge plus de tasks de ce service.

Étape 6 : Description attendue
L'apprenant devrait dire, avec ses mots, quelque chose comme :
"Quand j'ai tué worker2, pendant environ 30 secondes, quelques requêtes ont échoué. Ensuite, Swarm s'est rendu compte que worker2 était mort, a recréé des tasks sur les nœuds restants, Traefik a refait son routage, et tout est redevenu normal. Quand j'ai rallumé worker2, il a rejoint le cluster, mais les tasks sont restées là où elles avaient été recréées pendant la panne : Swarm n'a pas rééquilibré automatiquement."

Variante avancée pour les plus rapides :
Couper worker1 (qui héberge les bases de données via contrainte de placement).
Résultat : les bases deviennent injoignables. Les services applicatifs qui en dépendent tombent en erreur. Les services stateless qui n'ont pas besoin des bases continuent à tourner. On observe ainsi la différence cruciale entre stateless et stateful en cas de panne. Redémarrer worker1 fait revenir les bases, et les services applicatifs se reconnectent automatiquement (grâce aux health checks et retry).

Erreur fréquente pendant l'exercice :
Conclure trop vite "l'appli est morte" au bout de 10 secondes. Il FAUT attendre 60 secondes minimum avant de juger. C'est le piège classique : en prod, les alertes remontent à 10 secondes, les humains paniquent, alors que l'orchestrateur aurait réparé tout seul en 30 de plus. D'où la règle d'or : "on ne touche à rien pendant la première minute d'une incident, on observe."

Deuxième erreur fréquente : ne pas avoir de curl en boucle, et ne tester qu'une fois au début et une fois à la fin. On rate alors complètement la zone de dégradation temporaire.

Questions pendant l'exercice (AVEC RÉPONSES ATTENDUES) :
- Q : "Combien de requêtes ont échoué au total ?"
  R attendue : typiquement 1 à 5 requêtes sur une minute, soit moins de 10% de taux d'erreur transitoire. Varie selon le nombre de réplicas et la vitesse de Traefik.
- Q : "Auriez-vous remarqué la panne sans regarder docker node ls ?"
  R attendue : en tant qu'utilisateur final, probablement pas si on rafraîchit le navigateur 2 minutes plus tard (un simple F5 après 30 sec suffit à passer la zone de panne). En tant qu'admin avec monitoring, oui : les alertes de latence et de taux d'erreur remontent. C'est pour ça qu'on met en place du monitoring (Prometheus + alertes).
- Q : "Quelle leçon pratique tirer de cet exercice pour une vraie mise en prod ?"
  R attendue : (1) avoir plus d'un réplica de chaque service critique ; (2) surveiller le taux d'erreur et le nombre de nœuds sains ; (3) ne pas déclencher d'alerte immédiate sur une seule requête échouée ; (4) faire des exercices de chaos en staging pour valider la résilience.

Debrief en plénière (5 minutes) :
- Tour de table rapide : "Est-ce que la panne s'est passée comme prévu ?"
- Mettre en évidence les différences entre ceux qui ont vu 0 erreur (chanceux) et ceux qui en ont vu plusieurs (ratés de Traefik).
- Rappeler que ce comportement doit être testé régulièrement en prod (principe du chaos engineering).

Minutage : 15 min exécution + 5 min debrief = 20 minutes.
-->
