---
layout: section
---
# Bloc 2
## Concepts fondamentaux de Swarm



---

# Architecture d'un cluster Swarm

```mermaid {scale: 0.8}
flowchart TB
    Client((Client)) --> LB[Routing Mesh]
    LB --> M[Manager]
    M -.coordonne.-> W1[Worker 1]
    M -.coordonne.-> W2[Worker 2]
    W1 --> C1[Conteneurs]
    W2 --> C2[Conteneurs]
```



---

# Manager vs Worker

| Rôle               | Manager                     | Worker                      |
|--------------------|-----------------------------|-----------------------------|
| Reçoit les ordres  | Oui (swarm deploy)          | Non                         |
| Exécute des tasks  | Oui (par défaut)            | Oui                         |
| Maintient l'état   | Oui (base Raft)             | Non                         |
| Élit un leader     | Oui                         | Non                         |
| Nombre recommandé  | 1, 3, 5 ou 7                | Autant que nécessaire       |



---

# Service, Task, Conteneur

```mermaid
flowchart LR
    S[Service : api<br/>replicas=3] --> T1[Task 1]
    S --> T2[Task 2]
    S --> T3[Task 3]
    T1 --> C1[Conteneur<br/>Worker 1]
    T2 --> C2[Conteneur<br/>Worker 2]
    T3 --> C3[Conteneur<br/>Worker 2]
```



---

# Stacks et fichier Compose

Une **stack** = un ensemble de services décrits ensemble.

<v-clicks>

- Fichier `docker-compose.yml` compatible version 3.x
- Déployée avec `docker stack deploy`
- Regroupe services, réseaux, volumes, secrets, configs
- Mise à jour en relançant la même commande
- Supprimée avec `docker stack rm <nom>`

</v-clicks>



---

# Overlay networks

```mermaid
flowchart TB
    subgraph Cluster
        N1[Nœud 1] -.- N2[Nœud 2]
        N1 -.- N3[Nœud 3]
        N2 -.- N3
    end
    subgraph Overlay
        S1[api sur N1] --- S2[api sur N2]
        S2 --- S3[db sur N3]
    end
```



---

# Le routing mesh

<v-clicks>

- Port publié = accessible sur **tous** les nœuds
- Même si aucun conteneur ne tourne sur le nœud contacté
- Swarm redirige vers une task saine automatiquement
- Load balancing round-robin par défaut
- Pratique pour placer un load balancer externe devant
- Transparent pour le client

</v-clicks>



---

# Architecture cible du TP

```mermaid
flowchart LR
    U((Utilisateurs)) --> T[Traefik<br/>Reverse proxy]
    T --> F[Front nginx]
    T --> B[Back whoami]
    B --> P[(PostgreSQL)]
    B --> R[(Redis)]
    B --> M[(MongoDB)]
```


