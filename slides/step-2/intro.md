---
layout: section
---
# Étape 2
## Persistance, sécurité, production

<!--
Bonjour ! Reprise du deuxième jour. Durée totale J2 : 6h environ.

Contexte à partager à l'oral pour introduire la journée (plutôt que de lire le titre) :
Hier on a fait tourner un premier service dans Swarm. Tout marchait, mais c'était une démo. Aujourd'hui on va transformer cette démo en quelque chose qu'on pourrait presque montrer à un client en production.

Analogie à utiliser pour cadrer l'état d'esprit : hier on a appris à faire rouler une voiture sur un parking vide. Aujourd'hui on la met sur l'autoroute, avec du trafic, de la pluie, et un GPS qui peut tomber en panne. Les compétences ne sont pas les mêmes.

Anecdote qui marque : en projet réel, 80 % du temps d'un orchestrateur se passe sur ce qu'on va voir aujourd'hui (persistance, secrets, failover), pas sur le déploiement initial. Beaucoup d'étudiants pensent qu'une fois "ça tourne", c'est fini. C'est exactement l'inverse : c'est là que le vrai travail commence.

Point d'attention à annoncer : la journée est dense. Pauses toutes les 50 minutes environ, et les questions sont bienvenues à tout moment car les concepts s'empilent les uns sur les autres.

Minutage de la slide de section : 30 secondes.
-->

---

# Rappel de l'étape 1

<v-clicks>

- Cluster de 3 VMs Multipass (1 manager + 2 workers)
- Docker installé sur les 3 nœuds
- Swarm initialisé, nœuds joints, labels posés
- Stack `demo` avec whoami + routing mesh observé
- Scaling horizontal testé

</v-clicks>

<!--
Rappel rapide pour remettre tout le monde dans le bain après la nuit.

Analogie pour relancer la machine mentale : hier on a recruté une "équipe de serveurs" avec un chef d'équipe (manager) et deux exécutants (workers). Aujourd'hui on leur confie du vrai travail avec des vraies responsabilités.

Acronymes à développer :
- VM = Virtual Machine, machine virtuelle. Un ordinateur simulé par logiciel qui tourne à l'intérieur d'un autre ordinateur. Multipass crée des VMs Ubuntu légères.
- Swarm = "essaim" en anglais. Mode natif de Docker pour faire travailler plusieurs machines ensemble comme un seul système cohérent.

Procédure de redémarrage à faire avec les étudiants au tableau :
1. `multipass start --all` pour relancer les 3 VMs
2. `multipass list` pour vérifier qu'elles sont toutes en Running
3. `multipass shell manager` puis `docker node ls` pour confirmer le cluster

Erreur fréquente au redémarrage : un worker apparaît "Down". Cause : l'IP de la VM a changé entre les deux sessions, ou le daemon Docker n'a pas fini de démarrer. Solution : attendre 30 secondes, relancer `docker node ls`. Si toujours Down, faire `docker swarm leave` sur le worker puis le rejoindre avec un nouveau token généré par `docker swarm join-token worker` sur le manager.

Questions à poser à l'oral (avec les réponses attendues) :

Q1 : "Rappelez-moi la différence entre un service et une task ?"
Réponse : Le service est la DÉCLARATION de ce qu'on veut ("je veux 3 répliques de nginx sur le port 80"). C'est une intention, un état désiré. La task est l'INSTANCE concrète qui tourne : un conteneur vivant sur un nœud précis. Un service avec 3 répliques produit 3 tasks. Si une task meurt, le service en recrée automatiquement une autre pour maintenir l'état désiré. Analogie : le service est la recette, les tasks sont les gâteaux cuits.

Q2 : "Qu'est-ce que le routing mesh ?"
Réponse : C'est le mécanisme qui fait que n'importe quel nœud du Swarm accepte les requêtes sur le port publié, même si le conteneur cible tourne sur un autre nœud. Concrètement, on peut taper l'IP de n'importe quelle VM du cluster et la requête sera routée vers un conteneur qui répond, peu importe où il se trouve physiquement. C'est implémenté au niveau du noyau Linux avec IPVS (IP Virtual Server). Analogie : un standard téléphonique d'entreprise où n'importe quel numéro composé arrive sur un réceptionniste disponible.

Minutage : 10 minutes de rappel.
-->

---

# Objectifs de l'étape 2

<v-clicks>

- Comprendre le piège de la persistance en Swarm
- Utiliser les placement constraints
- Sécuriser les mots de passe avec les secrets
- Déployer PostgreSQL, Redis, MongoDB
- Configurer Traefik comme reverse proxy
- Mettre en œuvre rolling updates et rollback
- Simuler une panne et observer le failover

</v-clicks>

<!--
Programme copieux. Prévenir les étudiants que la journée sera dense mais logique.

Logique à raconter à l'oral (plutôt que de lire la liste) : ces objectifs ne sont pas dans le désordre, il y a une histoire qui les relie.
1. On commence par un PROBLÈME : la persistance naïve en Swarm casse.
2. On découvre les OUTILS pour le résoudre : placement constraints et secrets.
3. On APPLIQUE avec trois bases de données choisies exprès pour leurs profils différents (relationnel, cache, documentaire).
4. On ajoute la couche EXPOSITION avec Traefik, car un service sans porte d'entrée propre n'existe pas en prod.
5. On termine par l'EXPLOITATION : mettre à jour sans couper, tomber en panne, remonter.

Analogie d'ensemble pour donner du sens au tout : c'est comme construire une maison habitable. Les fondations (persistance), les serrures (secrets), les pièces meublées (bases de données), la porte d'entrée avec sonnette (Traefik), et enfin le contrat d'entretien (updates et failover). Sans l'une de ces couches, on n'a qu'un cabanon.

Acronymes et termes à définir :
- PostgreSQL = base de données relationnelle open source, souvent abrégée "Postgres". Stocke des données structurées avec relations (utilisateurs, commandes, factures). Schéma strict.
- Redis = REmote DIctionary Server. Base de données clé-valeur tenue en mémoire vive, donc ultra-rapide. Sert de cache ou de file de messages.
- MongoDB = base de données documentaire, famille NoSQL. Stocke des documents JSON, pratique pour les données sans schéma fixe ou qui évoluent vite.
- Traefik = reverse proxy moderne (proxy inverse), qui détecte automatiquement les services Docker et leur attribue des routes HTTP sans config manuelle.
- Rolling update = mise à jour progressive, une réplique à la fois, sans interruption de service perceptible.
- Rollback = retour arrière automatique ou manuel à la version précédente en cas d'échec d'une mise à jour.
- Failover = bascule automatique vers une ressource de secours quand la principale tombe en panne.

Erreurs de perception fréquentes chez les étudiants et comment y répondre :
- "Les bases de données, c'est pareil que mes conteneurs web." Non, la persistance change tout. C'est précisément l'objet du premier objectif.
- "Les secrets, c'est juste des variables d'environnement un peu cachées." Non, c'est un mécanisme distinct, chiffré au repos et en transit, avec un cycle de vie propre.
- "Traefik, c'est du luxe." Non, c'est ce qui transforme un tas de conteneurs en application web accessible proprement, avec HTTPS et routage par nom de domaine.

Question à poser à l'oral : "Lequel de ces objectifs vous semble le plus mystérieux ?"
Réponses typiques observées en promo et comment réagir :
- "Les secrets" (le plus cité) — rassurer : on verra que c'est une simple commande `docker secret create`, plus simple qu'il n'y paraît.
- "Placement constraints" — expliquer en une phrase : on dit à Swarm "mets tel service sur tel nœud précis" via des labels. Indispensable dès qu'on a un volume de données à fixer.
- "Le failover" — c'est le plus spectaculaire mais le plus simple conceptuellement : on débranche, on regarde ce qui se passe, on commente.
- "Rolling update / rollback" — vocabulaire intimidant mais mécanisme intuitif dès qu'on le voit tourner en direct.

Minutage : 3 minutes.
-->
