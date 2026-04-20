---
layout: section
---

# Bloc 11
## Déployer MongoDB

<!--
Bloc symétrique au précédent (Redis). Durée estimée : 20 minutes.

Transition pour l'oral :
"On a vu PostgreSQL pour les données relationnelles bien structurées, Redis pour la vitesse pure avec du clé-valeur. Il nous manque le troisième pilier de l'écosystème moderne : la base orientée document. On termine donc notre trio avec MongoDB."

Petite anecdote pour introduire :
- Le nom "MongoDB" vient de "huMONGOus" (énorme en anglais). Le projet est né en 2007 chez 10gen (rebaptisée MongoDB Inc. en 2013), fondée par les créateurs de DoubleClick (régie publicitaire rachetée par Google). Ils avaient été frustrés par les limites des bases SQL pour gérer des volumes publicitaires massifs avec des formats de données très variables.
- MongoDB est devenue la base NoSQL la plus téléchargée au monde, et a démocratisé le modèle document.
- Aujourd'hui c'est une société cotée en bourse (ticker MDB).

Pourquoi le citer en formation CDA : parce qu'en entreprise, un développeur rencontrera très probablement MongoDB à un moment donné, que ce soit dans une stack MEAN/MERN (avec Node et React/Angular), un projet data, ou un microservice qui a besoin de flexibilité de schéma.

Minutage de la slide de section : 30 secondes.
-->

---

# MongoDB : base documentaire

<v-clicks>

- Stocke des documents JSON (BSON en interne)
- Schemaless : souplesse du modèle
- Cas d'usage : catalogues, logs, contenus variables
- Index, agrégation, recherche textuelle
- Scalabilité horizontale native (sharding)
- Concurrent direct des bases relationnelles

</v-clicks>

<!--
Contexte à donner à l'oral avant de lire la slide :
"MongoDB est né d'une frustration. Dans les années 2000, les applications web évoluaient vite : une startup changeait le modèle de données toutes les semaines. Or, en SQL, modifier un schéma (ALTER TABLE) sur une table de millions de lignes est lent, voire bloquant. Les développeurs voulaient pouvoir ajouter un champ sans migration. C'est exactement ce que MongoDB propose."

Acronymes à définir :
- JSON = JavaScript Object Notation, format texte de données né avec JavaScript dans les années 2000, devenu le standard d'échange sur le web (remplaçant XML).
- BSON = Binary JSON. Même logique que JSON mais stocké en binaire : plus compact, plus rapide à parser, et supporte des types supplémentaires (dates, ObjectId, binaire).
- NoSQL = "Not Only SQL". Terme générique pour les bases non-relationnelles apparues vers 2009. Inclut : clé-valeur (Redis), document (MongoDB), colonne (Cassandra), graphe (Neo4j).
- Sharding = partitionnement horizontal des données sur plusieurs serveurs. Permet de dépasser les limites d'une seule machine.

Analogie filée à raconter :
"Imaginez un magasin. PostgreSQL c'est un meuble à tiroirs parfaitement étiquetés : chaque tiroir a une taille fixe, chaque case a un rôle précis. MongoDB c'est un entrepôt avec des cartons : dans un carton vous mettez ce que vous voulez, deux cartons peuvent contenir des choses totalement différentes. Redis, c'est des post-its collés sur votre bureau pour ce qu'il faut avoir sous la main immédiatement."

Exemple concret pour frapper les esprits :
"Prenez un site e-commerce qui vend à la fois des livres et des t-shirts. Un livre a : titre, auteur, ISBN, nombre de pages, éditeur. Un t-shirt a : taille, couleur, matière, genre. En SQL, soit vous faites deux tables séparées, soit une table avec plein de colonnes NULL. En MongoDB, chaque produit est un document avec uniquement les champs qui ont un sens pour lui. C'est naturel."

Cas d'usage typiques (à énumérer) :
- CMS / blog : articles avec champs variables (tags, métadonnées, blocs de contenu).
- Catalogue produit e-commerce : attributs différents par produit.
- Stockage de logs applicatifs hétérogènes.
- IoT : capteurs envoyant des données de structures variées.
- Profils utilisateurs riches (réseaux sociaux, gaming).

Erreur fréquente des apprenants : croire que "MongoDB remplace SQL" ou que "NoSQL est plus moderne donc toujours mieux". C'est faux. MongoDB et PostgreSQL sont complémentaires. Pour du transactionnel strict (banque, facturation), SQL reste plus adapté car il garantit nativement l'ACID.

Question 1 à l'oral : "Dans une application e-commerce, quelle base utiliser pour quoi ?"
Réponse attendue :
- Catalogue produit → MongoDB (attributs variables par type de produit).
- Commandes, facturation, paiements → PostgreSQL (besoin ACID strict, intégrité référentielle).
- Panier, sessions utilisateur → Redis (rapide, peut être éphémère).
- Recherche produit → MongoDB (index texte) ou Elasticsearch si volumétrie élevée.
- Authentification / droits → PostgreSQL (relations complexes).
La leçon : on n'utilise pas UNE base mais PLUSIEURS, chacune pour ce qu'elle fait le mieux. C'est ce qu'on appelle la "polyglot persistence".

Question 2 à l'oral : "Quand préférer MongoDB à PostgreSQL ?"
Réponse attendue :
Préférer MongoDB quand :
- Les données sont naturellement hiérarchiques ou imbriquées.
- Le schéma évolue vite (produit en early stage, itérations fréquentes).
- On a besoin de scalabilité horizontale native (sharding intégré).
- Les données sont semi-structurées (logs, événements, IoT).
- On veut prototyper rapidement sans migrations.
Préférer PostgreSQL quand :
- Il y a des transactions financières ou critiques.
- Les relations entre entités sont nombreuses et complexes.
- On a besoin de reporting avec jointures lourdes.
- On veut des contraintes d'intégrité fortes (foreign keys, checks).
- L'équipe maîtrise SQL et veut un outil éprouvé.

Minutage : 5 minutes.
-->

---

# Déployer MongoDB

```yaml
  mongo:
    image: mongo:7
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD_FILE: /run/secrets/mongo_password
    volumes:
      - mongo_data:/data/db
    secrets:
      - mongo_password
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.role == db
```

<!--
Introduction à l'oral (pour ne pas lire le YAML) :
"On retrouve exactement le même pattern que pour Postgres et Redis. Une fois qu'on a intégré ce schéma (image + env + volume + secret + placement), on peut déployer n'importe quelle base dans Swarm en quelques minutes. C'est ça la force de Docker : homogénéiser le déploiement."

Avant d'appliquer la stack, rappeler trois gestes à faire dans l'ordre :
1. Créer le secret : printf "monMotDePasse" | docker secret create mongo_password -
2. Déclarer le volume (mongo_data) dans la section volumes: du compose.
3. Déclarer le secret en external: true dans la section secrets: du compose.
Sinon : la task Swarm restera en boucle "starting → failing" et les logs montreront "FATAL: authentication failed".

Explication ligne par ligne du YAML :
- Ligne 2 : image officielle MongoDB 7 (dernière LTS au moment du cours). Image maintenue par MongoDB Inc., environ 700 Mo compressée.
- Lignes 3-5 : déclaration de l'utilisateur root. MongoDB supporte nativement le suffixe _FILE pour lire la valeur depuis un fichier — pratique pour les secrets Docker qui sont exposés sous /run/secrets/.
- Lignes 6-7 : volume nommé monté sur /data/db, chemin par défaut de stockage des données MongoDB.
- Lignes 8-9 : déclaration de l'utilisation du secret mongo_password. Sans cette ligne, le fichier /run/secrets/mongo_password n'existerait pas dans le conteneur.
- Lignes 10-14 : déploiement forcé sur un nœud étiqueté "db" (contrainte de placement Swarm).

Points d'attention à soulever :
- L'image mongo:7 pèse ~700 Mo. Sur une connexion de formation, prévoir quelques minutes pour le premier pull. Pour alléger : mongo:7-jammy (basée sur Ubuntu, plus légère en couches). Il n'existe pas de variante Alpine officielle pour MongoDB (raison historique : dépendances glibc).
- Le premier démarrage crée la structure de base (WiredTiger, _admin, _local...) en ~30 secondes. Les suivants sont quasi instantanés.
- L'utilisateur root "admin" créé ici est root au sens MongoDB, pas au sens Linux. En production, créer un utilisateur applicatif avec droits restreints à une seule base (rôle "dbOwner" ou "readWrite").

Acronymes à définir :
- INITDB = initialisation de la base. Les variables d'environnement MONGO_INITDB_* ne sont lues qu'au tout premier démarrage, quand le répertoire /data/db est vide.
- LTS = Long Term Support, version supportée longtemps par l'éditeur.

Analogie à raconter :
"MONGO_INITDB_ROOT_USERNAME, c'est comme le mot de passe initial de votre box internet quand l'installateur l'allume la première fois. Une fois configurée, si vous changez le Post-it de l'installateur, la box s'en moque : elle utilise le mot de passe enregistré en interne. Pareil pour MongoDB."

Erreur fréquente : oublier l'ordre. Les apprenants collent le YAML, font docker stack deploy, la task boucle en failing. Il faut créer le secret AVANT. Leur faire perdre un peu de temps là-dessus est formateur.

Question 1 à l'oral : "Pourquoi /data/db ?"
Réponse : c'est le chemin codé en dur dans l'image officielle MongoDB (instruction VOLUME /data/db dans le Dockerfile de l'image). Ce chemin est conventionnel et universel : tous les tutoriels, toutes les docs, tous les outils de backup MongoDB le supposent. On aurait pu le changer (--dbpath) mais ça compliquerait la vie sans apporter de valeur. Règle générale : ne pas se battre contre les conventions des images officielles, sauf raison impérieuse.

Question 2 à l'oral : "Que se passe-t-il si je change MONGO_INITDB_ROOT_USERNAME après le premier démarrage ?"
Réponse : rien du tout. Les variables MONGO_INITDB_* ne sont évaluées qu'à la toute première exécution, quand /data/db est vide. L'image contient un script d'entrypoint qui vérifie "le répertoire de données est-il initialisé ?" — si oui, elle ignore les variables d'init. Pour changer le mot de passe ensuite, il faut se connecter et faire db.changeUserPassword(). Pour tout réinitialiser, il faut supprimer le volume (docker volume rm mongo_data) — ce qui détruit aussi les données. Leçon : à traiter avec précaution en production.

Minutage : 7 minutes.
-->

---

# Tester MongoDB

```bash
# Sur worker1
multipass shell worker1
docker ps | grep mongo

# Entrer dans le shell mongo
docker exec -it <ID> mongosh -u admin -p
# (taper le mot de passe)

# Quelques commandes
> use appdb
> db.users.insertOne({ name: "Alice", age: 30 })
> db.users.find()
> exit
```

<!--
Introduction à l'oral :
"On va refaire exactement le même exercice qu'avec Redis : se connecter, insérer, relire, sortir. Le but est que vous voyiez à quel point l'API de Mongo est différente : au lieu de SET/GET, on parle en termes de collections et de documents. La syntaxe ressemble à du JavaScript parce que mongosh est un interpréteur JS embarqué — on pourrait littéralement écrire des boucles for et des if dedans."

Histoire à raconter pour contextualiser :
"Dans une base SQL classique, avant d'insérer, il faut créer la table avec ses colonnes. Imaginez que vous receviez un nouveau collaborateur : en SQL, vous l'accueillez avec un formulaire administratif pré-imprimé à remplir case par case. En MongoDB, vous lui tendez une feuille blanche et vous dites 'écris ce que tu veux qu'on sache sur toi'. Liberté totale. Mais attention : la liberté vient avec une responsabilité, celle de la cohérence de vos données, que vous devez gérer côté application."

Acronymes à définir :
- mongosh = MongoDB Shell. Le client officiel depuis MongoDB 5. Remplace l'ancien "mongo" (déprécié). Basé sur Node.js, supporte les promesses async/await et un excellent autocomplete.
- CLI = Command Line Interface, interface en ligne de commande.

Explication ligne par ligne :
- Lignes 2-3 : accès SSH au nœud worker1 via multipass, puis identification du conteneur mongo avec filtre grep.
- Ligne 6 : entrée dans mongosh avec authentification. Le -p sans valeur demande un prompt interactif (masqué).
- Ligne 7 : saisie du mot de passe. mongosh masque l'entrée (pas d'écho à l'écran).
- Ligne 10 : "use appdb" bascule le contexte courant sur la base "appdb". Si elle n'existe pas, elle est créée virtuellement — elle n'apparaîtra réellement sur disque qu'à la première écriture.
- Ligne 11 : insertion d'un document JSON dans la collection "users". Si la collection n'existe pas, elle est créée à la volée. MongoDB assigne un _id automatique (ObjectId) si on n'en fournit pas.
- Ligne 12 : db.users.find() sans argument = lecture de tous les documents, équivalent de SELECT * FROM users en SQL.
- Ligne 13 : sortie propre du shell.

Points d'attention :
- Pas de CREATE DATABASE, pas de CREATE COLLECTION. Tout est créé à la volée. C'est déroutant pour les apprenants venant de SQL.
- Le document est un objet JSON arbitraire. On peut imbriquer des tableaux, des sous-objets : { name: "Alice", skills: ["JS", "Python"], address: { city: "Paris" } }. C'est la force du modèle document.
- mongosh est un VRAI environnement JavaScript. On peut faire : for (let i = 0; i < 100; i++) db.users.insertOne({ id: i }).

Analogie sur la flexibilité :
"SQL c'est un formulaire papier avec des cases pré-imprimées. Ajouter une case = imprimer un nouveau formulaire ET ressaisir tous les anciens avec la nouvelle case. Mongo, c'est une feuille vierge : chacun écrit ce qu'il a à dire. Le mois prochain, on ajoute un champ 'téléphone' ? On le rajoute sur les NOUVEAUX documents, les anciens restent tels quels. Pas de migration, pas de downtime."

Erreurs fréquentes des apprenants :
- Oublier les virgules entre les champs d'un document : MongoDB rejette avec une erreur de syntaxe.
- Confondre db et une variable : db est un objet global de mongosh représentant la base courante.
- Essayer de taper les commandes sans le préfixe "db." : db.users.find() fonctionne, users.find() échoue.

Question 1 à l'oral : "Quelle est la différence entre insertOne et insertMany ?"
Réponse : insertOne prend un seul document ({ name: "Alice" }). insertMany prend un tableau de documents ([{ name: "Alice" }, { name: "Bob" }]). insertMany est plus performant pour les lots : un seul aller-retour réseau au lieu de N. Comportement par défaut d'insertMany : "ordered" — si un document échoue (clé dupliquée par exemple), les suivants ne sont pas traités. Avec l'option { ordered: false }, MongoDB continue malgré les erreurs et remonte un rapport final. Bonne pratique : toujours préférer insertMany quand on a plus d'un document à insérer.

Question 2 à l'oral : "Si j'insère un document avec un champ 'email', puis un autre sans ce champ, que se passe-t-il ?"
Réponse : les deux documents coexistent dans la même collection, sans erreur. MongoDB n'impose aucun schéma par défaut. C'est à l'application (ou à une couche ODM comme Mongoose côté Node.js) de garantir la cohérence. Depuis MongoDB 3.6, on peut déclarer des "schema validators" avec $jsonSchema au niveau de la collection pour imposer des règles (champs obligatoires, types, plages de valeurs). Bonne pratique en production : toujours définir des validators, pour éviter que la souplesse initiale se transforme en chaos de données au bout de 6 mois.

Mini-exercice suggéré (correction) :
Énoncé : "Insérez 3 produits dans une collection 'products', avec des attributs différents par produit (un livre, un t-shirt, un jeu vidéo). Puis retrouvez uniquement le livre."
Correction attendue :
> use shop
> db.products.insertMany([
    { type: "book", title: "1984", author: "Orwell", pages: 328 },
    { type: "tshirt", size: "M", color: "red", material: "cotton" },
    { type: "game", platform: "PS5", genre: "RPG", ageRating: 16 }
  ])
> db.products.find({ type: "book" })
Points pédagogiques à souligner dans la correction :
- Les 3 documents n'ont quasiment aucun champ en commun (à part type et _id) et pourtant ils vivent ensemble.
- Le filtre find({ type: "book" }) ressemble à un WHERE SQL mais s'écrit comme un objet JSON.

Minutage : 7 minutes.
-->

---

# Redis vs MongoDB : quand choisir quoi ?

| Critère             | Redis                       | MongoDB                      |
|---------------------|-----------------------------|------------------------------|
| Modèle              | Clé-valeur                  | Document JSON                |
| Stockage            | Principalement RAM          | Disque avec cache            |
| Performance         | Extrême (microsecondes)     | Élevée (millisecondes)       |
| Volume typique      | Go                          | To                           |
| Cas d'usage         | Cache, sessions, queues     | Données métier, catalogues   |
| Requêtes            | Simples                     | Riches (filtres, agrégation) |

<!--
Introduction à l'oral (pour ne pas lire le tableau) :
"Ce tableau est probablement la slide la plus importante de ce bloc. Beaucoup de débutants mettent 'Redis' et 'MongoDB' dans le même sac appelé 'NoSQL' et ne savent plus lequel choisir. Oui, les deux sont NoSQL, mais ils répondent à des problèmes RADICALEMENT différents. Un peu comme dire 'une moto et un camion, c'est pareil, les deux ont des roues et un moteur'."

Concept à introduire : la "polyglot persistence" (Martin Fowler, 2011). L'idée que dans une application moderne, on n'utilise plus une seule base mais plusieurs, chacune pour ce qu'elle fait le mieux. Exemple typique d'une app : PostgreSQL pour les données métier, Redis pour le cache/session, MongoDB pour les logs/analytics, Elasticsearch pour la recherche.

Acronymes à définir :
- RAM = Random Access Memory, mémoire vive volatile, rapide (nanosecondes) mais perdue à l'extinction.
- Go / To = Giga-octets / Téra-octets. 1 To = 1000 Go.
- TPS = Transactions Per Second, nombre d'opérations par seconde qu'une base peut traiter.

Points à faire ressortir ligne par ligne :
- Modèle : Redis manipule des clés simples (chaînes, listes, sets). MongoDB manipule des documents structurés et imbriqués.
- Stockage : Redis tient tout en RAM (persistance optionnelle). MongoDB écrit sur disque avec un cache RAM intelligent (WiredTiger).
- Performance : Redis répond en microsecondes (10^-6 s), Mongo en millisecondes (10^-3 s). Facteur 1000 d'écart sur les opérations simples.
- Volume : Redis limité par la RAM de la machine (typiquement quelques Go à quelques centaines de Go). Mongo peut gérer des téraoctets sur disque.
- Requêtes : Redis propose des GET/SET/LPUSH/ZADD très spécifiques. Mongo propose un langage de requête riche (find, aggregate, match, group, sort).

Analogie sportive à raconter :
"Imaginez Redis comme un sprinter sur 100 mètres : imbattable sur la distance courte, mais incapable de courir un marathon. MongoDB, c'est le marathonien : moins rapide au départ, mais il tient la distance sur de gros volumes et des requêtes complexes. Un bon coach ne demande pas au sprinter de courir un marathon, ni l'inverse. Un bon architecte logiciel non plus."

Erreurs fréquentes des apprenants :
- Utiliser Redis pour stocker des données critiques sans configurer la persistance (AOF/RDB) → perte totale au premier reboot.
- Utiliser MongoDB comme cache pour pallier des requêtes SQL lentes → Redis serait 100 à 1000 fois plus rapide pour ça.
- Stocker des sessions utilisateur dans MongoDB → gaspillage, Redis est conçu exactement pour ça avec TTL automatique.

Question 1 à l'oral : "Dans une appli de chat en temps réel, qui gère quoi ?"
Réponse :
- Redis : présence des utilisateurs (qui est en ligne), compteurs de messages non lus, liste des derniers messages d'un canal (List avec LPUSH + LTRIM pour garder les 100 derniers), pub/sub pour pousser les messages en temps réel.
- MongoDB : historique complet des conversations (consultable à l'ancienne), profils utilisateurs, métadonnées des canaux, recherche dans les archives.
- PostgreSQL : comptes utilisateurs, abonnements payants, facturation.
La leçon : les trois bases coexistent, chacune sur son créneau.

Question 2 à l'oral : "Pour le catalogue d'un supermarché en ligne, lequel choisir ?"
Réponse : MongoDB, sans hésiter. Raisons :
- Les produits ont des attributs très variés (une bouteille de vin a un "millésime", un yaourt a une "DLC", un t-shirt une "taille"). Modèle document = idéal.
- Le catalogue évolue tout le temps (nouveaux produits, nouveaux attributs marketing). Schéma flexible = gain de temps.
- La lecture est massive (clients qui consultent), l'écriture modérée (mise à jour catalogue le matin). MongoDB encaisse bien ce profil.
- Pour la recherche : index texte natif de Mongo ou, si la volumétrie est élevée, un couplage avec Elasticsearch.
Ce qu'on ne mettrait PAS dans Mongo pour ce même site : les commandes (SQL, besoin ACID), les paniers (Redis, éphémère et rapide).

Mini-exercice de synthèse (correction) :
Énoncé : "Vous concevez une plateforme de streaming vidéo. Listez 4 bases que vous utiliseriez et ce que chacune stockerait."
Correction :
- PostgreSQL : comptes utilisateurs, abonnements, moyens de paiement, historique de facturation.
- MongoDB : catalogue des vidéos (métadonnées riches : titre, genres multiples, casting, langues, sous-titres), commentaires des utilisateurs, profils de recommandation.
- Redis : sessions, compteur de vues en temps réel, file d'attente des transcodages, cache des pages d'accueil.
- Un stockage objet type S3 (hors BDD) : les fichiers vidéo eux-mêmes (pas dans une base).
Point pédagogique : aucune de ces 4 ne peut remplir le rôle des 3 autres efficacement. Polyglot persistence en action.

Minutage : 5 minutes.
-->
