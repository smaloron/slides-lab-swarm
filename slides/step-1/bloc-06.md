---
layout: section
---

# Bloc 6
## Première stack : whoami + Traefik



---

# Pourquoi `whoami` et pas une appli custom ?

<v-clicks>

- Image officielle Traefik, légère (quelques Mo)
- Répond son propre hostname à chaque requête
- Hostname = ID du conteneur = preuve visuelle du LB
- Aucun code à écrire ni à maintenir
- Concentration sur l'orchestration, pas sur le métier
- Démo reproductible en 5 lignes de YAML

</v-clicks>



---

# Un premier `docker-compose.yml`

```yaml
version: "3.9"

services:
  whoami:
    image: traefik/whoami
    ports:
      - "8080:80"
    deploy:
      replicas: 3
      placement:
        constraints:
          - node.role == worker
```



---

# Déployer la stack

```bash
# Sur le manager, créer le fichier
nano stack-demo.yml
# Coller le contenu, Ctrl+O, Entrée, Ctrl+X

# Déployer
docker stack deploy -c stack-demo.yml demo

# Vérifier
docker stack ls
docker stack services demo
docker stack ps demo
```



---

# Le routing mesh en action

```bash
# Depuis n'importe quel nœud (ou depuis l'hôte)
curl http://192.168.64.2:8080
curl http://192.168.64.3:8080
curl http://192.168.64.4:8080

# Ou en boucle, depuis l'hôte
for i in {1..10}; do curl -s http://192.168.64.2:8080 | grep Hostname; done
```

<v-click>

Sortie : 3 hostnames différents qui tournent. Preuve du load balancing.

</v-click>



---

# Scaler le service

```bash
# Passer à 6 répliques
docker service scale demo_whoami=6

# Observer
docker service ps demo_whoami

# Revenir à 3 répliques
docker service scale demo_whoami=3

# Ou bien mettre à jour via le fichier
# (modifier replicas: 6 dans stack-demo.yml)
docker stack deploy -c stack-demo.yml demo
```



---

# Mini-exercice

<v-clicks>

**À vous de jouer :**

1. Déployer la stack `demo`
2. Scaler `whoami` à 10 répliques
3. Identifier sur quels nœuds tournent les tasks
4. Vérifier que le port 8080 répond sur le manager
5. Supprimer la stack avec `docker stack rm demo`

</v-clicks>

<v-click>

**Temps alloué : 15 minutes**

</v-click>


