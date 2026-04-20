---
layout: section
---

# Bloc 15
## Sécurité et bonnes pratiques

<!--
Bloc bref sur la sécurité. Durée estimée : 20 minutes.

Pas d'approfondissement technique, juste les points à retenir pour le CCP3.

Ouverture possible (storytelling) : en 2017, l'attaque NotPetya a détruit en quelques heures l'infrastructure de Maersk, leader mondial du transport maritime. 49 000 ordinateurs, 4 000 serveurs, 2 500 applications rendus inutilisables. Coût estimé : 300 millions de dollars, et la société a dû reconstruire son système d'information pendant 10 jours, en partie grâce à une unique copie survivante de son Active Directory au Ghana (épargnée à cause d'une simple coupure électrique). La leçon : une entreprise qui ne pense pas à la sécurité et à la sauvegarde dès le déploiement se retrouve un jour devant une salle serveur vide. Ce bloc donne les réflexes pour éviter ce scénario.

Objectif du bloc : les apprenants doivent ressortir avec 2 choses :
1. Savoir que Swarm protège déjà beaucoup de choses par défaut (ne pas sous-estimer l'outil).
2. Connaître la checklist minimale à appliquer en production (ne pas sur-estimer les défauts).

Ce n'est pas un cours de cybersécurité complet, c'est un survol orienté déploiement. Le référent cybersécurité de l'entreprise (ou un RSSI) prendra le relais pour les aspects avancés : pentests, durcissement système, gestion des identités, conformité.

Minutage de la slide de section : 30 secondes.
-->

---

# Sécurité native de Swarm

<v-clicks>

- TLS mutuel entre tous les nœuds (automatique)
- Rotation des certificats (90 jours par défaut)
- Secrets chiffrés au repos dans la base Raft
- Logs chiffrés en transit
- Autorité de certification interne au cluster
- Join tokens différenciés (worker/manager)

</v-clicks>

<!--
Swarm embarque plusieurs mécanismes de sécurité actifs par défaut. C'est une bonne nouvelle : beaucoup d'orchestrateurs demandent une configuration manuelle lourde pour obtenir le même niveau de protection. Swarm est le seul grand orchestrateur qui fournit tout ça "out of the box".

Acronymes :
- TLS = Transport Layer Security, protocole de chiffrement qui sécurise les communications réseau (successeur de SSL, utilisé par HTTPS).
- CA = Certificate Authority, autorité de certification, entité qui signe et délivre les certificats.
- PKI = Public Key Infrastructure, infrastructure à clés publiques.

Détail des protections :
- TLS mutuel = chaque nœud s'authentifie auprès des autres par certificat. Contrairement à HTTPS classique où seul le serveur prouve son identité, ici client ET serveur se prouvent mutuellement. Un attaquant qui sniff le réseau ne voit que du chiffré, et il ne peut pas se faire passer pour un nœud légitime.
- Rotation = les certificats changent tous les 90 jours automatiquement. Limite la fenêtre d'exploitation en cas de compromission.
- La CA interne est créée à `swarm init`, stockée sur les managers. Pas de dépendance à une PKI externe type Let's Encrypt ou autorité d'entreprise.
- Les 2 types de tokens empêchent qu'un worker ne puisse s'élever en manager de sa propre initiative : il faut posséder le token manager pour rejoindre en tant que tel.

Analogie : imaginez un immeuble de bureaux. Swarm installe d'office le badge d'accès à l'entrée (TLS mutuel), renouvelle les badges tous les 3 mois (rotation), différencie les badges visiteurs / employés / direction (tokens). Le locataire n'a rien à faire, c'est le syndic qui gère. À l'inverse, Kubernetes vous livre un immeuble brut : à vous d'installer l'interphone, de commander les badges, de gérer le planning de renouvellement.

Histoire à raconter : en 2018, des chercheurs de Lacework ont scanné Internet et trouvé plus de 21 000 conteneurs Docker exposés publiquement sans authentification, dont certains appartenant à des entreprises du Fortune 500. Le problème ne venait pas de Swarm en lui-même, mais de l'exposition du port d'API Docker (2375) sans TLS. Moralité : la sécurité par défaut de Swarm ne sauve pas d'une mauvaise configuration réseau en amont.

Erreur fréquente : penser que la sécurité réseau suffit. Non, il faut AUSSI :
- Sécuriser les images (scan CVE, images signées).
- Limiter les droits des conteneurs (read-only, drop capabilities).
- Protéger les secrets en amont (pas dans l'historique shell, pas dans Git).

Questions à l'oral (avec réponses) :

- Q : "Pourquoi une rotation automatique des certificats ?"
  R : Trois raisons. (1) Si un certificat est compromis (vol, fuite de backup non chiffré, disque mal effacé), un attaquant peut l'utiliser jusqu'à expiration ; la rotation ferme cette fenêtre. (2) La rotation manuelle est systématiquement oubliée en entreprise, jusqu'au jour où un cert expire un samedi soir et le site tombe. (3) En cas de départ d'un administrateur ayant eu accès aux certs, la rotation garantit qu'il ne peut pas s'en resservir dans les 90 jours.

- Q : "Que se passe-t-il si tous les managers sont perdus ?"
  R : Le cluster est irrécupérable. La base Raft (stockée sur les managers dans `/var/lib/docker/swarm`) contient TOUT l'état du cluster : liste des services, réseaux, secrets, certificats, tokens. Sans elle, on repart de zéro : `docker swarm init` sur une nouvelle machine, redéploiement complet des stacks depuis les fichiers YAML versionnés. Les workers orphelins doivent être nettoyés (`docker swarm leave --force`). D'où l'importance capitale du backup de `/var/lib/docker/swarm`, abordée dans la slide suivante.

Minutage : 7 minutes.
-->

---

# Bonnes pratiques de production

<v-clicks>

- 3 managers minimum, sur 3 machines physiques distinctes
- Sauvegardes régulières de `/var/lib/docker/swarm` sur les managers
- Images depuis un registre privé et signées
- Scan des vulnérabilités (Trivy, Snyk)
- Réseau overlay chiffré (`--opt encrypted`)
- Logs centralisés hors cluster

</v-clicks>

<!--
Checklist à cocher avant de mettre un cluster Swarm en production. Pas de fioritures : chaque point a déjà coûté cher à quelqu'un qui l'avait ignoré. À présenter comme une liste de contrôle du pilote avant décollage.

Acronymes :
- CVE = Common Vulnerabilities and Exposures, base publique recensant les failles connues, chacune identifiée par un numéro type CVE-2024-XXXXX.
- LAN = Local Area Network, réseau local d'entreprise.
- AZ = Availability Zone, zone de disponibilité (datacenter isolé chez un cloud provider).
- CI = Continuous Integration, intégration continue.

Détails :
1. 3 managers = quorum Raft tolérant la panne d'1 manager. Sur 3 machines physiques séparées = tolérance matérielle. Idéalement dans 3 zones de disponibilité différentes en cloud. Avec 5 managers on tolère 2 pannes, au-delà on perd en performance sans gagner en fiabilité utile.
2. Backup `/var/lib/docker/swarm` = tout l'état du cluster, y compris les secrets déchiffrables avec la clé de chiffrement stockée au même endroit. Sans ce dossier, le cluster est irrémédiablement perdu. Point crucial : ce backup doit être LUI-MÊME chiffré, car il contient tous les secrets applicatifs.
3. Registre privé = pas de dépendance à Docker Hub (rate limiting depuis 2020 : 100 pulls / 6 h en anonyme, suppression des images inactives depuis 6 mois en 2023, risque de supply chain attack). Exemples : Harbor (open source), GitLab Registry, AWS ECR, Azure Container Registry.
4. Scan d'images = détecter les CVE connues avant déploiement. Trivy est gratuit, rapide, s'intègre en CI en 3 lignes. Snyk est payant mais a une meilleure couverture "dev" (dépendances npm, pip, etc.).
5. Overlay chiffré = par défaut, le trafic entre nœuds sur le réseau overlay est en CLAIR. L'option `--opt encrypted` active IPsec. Coût : environ 10 % de CPU, mais nécessaire même en LAN (un attaquant interne ou un routeur compromis sont des scénarios réels).
6. Logs centralisés = si un nœud brûle ou est compromis, ses logs locaux partent avec. Solutions : ELK (Elasticsearch/Logstash/Kibana), Loki (Grafana), Graylog, ou plus simplement un collecteur cloud (Datadog, CloudWatch).

Analogie : c'est le même réflexe qu'un pilote d'avion avec sa checklist avant décollage. Pas de glamour, pas de technique avancée, mais chaque point coché vous évite un crash. Le pilote le plus expérimenté du monde coche quand même toute la liste à chaque vol, parce que c'est celui qui se croit au-dessus de ça qui finit aux infos.

Histoire vraie à raconter : GitLab.com a perdu 6 heures de données de production en 2017 suite à une mauvaise manipulation d'un admin épuisé à 23h. Il a lancé un `rm -rf` sur la base de production au lieu de la base de staging. Les 5 mécanismes de backup en place ont TOUS échoué : backups désactivés sans alerte, snapshots obsolètes, logs purgés, S3 mal configuré, réplication en retard. Un stagiaire avait fait un dump manuel 6h plus tôt par pure chance : c'est ce qui a sauvé l'entreprise. Depuis, GitLab teste ses restaurations chaque mois et publie ses post-mortems publiquement. Leçon : un backup jamais testé n'est pas un backup, c'est un espoir.

Erreur fréquente : "on verra plus tard pour la sauvegarde". Puis un crash, et on redécouvre tout depuis zéro, avec un client furieux et un week-end gâché. Autre erreur : tester le backup mais jamais la restauration complète.

Questions à l'oral (avec réponses) :

- Q : "Laquelle de ces mesures vous semble la plus critique ?"
  R : Réponse défendable : la sauvegarde. Sans elle, les 5 autres ne suffisent pas à récupérer après un incident majeur. Mais la réponse nuancée qu'un jury apprécie est : "ça dépend du modèle de menace". Face à un ransomware, le backup est roi. Face à une exfiltration de données internes, c'est le chiffrement overlay + la limitation des accès. Face à une supply chain attack (type SolarWinds ou xz-utils en 2024), c'est le registre privé + scan d'images. Cette capacité à raisonner par scénario est ce que le jury RNCP valorise.

- Q : "Combien coûte d'ignorer ces points ?"
  R : Chiffres concrets à citer : (1) coût moyen d'une fuite de données en 2024 = 4,88 M$ selon l'étude IBM "Cost of a Data Breach". (2) Une heure de downtime pour un e-commerce moyen est estimée entre 100 k€ et 1 M€. (3) Une amende RGPD peut monter à 4 % du chiffre d'affaires mondial : Amazon a été condamné à 746 M€ en 2021, Meta à 1,2 Md€ en 2023. Comparé au coût d'un registre privé ou d'un outil de backup (quelques centaines d'euros par mois), le calcul est vite fait. La sécurité n'est pas un coût, c'est une assurance.

Minutage : 7 minutes.
-->

---

# Lien avec le CCP3 du titre CDA

<v-clicks>

- Déployer une appli sécurisée : secrets, TLS, least privilege
- Démarche DevOps : fichiers versionnés, déploiements reproductibles
- Contribuer à la mise en production : rolling updates, rollback
- Automatisation : scripts d'installation, IaC
- Monitoring : logs, health checks, diagnostic
- Gestion d'incidents : simulation de pannes, plan de reprise

</v-clicks>

<!--
Récapitulatif pédagogique : comment ce cours coche les compétences attendues au CCP3. Moment important de la formation : les apprenants doivent repartir avec les bons mots-clés en tête pour l'entretien du jury RNCP.

Acronymes :
- DevOps = Development + Operations, culture et pratiques qui rapprochent les développeurs et les administrateurs système pour livrer plus vite et plus fiablement.
- IaC = Infrastructure as Code, décrire l'infrastructure dans des fichiers texte versionnés (exemples : Terraform, Ansible, docker-compose.yml, stack.yml).
- Least privilege = principe du moindre privilège, n'accorder que les droits strictement nécessaires à une tâche.
- CCP = Certificat de Compétences Professionnelles, bloc du titre RNCP.
- RNCP = Répertoire National des Certifications Professionnelles, registre des certifications reconnues par l'État.
- CDA = Concepteur Développeur d'Applications, titre RNCP 37873 niveau 6 (équivalent Bac+3/4).

Les compétences validées au CCP3 :
- C3.1 : préparer les composants pour la mise en production.
- C3.2 : contribuer à la mise en production dans une démarche DevOps.

Analogie : le CCP3, c'est la dernière étape avant la livraison. Analogie automobile : CCP1 = concevoir la voiture, CCP2 = l'assembler, CCP3 = la préparer pour la route (contrôle technique, plein, assurance, clés au client, suivi après-vente). Sans CCP3, vous avez une belle voiture dans un garage, sans immatriculation et sans assurance. Docker Swarm, ici, est l'outil qui assure le contrôle technique + la clé de contact + le suivi en circulation.

À dire explicitement aux apprenants : en entretien RNCP, les jurys n'attendent PAS un exposé technique parfait. Ils attendent que vous sachiez expliquer à un non-spécialiste POURQUOI chaque choix a été fait. "J'ai utilisé Swarm parce que mon équipe manquait d'expérience Kubernetes et que le besoin de scalabilité restait modéré" est une BIEN meilleure réponse que "j'ai déployé un cluster multi-AZ avec rolling updates canary". Le premier montre du discernement, le second récite un glossaire.

Conseil pratique : demander aux apprenants de noter 2 ou 3 anecdotes vécues pendant la formation (un bug résolu, un rollback déclenché, un secret mal configuré). Ces histoires concrètes valent dix définitions récitées à l'oral.

Question à l'oral (avec réponse modèle) :

- Q : "En entretien RNCP, comment expliquerez-vous ce que vous avez appris ici ?"
  R suggérée (à faire reformuler par chaque apprenant avec ses propres mots) : "J'ai appris à déployer une application en production de façon reproductible et sécurisée avec Docker Swarm. Concrètement, je sais versionner mes déploiements dans un fichier stack YAML, mettre à jour une appli sans coupure grâce aux rolling updates, revenir en arrière si besoin via le rollback automatique, gérer les secrets de façon chiffrée plutôt qu'en variables d'environnement, et diagnostiquer un incident via les logs centralisés et les health checks. J'ai aussi compris les limites de Swarm et les cas où il faudrait basculer vers Kubernetes : scalabilité au-delà de quelques dizaines de nœuds, écosystème de plugins, recrutement." Cette formulation coche C3.1 et C3.2, démontre la maîtrise des mots-clés, et reconnaît les limites de l'outil, ce que le jury apprécie particulièrement car c'est le signe d'un candidat mature et non d'un fan technologique.

Clôture du bloc : inviter les apprenants à rédiger leur propre synthèse en 5 lignes dans leur carnet de bord, qu'ils relieront la veille de l'oral. Rappeler que le titre CDA se joue autant sur la technique que sur la capacité à raconter son parcours professionnel.

Minutage : 5 minutes.
-->
