---
layout: section
---

# Bloc 13
## Scaling et mises à jour

<!--
Dernier gros bloc opérationnel. Durée estimée : 40 minutes.

Contexte à poser à l'oral : jusqu'ici on a vu comment déployer. Maintenant
on attaque le vrai sujet de la prod : faire VIVRE un service déjà en ligne.
Grossir quand le trafic monte, mettre à jour sans couper, et savoir faire
marche arrière quand ça dérape.

Petite histoire pour introduire : en 2017, GitLab a détruit par erreur sa
base de production en live. Ce qui a sauvé l'équipe, ce n'est pas la
sophistication de leurs outils, c'est le fait d'avoir des sauvegardes ET
une procédure de rollback écrite. Moralité : connaître le "plan B" n'est
pas un luxe, c'est le cœur du métier d'ops. C'est exactement ce qu'on va
outiller dans ce bloc.

À annoncer : à la fin de ce bloc, vous saurez passer de 3 à 30 instances
d'un service sans coupure, déployer une nouvelle version en live, et
revenir en arrière en une commande. Le tout couvert par des health checks
qui font le travail de surveillance à votre place.

Minutage de la slide de section : 30 secondes.
-->

---

# Scaling horizontal

```bash
# Via commande
docker service scale infra_whoami=10

# Via fichier (recommandé)
# Modifier "replicas: 10" puis
docker stack deploy -c stack.yml infra

# Observer
watch docker service ls
```

<v-click>

Swarm convergera progressivement vers l'état cible.

</v-click>

<!--
Contexte supplémentaire : le scaling horizontal, c'est l'idée d'ajouter des
instances plutôt que d'agrandir une machine. L'industrie est passée du
scaling vertical (acheter un plus gros serveur) au scaling horizontal
(multiplier les petits) dans les années 2000, notamment chez Google qui a
publié le papier fondateur sur ce paradigme. C'est la base de tout le cloud
moderne.

Point important à rappeler : "horizontal" = on multiplie les instances
identiques. "Vertical" = on augmente la RAM ou le CPU d'une seule machine.
Le premier scale quasi à l'infini, le second bute très vite sur le prix du
matériel.

Explication ligne par ligne :
- Ligne 2 : méthode impérative (commande directe). Rapide mais non tracée.
- Lignes 5-6 : méthode déclarative (fichier). Tracée, versionnable en Git,
  reproductible. C'est la bonne méthode en équipe.
- Ligne 9 : watch = rafraîchit l'affichage toutes les 2 secondes, utile
  pour voir l'évolution en direct. Raccourci clavier pour quitter : Ctrl+C.

Points d'attention :
- Le scaling est progressif : Swarm démarre les nouvelles tasks une par une.
- Traefik détecte automatiquement les nouvelles instances (grâce à la
  découverte de service Docker).
- Aucun redémarrage du front : les clients existants restent connectés.

Analogie : scaling = ouvrir plus de caisses dans un supermarché un samedi
après-midi. On ne ferme pas le magasin pendant l'opération, on ajoute juste
de la capacité pendant que les clients continuent de passer.

Erreur fréquente : scaler une base de données SQL. Rappel : non, jamais,
sous peine de corruption. Une base relationnelle stocke des fichiers sur
disque, impossible d'avoir deux processus qui écrivent au même endroit. Il
faut soit un cluster pensé pour (Galera, Patroni), soit rester à UNE seule
instance avec un volume.

Questions à l'oral avec réponses :
- "Combien de temps prend Swarm pour passer de 3 à 30 répliques ?"
  → Réponse : quelques secondes si l'image est déjà téléchargée sur les
  nœuds. Plusieurs minutes si elle doit être pullée depuis un registre
  distant. Le démarrage du processus en lui-même est quasi instantané, le
  goulot c'est le réseau.

- "Que fait Traefik pendant le scaling ?"
  → Réponse : Traefik interroge en continu l'API Docker, détecte les
  nouveaux conteneurs au fur et à mesure qu'ils passent "running", et les
  ajoute à son pool de backends. Le load balancing round-robin intègre les
  nouvelles instances sans reconfiguration manuelle, sans redémarrage.

Minutage : 5 minutes.
-->

---

# Rolling updates

```mermaid {scale: 0.65}
stateDiagram-v2 
    [*] --> v1_all : 3 répliques v1
    v1_all --> v1_v2 : update-parallelism=1
    v1_v2 --> v1_v2b : 1 v2, 2 v1
    v1_v2b --> v1_v2c : 2 v2, 1 v1
    v1_v2c --> v2_all : 3 répliques v2
    v2_all --> [*]
```

<!--
Histoire pour contextualiser : avant les rolling updates, on faisait des
"fenêtres de maintenance". Le samedi à 3h du matin, on coupait le site,
on mettait à jour, on priait pour que ça remarche, on rallumait. Les
utilisateurs voyaient une page "Site en maintenance". Netflix, Amazon et
consorts ont popularisé l'idée qu'une mise à jour NE DOIT PAS se voir. On
déploie en pleine journée, plusieurs fois par jour, sans coupure. Le
rolling update est la brique technique qui rend ça possible.

Sens de lecture du diagramme : gauche à droite, chaque étape représente
l'état du cluster à un instant donné. On voit la cohabitation progressive
de v1 et v2 jusqu'à bascule complète.

Acronymes :
- Rolling = déroulement progressif, par opposition à "big bang" où tout
  est remplacé d'un coup.

Points d'attention :
- update_parallelism = nombre de tasks remplacées simultanément. Plus c'est
  élevé, plus la mise à jour est rapide, mais plus le risque grandit.
- update_delay = temps d'attente entre chaque batch. Sert à laisser le
  temps de détecter une régression avant de continuer.
- Par défaut : 1 par 1, sans délai. Safe mais lent sur beaucoup de répliques.

Analogie : changer les ampoules d'un couloir une par une, sans jamais
plonger le couloir dans le noir. Il y a toujours au moins une ampoule qui
éclaire. Rolling update.

Implication moins évidente à signaler : pendant la mise à jour, deux
versions du code coexistent en production. Si v1 et v2 partagent une base
de données, il faut que le schéma SQL soit compatible avec les deux. C'est
le principe des "backward-compatible migrations". Sujet avancé qu'on ne
creuse pas ici, mais à mentionner pour semer la graine.

Erreur fréquente : mettre update_parallelism = replicas. Résultat : toutes
les instances remplacées en même temps = coupure de service. Autant faire
un "stop the world" à ce moment-là.

Questions à l'oral avec réponses :
- "Pourquoi remplacer une par une et pas toutes d'un coup ?"
  → Réponse : pour préserver la disponibilité (il reste toujours des
  instances saines qui servent le trafic) ET pour limiter l'impact d'un
  bug. Si la v2 plante, seule une fraction des users est touchée et Swarm
  peut déclencher un rollback automatique avant de continuer.

- "Quel est le compromis entre vitesse et sécurité ?"
  → Réponse : parallelism élevé = mise à jour rapide mais peu de marge de
  sécurité si la nouvelle version pose problème. Parallelism bas = lent
  mais on détecte un problème après quelques instances seulement, avant
  qu'il touche tout le cluster. Règle empirique : 10 à 25% du nombre de
  répliques.

Minutage : 5 minutes.
-->

---

# Configurer une rolling update

```yaml
    deploy:
      replicas: 6
      update_config:
        parallelism: 2
        delay: 10s
        order: start-first
        failure_action: rollback
      rollback_config:
        parallelism: 2
        delay: 5s
```

<!--
Contexte : c'est ici que la magie opère. Cette config YAML, bien écrite,
transforme Swarm en système autoréparant. Si la nouvelle version plante,
Swarm revient tout seul à l'ancienne, sans qu'on ait besoin d'intervenir à
3h du matin.

Explication ligne par ligne :
- Ligne 2 : 6 répliques au total. C'est l'état stable visé.
- Ligne 3 : ouverture de la config de mise à jour.
- Ligne 4 : 2 tasks remplacées en parallèle. Donc 3 batchs pour passer les
  6 instances (2 + 2 + 2).
- Ligne 5 : 10 secondes entre chaque batch. Temps suffisant pour qu'un
  monitoring détecte une erreur 500 ou une alerte CPU.
- Ligne 6 : start-first = démarrer les nouvelles AVANT d'arrêter les
  anciennes. Mode zero-downtime strict.
- Ligne 7 : si la mise à jour échoue (health check KO, par exemple), Swarm
  déclenche un rollback automatique.
- Lignes 8-10 : configuration SYMÉTRIQUE du rollback. Pareil qu'une update,
  mais dans l'autre sens. Souvent plus rapide (delay plus court), car on
  revient vers une version connue et stable.

Point clé : "order: start-first" = mode zero-downtime. Sans cette option,
Swarm fait "stop-first" (arrête avant de démarrer), avec risque de coupure
brève pendant 1 à 2 secondes le temps que le nouveau conteneur démarre.

Info en plus : start-first double temporairement le nombre d'instances sur
le nœud (on a anciennes + nouvelles en même temps). Il faut avoir un peu
de marge CPU/RAM sur le cluster pour encaisser ce pic. Sur un cluster
saturé à 90%, start-first peut faire tomber le nœud.

Analogie : start-first, c'est comme changer de voiture sans descendre.
Impossible en vrai, mais c'est l'idée. Stop-first, c'est garer l'ancienne,
descendre, prendre la nouvelle. Il y a un moment où on n'a pas de voiture.

Erreur fréquente : oublier start-first sur un service stateless. Résultat :
coupure de 1 à 2 secondes à chaque batch. Pas dramatique, mais évitable
pour une config de trois lignes.

Questions à l'oral avec réponses :
- "Pourquoi start-first ?"
  → Réponse : pour ne jamais descendre sous la capacité nominale. Avec
  stop-first, pendant 1-2s on est à N-parallelism instances. Avec
  start-first, on est à N+parallelism, puis on redescend à N. Jamais
  moins. Zéro interruption, même brève.

- "Dans quels cas on préfèrerait stop-first ?"
  → Réponse : pour les services stateful qui montent un volume en écriture
  exclusive (une base de données, par exemple). Deux instances ne peuvent
  pas écrire simultanément dans le même fichier SQLite ou PostgreSQL. Il
  FAUT arrêter l'ancienne avant de démarrer la nouvelle. Autre cas :
  ressources rares, comme un port système spécifique ou un GPU unique.

Minutage : 7 minutes.
-->

---

# Lancer une mise à jour

```bash
# Modifier l'image dans le fichier
# image: traefik/whoami  →  image: nginx:alpine

# Redéployer
docker stack deploy -c stack.yml infra

# Observer la mise à jour en direct
docker service ps infra_whoami

# Logs du service
docker service logs -f infra_whoami
```

<!--
Moment clé : on passe de la théorie à la démo. À ce stade, ouvrir trois
terminaux en parallèle sur le vidéoprojecteur :
- Terminal 1 : édition du stack.yml
- Terminal 2 : `watch docker service ps infra_whoami` (suivi en direct)
- Terminal 3 : `docker service logs -f infra_whoami` (logs en temps réel)

C'est très visuel et c'est là que les apprenants "voient" ce qui se passe.

Anecdote à raconter : la première fois qu'on fait ça, on n'en revient pas.
On change une ligne dans un fichier, on tape une commande, et 30 secondes
plus tard toute l'application est passée à la nouvelle version sans qu'un
seul utilisateur s'en soit rendu compte. C'est un moment "clic" de la
formation, à savourer.

Explication ligne par ligne :
- Lignes 1-2 : on édite le fichier pour changer l'image du service. Ici,
  on passe volontairement d'une image à une autre très différente (whoami
  vers nginx) pour que le changement soit flagrant dans les réponses HTTP.
- Ligne 5 : on redéploie. Swarm compare l'état voulu (fichier) à l'état
  actuel (cluster) et ne touche QUE ce qui a changé. C'est du déclaratif.
- Ligne 8 : on observe les tasks. Colonne STATE : running, preparing,
  starting, shutdown. La colonne CURRENT STATE montre l'état réel, DESIRED
  STATE montre la cible.
- Ligne 11 : logs en suivi continu. Le -f c'est "follow", comme tail -f.

Points d'attention :
- Chaque ancienne task passe à "Shutdown" quand sa remplaçante est "Running".
- La colonne DESIRED STATE montre ce que Swarm veut faire.
- Les anciennes tasks restent dans l'historique (Shutdown) quelques minutes
  avant d'être purgées. C'est utile pour debugger après coup.

Erreur fréquente : changer une variable d'environnement et s'étonner que
le service redémarre. Normal : toute modification = nouvelle configuration
= mise à jour. Même si l'image n'a pas bougé.

Questions à l'oral avec réponses :
- "Combien de tasks différentes voyez-vous ?"
  → Réponse : environ 10 à 12 pour 6 répliques mises à jour. On voit les 6
  anciennes (en Shutdown) plus les 6 nouvelles (en Running), soit 12
  entrées dans l'historique. Le nombre exact dépend du moment où on regarde.

- "Peut-on annuler en cours ?"
  → Réponse : oui, `docker service update --rollback infra_whoami` stoppe
  la mise à jour en cours et inverse le mouvement. Les instances déjà
  passées en v2 sont ramenées en v1. C'est exactement le mécanisme que le
  failure_action: rollback déclenche automatiquement.

Minutage : 7 minutes.
-->

---

# Rollback

```bash
# Revenir à la version précédente
docker service rollback infra_whoami

# Ou rollback via le fichier (modifier l'image en arrière)
docker stack deploy -c stack.yml infra

# Historique (limité)
docker service inspect infra_whoami --format '{{ .PreviousSpec }}'
```

<v-click>

Swarm mémorise UNE version précédente, pas un historique complet.

</v-click>

<!--
Histoire pour contextualiser : Knight Capital, 2012. Une société de
trading. Un déploiement mal fait, une ancienne version de code non nettoyée
sur un serveur. En 45 minutes, l'algorithme achète et revend en boucle
pour 7 milliards de dollars avant qu'on arrête tout. Perte sèche : 440
millions de dollars. Knight a fait faillite. Moralité : un rollback
rapide et fiable n'est pas un gadget, c'est une assurance-vie pour une
entreprise. Tout système de déploiement sérieux doit offrir ce bouton
rouge.

Explication ligne par ligne :
- Ligne 2 : commande de rollback immédiate. Un seul mot-clé, rollback, et
  Swarm inverse la dernière mise à jour en respectant la config rollback_config.
- Ligne 5 : méthode fichier (plus explicite, versionnée en Git). Préférable
  en équipe car on voit dans la PR ce qui change.
- Ligne 8 : inspection de l'état précédent stocké. Utile pour un audit ou
  pour comprendre ce qui a été modifié.

Points d'attention :
- Swarm ne stocke QUE le "PreviousSpec", pas un historique complet.
- Si vous faites update → update → rollback, vous revenez à l'avant-dernière
  version, pas la toute première. Deux rollbacks consécutifs vous ramènent
  à la version actuelle (ping-pong).
- La gestion fine des versions passe par Git : on garde tous les fichiers
  de stack avec des tags, et on redéploie le bon.

Analogie : le "Ctrl+Z" de Swarm ne peut annuler qu'une action. Git, en
revanche, garde tout l'historique. D'où la règle d'or : le YAML de stack
doit TOUJOURS être versionné, sinon on perd l'histoire de la production.

Erreur fréquente : faire trois mises à jour successives, puis vouloir
revenir à la première. Impossible via rollback. Il faut redéployer le
fichier correspondant depuis Git (git checkout + docker stack deploy).

Questions à l'oral avec réponses :
- "Comment garder tout l'historique ?"
  → Réponse : en versionnant TOUS les fichiers stack.yml dans Git, avec un
  commit par modification, idéalement taggé (v1.0, v1.1, etc.). Pour
  revenir à une ancienne version : `git checkout v1.0 -- stack.yml` puis
  `docker stack deploy`. Git devient l'historique des déploiements.

- "Que se passe-t-il lors d'un rollback ?"
  → Réponse : Swarm applique la config précédente en utilisant la stratégie
  définie dans rollback_config (parallelism, delay). Ce n'est PAS
  instantané : c'est à nouveau un rolling update, juste dans l'autre sens.
  La cohabitation des deux versions reste le temps du rolling.

Minutage : 5 minutes.
-->

---

# Health checks

```yaml
  whoami:
    image: traefik/whoami
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 15s
```

<!--
Contexte : un conteneur qui "tourne" n'est pas forcément un conteneur qui
"marche". Il peut être lancé mais bloqué sur une connexion DB, en train de
charger un gros fichier, ou complètement figé sans avoir crashé. Sans
health check, Swarm considère qu'il est OK dès que le processus est vivant.
Résultat : Traefik envoie du trafic dans le vide.

Anecdote : chez beaucoup d'équipes, la première heure de post-mortem d'un
incident se conclut par "ah, on n'avait pas de health check, on ne savait
pas que le service était cassé". Le health check, c'est la différence entre
"le process tourne" et "le service rend effectivement le service promis".

Explication ligne par ligne :
- Ligne 3 : ouverture de la section healthcheck.
- Ligne 4 : commande à exécuter DANS le conteneur. Si le code de retour
  est 0, "healthy". Sinon "unhealthy". wget -qO- = silencieux, sortie
  standard. Alternative courante : curl -f http://localhost/health.
- Ligne 5 : fréquence de la vérification. Toutes les 10 secondes ici.
- Ligne 6 : temps max pour une vérification. Au-delà, considérée comme
  échouée (comme si le service ne répondait plus).
- Ligne 7 : nombre d'échecs consécutifs avant de déclarer unhealthy. Trois
  retries, ça évite les faux positifs sur un hoquet réseau.
- Ligne 8 : période de grâce au démarrage. Pendant ces 15 secondes, les
  échecs ne comptent pas. Indispensable pour les applis qui mettent du
  temps à charger (JVM, frameworks lourds).

Points d'attention :
- Un conteneur unhealthy sera redémarré par Swarm.
- Traefik ignore les instances unhealthy (ne route plus vers elles). On a
  donc un auto-healing naturel : le trafic évite les instances malades.
- Les rolling updates attendent le "healthy" avant de passer au batch
  suivant. C'est ce qui permet de détecter une régression sur la première
  instance et de stopper avant de casser tout le cluster.

Acronymes :
- CMD = command, commande à exécuter dans le conteneur.

Analogie : le health check, c'est l'infirmière qui vérifie le pouls. Tant
qu'elle n'a pas confirmé "tout va bien", on ne laisse pas le patient
sortir de l'hôpital. Start_period, c'est le temps qu'on laisse au patient
pour se réveiller après l'anesthésie avant de commencer à le surveiller.

Info utile : l'endpoint /health doit rester LÉGER. Pas de requête SQL
lourde, pas d'appel externe. Sinon le check devient lui-même un facteur
de charge. Règle empirique : un /health doit répondre en moins de 100ms.

Erreur fréquente : oublier start_period. Au démarrage, le conteneur n'est
pas encore prêt, il est déclaré unhealthy et redémarré en boucle. Boucle
infinie, le conteneur ne décolle jamais. On le voit en loop dans
`docker service ps`.

Questions à l'oral avec réponses :
- "Que se passe-t-il si le health check échoue 3 fois ?"
  → Réponse : le conteneur est marqué "unhealthy". Swarm le retire du
  load balancing (Traefik ne lui envoie plus de trafic) et le remplace par
  un nouveau conteneur. L'ancien est tué, un nouveau est créé. C'est un
  auto-healing complet, sans intervention humaine.

- "Quelle différence entre healthcheck et readiness probe (Kubernetes) ?"
  → Réponse : Kubernetes distingue deux choses. La liveness probe = "le
  conteneur est-il vivant ?" (si non, on le redémarre). La readiness probe
  = "le conteneur est-il prêt à recevoir du trafic ?" (si non, on ne lui
  en envoie pas, mais on ne le tue pas). Docker Swarm ne fait qu'UNE seule
  vérification qui joue les deux rôles. C'est plus simple, mais moins fin.

Minutage : 7 minutes.
-->
