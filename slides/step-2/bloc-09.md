---
layout: section
---

# Bloc 9
## Déployer PostgreSQL

<!--
CONTEXTE POUR OUVRIR LE BLOC :
Jusqu'ici on a manipulé des concepts Swarm "à vide" : constraints, secrets, volumes, chacun présenté isolément. Maintenant on assemble TOUT sur un vrai service métier. C'est le moment où les apprenants réalisent que ces briques disparates forment un système cohérent.

Petite histoire à raconter : "Imaginez que vous reprenez le projet d'un collègue parti en congé. Il vous laisse 3 machines et vous dit : déploie la base de données, tiens les clés, et surtout ne perds aucune donnée. Ce qu'on va faire maintenant, c'est exactement ce scénario."

Analogie fil rouge : on construit une salle des coffres. Les volumes = les coffres eux-mêmes (le contenant physique). Les secrets = les clés. Les constraints = le plan du bâtiment qui dit où installer chaque coffre. PostgreSQL = la banque qu'on installe dedans.

Durée estimée : 35 minutes. Ce bloc rassemble tout ce qu'on a vu : constraints, secrets, volumes. PostgreSQL est le premier vrai service métier.

Minutage de la slide de section : 30 secondes.
-->

---

# Architecture cible (étape 1)

```mermaid
flowchart LR
    A[App back] --> P[(PostgreSQL)]
    P --> V[(Volume pg_data<br/>sur worker1)]
```

<!--
CONTEXTE AVANT DE COMMENTER LE SCHÉMA :
Avant de décrire ce que les apprenants voient, leur faire remarquer ce qui N'EST PAS sur le schéma : pas de load balancer devant la base, pas de réplication, pas de cluster. C'est volontaire. Une base SQL ne se scale pas horizontalement comme un front web, on verra pourquoi.

Pour l'instant, on déploie juste PostgreSQL. Le back viendra plus tard.

SENS DE LECTURE DU DIAGRAMME :
Gauche à droite, dans le sens du flux de données. L'app appelle la base, la base écrit dans son volume, le volume est physiquement sur worker1.

POINTS D'ATTENTION :
- Le volume est NOMMÉ (pg_data), pas un bind mount. Swarm le gère, on ne précise pas de chemin hôte.
- La base est ÉPINGLÉE sur worker1 via placement constraint (label role=db). Sinon Swarm pourrait la déplacer et la séparer de son volume.
- Une seule réplique (pas de scaling d'une base SQL).

ACRONYMES :
- PostgreSQL = base de données relationnelle open source, prononcée "post-grès-QL" ou "post-grès". Créée en 1986 à Berkeley.
- SQL = Structured Query Language, le langage standard d'interrogation des bases relationnelles.

POURQUOI POSTGRESQL ET PAS MYSQL ?
Préférence des architectures modernes : types avancés (JSON natif, géométrie), conformité stricte aux standards SQL, communauté très active, licence permissive. Le choix est aussi adapté aux besoins CDA.

ERREUR FRÉQUENTE :
Certains apprenants imaginent qu'on peut "dupliquer" la base sur 3 nœuds pour la haute dispo, comme on duplique un front. C'est une trappe classique : les bases SQL maîtres-esclaves ou en cluster demandent une configuration dédiée (Patroni, Citus, streaming replication...). Ce n'est pas du scope CDA et ça ne se fait pas avec un simple "replicas: 3".

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Pourquoi une seule réplique ?"
R : Parce qu'on ne peut pas avoir plusieurs instances PostgreSQL qui écrivent sur le MÊME volume en même temps, elles se corrompraient mutuellement. La réplication PostgreSQL existe mais c'est un tout autre sujet (streaming replication avec un nœud primaire et des nœuds de secours en lecture seule).

Q2 : "Que se passe-t-il si worker1 tombe ?"
R : Le service devient indisponible. Swarm ne peut pas redémarrer la task ailleurs car le volume n'existe que sur worker1. En revanche, les données sur disque sont préservées (tant que le disque lui-même n'est pas détruit). Au retour de worker1, le service reprend automatiquement avec toutes les données.

Minutage : 5 minutes.
-->

---

# Créer le secret du mot de passe

```bash
# Depuis le manager
echo "SuperMotDePasse42" | docker secret create pg_password -

# Vérifier
docker secret ls
```

<v-click>

Le secret sera consommé par le service PostgreSQL au déploiement.

</v-click>

<!--
CONTEXTE À RACONTER AVANT LE CODE :
Ordre des opérations ici est critique. On ne déploie PAS la base puis on ajoute le mot de passe. On prépare la clé, PUIS on installe le coffre. Inverser l'ordre force un redéploiement et révèle qu'on a travaillé à l'envers.

Petit vécu à partager : "En entreprise, j'ai vu des équipes passer 20 minutes à debugger un service qui crashait en boucle, pour finalement se rendre compte que le secret n'avait jamais été créé. Le message d'erreur 'secret not found' est littéral : il n'est pas là."

EXPLICATION LIGNE PAR LIGNE :
- Ligne 2 : "echo ... | docker secret create pg_password -". Le tiret final signifie "lire depuis stdin". Le pipe envoie la chaîne au processus sans l'écrire dans un fichier.
- Ligne 5 : "docker secret ls" liste tous les secrets du cluster. On voit le nom, l'ID, la date de création. On ne voit JAMAIS la valeur, c'est le principe.

POINT D'ATTENTION :
En production, on génère un mot de passe aléatoire fort (32 caractères minimum) avec un outil dédié, pas "SuperMotDePasse42". Le mot de passe en clair reste aussi dans l'historique shell (~/.bash_history), ce qui est un trou de sécurité.

BONNE PRATIQUE DE GÉNÉRATION :
openssl rand -base64 32 | docker secret create pg_password -
Cette commande génère 32 octets aléatoires, les encode en base64, et les envoie directement à Docker sans passer par le disque ni l'historique.

ANALOGIE :
On prépare les clés du coffre-fort avant d'y mettre les bijoux. Pas l'inverse. Et surtout : une fois que les clés sont dans le coffre, on ne peut plus les relire, on peut seulement les remplacer.

ERREUR FRÉQUENTE :
Déployer le service, voir l'erreur "secret not found", créer le secret, redéployer. Mieux vaut créer le secret d'abord.

Autre erreur : utiliser "echo -n" pour éviter le retour à la ligne final. Sur certains shells, le retour à la ligne finit dans le secret et PostgreSQL refuse de démarrer car le mot de passe comporte un caractère invisible. Avec "echo" simple, bash ajoute un \n ; le plus sûr est "printf" : printf "SuperMotDePasse42" | docker secret create ...

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Pourquoi créer le secret avant le service ?"
R : Parce que le service référence le secret au déploiement. Si le secret n'existe pas, Swarm refuse de démarrer les tasks et le service reste à 0/1 réplique. Créer le secret a posteriori ne "rattrape" pas la task déjà plantée, il faut forcer un redéploiement.

Q2 : "Comment générer un mot de passe fort en ligne de commande ?"
R : Plusieurs options : "openssl rand -base64 32" (portable), "pwgen -s 32 1" (si installé), "head -c 32 /dev/urandom | base64" (sans outil externe). L'idée commune : une source d'entropie cryptographique + un encodage ASCII.

Minutage : 3 minutes.
-->

---

# Stack PostgreSQL

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_password
    volumes:
      - pg_data:/var/lib/postgresql/data
    secrets:
      - pg_password
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == db
```

<!--
CONTEXTE À POSER AVANT LE CODE :
C'est LA slide de synthèse du bloc. Si un apprenant pouvait retenir un seul fichier de toute la journée, ce serait celui-ci. Prendre 30 secondes pour faire remarquer que chaque directive correspond à un concept déjà vu :
- environment + PASSWORD_FILE = la technique des secrets (on passe un chemin de fichier, pas la valeur)
- volumes = la persistance
- deploy.placement = les constraints
Ce n'est pas un fichier mystérieux, c'est 3 concepts assemblés.

Fichier de stack complet pour PostgreSQL. Toutes les briques vues précédemment sont réunies.

EXPLICATION LIGNE PAR LIGNE :
- Ligne 1 : version compose compatible Swarm. La 3.9 est la dernière version du schéma historique. Les versions "2.x" ne supportent pas Swarm.
- Ligne 4 : service postgres, image officielle version 16. On épingle la version majeure, pas "latest", pour éviter une mauvaise surprise lors d'une montée de version automatique.
- Lignes 6-9 : variables d'environnement. DB = nom de la base créée automatiquement au premier boot, USER = utilisateur principal, PASSWORD_FILE = chemin du fichier secret (c'est l'image Postgres officielle qui sait lire ce fichier).
- Lignes 10-11 : volume nommé pg_data, monté à /var/lib/postgresql/data qui est l'emplacement standard où PostgreSQL stocke ses données.
- Lignes 12-13 : le service utilise le secret pg_password, qui apparaîtra dans le conteneur à /run/secrets/pg_password.
- Lignes 14-18 : bloc deploy. Une seule réplique, sur un nœud role=db.

POINTS D'ATTENTION :
- Il FAUT déclarer les secrets et volumes globalement à la fin du fichier aussi (slide suivante).
- Le volume nommé sera créé automatiquement au premier déploiement.
- L'image postgres:16 fait environ 450 Mo, prévoir du temps au premier téléchargement. Sur les postes des apprenants en VM légère, ça peut prendre 2-3 minutes.

POURQUOI PASSWORD_FILE ET PAS PASSWORD ?
L'image officielle Postgres supporte les deux. Avec POSTGRES_PASSWORD (valeur brute), le mot de passe apparaît dans "docker inspect" et dans les logs de l'API Docker. Avec POSTGRES_PASSWORD_FILE, il reste confiné dans le tmpfs /run/secrets, lisible uniquement par le conteneur.

ERREUR FRÉQUENTE :
Oublier POSTGRES_DB ou POSTGRES_USER. Par défaut ça crée une base "postgres" avec l'utilisateur "postgres". Pas forcément ce qu'on veut, et surtout incohérent avec le reste de l'application qui tentera de se connecter à "appdb".

Autre erreur : écrire "POSTGRES_PASSWORD: /run/secrets/pg_password". L'image interprète ça comme un mot de passe dont la valeur littérale est "/run/secrets/pg_password". Le nom de la variable compte.

ACRONYMES :
- PostgreSQL = Postgres SQL.
- YAML = YAML Ain't Markup Language, format de configuration lisible, sensible à l'indentation (2 espaces, JAMAIS de tabulation).

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Où sera physiquement stocké le volume pg_data ?"
R : Sur worker1, puisque c'est là que la task tourne (constraint role=db). Docker crée le répertoire /var/lib/docker/volumes/infra_pg_data/_data sur l'hôte, et le monte dans le conteneur à /var/lib/postgresql/data.

Q2 : "Que se passe-t-il si je supprime la stack et que je la redéploie ?"
R : Le volume EXISTE TOUJOURS, car Docker ne supprime pas les volumes nommés en même temps que la stack. À la recréation, le service remonte sur le même volume, retrouve les fichiers de données, et les données sont conservées. C'est le but du TP suivant.

Minutage : 7 minutes.
-->

---

# Stack PostgreSQL — suite

```yaml
volumes:
  pg_data:

secrets:
  pg_password:
    external: true

networks:
  default:
    driver: overlay
```

<!--
CONTEXTE AVANT LE CODE :
Ces trois blocs sont souvent oubliés parce qu'ils semblent "techniques" et "à part". En réalité, ils CONNECTENT la stack au cluster. Sans eux, le fichier ne sait pas que pg_data doit être géré par Docker, ni que pg_password existe déjà ailleurs.

Analogie : dans une déclaration de travaux, vous décrivez la maison (services), puis vous listez les matériaux (volumes) et les équipements déjà présents sur le terrain (secrets external). Les deux parties sont nécessaires.

Fin du fichier : déclarations globales.

EXPLICATION LIGNE PAR LIGNE :
- Lignes 1-2 : déclaration du volume pg_data (sans options : Docker gère tout, driver local par défaut).
- Lignes 4-6 : déclaration du secret, marqué external: true. "external" signifie "le secret existe déjà dans le cluster, ne le crée pas, va juste le chercher". Sans cette mention, Swarm essaierait de le créer à partir d'un fichier source absent.
- Lignes 8-10 : réseau par défaut en mode overlay (crucial pour la communication multi-nœuds).

POINT D'ATTENTION SUR LE RÉSEAU :
- En Swarm, le driver doit être "overlay", pas "bridge" (valeur par défaut hors Swarm).
- Si on ne précise rien, Swarm utilise déjà un overlay par défaut pour les stacks. L'écrire explicitement est une bonne pratique documentaire : on signale au lecteur que c'est voulu.

ERREUR FRÉQUENTE :
Utiliser "driver: bridge" par habitude (vestige du Docker standalone). Swarm refusera de déployer avec une erreur explicite. C'est un classique pour qui passe de docker-compose à Swarm.

Autre erreur fréquente : oublier "external: true" sur le secret. Swarm cherche alors un fichier source sur disque et échoue avec "secret pg_password not found".

ANALOGIE :
Bridge = réseau local à votre domicile (une seule maison, tout le monde se voit). Overlay = internet qui relie plusieurs domiciles (chaque maison a sa propre adresse, un routage assure la communication). En Swarm, les conteneurs peuvent tourner sur des machines différentes : il faut du "routage" entre machines = overlay.

ACRONYMES :
- Overlay = littéralement "couche par-dessus". Ici, réseau virtuel qui encapsule les paquets dans un tunnel VXLAN entre les nœuds physiques.
- VXLAN = Virtual eXtensible LAN, protocole d'encapsulation réseau utilisé par Docker pour les réseaux overlay.

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Pourquoi overlay et pas bridge ?"
R : Parce que bridge est un réseau local à UNE machine. Les conteneurs d'une même machine peuvent se parler via bridge, mais pas ceux sur des machines différentes. Overlay crée un réseau virtuel qui traverse toutes les machines du Swarm, donc l'app-back sur worker2 peut résoudre "postgres" et atteindre la base sur worker1.

Q2 : "Que se passe-t-il si je ne déclare pas de réseau du tout ?"
R : Swarm en crée un automatiquement, de type overlay, nommé "infra_default" (nom de la stack + _default). Déclarer explicitement n'est pas strictement nécessaire, mais aide à documenter et à ajouter des options (chiffrement, sous-réseau, etc.) plus tard.

Minutage : 3 minutes.
-->

---

# Déployer et vérifier

```bash
# Déploiement
docker stack deploy -c stack-pg.yml infra

# Vérifier le service
docker stack services infra

# Vérifier les tasks (où tourne la DB ?)
docker service ps infra_postgres

# Logs
docker service logs infra_postgres
```

<!--
CONTEXTE AVANT D'EXÉCUTER :
Moment clé : on passe du papier au réel. Prévenir les apprenants qu'ils vont voir le premier démarrage de PostgreSQL, qui est plus long que les démarrages suivants (initialisation de la base système, création des catalogues). S'ils voient le service à "0/1" pendant 10-15 secondes, c'est normal, il ne faut pas paniquer et relancer.

Petit rituel de vérification que je conseille : toujours faire ces 4 commandes dans cet ordre. "deploy" - "services" - "ps" - "logs". Dans 95% des cas, c'est dans cet ordre qu'on trouve le problème quand il y en a un.

On déploie et on observe.

EXPLICATION LIGNE PAR LIGNE :
- Ligne 2 : déploiement. La stack s'appelle "infra", on complètera plus tard avec l'app back et le reverse proxy. Tous les objets créés seront préfixés par "infra_" (services, volumes, réseaux).
- Ligne 5 : liste des services de la stack. Colonne REPLICAS importante : "1/1" = OK, "0/1" = en cours ou en échec.
- Ligne 8 : liste des tasks, avec la colonne NODE qui confirme le placement sur worker1. Colonne CURRENT STATE donne le statut détaillé (Running, Starting, Failed).
- Ligne 11 : consultation des logs. On doit voir "database system is ready to accept connections".

POINTS D'ATTENTION :
- Au premier démarrage, PostgreSQL initialise sa base : ça peut prendre 10-20 secondes. Sur VM légère, jusqu'à 30-40 secondes.
- Les logs affichent les logs de TOUTES les tasks du service, agrégés. Si le service tourne depuis longtemps, ajouter --tail 50 pour ne voir que les dernières lignes.
- Si le conteneur plante, utiliser "docker service ps infra_postgres --no-trunc" pour voir l'erreur complète (sans troncature).

ASTUCE DE DEBUG :
Si le service reste à 0/1 sans erreur visible, c'est souvent que l'image est en cours de téléchargement sur le nœud cible. "docker service ps" affiche alors "Preparing". Patienter, ne pas relancer.

ERREUR FRÉQUENTE :
Lancer immédiatement des requêtes alors que Postgres n'a pas fini de s'initialiser. Attendre "ready to accept connections" dans les logs. Sinon on obtient "FATAL: the database system is starting up" et on croit à un bug.

Autre erreur : lancer "docker stack deploy" sans le flag "-c". La commande attend obligatoirement un fichier compose.

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Sur quel nœud voyez-vous la task ?"
R : Worker1, comme attendu grâce à la constraint "node.labels.role == db". Si ça tombe sur un autre nœud, c'est que le label n'a pas été posé ; vérifier avec "docker node inspect worker1 --format '{{.Spec.Labels}}'".

Q2 : "Que raconte le log ?"
R : Trois phases : initialisation (création des fichiers de données si volume vide), démarrage (lancement du processus), prêt ("database system is ready to accept connections"). Si le volume existe déjà, la phase 1 est sautée et ça démarre plus vite.

Q3 : "Si j'arrête puis redémarre la stack, les données sont-elles conservées ?"
R : Oui. "docker stack rm" supprime les services et le réseau, mais PAS les volumes nommés. À la recréation, la constraint envoie la task sur worker1, qui a conservé /var/lib/docker/volumes/infra_pg_data. PostgreSQL retrouve ses fichiers et démarre sans réinitialiser. C'est ce qu'on vérifie dans l'exercice suivant.

Minutage : 7 minutes.
-->

---

# Test de connexion

```bash
# Se connecter en SSH au worker1 (où tourne la DB)
multipass shell worker1

# Trouver le conteneur PostgreSQL
docker ps | grep postgres

# Entrer dans le conteneur
docker exec -it <ID_CONTENEUR> psql -U appuser -d appdb

# Dans psql
\dt    -- Liste les tables (aucune pour l'instant)
\q     -- Quitter
```

<!--
CONTEXTE À RACONTER :
Premier contact direct avec la base. Jusqu'ici on a manipulé des fichiers YAML et des commandes Docker, maintenant on entre DANS la base. Beaucoup d'apprenants débutants n'ont jamais tapé une commande psql ; leur montrer que c'est un prompt comme un autre, avec des commandes méta préfixées par "\".

Anecdote utile : psql est l'un des clients en ligne de commande les plus anciens et les plus puissants du monde open source. On peut y faire presque autant de choses que dans pgAdmin ou DBeaver, avec l'avantage d'être disponible par SSH partout.

On ouvre la base et on vérifie qu'elle est accessible.

ACRONYMES :
- psql = client en ligne de commande de PostgreSQL. "p" pour PostgreSQL, "sql" pour le langage. Livré avec l'image officielle, donc disponible dans le conteneur sans installation.
- SSH = Secure SHell, protocole de connexion distante chiffrée.

EXPLICATION LIGNE PAR LIGNE :
- Ligne 2 : on va sur worker1 puisque la DB y tourne. "multipass shell" ouvre un shell interactif sur la VM cible (équivalent de ssh).
- Ligne 5 : on identifie l'ID ou le nom du conteneur. Le nom contient "infra_postgres" et un suffixe aléatoire.
- Ligne 8 : exec interactif (-it) dans le conteneur. "-i" pour input interactif, "-t" pour allouer un pseudo-terminal. On lance psql avec -U (user) et -d (database).
- Lignes 11-12 : commandes psql. "\dt" (describe tables) liste les tables ; "\l" liste les bases ; "\du" liste les utilisateurs ; "\q" sort.

POINT D'ATTENTION :
Postgres ne demande PAS de mot de passe ici car on est en local dans le conteneur (authentification "trust" pour les connexions depuis localhost par défaut dans l'image officielle). Depuis l'extérieur (réseau overlay, autre conteneur), le mot de passe serait nécessaire via l'authentification md5 ou scram-sha-256.

ERREUR FRÉQUENTE :
Faire "docker exec" sur le manager alors que la task tourne sur worker1. Le conteneur n'existe pas sur le manager. Erreur "No such container". Toujours se connecter au bon nœud d'abord. Le réflexe à instaurer : "docker service ps" AVANT "docker exec", pour savoir où aller.

Autre erreur : oublier "-it", ce qui donne une session psql sans prompt, qui se ferme immédiatement.

ALTERNATIVE PLUS ERGONOMIQUE :
docker exec -it $(docker ps -q -f name=infra_postgres) psql -U appuser -d appdb
Cette commande récupère automatiquement l'ID du conteneur via un filtre sur le nom. Plus d'ID à copier-coller.

QUESTIONS À POSER À L'ORAL (avec réponses) :
Q1 : "Pourquoi on ne peut pas lancer psql directement depuis le manager ?"
R : Parce que "docker exec" s'exécute sur le daemon Docker LOCAL. Depuis le manager, on parle au daemon du manager, qui ne voit pas les conteneurs de worker1. Pour exécuter une commande dans un conteneur, il faut être sur le nœud qui l'héberge. (En avancé : "docker -H ssh://worker1 exec ..." permet de cibler un daemon distant, mais c'est un détour.)

Q2 : "Comment rendre la base accessible depuis un autre conteneur ?"
R : Par son nom de service "postgres" sur le réseau overlay. Dans l'app back, la chaîne de connexion sera quelque chose comme "postgresql://appuser:xxx@postgres:5432/appdb". Swarm gère une DNS interne qui résout "postgres" vers l'IP virtuelle du service, et load-balance vers la task qui tourne (ici, la seule, sur worker1).

Minutage : 7 minutes.
-->

---

# Exercice PostgreSQL

<v-clicks>

**À vous :**

1. Créer une table `users (id, name)` dans la base
2. Insérer 2 lignes
3. Sortir du conteneur
4. Arrêter la stack avec `docker stack rm infra`
5. Redéployer la stack
6. Re-vérifier : les données sont-elles toujours là ?

</v-clicks>

<!--
CONTEXTE POUR LANCER L'EXERCICE :
C'est LE moment de vérité du bloc. Tout ce qui a été dit sur la persistance des volumes est abstrait jusqu'à ce qu'on le vérifie de ses propres yeux. Encourager les apprenants à faire l'exercice MÊME s'ils sont convaincus que ça va marcher. Voir les données survivre à la destruction d'une stack, c'est un déclic pédagogique.

Mise en scène à proposer : "Faites-moi la démo inverse aussi : après avoir vérifié la persistance, supprimez explicitement le volume avec 'docker volume rm infra_pg_data', redéployez, et constatez que la table 'users' a disparu. Ça cadre bien la différence entre 'stack rm' (safe) et 'volume rm' (destructif)."

Exercice clé : démontrer la persistance du volume.

CORRECTION DÉTAILLÉE :

Étape 1 - Créer la table (dans psql, depuis worker1) :


CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL
);


Note : SERIAL = entier auto-incrémenté (équivalent AUTO_INCREMENT en MySQL). PRIMARY KEY implique NOT NULL et UNIQUE.

Étape 2 - Insérer 2 lignes :


INSERT INTO users (name) VALUES ('Alice'), ('Bob');
SELECT * FROM users;


Étape 3 - Sortir :


\q
exit

Le "\q" quitte psql. Le "exit" quitte le conteneur (retour sur worker1). Un second "exit" revient sur le manager si on était en SSH.

Étape 4 - Arrêter la stack (depuis le manager) :


docker stack rm infra


Vérification : "docker service ls" ne doit plus rien lister pour infra. "docker ps" sur worker1 ne doit plus montrer de conteneur postgres.

Vérification cruciale : "docker volume ls" SUR WORKER1 doit TOUJOURS montrer "infra_pg_data". C'est la preuve que le volume survit à la suppression de la stack.

Étape 5 - Redéployer :


docker stack deploy -c stack-pg.yml infra

Attendre 10-15 secondes. Les logs cette fois ne montrent PAS "initdb", seulement "database system was shut down" puis "ready to accept connections". Différence importante : PostgreSQL a retrouvé ses fichiers, il n'a rien initialisé.

Étape 6 - Vérifier la persistance :


# Sur worker1
docker exec -it $(docker ps -q -f name=infra_postgres) psql -U appuser -d appdb

Dans psql :


SELECT * FROM users;

Résultat attendu : Alice et Bob sont toujours là, avec leurs IDs 1 et 2. Succès.

MESSAGE PÉDAGOGIQUE À MARTELER :
La stack est supprimée, le conteneur disparaît, mais le VOLUME reste sur worker1. À la recréation, la base remonte sur le même volume (car même nœud via constraint), et retrouve ses données. C'est exactement pour ça qu'on a mis la constraint role=db : sans elle, Swarm aurait pu envoyer la nouvelle task sur worker2, et on aurait cru avoir perdu les données (en réalité elles seraient toujours sur worker1, mais la nouvelle task serait sur un volume vide de worker2).

ERREUR FRÉQUENTE :
Au point 6, faire "docker volume ls" sur le manager et ne rien voir. Normal : le volume est sur worker1, pas sur le manager. Se connecter à worker1 et "docker volume ls" montre bien "infra_pg_data". Les volumes Docker sont locaux à chaque nœud, il n'y a pas de vue cluster unifiée.

Autre erreur : faire "docker stack rm infra" puis "docker volume rm infra_pg_data" avant de redéployer, en croyant "nettoyer". Cela DÉTRUIT les données. C'est irréversible sans sauvegarde.

QUESTIONS APRÈS EXERCICE (avec réponses) :

Q1 : "Que se passerait-il si le worker1 était détruit ?"
R : Perte totale des données. Le volume est sur le disque de worker1 uniquement, aucune réplication. Swarm ne pourrait pas redémarrer la task ailleurs car le volume n'existerait nulle part ailleurs, et même en relâchant la constraint, la nouvelle task partirait sur un volume vide.

Q2 : "Comment garantir la survie à la panne de worker1 ?"
R : Plusieurs stratégies complémentaires : (a) sauvegardes régulières via pg_dump exportées hors du nœud (rsync, S3, etc.) ; (b) réplication PostgreSQL native (streaming replication) vers une instance de standby sur un autre nœud ; (c) stockage répliqué au niveau bloc (NFS, GlusterFS, solutions cloud type EBS multi-AZ) ; (d) en cloud managé, externaliser complètement la base (RDS, Cloud SQL). Pour le scope CDA, la bonne réponse attendue est "sauvegardes pg_dump régulières stockées ailleurs".

Q3 (bonus) : "Pourquoi la table a-t-elle survécu mais pas la session psql ?"
R : Parce que la session psql est un processus éphémère dans le conteneur, alors que la table est un fichier sur disque dans /var/lib/postgresql/data. Le conteneur a été détruit (processus tués, système de fichiers conteneur effacé), mais le volume monté reste sur l'hôte.

Minutage : 15 min exo + 5 min debrief.
-->
