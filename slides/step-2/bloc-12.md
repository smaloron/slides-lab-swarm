---
layout: section
---

# Bloc 12
## Reverse proxy avec Traefik

<!--
Bloc majeur : le reverse proxy. Durée estimée : 60 minutes.

Contexte à raconter avant de démarrer : jusqu'ici, pour joindre nos services, on tapait des IP et des ports (192.168.64.2:8080, :5432, etc.). Ça marche en TP, mais aucun utilisateur réel ne fait ça. Personne ne tape "https://facebook.com:8443/login". On veut des noms de domaine propres, un seul port public (80/443), et idéalement du HTTPS. C'est exactement ce qu'un reverse proxy apporte.

Petite histoire : Traefik a été créé en 2015 par Emile Vauge (un développeur français, cocorico), frustré de devoir réécrire des configs nginx à chaque déploiement Docker. Il a eu l'idée révolutionnaire à l'époque : "et si le proxy lisait directement Docker pour se configurer tout seul ?". Aujourd'hui Traefik est devenu un standard avec Containous devenu Traefik Labs.

Traefik est idéal avec Swarm : il lit les labels des services et s'adapte dynamiquement. Aucun rechargement de configuration.

Point d'ancrage : à la fin de ce bloc, les apprenants auront une URL "app.local" qui marche. C'est un moment "waouh" pédagogique, à valoriser.

Minutage de la slide de section : 30 secondes.
-->

---

# Pourquoi Traefik ?

<v-clicks>

- Auto-découverte des services via labels Docker
- Pas de fichier de conf à recharger
- Dashboard web intégré pour visualiser l'état
- Gestion native de Let's Encrypt (TLS)
- Intégration parfaite avec Swarm
- Une entrée unique pour toute l'application

</v-clicks>

<!--
Accroche : avant Traefik, la vie d'un admin sys ressemblait à ça : "Ajoute un service → modifie nginx.conf → nginx -t pour tester → nginx -s reload → prie pour que rien ne casse". À chaque déploiement. 50 fois par jour dans une boîte qui bouge. Traefik a transformé ça en "ajoute un label, c'est fini".

Acronymes :
- TLS = Transport Layer Security, protocole de chiffrement qui sécurise les échanges réseau. C'est le "S" de HTTPS. Successeur de SSL (déprécié depuis 2015).
- Let's Encrypt = autorité de certification à but non lucratif, fondée en 2015 par l'EFF, Mozilla et d'autres. Fournit des certificats TLS gratuits valides 90 jours. Avant Let's Encrypt, un certif coûtait 50 à 500 €/an.
- HTTPS = HyperText Transfer Protocol Secure, HTTP dans un tunnel chiffré.

Analogie concrète : nginx = menu imprimé du restaurant. Changez un plat, réimprimez toute la carte. Traefik = écran digital du fast-food : changez un produit dans la base, l'écran se met à jour tout seul.

Fonctionnement technique : Traefik ouvre une connexion permanente sur le socket Docker (/var/run/docker.sock), s'abonne aux événements ("service créé", "service mis à jour", "réplique arrêtée"), repère les services avec des labels "traefik.*", et construit dynamiquement sa table de routage en RAM. Zéro fichier, zéro reload.

Erreur fréquente : commencer à écrire une configuration statique alors que Traefik brille justement en mode dynamique. Certains veulent absolument un traefik.yml massif "pour maîtriser". Laisser Traefik auto-découvrir, on n'écrit que les choses statiques (entrypoints, certificats).

Alternatives à connaître :
- nginx + nginx-proxy (par Jason Wilder) : plus ancien, moins élégant.
- HAProxy : excellent pour L4 (TCP), moins naturel pour L7.
- Caddy : cousin très proche de Traefik, HTTPS automatique, plus simple mais moins de fonctionnalités.
- Envoy : utilisé par Istio, très puissant mais complexité industrielle.
Pour Swarm débutant, Traefik est le choix le plus simple.

Questions à l'oral :
- "Que se passe-t-il quand on ajoute un service avec un nouveau domaine ?"
  → Réponse : Traefik reçoit un événement Docker, lit les labels du nouveau service, crée un routeur et un service dans sa table interne, et route le trafic dès la seconde suivante. Aucun reload, aucune coupure des services existants.
- "Quelle différence fondamentale avec nginx ?"
  → Réponse : nginx est statique et généraliste (fichier de conf + reload). Traefik est dynamique et conçu pour les orchestrateurs (auto-découverte via API). Nginx reste plus performant en pur statique et plus mature, Traefik gagne sur la productivité en environnement conteneurisé.

Minutage : 5 minutes.
-->

---

# Architecture avec Traefik

```mermaid
flowchart TB
    U((Internet)) --> T[Traefik<br/>port 80/443]
    T -->|Host app.local| F[Front]
    T -->|Host api.local| B[Back whoami]
    T -->|Host traefik.local| D[Dashboard Traefik]
```

<!--
Histoire pour introduire : imaginez un grand immeuble de bureaux à la Défense. Un seul hall d'entrée, un seul accueil. Vous dites "Je viens voir M. Dupont au service compta" → l'hôtesse vous oriente au 12ᵉ. "M. Martin au service RH ?" → 5ᵉ étage. Traefik c'est ça, mais pour les requêtes HTTP.

Traefik est la porte d'entrée unique. Il écoute sur 80 et 443, et route selon le nom de domaine (ou le chemin) de la requête.

Sens de lecture : top-down. Le trafic entre par Traefik (en haut), qui aiguille selon le header "Host" HTTP vers les bons services (en bas).

Détail technique important à mentionner : quand votre navigateur tape "http://app.local", il ouvre une connexion TCP vers Traefik, puis envoie une requête qui commence par "GET / HTTP/1.1\nHost: app.local\n...". C'est cette ligne "Host:" qui permet à Traefik de savoir quel service viser. Sans ce header, impossible de démultiplexer plusieurs sites sur une même IP.

Points d'attention :
- Un seul port 80 ouvert publiquement → toute l'application.
- Traefik discrimine les services par le header "Host" HTTP.
- Possibilité de router aussi par chemin (/api, /admin, etc.), par méthode HTTP, par header custom...
- Le dashboard Traefik s'expose comme n'importe quel autre service.

Acronymes :
- HTTP = HyperText Transfer Protocol, protocole de communication web, texte clair (lisible) sur le réseau.
- Host = header HTTP obligatoire depuis HTTP/1.1 (1999) qui indique le nom de domaine demandé. C'est ce qui a permis le "virtual hosting" : plusieurs sites sur une même IP.

Analogie : Traefik est l'accueil d'un grand immeuble. Un seul numéro de rue, mais il oriente vers l'étage demandé selon qui vous venez voir.

Erreur fréquente : vouloir exposer chaque service sur un port différent (3000, 3001, 3002...). "Un service = un port" est une mauvaise idée : on multiplie les ports, les règles firewall, les URL imprononçables pour l'utilisateur. Un seul Traefik, plein de domaines, zéro complication.

Questions à l'oral :
- "Comment un navigateur dit-il à Traefik qui il veut joindre ?"
  → Réponse : via le header HTTP "Host" inclus dans chaque requête. Le navigateur le remplit automatiquement à partir de l'URL tapée dans la barre d'adresse.
- "Peut-on router aussi selon le chemin de l'URL ?"
  → Réponse : oui, avec la règle PathPrefix(`/api`) par exemple. On peut combiner : Host(`app.local`) && PathPrefix(`/admin`). C'est très utile pour exposer plusieurs microservices sous un même domaine.

Minutage : 7 minutes.
-->

---

# Stack Traefik — début

```yaml
  traefik:
    image: traefik:v3
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    command:
      - "--providers.swarm=true"
      - "--providers.swarm.exposedByDefault=false"
      - "--entrypoints.web.address=:80"
      - "--api.insecure=true"
    deploy:
      mode: global
      placement:
        constraints: [node.role == manager]
```

<!--
Contexte : voilà LA configuration Traefik minimale. En 15 lignes de YAML, vous avez un reverse proxy production-ready (modulo la partie sécurité qu'on verra). À comparer avec un nginx.conf équivalent qui ferait 50+ lignes et devrait être régénéré à chaque changement.

Anecdote à raconter : le socket Docker (/var/run/docker.sock) est LA porte dérobée de Docker. Quiconque a accès à ce socket peut lancer un conteneur privilégié qui monte le filesystem de l'hôte et devient root. C'est pour ça qu'on le monte en lecture seule (:ro). Même en RO, un attaquant qui compromettrait Traefik pourrait lister tous les secrets, tous les services, toute la topologie.

Explication ligne par ligne :
- Ligne 2 : image officielle, version 3 (la plus récente, sortie en 2024).
- Lignes 3-5 : port 80 (trafic HTTP public), port 8080 (dashboard, non sécurisé ici).
- Lignes 6-7 : montage du socket Docker en lecture seule. Traefik l'utilise pour découvrir les services via l'API Docker.
- Ligne 8 : configuration via arguments de ligne de commande (alternative : fichier traefik.yml).
- Ligne 9 : activation du provider Swarm (différent du provider Docker classique).
- Ligne 10 : les services ne sont PAS exposés par défaut, il faut un label "traefik.enable=true" explicite. C'est une sécurité : pas d'exposition accidentelle.
- Ligne 11 : définition d'un point d'entrée "web" sur le port 80. On pourra en ajouter d'autres ("websecure" sur 443).
- Ligne 12 : activation du dashboard (insecure = sans auth, à NE PAS faire en prod).
- Lignes 13-16 : mode global = une instance par nœud éligible. Placement manager pour accéder au socket Docker Swarm (seuls les managers ont l'API Swarm complète).

Points d'attention :
- "mode: global" + "placement: manager" = une instance de Traefik sur chaque manager. Si on a 3 managers, on a 3 Traefik, ce qui donne de la HA (haute disponibilité).
- Le socket Docker est très sensible : quiconque y accède a les pleins pouvoirs sur le cluster.
- exposedByDefault=false = sécurité par défaut, principe "deny by default".

Acronymes :
- HA = High Availability, haute disponibilité. Capacité d'un système à rester fonctionnel même en cas de panne d'un de ses composants.
- YAML = YAML Ain't Markup Language (acronyme récursif). Format de configuration lisible par humain.

Erreur fréquente : oublier le montage du socket Docker. Traefik démarre mais ne voit aucun service, et les apprenants cherchent pendant 20 minutes pourquoi "ça ne marche pas". Réflexe : en cas de silence total de Traefik, vérifier d'abord le volume.

Autre erreur fréquente : mettre "--providers.docker=true" au lieu de "--providers.swarm=true". En Swarm, il faut le provider Swarm, sinon Traefik voit les conteneurs individuels et pas les services logiques.

Questions à l'oral :
- "Pourquoi Traefik doit-il être sur le manager ?"
  → Réponse : parce que l'API Docker Swarm (celle qui liste les services, pas juste les conteneurs) n'est accessible que depuis les managers. Un worker ne voit que ses propres conteneurs, pas la vision globale du cluster.
- "Qu'est-ce que le mode global ?"
  → Réponse : c'est un mode de déploiement où une réplique du service tourne automatiquement sur chaque nœud correspondant aux contraintes. L'inverse du mode "replicated" où on fixe un nombre N. Utile pour Traefik, les agents de monitoring, les collecteurs de logs.

Minutage : 10 minutes.
-->

---

# Exposer un service via Traefik

```yaml
  whoami:
    image: traefik/whoami
    deploy:
      replicas: 3
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.whoami.rule=Host(`whoami.local`)"
        - "traefik.http.routers.whoami.entrypoints=web"
        - "traefik.http.services.whoami.loadbalancer.server.port=80"
```

<!--
Accroche : les labels Traefik sont la source de 80 % des tickets Stack Overflow sur Traefik. Ça paraît ésotérique au début, mais il y a une grammaire très régulière une fois qu'on la voit. Promettez à vos apprenants qu'à la fin de la slide, ils la comprendront.

Grammaire des labels : traefik.<protocole>.<type>.<nom>.<propriété>=<valeur>
- protocole = http, tcp, udp
- type = routers (règles), services (destinations), middlewares (traitements)
- nom = un identifiant libre (ici "whoami")
- propriété = la configuration spécifique

Une fois qu'on voit ce pattern, tout devient lisible.

Explication ligne par ligne :
- Ligne 2 : notre bon vieux whoami (image Traefik qui renvoie le hostname du conteneur, parfaite pour tester le load balancing).
- Ligne 4 : 3 répliques, donc 3 conteneurs en load balancing.
- Lignes 5-9 : labels, placés sous "deploy" (pas directement sous le service, très important en Swarm).
- Ligne 6 : on active Traefik pour ce service (rappel : exposedByDefault=false).
- Ligne 7 : règle de routage. Si la requête a Host=whoami.local, on envoie ici. Les backticks entourent la valeur du Host.
- Ligne 8 : point d'entrée "web" (le port 80 défini dans Traefik).
- Ligne 9 : port interne du conteneur vers lequel rediriger (80 pour whoami).

Points d'attention en Swarm :
- Les labels doivent être sous "deploy:", pas directement sous le service. Sinon Traefik (en mode Swarm) ne les voit pas.
- La règle peut être complexe : Host(`a.com`) && PathPrefix(`/api`) || Host(`b.com`).
- Le port est celui du CONTENEUR, pas celui exposé sur l'hôte. Traefik passe par le réseau Docker interne.

Acronyme :
- Host = header HTTP indiquant le domaine visé par la requête.

Analogie : les labels Traefik sont comme des étiquettes sur des colis. "Destinataire : whoami.local", "Entrée : porte 80", "Livraison : au conteneur port 80". Traefik lit les étiquettes et aiguille.

Erreur fréquente 1 : mettre les labels au niveau du service au lieu de sous deploy. Ça marche avec docker-compose classique, mais pas avec Swarm+Traefik. Explication : avec Swarm, Traefik interroge l'API Swarm qui retourne les "services" (objets logiques) et leurs "deploy.labels". Les labels directement sur le service sont des labels du conteneur, pas du service Swarm.

Erreur fréquente 2 : oublier les backticks autour de la valeur du Host. Sans backticks, YAML interprète mal et Traefik refuse la règle. Les backticks sont obligatoires dans la syntaxe Traefik v2/v3.

Erreur fréquente 3 : mettre deux fois le même nom de routeur pour deux services différents. Les noms doivent être uniques dans le cluster.

Questions à l'oral :
- "Que se passe-t-il si 10 services ont tous Host(whoami.local) ?"
  → Réponse : Traefik va détecter le conflit et n'en activer qu'un (généralement le premier rencontré), en loggant un warning. Le dashboard affichera les routeurs en erreur. C'est pour ça que le nom de domaine doit être unique par intention de routage.
- "Comment router par URL (/api/v1) ?"
  → Réponse : avec la règle PathPrefix, par exemple `Host(\`app.local\`) && PathPrefix(\`/api/v1\`)`. On peut aussi combiner avec && et ||. Très utile pour exposer plusieurs microservices sous un seul domaine.

Minutage : 10 minutes.
-->

---

# Tester le routage

```bash
# Ajouter un alias dans /etc/hosts de la machine hôte
echo "192.168.64.2 whoami.local" | sudo tee -a /etc/hosts

# Sur Windows : C:\Windows\System32\drivers\etc\hosts
# (en administrateur)

# Test
curl http://whoami.local
curl http://whoami.local
curl http://whoami.local
```

<v-click>

Les hostnames renvoyés doivent alterner : Traefik a pris le relais du routing mesh.

</v-click>

<!--
Petite histoire à raconter : le fichier /etc/hosts est vieux comme l'Internet. Avant qu'il y ait un DNS mondial, dans les années 1980, chaque machine avait un fichier hosts.txt maintenu à la main et distribué par e-mail par un centre au Stanford. Imaginez : quand une nouvelle machine rejoignait le réseau, il fallait envoyer un mail à Stanford et attendre la prochaine diffusion. Le DNS a été inventé en 1983 précisément pour scaler ça. Mais /etc/hosts est resté, utile pour le dev local et les overrides.

Pourquoi cette manipulation : notre domaine "whoami.local" n'existe nulle part sur Internet. Sans DNS, notre machine ne sait pas à quelle IP l'associer. On trompe donc notre propre OS en lui disant "whoami.local = 192.168.64.2". Notre machine prend cette réponse sans rien demander à personne.

Acronymes :
- /etc/hosts = fichier texte de résolution de nom manuel, prioritaire sur le DNS (ordre défini dans /etc/nsswitch.conf sur Linux).
- DNS = Domain Name System, annuaire distribué qui traduit les noms (google.com) en IP (142.250.74.206).

Explication ligne par ligne :
- Ligne 2 : ajout d'une ligne dans /etc/hosts. L'IP 192.168.64.2 est celle du manager Swarm (à adapter selon votre VM).
- Ligne 5 : équivalent Windows. Le fichier hosts y est au même endroit depuis Windows NT. Éditeur à lancer en administrateur.
- Lignes 8-10 : trois appels successifs sur le nom de domaine pour observer le load balancing des 3 répliques.

Points d'attention :
- L'IP doit être celle d'un nœud accessible. Le manager convient.
- Le /etc/hosts ne se propage qu'à la machine hôte. Pour un vrai nom de domaine accessible à tous, il faudrait un DNS public.
- Grâce au routing mesh Swarm, n'importe quel nœud aurait fait l'affaire (192.168.64.3 ou .4) : Swarm redirigerait en interne.

Analogie : /etc/hosts = carnet d'adresses personnel de votre téléphone. DNS = annuaire universel des Pages Blanches. Les deux existent, le carnet prime pour les contacts que vous avez enregistrés.

Erreur fréquente : oublier sudo / droits admin. Le fichier /etc/hosts n'est éditable que par root. Sur Windows, il faut lancer Notepad "en tant qu'administrateur" sinon la sauvegarde échoue silencieusement.

Autre erreur : coller plusieurs domaines sur une même ligne sans espace, ou mélanger tabulations et espaces. Format attendu : "IP<espaces/tabs>nom [autres_noms]".

Questions à l'oral :
- "Pourquoi avons-nous besoin de /etc/hosts ?"
  → Réponse : parce que "whoami.local" n'est pas enregistré dans un DNS public. Sans cette astuce, taper ce nom donnerait une erreur "NXDOMAIN". /etc/hosts nous permet de simuler un DNS local pour le dev.
- "Comment ferait-on en production ?"
  → Réponse : on achèterait un nom de domaine (OVH, Gandi, Cloudflare...), on configurerait un enregistrement DNS de type A pointant vers l'IP publique du serveur, et on attendrait la propagation (quelques minutes à 48h). Pour du plus dynamique : wildcard DNS (*.app.example.com → IP) ou service comme Cloudflare.

Minutage : 7 minutes.
-->

---

# Le dashboard Traefik

```
http://192.168.64.2:8080/dashboard/
```

<v-click>

Panel complet :
- Services découverts
- Routeurs actifs
- Entrypoints configurés
- Middlewares appliqués
- État de santé de chaque route

</v-click>

<!--
Accroche : montrer le dashboard en live est toujours un moment appréciable. Les apprenants voient leurs services apparaître et surtout, ils comprennent visuellement la logique "entrypoint → router → middleware → service".

Histoire du dashboard : Traefik est l'un des premiers reverse proxy à avoir intégré un dashboard natif propre. Nginx nécessite nginx-amplify ou des outils tiers. HAProxy a un "stats page" très austère. Traefik en a fait un argument commercial fort à sa sortie.

Acronymes :
- Middleware = étape intermédiaire de traitement HTTP (auth basic, réécriture d'URL, retry automatique, rate limiting, strip de préfixe, redirection...).
- API = Application Programming Interface, interface de programmation. Ici, "api.insecure" active l'API HTTP de Traefik (qui sert aussi le dashboard).

Contenu du dashboard à faire explorer :
- Onglet HTTP : tous les routeurs, services, middlewares avec leur état (vert = OK, rouge = erreur).
- Onglet Docker Swarm : services découverts automatiquement depuis l'API Docker.
- Panneaux de détail : quand on clique sur un routeur, on voit la règle exacte, le service cible, les middlewares chaînés.
- Graphiques de trafic en temps réel (nombre de requêtes, codes HTTP renvoyés).

Attention sécurité à insister : dans notre TP, on a activé --api.insecure=true. En production, il FAUT impérativement :
- Désactiver insecure.
- Mettre le dashboard derrière un middleware d'authentification (basic auth minimum, mieux : OAuth2/OIDC).
- Ou ne pas l'exposer publiquement du tout (bind local, accès via VPN ou tunnel SSH).

Analogie sécurité : laisser le dashboard ouvert sur Internet, c'est comme afficher le plan d'évacuation et le code de l'alarme sur la vitrine de votre magasin. Tout attaquant voit vos services, leurs domaines, leurs états de santé. Avec ça, il sait où attaquer.

Erreur fréquente : laisser le dashboard exposé sur Internet après la phase de dev. Pour s'en prémunir : en CI, scanner les ports publics avant mise en prod.

Questions à l'oral :
- "Quel risque si le dashboard est public ?"
  → Réponse : un attaquant voit toute votre topologie (quels services, quels domaines, quels middlewares). C'est une phase de reconnaissance offerte. Il peut identifier des services fragiles, deviner votre stack, préparer une attaque ciblée. Sans parler de services Traefik mal configurés qui exposent aussi l'endpoint /api (potentiellement modifiable).
- "Pourquoi est-il affiché en rouge dans l'interface quand c'est 'insecure' ?"
  → Réponse : Traefik lui-même affiche un avertissement visuel car l'équipe Traefik considère cette config dangereuse. C'est un nudge UX : l'opérateur voit rouge, se demande pourquoi, et comprend qu'il faut durcir avant la prod. Bonne pratique de design sécurité.

Minutage : 7 minutes.
-->

---

# Stack complète

```mermaid {scale: 0.8}
flowchart TB
    U((Utilisateurs)) --> T[Traefik<br/>sur manager]
    T --> F[nginx front]
    T --> B[whoami back]
    B -.-> P[(Postgres<br/>worker1)]
    B -.-> R[(Redis<br/>worker1)]
    B -.-> M[(Mongo<br/>worker1)]
    T --> D[Dashboard]
```

<!--
Moment bilan du J1 : cette slide est l'occasion de faire une pause et de réaliser le chemin parcouru. On est parti d'un docker run isolé, on termine sur une architecture qu'on retrouve dans 80 % des startups web. Insister sur cette progression.

Architecture complète cible, reprise du début du J1.

Sens de lecture : top-down. Les flèches pleines = trafic utilisateur HTTP. Les flèches pointillées = accès internes aux données (pas exposées à l'extérieur, c'est un point de sécurité crucial).

Répartition par nœud :
- Manager : Traefik (mode global), potentiellement whoami.
- Worker 1 : les 3 bases de données (contrainte role=db).
- Worker 2 : whoami (copies supplémentaires), front nginx.

Points d'attention :
- Les bases ne sont PAS exposées via Traefik. Elles sont sur le réseau overlay interne, invisibles de l'extérieur. Règle d'or : jamais de base de données directement accessible depuis Internet.
- Les 3 bases peuvent cohabiter sur worker1 car leurs volumes sont distincts (postgres_data, redis_data, mongo_data). En revanche elles se partagent CPU/RAM/IO du même nœud.
- En cas de croissance : séparer chaque base sur un nœud dédié, voire externaliser (RDS, Atlas, managés).

Analogie : c'est la topologie classique d'une application web production-ready, souvent appelée "three-tier architecture" (présentation / applicatif / données). Vous la retrouverez, avec des variations (microservices, serverless, event-driven), dans l'écrasante majorité des projets.

Retour d'expérience à partager : dans une vraie mise en prod, on ajouterait typiquement : un WAF (Web Application Firewall) devant Traefik, un CDN (Cloudflare/Fastly) pour le statique, un système de backup automatique des bases, du monitoring (Prometheus/Grafana), de la collecte de logs (Loki/ELK). Tout ça se branche progressivement autour de cette base.

Acronymes :
- WAF = Web Application Firewall, pare-feu applicatif qui filtre les requêtes malveillantes (injections SQL, XSS...).
- CDN = Content Delivery Network, réseau de serveurs qui distribuent le contenu statique au plus près de l'utilisateur.

Questions à l'oral :
- "Quel est le maillon le plus fragile de cette architecture ?"
  → Réponse : worker1. S'il tombe, on perd Postgres + Redis + Mongo simultanément, donc toute la persistance. L'application peut continuer à servir des pages mais rien de dynamique ne fonctionnera. C'est le "single point of failure" évident.
- "Comment améliorer la résilience ?"
  → Réponse : plusieurs pistes, par ordre de coût croissant — (1) sauvegardes régulières des volumes pour limiter la perte de données, (2) séparer les 3 bases sur 3 nœuds différents pour isoler les pannes, (3) mettre en place de la réplication (Postgres streaming, Redis Sentinel, Mongo replica set) pour basculer automatiquement, (4) externaliser vers des services managés (RDS, ElastiCache, Atlas) qui gèrent la HA pour vous.

Minutage : 5 minutes.
-->

---

# Ajouter un front nginx

```yaml
  front:
    image: nginx:alpine
    deploy:
      replicas: 2
      labels:
        - "traefik.enable=true"
        - "traefik.http.routers.front.rule=Host(`app.local`)"
        - "traefik.http.routers.front.entrypoints=web"
        - "traefik.http.services.front.loadbalancer.server.port=80"
```

<!--
Accroche : dernière slide du bloc, on ajoute le "vrai" front pour que l'architecture soit complète. Avec nginx + Traefik on combine deux proxy : Traefik en bord (TLS, routing global), nginx en "serveur d'applications" (assets statiques, SPA). Configuration très courante dans les projets React/Vue/Angular + backend.

Histoire : nginx a été créé en 2004 par Igor Sysoev, un développeur russe, pour répondre au "problème des 10 000 connexions simultanées" (C10k problem) que le serveur Apache gérait mal. nginx est devenu en 20 ans le serveur web le plus utilisé au monde devant Apache. L'image nginx:alpine fait 20 Mo, c'est une référence en matière de légèreté.

Explication ligne par ligne :
- Ligne 2 : image Alpine (basée sur Alpine Linux, minimaliste et sécurisée).
- Ligne 4 : 2 répliques sans placement = tournent sur les workers disponibles, Swarm décide.
- Lignes 5-9 : labels Traefik, routage sur app.local.
- Ligne 6 : on active Traefik pour ce service (rappel : exposedByDefault=false dans notre config).
- Ligne 7 : règle de routage sur le domaine app.local.
- Ligne 8 : point d'entrée "web" (port 80 de Traefik).
- Ligne 9 : port interne du conteneur nginx (80 par défaut).

Points d'attention :
- On n'a pas forcé le placement : le front n'a pas besoin de contraintes spécifiques (pas de persistance, pas de dépendance matérielle).
- Nginx affichera sa page par défaut "Welcome to nginx!". Pour du contenu custom, monter un volume avec des fichiers HTML ou utiliser une image custom issue d'un Dockerfile.
- 2 répliques = tolérance à la perte d'un worker. Si un worker tombe, il reste une réplique pour servir.

N'oubliez pas d'ajouter "192.168.64.2 app.local" dans /etc/hosts sur votre machine hôte, sinon "curl http://app.local" renverra "Could not resolve host".

Analogie : on termine l'immeuble. Traefik = hall d'accueil, whoami = service API au 5ᵉ, front nginx = service commercial en vitrine au rez-de-chaussée. Chaque service a son étage, une seule porte d'entrée publique.

Erreur fréquente : ajouter aussi "replicas" sous "deploy.labels" au lieu de "deploy". Souvent par copier-coller trop rapide. Le YAML est strict sur l'indentation : replicas doit être sous deploy, au même niveau que labels.

Autre erreur : définir le même "Host(`app.local`)" que celui du whoami. Conflit de routage, Traefik n'en activera qu'un. Penser à différencier (whoami.local / app.local / etc.).

Questions à l'oral :
- "Comment servir une page HTML personnalisée ?"
  → Réponse : deux approches. (1) Monter un volume avec ses fichiers HTML dans /usr/share/nginx/html du conteneur (rapide, pratique en dev). (2) Construire une image custom à partir de nginx:alpine avec un Dockerfile qui COPY les fichiers (propre, versionné, production-ready). La seconde est préférée pour la reproductibilité.
- "Pourquoi 2 répliques pour le front et pas 3 ?"
  → Réponse : parce qu'on a 2 workers disponibles et qu'on veut une instance par worker pour répartir la charge et tolérer une panne. Avec 3 répliques sur 2 workers, deux répliques cohabiteraient sur le même nœud sans apporter de résilience supplémentaire. La règle empirique : nombre de répliques ≈ nombre de nœuds disponibles, à ajuster selon la charge réelle.

Minutage : 7 minutes.
-->
