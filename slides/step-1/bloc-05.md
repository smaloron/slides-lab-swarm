---
layout: section
---

# Bloc 5
## Initialiser le cluster Swarm



---

# Initialiser le manager

```bash
# Dans la VM manager
# Récupérer l'IP de la VM d'abord (si besoin)
ip addr show | grep "inet "

# Initialiser Swarm en indiquant l'IP de publication
docker swarm init --advertise-addr 192.168.64.2
```

<v-click>

Résultat : Swarm est initialisé.

Un message affiche la commande `docker swarm join ...` à utiliser sur les workers.

</v-click>



---

# Les join tokens

```bash
# Sur le manager, afficher le token pour les workers
docker swarm join-token worker

# Exemple de sortie :
# To add a worker to this swarm, run the following command:
#   docker swarm join --token SWMTKN-1-xxx... 192.168.64.2:2377

# Afficher aussi le token manager (pour ajouter un autre manager)
docker swarm join-token manager
```



---

# Rejoindre le cluster — Worker 1

```bash
# Depuis votre hôte
multipass shell worker1

# Dans worker1, exécuter la commande fournie
docker swarm join \
  --token SWMTKN-1-xxx... \
  192.168.64.2:2377

# Résultat attendu
# This node joined a swarm as a worker.

exit
```



---

# Rejoindre le cluster — Worker 2

```bash
multipass shell worker2

docker swarm join \
  --token SWMTKN-1-xxx... \
  192.168.64.2:2377

exit
```

<v-click>

Même commande exactement, seul le nom de la VM change.

</v-click>



---

# Vérifier le cluster

```bash
# Dans le manager
docker node ls

# Sortie attendue
# ID           HOSTNAME  STATUS  AVAILABILITY  MANAGER STATUS
# xxx *        manager   Ready   Active        Leader
# yyy          worker1   Ready   Active
# zzz          worker2   Ready   Active
```

<v-click>

L'astérisque `*` indique le nœud sur lequel on est connecté.

</v-click>



---

# Promotion et démotion

```bash
# Promouvoir worker1 en manager
docker node promote worker1

# Démettre worker1 de son rôle manager
docker node demote worker1

# Vérifier
docker node ls
```

<v-click>

En production : 3 managers pour tolérer 1 panne, 5 pour en tolérer 2.

</v-click>



---

# Étiqueter les nœuds avec des labels

```bash
# Ajouter un label à worker1
docker node update --label-add role=db worker1

# Ajouter un label à worker2
docker node update --label-add role=app worker2

# Vérifier
docker node inspect worker1 --format '{{ .Spec.Labels }}'
# map[role:db]
```



---

# Synthèse initialisation Swarm

```mermaid {scale: 0.7}
stateDiagram-v2
    [*] --> DockerSeul : docker installé
    DockerSeul --> Manager : swarm init
    Manager --> Cluster : workers join
    Cluster --> ClusterLabelise : node update --label-add
    ClusterLabelise --> [*] : swarm leave --force
```


