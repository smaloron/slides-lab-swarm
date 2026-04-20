---
layout: section
---
# Bloc 1
## Pourquoi orchestrer ?



---

# Les limites de `docker-compose`

<v-clicks>

- Un seul hôte : pas de répartition de charge réelle
- Pas de tolérance de panne : la machine tombe, tout tombe
- Pas de rolling updates automatiques
- Pas de reprogrammation d'un conteneur sur un autre nœud
- Scaling limité à la puissance d'une seule machine
- Mise à jour = arrêt + relance manuelle

</v-clicks>



---

# Ce qu'apporte un orchestrateur

<v-clicks>

- Cluster : plusieurs machines vues comme une seule
- Haute disponibilité : redémarrage automatique en cas de panne
- Load balancing intégré entre les répliques
- Mises à jour sans interruption de service
- Déclaratif : on décrit l'état cible, Swarm converge
- Scaling horizontal à la demande

</v-clicks>



---

# Swarm ou Kubernetes ?

| Critère              | Docker Swarm               | Kubernetes              |
|----------------------|----------------------------|-------------------------|
| Courbe d'apprentissage | Faible                   | Forte                   |
| Complexité d'installation | Native avec Docker    | Élevée                  |
| Écosystème           | Limité                     | Très riche              |
| Adoption marché      | En recul                   | Standard de fait        |
| Idéal pour           | PME, petits clusters       | Grandes infrastructures |
| Fichier de déploiement | docker-compose.yml       | Manifests YAML multiples |


