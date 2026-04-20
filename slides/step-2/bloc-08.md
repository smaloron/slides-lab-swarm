---
layout: section
---

# Bloc 8
## Les secrets Swarm

<!--
Bloc court mais important. Durée estimée : 25 minutes.

Petit mise en contexte avant de démarrer : demandez à la salle « Qui a déjà commité par erreur un mot de passe sur Git ? ». En général, la moitié des mains se lèvent (et les autres mentent). C'est exactement le problème qu'on va résoudre : comment gérer les données sensibles dans une infrastructure Docker Swarm sans les exposer.

Anecdote utile : en 2019, une étude de North Carolina State University a trouvé plus de 100 000 dépôts GitHub publics contenant des clés AWS, des mots de passe de bases de données, des tokens d'API. Coût moyen d'une fuite de credentials cloud en 2024 : environ 4,45 millions de dollars selon le rapport IBM Cost of a Data Breach. Le sujet est donc très concret.

Les secrets sont la réponse Swarm aux mots de passe "en dur" dans les fichiers. C'est un point souvent mal compris, et critique pour le CCP3 (sécurité = Certificat de Compétences Professionnelles 3, préparation du déploiement d'une application sécurisée).

Minutage de la slide de section : 30 secondes.
-->

---

# Pourquoi les secrets ?

<v-clicks>

- Ne JAMAIS écrire un mot de passe en clair dans un YAML
- Variables d'environnement = lisibles par tout process root
- Les secrets Swarm sont chiffrés au repos
- Montés dans le conteneur comme fichiers (pas dans ENV)
- Accessibles uniquement aux services déclarés
- Rotation possible sans redéploiement

</v-clicks>

<!--
Introduction par l'analogie : imaginez que vous partiez en vacances et que vous laissiez la clé de la maison sous le paillasson avec une étiquette « CLÉ DE LA MAISON ». C'est exactement ce qu'on fait quand on écrit un mot de passe dans un docker-compose.yml versionné sur Git. Le secret Swarm, c'est le coffre-fort à empreinte digitale : la clé n'existe nulle part en clair, et seuls les services autorisés peuvent l'utiliser.

Petite histoire vraie qu'on peut raconter : en 2022, un développeur Uber a poussé accidentellement un fichier contenant des credentials AWS. En moins de 4 minutes, un bot automatisé avait détecté la fuite et lancé du minage de cryptomonnaie sur leur infra. Facture : plusieurs milliers de dollars en quelques heures. Les bots GitHub scannent en permanence les commits publics.

Acronymes à développer :
- ENV = Environment Variables, variables d'environnement. Ce sont des paires clé/valeur passées au processus au démarrage (comme PATH, HOME, etc.).
- YAML = YAML Ain't Markup Language, format de fichier texte pour la configuration, utilisé par docker-compose.
- Chiffré au repos = "encrypted at rest" en anglais, signifie que les données sont stockées sous forme chiffrée sur le disque, pas en clair.
- AES = Advanced Encryption Standard, standard de chiffrement symétrique le plus utilisé au monde.
- GCM = Galois/Counter Mode, mode d'opération qui ajoute l'authentification au chiffrement AES (détecte les altérations).
- Raft = algorithme de consensus distribué utilisé par Swarm pour synchroniser les managers.
- tmpfs = temporary filesystem, système de fichiers stocké en RAM et non sur disque.

Pourquoi les variables d'environnement sont dangereuses (à détailler à l'oral) :
- Visibles avec "docker inspect <container>" par toute personne ayant accès au daemon Docker.
- Présentes dans les logs si imprudemment affichées (ex : "echo $DB_PASSWORD" pour debug).
- Lisibles dans /proc/PID/environ par tout processus root du système hôte.
- Apparaissent parfois dans les rapports de crash et les outils de monitoring.

Les secrets Swarm techniquement :
- Chiffrés avec AES-256-GCM dans la base Raft des managers.
- Transmis aux nœuds workers uniquement via TLS mutuel (mTLS).
- Montés en RAM (tmpfs) dans le conteneur, jamais écrits sur disque.
- Effacés du nœud dès que la task se termine ou migre.
- Listés mais jamais lisibles via "docker secret ls" (on voit l'ID et le nom, pas la valeur).

Erreur fréquente : stocker un JSON de configuration entier dans un secret. Limite technique : 500 Ko. Pour de la configuration non sensible, utiliser plutôt "docker config" (même mécanique, mais sans le chiffrement au repos).

Autre erreur classique : croire qu'un .gitignore suffit. Non : une fois qu'un secret a été commité, même s'il est effacé dans le commit suivant, il reste dans l'historique Git. Il faut considérer le secret comme compromis et le changer.

Questions à l'oral (avec réponses) :

Q1 : "Quelle est la différence entre un secret et une variable d'environnement ?"
R1 : La variable d'environnement est stockée en clair dans la mémoire du processus et visible via docker inspect, /proc/PID/environ, et les logs. Le secret est chiffré dans la base Raft des managers, transmis chiffré via mTLS, et monté uniquement en RAM sous forme de fichier dans /run/secrets/. Seuls les services explicitement autorisés y ont accès.

Q2 : "Peut-on lire un secret depuis un autre conteneur ?"
R2 : Non, sauf si ce conteneur est lui aussi déclaré comme utilisateur du secret dans sa section "secrets:". C'est le principe du moindre privilège : chaque service ne voit que les secrets dont il a explicitement besoin. Même un conteneur sur le même hôte ne peut pas lire le /run/secrets/ d'un autre (isolation namespace).

Minutage : 7 minutes.
-->

---

# Créer un secret

```bash
# Méthode 1 : depuis l'entrée standard
echo "MonMotDePasseFort42" | docker secret create postgres_password -

# Méthode 2 : depuis un fichier
echo "MonMotDePasseFort42" > pg_pwd.txt
docker secret create postgres_password pg_pwd.txt
rm pg_pwd.txt

# Lister les secrets
docker secret ls
```

<!--
Introduction : ces commandes sont le pain quotidien de l'administrateur Swarm. Deux méthodes, deux philosophies. La première est rapide et pratique en démo. La seconde est ce qu'on fait en vrai dans une entreprise, où le mot de passe vient d'un coffre-fort comme HashiCorp Vault, AWS Secrets Manager ou Azure Key Vault.

Analogie pour introduire : créer un secret Docker, c'est comme déposer une enveloppe cachetée au coffre de la banque. Une fois déposée, on peut vérifier qu'elle existe (numéro de référence), mais on ne peut plus jamais relire son contenu depuis le guichet. Si on veut le changer, on dépose une nouvelle enveloppe et on met à jour qui peut y accéder.

Explication ligne par ligne :
- Ligne 2 : le "-" final est un argument qui signifie "lire depuis stdin". Le pipe "|" redirige la sortie de echo vers l'entrée de docker secret. L'avantage : le mot de passe ne passe jamais par un fichier.
- Ligne 5 : on écrit le mot de passe dans un fichier temporaire. Attention, c'est une fuite potentielle.
- Ligne 6 : on crée le secret à partir de ce fichier.
- Ligne 7 : CRITIQUE - on supprime le fichier tout de suite. Sinon le secret fuit via le filesystem. Idéalement, "shred -u pg_pwd.txt" pour écraser avant suppression.
- Ligne 10 : liste des secrets. On voit l'ID (hash), le nom, et la date de création, jamais la valeur.

Point d'attention sur la méthode 1 : l'"echo" laisse une trace dans l'historique du shell (~/.bash_history, fichier qui mémorise les commandes tapées). En production, préférer :
- Ajouter un espace AVANT la commande (beaucoup de shells ignorent alors l'historique si HISTCONTROL=ignorespace).
- Utiliser "read -s -p 'Mot de passe: ' pwd && echo $pwd | docker secret create ..." qui masque la saisie.
- Encore mieux : lire depuis un coffre-fort avec "vault kv get -field=password secret/postgres | docker secret create postgres_password -".

Erreur fréquente : créer deux fois le même secret avec des valeurs différentes. Impossible, les secrets sont IMMUABLES. Docker renverra "secret with name postgres_password already exists". Pour changer la valeur, il faut :
1. Créer un nouveau secret avec un nom versionné : postgres_password_v2.
2. Mettre à jour les services avec "docker service update --secret-rm postgres_password --secret-add postgres_password_v2 mon_service".
3. Supprimer l'ancien secret.

Acronymes :
- stdin = Standard Input, flux d'entrée standard d'un processus Unix (file descriptor 0).
- CLI = Command Line Interface, interface en ligne de commande.

Questions à l'oral (avec réponses) :

Q1 : "Pourquoi supprimer le fichier après l'avoir utilisé ?"
R1 : Parce que le but du secret est justement d'éviter que le mot de passe traîne en clair sur un disque. Si on laisse le fichier pg_pwd.txt, n'importe qui ayant accès à l'hôte peut le lire. Pire : si on pousse le projet sur Git, le fichier part avec, même si le secret a été correctement créé dans Swarm. Le secret Swarm ne protège rien si la source reste accessible.

Q2 : "Comment auditer qui a créé quel secret et quand ?"
R2 : "docker secret inspect <nom>" donne la date de création (CreatedAt) et l'ID. Pour l'utilisateur qui a créé le secret, il faut activer l'audit au niveau du daemon Docker (dockerd-audit) ou au niveau du système (auditd sur Linux qui logue les appels à docker). En entreprise, on pousse ces logs dans un SIEM (Security Information and Event Management) comme Splunk ou Elastic.

Q3 : "Peut-on modifier la valeur d'un secret existant ?"
R3 : Non, les secrets sont immuables par conception. C'est une fonctionnalité de sécurité, pas une limitation : cela garantit qu'un secret utilisé par un service ne peut pas être modifié à son insu. Pour une rotation, on crée un nouveau secret et on met à jour le service.

Minutage : 5 minutes.
-->

---

# Utiliser un secret dans un service

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password

secrets:
  postgres_password:
    external: true
```

<!--
Introduction : c'est LA slide à comprendre. Si on retient une seule chose de ce bloc, c'est cette syntaxe. Insistez sur le fait que 90% des bugs de configuration de secrets viennent d'une mauvaise compréhension de ces 11 lignes.

Analogie pour introduire : pensez à un hôtel avec un coffre-fort. La clé (le secret) n'est jamais donnée directement au client. À la place, le réceptionniste (Swarm) dépose le contenu dans une enveloppe dans la chambre (le fichier /run/secrets/). Le client (l'application) sait qu'il doit aller ouvrir cette enveloppe précise dans cette chambre précise. Si vous dites à l'application « ta clé c'est /chambre/203 » au lieu de « va ouvrir l'enveloppe en /chambre/203 », elle va essayer d'ouvrir la porte avec l'adresse imprimée sur le papier. C'est exactement le bug du POSTGRES_PASSWORD sans _FILE.

Explication ligne par ligne :
- Ligne 1-3 : service postgres standard, image officielle PostgreSQL version 16.
- Ligne 4 : section environment, classique.
- Ligne 5 : L'ASTUCE. Les images bien conçues (PostgreSQL, MySQL, MariaDB, Redis, etc.) supportent une convention : pour chaque variable SENSIBLE, elles acceptent une variante "_FILE" qui contient un CHEMIN vers un fichier. L'image lit elle-même le contenu du fichier au démarrage. C'est le « pattern _FILE ».
- Lignes 6-7 : déclaration des secrets montés dans CE service précisément. Principe du moindre privilège.
- Lignes 9-11 : déclaration globale. "external: true" signifie « ce secret existe déjà dans Swarm, créé à part par docker secret create ». Si on met "external: false" (ou rien), docker stack deploy essaiera de créer le secret à partir d'un fichier local.

Convention Docker : le secret est toujours monté dans /run/secrets/<nom_du_secret>. Le fichier contient uniquement la valeur brute, pas de retour à la ligne supplémentaire si on a créé avec "echo -n" (-n supprime le \n final). Avec "echo" simple, il y a un \n à la fin, ce qui peut casser certaines applications strictes. En pratique, pour les mots de passe, utiliser echo -n.

Point d'attention : toutes les images officielles bien conçues supportent le pattern <VAR>_FILE. Consulter systématiquement la doc Docker Hub de l'image. Si l'image ne le supporte pas (typiquement des images maison ou vieilles), deux solutions :
1. Créer un entrypoint custom qui lit le fichier et exporte la variable : export DB_PASSWORD=$(cat /run/secrets/db_password) && exec original_entrypoint.
2. Utiliser un sidecar (conteneur compagnon) qui alimente l'application.

Erreur fréquente 1 : écrire "POSTGRES_PASSWORD: /run/secrets/postgres_password" (SANS _FILE). Résultat : PostgreSQL prend littéralement le texte "/run/secrets/postgres_password" comme mot de passe. L'application démarre sans erreur visible, mais aucune connexion normale ne passe. Bug très subtil, souvent découvert en production.

Erreur fréquente 2 : oublier "external: true". Au déploiement, erreur "secret not found" ou tentative de création d'un secret vide.

Erreur fréquente 3 : mettre "secrets:" au niveau du service mais pas au niveau racine. Erreur de parsing YAML.

Questions à l'oral (avec réponses) :

Q1 : "Pourquoi le fichier est-il monté en /run/secrets/ et pas dans /tmp ou ailleurs ?"
R1 : /run est un tmpfs (système de fichiers en RAM) prévu pour les données volatiles liées à l'exécution des processus. C'est une convention Linux standardisée par la Filesystem Hierarchy Standard (FHS). /tmp peut être persistant sur disque selon la configuration, et est accessible en écriture par tous les utilisateurs par défaut. /run/secrets est monté en lecture seule avec les permissions 0444 par défaut, uniquement pour l'utilisateur du conteneur.

Q2 : "Peut-on utiliser un secret dans plusieurs services ?"
R2 : Oui, absolument. Il suffit de déclarer le même secret dans la section "secrets:" de chaque service qui en a besoin, et de le lister une seule fois dans la section globale "secrets:". C'est courant pour un mot de passe de base de données partagé entre l'API et un worker par exemple. Chaque service reçoit sa propre copie en RAM dans son propre /run/secrets/.

Q3 : "Que se passe-t-il si un secret disparaît pendant qu'un service tourne ?"
R3 : Rien pour les tasks déjà lancées, le fichier reste monté en RAM jusqu'à la fin de la task. Mais les nouvelles tasks (redémarrage, scaling) échoueront car Swarm ne trouvera plus le secret. C'est pour ça qu'on supprime un secret seulement après avoir retiré sa référence de tous les services.

Minutage : 7 minutes.
-->

---

# Mini-exercice secrets

<v-clicks>

**À vous :**

1. Créer un secret nommé `mongo_password` avec une valeur quelconque
2. Lister les secrets : combien en voyez-vous ?
3. Tenter de lire la valeur : que se passe-t-il ?
4. Supprimer le secret avec `docker secret rm`

</v-clicks>

<!--
Introduction à l'exercice : cet exercice court permet de manipuler toutes les commandes de base en 10 minutes. Le point 3 est le plus formateur : il va frustrer les apprenants, et c'est voulu. Beaucoup vont essayer plusieurs approches avant de comprendre qu'un secret, par conception, n'est pas relisable. Cette frustration est pédagogique : elle grave le concept en mémoire.

Contexte à donner avant de lancer : « Vous êtes administrateur Swarm. Votre collègue vous demande de vérifier si le mot de passe Mongo qu'il a mis en place est bien celui convenu. Vous allez découvrir que c'est impossible, et comprendre pourquoi c'est une bonne chose. »

CORRECTIONS COMPLÈTES (à donner après l'exercice) :

Correction point 1 :
```bash
echo "passwordMongo42" | docker secret create mongo_password -
```
Sortie attendue : une chaîne hexadécimale (l'ID du secret), par exemple "abc123def456...".
Vérification : "docker secret ls" doit afficher mongo_password dans la liste.

Variantes acceptables :
- printf "passwordMongo42" | docker secret create mongo_password -  (sans \n final, plus propre)
- echo "passwordMongo42" > /tmp/pwd.txt && docker secret create mongo_password /tmp/pwd.txt && rm /tmp/pwd.txt

Correction point 2 :
```bash
docker secret ls
```
Sortie attendue :
```
ID                          NAME              DRIVER    CREATED         UPDATED
abc123def456...             mongo_password              10 seconds ago  10 seconds ago
```
On doit voir AU MOINS un secret (mongo_password). Il peut y en avoir d'autres si l'environnement était déjà utilisé.

Correction point 3 :
Il n'existe AUCUNE commande Docker pour lire la valeur en clair. C'est une caractéristique de sécurité, pas une limitation.
Les apprenants vont probablement tenter :
- "docker secret inspect mongo_password" → affiche les métadonnées (ID, nom, date), mais PAS la valeur. La valeur est absente par conception.
- "docker secret inspect --pretty mongo_password" → idem, plus joli mais toujours pas de valeur.
- Chercher un fichier dans /var/lib/docker → ils trouveront peut-être des données chiffrées AES, inutilisables sans la clé Raft.
- Pour VRAIMENT lire : il faut déployer un service qui monte le secret, puis "docker exec <container> cat /run/secrets/mongo_password". C'est la seule façon.

Message pédagogique : cette restriction est une protection contre les attaques par escalade de privilège. Même un administrateur Docker n'est pas censé pouvoir lire les secrets. Si vous devez récupérer une valeur, c'est probablement que vous ne l'avez pas stockée dans votre coffre-fort maître (Vault, 1Password, etc.).

Correction point 4 :
```bash
docker secret rm mongo_password
```
Sortie attendue : "mongo_password" (le nom du secret supprimé).
Vérification : "docker secret ls" ne doit plus montrer mongo_password.

Cas d'erreur à anticiper :
- "Error: rpc error: code = InvalidArgument desc = secret 'mongo_password' is in use by the following service: mon_service" → il faut d'abord retirer le secret du service avec "docker service update --secret-rm mongo_password mon_service" ou supprimer le service.

Questions à l'oral pendant l'exercice (avec réponses) :

Q1 : "Comment vérifier qu'un secret n'est pas utilisé avant de le supprimer ?"
R1 : Deux approches.
Approche 1 (propre) : "docker service ls" pour lister les services, puis pour chaque service "docker service inspect <service> --format '{{ .Spec.TaskTemplate.ContainerSpec.Secrets }}'" qui affiche la liste des secrets montés.
Approche 2 (rapide) : "docker service ls -q | xargs -I {} docker service inspect {} --format '{{ .Spec.Name }}: {{ range .Spec.TaskTemplate.ContainerSpec.Secrets }}{{ .SecretName }} {{ end }}'" qui liste tous les services avec leurs secrets.
Approche 3 (la plus simple) : tenter "docker secret rm mon_secret" et voir si Docker proteste. Il refusera si le secret est en usage.

Q2 : "Que penser du fait qu'un admin ne puisse pas lire un secret ?"
R2 : C'est une excellente propriété de sécurité, appelée « secret write-only ». Elle applique le principe du moindre privilège même aux administrateurs. Cela protège contre :
- Les administrateurs malveillants (insider threat).
- Les comptes admin compromis (un attaquant ne peut pas exfiltrer les secrets existants).
- Les erreurs humaines (un admin ne peut pas logger accidentellement un secret qu'il regarde).
La contrepartie : il faut conserver la source de vérité des mots de passe ailleurs (gestionnaire de mots de passe d'entreprise, HSM, Vault). Le secret Swarm est une « copie opérationnelle », pas le coffre-fort maître.

Minutage : 10 minutes (2 min d'énoncé, 5 min de pratique, 3 min de correction).
-->
