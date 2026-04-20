---
layout: section
---
# Bloc 7
## Persistance des données en cluster

<!--
CONTEXTE À RACONTER AVANT D'ENTRER DANS LE BLOC :

"Jusqu'ici, on a déployé des services web qui sont 'stateless' : si une task
meurt, une autre la remplace, personne ne s'en aperçoit. Mais dès qu'on parle
de base de données, tout change. Une DB, c'est de la mémoire. Si on la perd,
on perd TOUT : les comptes clients, les commandes, l'historique."

ANECDOTE POUR OUVRIR : en 2017, GitLab a perdu 6 heures de données de production
à cause d'une mauvaise manipulation de volume sur un cluster. L'incident est
devenu un cas d'école : https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
L'ingénieur a supprimé le mauvais dossier sur le mauvais nœud. Les sauvegardes
étaient cassées depuis des semaines. Personne ne vérifiait.

POURQUOI CE BLOC EST CRITIQUE : la majorité des bugs graves en production ne
viennent pas du code applicatif mais de la couche données. Les apprenants qui
sortent de formation et oublient ces notions peuvent causer des dégâts bien
réels dès leur premier stage.

OBJECTIFS DU BLOC (à mentionner) :
- Comprendre pourquoi Swarm ne "déplace" pas les données
- Savoir choisir une stratégie de persistance adaptée au contexte
- Éviter les pièges classiques (scaling d'une base SQL, volumes locaux)

Durée totale du bloc : 30 minutes.
Minutage de la slide de section : 30 secondes (on enchaîne vite).
-->

---

# Le problème du volume local

```mermaid
flowchart LR
    S[Service db<br/>avec volume local]
    S --> T1[Task sur<br/>worker1]
    T1 --> V1[(Volume<br/>worker1)]
    T1 -.panne.-> X((X))
    S --> T2[Task recréée<br/>sur worker2]
    T2 --> V2[(Volume vide<br/>worker2)]
```

<!--
HISTOIRE POUR INTRODUIRE (avant de montrer le diagramme) :

"Imaginez que vous louez un bureau dans un immeuble. Vous y laissez tous vos
dossiers papier dans un classeur. Un incendie ravage cet étage. Le propriétaire
vous dit : 'Pas de souci, on vous réaffecte au bureau d'en face, même surface,
même mobilier.' Super... sauf que vos dossiers, eux, ont brûlé. Le bureau est
remplaçable, vos données non."

C'est exactement ce qui se passe avec un volume local en Swarm.

LECTURE DU DIAGRAMME :
Sens : haut à bas, gauche à droite. Flèches pleines = flux normal. Flèche
pointillée "panne" = événement imprévu. On voit clairement que le volume V2
(à droite) est VIDE : Swarm n'a rien copié.

CE QU'IL FAUT QUE LES APPRENANTS RETIENNENT :
Swarm orchestre les CONTENEURS, pas les DONNÉES. L'orchestrateur sait
redémarrer un processus ailleurs, mais il ne sait pas téléporter un disque.

ACRONYME :
- Volume = zone de stockage persistante déclarée dans Docker, indépendante
  du cycle de vie du conteneur. "Indépendante" signifie que si le conteneur
  meurt, le volume survit... MAIS uniquement sur la machine où il a été créé.

ERREUR FRÉQUENTE : croire que Swarm réplique les données entre nœuds.
Réponse à donner : "Non, Docker Swarm n'a aucun mécanisme natif de
réplication de données. C'est une décision de conception : la réplication
est un problème spécifique à chaque application (PostgreSQL a son propre
mécanisme, MongoDB aussi, etc.). Swarm ne peut pas décider pour elles."

QUESTIONS À POSER ET RÉPONSES :

Q1 : "Si le nœud worker1 se rallume plus tard, les données sont-elles
récupérables ?"
R1 : "OUI, elles sont toujours sur le disque de worker1. Mais entre-temps,
Swarm a créé une nouvelle task sur worker2 qui a commencé à écrire dans un
volume vide. On se retrouve avec DEUX versions divergentes : l'ancienne
(worker1, à l'arrêt) et la nouvelle (worker2, en cours). Le merge est
manuel, souvent impossible proprement. C'est pour ça qu'on doit empêcher
ce scénario en amont."

Q2 : "Que faire pour éviter cette perte ?"
R2 : "Trois approches : (1) forcer la base à toujours tourner sur le même
nœud (placement constraint, qu'on verra juste après), (2) mettre les
données sur un stockage partagé accessible depuis tous les nœuds (NFS,
Ceph...), (3) sauvegarder régulièrement hors du cluster pour pouvoir
restaurer si tout brûle."

Minutage : 7 minutes.
-->

---

# Trois stratégies possibles

| Stratégie            | Principe                          | Complexité |
|----------------------|-----------------------------------|------------|
| Placement constraint | Épingler la DB sur un nœud fixe   | Faible     |
| Volume partagé (NFS) | Toutes les tasks lisent au même endroit | Moyenne |
| Stockage distribué   | GlusterFS, Ceph, stockage objet   | Élevée     |

<v-click>

Pour cette formation : placement constraint.

</v-click>

<!--
ANECDOTE POUR CONTEXTUALISER :

"Quand Netflix est passé sur le cloud en 2008-2012, ils ont d'abord essayé
l'approche 'stockage partagé' (l'équivalent NFS d'AWS, EFS à l'époque). Ça a
mal fini : latences imprévisibles, corruption silencieuse. Ils sont passés à
du stockage distribué propriétaire (Cassandra) et n'ont jamais regardé en
arrière. Morale : le choix de persistance dépend de l'échelle. Pour 10
utilisateurs, constraint suffit. Pour 200 millions, il faut autre chose."

GRILLE DE DÉCISION À EXPLIQUER :
- Un seul serveur DB, pas de HA demandée ? → Placement constraint.
- Plusieurs services doivent lire les mêmes fichiers (images uploadées,
  médias) ? → Volume partagé type NFS ou S3.
- Besoin de haute dispo transparente avec réplication automatique ?
  → Stockage distribué (Ceph, GlusterFS) ou service managé.

ACRONYMES :
- NFS = Network File System, protocole créé par Sun Microsystems en 1984.
  Permet de monter un dossier distant comme s'il était local. Très simple
  en apparence, mais piège à débutant : pas de verrou distribué fiable
  pour les DB, et pénalités de performance sur les accès aléatoires.
- Ceph = système de stockage distribué open source, utilisé par OVH,
  CERN, etc. Réplique automatiquement les données sur plusieurs machines.
- GlusterFS = concurrent historique de Ceph, plus simple mais moins
  performant sur de gros volumes.
- HA = High Availability (haute disponibilité).

ANALOGIE COMPLÈTE :
- Placement constraint = "la machine à café, c'est dans la cuisine du 2e
  étage, elle ne bouge pas. Tout le monde sait où elle est."
- Volume partagé = "on a une cuisine partagée au sous-sol, tout le monde
  y va. Pratique, mais si plusieurs personnes se battent pour la même
  casserole, ça coince."
- Stockage distribué = "chaque étage a la même cuisine, équipée à
  l'identique, synchronisée en temps réel. Cher, mais aucune machine
  indispensable."

POURQUOI ON CHOISIT LE PLACEMENT CONSTRAINT ICI :
1. Pédagogiquement limpide : on voit exactement où vont les données.
2. Aucune infra supplémentaire à installer (pas de serveur NFS à monter).
3. Fonctionne parfaitement pour la majorité des PME et projets étudiants.
4. En production, on le combine avec des sauvegardes régulières, et c'est
   tout à fait viable.

ERREUR FRÉQUENTE : tenter NFS "vite fait" pour "faire comme les grands".
Réponse à donner : NFS en amateur, c'est la porte ouverte à des bugs
subtils (corruption silencieuse, verrouillage cassé, permissions UID/GID
incohérentes entre nœuds). Si on veut vraiment du partagé, on passe par
un service managé (AWS EFS, Google Filestore) ou on laisse tomber.

QUESTIONS À POSER ET RÉPONSES :

Q1 : "Quelle stratégie utilise votre entreprise actuelle ?"
R1 : (question ouverte, on récolte les retours) — attendre 2-3 réponses.
Réponses typiques attendues : "chez nous c'est géré par l'infra, on ne
sait pas", "on utilise AWS RDS" (= stockage managé, équivalent à la 3e
stratégie), "on a un serveur Windows avec un share" (= NFS maison, à
surveiller). Rebondir : "intéressant, et vous savez qui fait les
sauvegardes ?"

Q2 : "Laquelle vous paraît la plus robuste ?"
R2 : "La plus robuste en théorie, c'est le stockage distribué, parce
qu'un nœud peut disparaître sans impact. MAIS la plus robuste EN
PRATIQUE pour une petite équipe, c'est souvent le placement constraint
+ sauvegardes, parce qu'on maîtrise chaque pièce. Un Ceph mal configuré
est moins fiable qu'un PostgreSQL épinglé sur un serveur bien sauvegardé.
La complexité qu'on ne maîtrise pas est un risque, pas une garantie."

Minutage : 5 minutes.
-->

---

# Les placement constraints

```yaml
services:
  postgres:
    image: postgres:16
    deploy:
      placement:
        constraints:
          - node.labels.role == db
```

<v-clicks>

- Contrainte évaluée au déploiement
- La task ne démarre que sur un nœud conforme
- Si aucun nœud ne correspond : task en attente (Pending)
- Permet d'épingler un service à un nœud précis

</v-clicks>

<!--
RAPPEL DU JOUR 1 À MENTIONNER :
"Vous vous souvenez qu'au J1 on avait tapé la commande :
  docker node update --label-add role=db worker1
On avait posé une étiquette sur worker1. À l'époque on ne savait pas trop
à quoi ça servait. Aujourd'hui, on s'en sert. Les labels sont des
métadonnées libres : on peut en mettre autant qu'on veut, avec n'importe
quelle clé et valeur. Ils sont le ciment entre le code déclaratif (ce
YAML) et l'infra réelle."

ANECDOTE VÉCUE :
"Dans un projet où j'ai travaillé, on avait ajouté des labels
'ssd=true' sur les nœuds équipés de disques SSD. Notre service
PostgreSQL avait la contrainte 'node.labels.ssd == true'. Le jour où un
nouveau nœud a été ajouté SANS le label, Swarm a refusé d'y déployer la
DB : la sécurité a joué. C'est exactement ce qu'on veut."

EXPLICATION LIGNE PAR LIGNE :
- Ligne 1 : 'services:' — début de la section services du fichier compose.
- Ligne 2 : 'postgres:' — nom logique du service (utilisable en DNS
  interne par les autres services).
- Ligne 3 : 'image: postgres:16' — image Docker officielle, version 16
  majeure. On fige la version majeure pour éviter les surprises de
  migration.
- Ligne 4 : 'deploy:' — bloc spécifique Swarm (ignoré par docker-compose
  classique). Contient la config d'orchestration.
- Ligne 5 : 'placement:' — sous-bloc dédié aux règles de placement.
- Ligne 6 : 'constraints:' — liste YAML (chaque entrée commence par '-').
- Ligne 7 : 'node.labels.role == db' — condition. Se lit : "le label
  'role' du nœud candidat doit être égal à 'db'".

POINTS D'ATTENTION TECHNIQUES :
- Syntaxe exacte : deux signes égal '==' (pas un seul), espaces autour.
- Opérateurs possibles : '==', '!='. Pas de '>' ou '<'.
- Autres expressions utiles :
    node.role == manager       (réserver aux managers)
    node.role != manager       (exclure les managers)
    node.hostname == srv-01    (cibler un nom de machine précis)
    node.id == xxxx            (cibler un ID technique)
- On peut empiler plusieurs contraintes : toutes doivent être vraies (ET logique).

ANALOGIE :
"C'est comme un GPS programmé avec une contrainte : 'je ne roule que sur
des routes goudronnées, pas de chemin de terre'. Si aucune route goudronnée
ne mène à destination, le GPS ne calcule pas d'itinéraire, il dit
'aucun itinéraire trouvé'. Swarm fait pareil : pas de nœud conforme =
pas de déploiement."

ERREUR FRÉQUENTE : oublier d'avoir posé le label avant de déployer.
Symptôme : la task reste en 'Pending' éternellement, le service ne
démarre jamais.
Diagnostic :
  docker service ps demo_postgres --no-trunc
Et on lit dans la colonne 'ERROR' un message du type :
  "no suitable node (scheduling constraints not satisfied on 3 nodes)"
Correction : ajouter le label manquant, puis Swarm fait un 'converge'
automatique dans les secondes qui suivent.

QUESTIONS À POSER ET RÉPONSES :

Q1 : "Que se passe-t-il si worker1 (le seul avec role=db) tombe ?"
R1 : "La task devient 'Pending'. Swarm essaie de la replacer, mais aucun
autre nœud n'a le label 'role=db', donc la contrainte n'est jamais
satisfaite. Conséquence : le service est INDISPONIBLE tant qu'on n'agit
pas. Deux options : (1) rallumer worker1, les données sont toujours là,
tout repart ; (2) poser le label 'role=db' sur un autre nœud ET y
copier les données préalablement sauvegardées. L'option 2 implique
d'avoir des sauvegardes utilisables, d'où l'importance du dernier
point de la slide suivante."

Q2 : "Peut-on mettre 2 nœuds avec le label role=db ? Pourquoi pas ?"
R2 : "Techniquement OUI, Swarm acceptera le déploiement. Mais
PROBLÈME : si on n'a qu'une seule réplique du service, Swarm choisira
un seul des deux nœuds — et on ne sait pas lequel. Si la task bascule
plus tard sur l'autre nœud, son volume local sera vide : on perd les
données. Conclusion : pour une DB avec volume local, 1 seul nœud doit
porter le label, point. Si on veut vraiment la HA, il faut soit un
stockage partagé (NFS), soit la réplication applicative de PostgreSQL
(streaming replication), qui est un tout autre sujet."

Minutage : 5 minutes.
-->

---

# Bonnes pratiques persistance

<v-clicks>

- Toujours définir un volume nommé (jamais un bind mount arbitraire)
- Épingler la base sur un nœud avec placement constraint
- Sauvegarder régulièrement hors du cluster
- Ne jamais mettre plusieurs répliques d'une base SQL classique
- Documenter le nœud hébergeant chaque base
- Prévoir un plan de reprise en cas de perte du nœud

</v-clicks>

<!--
INTRODUCTION POUR NE PAS LIRE LA SLIDE :

"Ces six points ne sont pas des suggestions. Ce sont les règles qu'on
aurait aimé connaître AVANT le premier incident grave. Chacun correspond
à un drame vécu par quelqu'un, quelque part. Je vais vous raconter le
drame derrière chaque règle."

HISTOIRE POUR CHAQUE POINT :

1. VOLUME NOMMÉ vs bind mount arbitraire :
"Cas vécu : un dev met '/tmp/postgres' comme volume. Au reboot de la
machine, '/tmp' est vidé (c'est son rôle sous Linux). Toutes les
données disparaissent sans message d'erreur. Avec un volume nommé
comme 'postgres_data', Docker le crée dans /var/lib/docker/volumes/
qui survit aux reboots."

2. PLACEMENT CONSTRAINT : couvert à la slide précédente, on enchaîne.

3. SAUVEGARDES HORS CLUSTER :
"Le drame classique : les sauvegardes sont sur le même nœud que la base.
Le disque meurt, on perd base ET sauvegardes simultanément. Les
sauvegardes doivent PHYSIQUEMENT sortir du cluster : S3, NAS externe,
serveur tiers. Minimum une fois par jour pour une DB de production.
Un conteneur simple avec 'pg_dump' + 'aws s3 cp' dans un cron suffit."

4. UNE SEULE RÉPLIQUE SQL :
"Deux processus PostgreSQL qui écrivent dans le même dossier =
corruption garantie en quelques secondes. Les fichiers de log de
transaction (WAL) sont écrits en concurrence sans verrou cross-process
fiable. J'ai vu des DB devenir illisibles en 3 minutes à cause de ça."

5. DOCUMENTER LE NŒUD :
"À 3h du matin, sous pression, le dev d'astreinte doit savoir 'où est la
DB'. Avoir un fichier INFRA.md dans le repo git avec les hostnames,
IPs, emplacements des volumes et procédures. Sans ça, on perd 20
minutes à chercher sous stress."

6. PLAN DE REPRISE :
"Question à se poser MAINTENANT, pas le jour de l'incident : 'combien de
temps pour restaurer si worker1 meurt ?' Réponse acceptable : on sait,
c'est écrit, on l'a testé. Réponse inacceptable : 'euh... j'ai pas
regardé'. Faire un test de restauration au moins une fois par
trimestre. Une sauvegarde jamais restaurée est une sauvegarde
présumée morte."

ACRONYMES :
- Bind mount = montage direct d'un chemin de l'hôte dans le conteneur.
  Exemple : '-v /home/user/data:/var/lib/postgresql/data'. Dépendant de
  la machine hôte, non portable.
- Volume nommé = ressource Docker abstraite, portable. Exemple :
  '-v postgres_data:/var/lib/postgresql/data'. Docker gère
  l'emplacement physique.
- SQL = Structured Query Language. Les bases SQL historiques
  (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) ont toutes le même
  problème de verrou de fichier.
- WAL = Write-Ahead Log, journal des transactions PostgreSQL.

ANALOGIE FINALE :
"La persistance, c'est comme la conduite en montagne en hiver. Tant que
tout va bien, les règles paraissent exagérées. Le jour où ça dérape,
on comprend pourquoi elles existent. Les équipes qui n'ont jamais
perdu de données sont celles qui appliquent ces règles depuis
toujours — pas celles qui ont eu de la chance."

ERREUR FRÉQUENTE : 'deploy.replicas: 3' sur une base SQL.
Réponse à donner : "Catastrophe quasi immédiate. Trois instances
PostgreSQL vont essayer d'écrire dans le même volume (si constraint
fixe) ou dans trois volumes vides (si pas de constraint). Dans les
deux cas, corruption ou perte. Pour scaler une DB SQL, il faut la
réplication native de la DB (streaming replication PostgreSQL, Galera
pour MariaDB), PAS le scaling Swarm."

QUESTIONS À POSER ET RÉPONSES :

Q1 : "Pourquoi on ne peut pas scaler PostgreSQL comme un service web
classique ?"
R1 : "Parce qu'un service web est stateless : chaque requête est
indépendante, peu importe quelle instance la traite. PostgreSQL est
stateful : il maintient un état (les données du disque, les verrous
en mémoire, les transactions en cours). Deux instances PostgreSQL sur
le même volume se marchent dessus car elles ont chacune leur propre
vision de l'état, incompatibles. Pour avoir plusieurs instances de
DB en parallèle, il faut un protocole de consensus entre elles
(réplication), qui est intégré dans la DB elle-même, pas dans Swarm."

Q2 : "Quelle fréquence de sauvegarde vous paraît raisonnable ?"
R2 : "La bonne réponse dépend de 'combien de données vous acceptez de
perdre'. C'est ce qu'on appelle le RPO (Recovery Point Objective).
Ordre de grandeur pour une appli SaaS classique : sauvegarde
quotidienne + WAL archivés en continu, ce qui limite la perte à
quelques minutes. Pour un blog perso : une sauvegarde par jour
suffit. Pour de la banque : réplication synchrone, zéro perte
tolérée. La question à poser au métier : 'si on perd les données de
la dernière heure, c'est grave ?' La réponse oriente le budget et
l'architecture."

CONCLUSION À ÉNONCER :
"Si vous ne retenez qu'une chose de ce bloc : la persistance est un
problème de l'application, pas de l'orchestrateur. Swarm ne sauve pas
les données, il place les conteneurs. C'est à vous de concevoir votre
persistance en connaissance de cause."

Minutage : 5 minutes.
-->
