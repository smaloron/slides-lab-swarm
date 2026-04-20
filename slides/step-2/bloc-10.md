---
layout: section
---

# Bloc 10
## Déployer Redis

<!--
Bloc court : on refait la même chose qu'avec PostgreSQL, mais avec Redis, en insistant sur les différences de cas d'usage. Durée estimée : 20 minutes.

Pour introduire : "On vient de déployer PostgreSQL, une base relationnelle robuste. Maintenant, on va ajouter un outil complètement différent dans sa philosophie : Redis. Si PostgreSQL est le coffre-fort, Redis est le carnet de notes qu'on garde à portée de main. Les deux sont complémentaires et cohabitent dans 80% des stacks web modernes."

Petite histoire pour contextualiser : Redis a été créé en 2009 par Salvatore Sanfilippo, un développeur italien, pour résoudre un problème de performance sur son outil d'analyse web. Il avait besoin de quelque chose de plus rapide qu'une base classique. Aujourd'hui, Redis est utilisé par Twitter, GitHub, Stack Overflow, Instagram… pratiquement toutes les grandes plateformes en ont au moins un cluster.

Pourquoi ce bloc est court : les concepts de déploiement Swarm sont déjà acquis avec PostgreSQL. On se concentre sur les spécificités Redis.

Minutage de la slide de section : 30 secondes.
-->

---

# Redis : cache clé-valeur

<v-clicks>

- Stockage en mémoire, ultra rapide
- Modèle clé-valeur (pas de schéma)
- Cas d'usage : cache, sessions, compteurs, files
- Persistance optionnelle (snapshots, AOF)
- Single-thread mais très performant
- Millions d'opérations par seconde

</v-clicks>

<!--
Pour ouvrir la slide (sans la lire) : "Imaginez que vous travaillez dans une bibliothèque immense. Chercher un livre dans les rayonnages prend du temps : il faut marcher, vérifier la cote, redescendre l'échelle. C'est PostgreSQL. Maintenant, imaginez qu'à côté de votre bureau, vous avez une petite étagère avec les 50 livres les plus demandés. Vous les attrapez en une seconde. C'est Redis."

Acronymes à définir pour les apprenants :
- Redis = REmote DIctionary Server, littéralement "serveur de dictionnaire distant". Le mot "dictionary" au sens informatique signifie une structure clé→valeur.
- AOF = Append-Only File, journal d'écritures ajoutées en bout de fichier.
- RDB = Redis DataBase, format de snapshot binaire.
- RAM = Random Access Memory, mémoire vive (volatile).
- TTL = Time To Live, durée de vie.

Analogie supplémentaire : Redis = bloc-notes ultra-rapide sur le bureau. PostgreSQL = armoire d'archives classées. Les deux ont leur place, ils ne se remplacent pas.

Cas d'usage typiques à détailler :
- Cache d'une API (réponses mises en cache 5 min) : on évite de recalculer à chaque requête.
- Stockage de sessions utilisateur : l'ID de session → les infos utilisateur.
- Compteurs (visites, likes) : incrémentation atomique ultra rapide.
- Files de messages simples : LPUSH/RPOP.
- Rate limiting : "combien de requêtes cet utilisateur a-t-il faites dans la dernière minute ?"

Pourquoi single-thread ? Pour éviter les contentions de verrous. Comme c'est en RAM, un seul thread suffit à saturer le réseau avant de saturer le CPU. C'est contre-intuitif à l'ère du multi-cœur, mais ça marche. Pour scaler, on déploie plusieurs instances Redis.

Information supplémentaire intéressante : Redis peut faire environ 100 000 requêtes par seconde par cœur, là où PostgreSQL plafonne typiquement à quelques milliers de transactions par seconde. La différence s'explique par le stockage RAM vs disque, et l'absence de transactions ACID.

Erreur fréquente des apprenants : utiliser Redis comme base principale. Sans configuration fine de la persistance, un crash = données perdues. À réserver au cache et à l'éphémère. Quand un apprenant dit "on va tout mettre dans Redis, c'est plus rapide !", lui demander "que se passe-t-il si le serveur redémarre ?".

Autre erreur : confondre Redis et Memcached. Memcached est purement un cache, Redis offre des structures de données riches (listes, sets, hashes...) et une persistance optionnelle.

Questions à l'oral et leurs réponses :
- Q : "Pourquoi Redis est-il si rapide ?"
  R : Trois raisons cumulées : (1) les données sont en RAM et non sur disque, donc accès en nanosecondes au lieu de millisecondes ; (2) le modèle clé-valeur évite les calculs complexes (pas de JOIN, pas d'optimiseur de requêtes) ; (3) le single-thread évite le coût des verrous et du changement de contexte.

- Q : "Est-ce adapté pour stocker les données client d'une banque ?"
  R : Non. Même avec AOF, Redis n'offre pas les garanties ACID complètes de PostgreSQL. Pour des données critiques (soldes bancaires, dossiers médicaux, commandes e-commerce), il faut une base relationnelle. Redis convient pour le cache de ces données, pas pour leur stockage principal.

Minutage : 5 minutes.
-->

---

# Déployer Redis

```yaml
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == db
    command: ["redis-server", "--appendonly", "yes"]
```

<!--
Pour introduire la slide : "Vous allez voir qu'ajouter Redis à notre stack, c'est littéralement 10 lignes de YAML. C'est l'élégance de Docker Swarm : une fois qu'on a compris le pattern, on l'applique à n'importe quel service."

Contexte à donner : on ajoute ce service au fichier stack-pg.yml qu'on va renommer stack-infra.yml puisqu'il contient maintenant plusieurs services d'infrastructure. Ne pas oublier de déclarer "redis_data" dans la section volumes en bas du fichier, comme on l'a fait pour postgres_data.

Explication ligne par ligne :
- Ligne 1 : nom du service (redis), qui devient aussi le nom DNS interne. Les applis pourront se connecter via "redis://redis:6379".
- Ligne 2 : image officielle Redis version 7, variante Alpine. Alpine est une distribution Linux ultra-minimaliste (~5 Mo).
- Lignes 3-4 : volume nommé "redis_data" monté sur /data (le dossier où Redis écrit ses fichiers de persistance).
- Lignes 5-9 : une seule réplique, épinglée sur le nœud ayant le label role=db (notre worker1).
- Ligne 10 : commande custom qui écrase le CMD par défaut de l'image. "--appendonly yes" active l'AOF.

Points d'attention techniques :
- Alpine réduit l'image à ~35 Mo (vs ~130 Mo pour l'image standard basée Debian). Sur 100 serveurs, c'est 10 Go d'économie de bande passante et de stockage.
- AOF = journal de toutes les modifications, rejoué au redémarrage pour reconstruire l'état.
- Pas de mot de passe ici : le réseau overlay Swarm est isolé des réseaux externes. En production réelle, on mettrait --requirepass avec un secret Docker.
- Le port 6379 (port par défaut de Redis) n'est pas exposé à l'extérieur : seuls les autres services du stack peuvent y accéder.

Information intéressante : le nom "Alpine" vient des Alpes, et la distribution a été créée par un Norvégien. Elle utilise musl libc au lieu de glibc, d'où sa taille réduite. Attention, certaines librairies C compilées pour glibc ne fonctionnent pas sur Alpine.

Erreur fréquente : déployer Redis sans activer AOF et s'étonner de perdre des données après un redémarrage. Par défaut, seule la snapshot périodique RDB est active (toutes les 5 minutes si 10 clés ont changé, etc.). Entre deux snapshots, les écritures sont perdues en cas de crash.

Autre erreur fréquente : oublier de déclarer le volume dans la section volumes: en bas du compose. Swarm refuse alors le déploiement avec une erreur pas toujours claire.

Acronymes :
- RDB = Redis DataBase, format de snapshot binaire.
- AOF = Append-Only File.
- YAML = YAML Ain't Markup Language (acronyme récursif), format de configuration lisible.
- DNS = Domain Name System, service de résolution de noms.

Questions à l'oral et leurs réponses :
- Q : "Pourquoi épingler Redis sur le même nœud que Postgres ?"
  R : Pour la simplicité en formation : un seul nœud "data" à sauvegarder. En production réelle, on les sépare sur des nœuds différents pour : (1) éviter qu'une panne hardware prenne les deux services, (2) ne pas faire se concurrencer leur consommation de RAM.

- Q : "Que change Alpine par rapport à l'image standard ?"
  R : Trois choses : (1) taille réduite (~35 Mo au lieu de ~130 Mo), donc déploiement plus rapide et économie de stockage ; (2) surface d'attaque plus petite (moins de paquets installés = moins de failles potentielles) ; (3) utilise musl libc au lieu de glibc, ce qui peut poser problème avec certaines bibliothèques C natives. Pour Redis qui est auto-contenu, aucun impact.

Minutage : 5 minutes.
-->

---

# Tester Redis

```bash
# Sur worker1
multipass shell worker1

# Trouver le conteneur
docker ps | grep redis

# Entrer et tester
docker exec -it <ID> redis-cli
> SET hello "monde"
> GET hello
"monde"
> KEYS *
> exit
```

<!--
Pour introduire la slide : "Maintenant, le moment de vérité. On va parler à Redis en direct, en tapant des commandes dans son shell natif. C'est un peu comme ouvrir un terminal Python interactif : on tape, ça répond immédiatement."

Petite histoire pour contextualiser : redis-cli est volontairement spartiate. Pas de menu, pas d'auto-complétion sophistiquée par défaut. C'est un outil Unix au sens classique : il fait une chose, il la fait bien. Les développeurs qui utilisent Redis tous les jours finissent par connaître 20-30 commandes par cœur, et c'est suffisant pour 90% des cas.

Explication ligne par ligne :
- Ligne 2 : "multipass shell worker1" ouvre un shell SSH sur la VM worker1. On y va parce que c'est le nœud qui héberge Redis (épinglé via le label role=db).
- Ligne 5 : "docker ps | grep redis" liste les conteneurs en cours et filtre ceux qui contiennent "redis" dans le nom. On récupère l'ID court du conteneur (12 caractères hexa).
- Ligne 8 : "docker exec -it <ID> redis-cli" lance redis-cli *dans* le conteneur Redis en cours. Les flags -i (interactif) et -t (tty) permettent d'avoir un shell interactif.
- Ligne 9 : SET crée ou écrase une clé. C'est atomique : soit ça marche, soit ça ne marche pas. Pas de résultat partiel.
- Lignes 10-11 : GET lit la valeur. Retourne (nil) si la clé n'existe pas.
- Ligne 12 : KEYS * liste toutes les clés. TRÈS DÉCONSEILLÉ en production sur de grosses bases : bloque le serveur single-thread tant que la liste n'est pas construite.
- Ligne 13 : exit pour sortir de redis-cli et revenir au shell du conteneur.

Points d'attention :
- Redis est schemaless : on peut mettre ce qu'on veut comme clé et comme valeur. La clé est toujours une string. La valeur peut être une string, mais aussi une liste, un set, un hash, un sorted set, un stream, un bitmap, un HyperLogLog…
- Convention de nommage : séparer par des deux-points, ex "user:123:sessions", "cache:articles:latest". Ça simule une hiérarchie.
- KEYS * est à éviter en production : préférer SCAN qui parcourt par petits paquets sans bloquer.

Analogie : SET/GET = coller/lire un post-it sur le frigo. KEYS = lister tous les post-its du frigo (si le frigo est couvert, ça prend du temps !).

Information intéressante : il existe plus de 240 commandes Redis. Les plus utilisées : SET, GET, DEL, EXPIRE, INCR, LPUSH, RPOP, HSET, HGET, SADD, SMEMBERS, ZADD, ZRANGE. Documentation complète : https://redis.io/commands.

Erreur fréquente : taper les commandes en minuscules. Redis accepte les deux, mais la convention (et la documentation) utilise les majuscules pour les commandes et minuscules pour les arguments. Ça aide à relire.

Autre erreur : oublier les guillemets autour d'une valeur contenant des espaces. "SET hello bonjour le monde" échoue, "SET hello 'bonjour le monde'" fonctionne.

Acronymes :
- CLI = Command Line Interface, interface en ligne de commande.
- TTY = TeleTYpewriter, terminal (vestige historique des téléscripteurs).
- SSH = Secure SHell, protocole de connexion distante sécurisée.

Mini-exercice à proposer et sa correction :
- Énoncé : "Stockez un compteur de visites initialisé à 0, puis incrémentez-le trois fois et affichez sa valeur finale."
- Correction :
    SET visites 0         → OK
    INCR visites          → (integer) 1
    INCR visites          → (integer) 2
    INCR visites          → (integer) 3
    GET visites           → "3"
  Point à souligner : INCR est atomique. Si 100 clients incrémentent en même temps, le compteur final sera juste. C'est ce qui rend Redis parfait pour les compteurs de vues/likes.

Questions à l'oral et leurs réponses :
- Q : "Comment ajouter un TTL (durée de vie) sur une clé ?"
  R : Deux manières. En une commande : SET hello "monde" EX 60 (expire après 60 secondes). Ou en deux commandes : SET hello "monde" puis EXPIRE hello 60. On peut aussi vérifier le TTL restant avec TTL hello (retourne le nombre de secondes restantes, -1 si pas de TTL, -2 si la clé n'existe plus).

- Q : "Pourquoi KEYS * est dangereux en production ?"
  R : Parce que Redis est single-thread. La commande KEYS parcourt l'intégralité de l'espace de clés avant de retourner un résultat. Sur une base de 10 millions de clés, ça peut bloquer le serveur plusieurs secondes, pendant lesquelles aucune autre requête n'est traitée. Tous les clients connectés attendent. L'alternative est SCAN, qui parcourt par petits paquets (quelques centaines de clés) et retourne un curseur pour continuer, sans bloquer les autres requêtes.

Minutage : 5 minutes.
-->
