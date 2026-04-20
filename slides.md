---
theme: seriph
title: Orchestration avec Docker Swarm
author: Sébastien Maloron
info: |
  ## Formation CDA - Orchestration avec Docker Swarm
  Mise en place pas à pas d'un cluster multi-nœuds avec Multipass.

  Titre RNCP 37873 - CCP3 : Préparer le déploiement d'une application sécurisée.
highlighter: shiki
lineNumbers: true
fonts:
  sans: 'Inter'
  mono: 'Fira Code'
drawings:
  persist: false
transition: slide-left
mdc: true
download: true
---

# Docker Swarm

## Orchestrer ses conteneurs en cluster

Formation CDA — Titre RNCP 37873
CCP3 : Préparer le déploiement d'une application sécurisée



---

# Plan de la formation

<v-click>

**Étape 1 — Fondamentaux et premier cluster**

- Concepts d'orchestration et architecture Swarm
- Préparation de l'environnement Multipass
- Initialisation du cluster (1 manager + 2 workers)
- Déploiement d'une première stack

</v-click>

<v-click>

**Étape 2 — Persistance, sécurité, production**

- Volumes, secrets et placement constraints
- Déploiement de PostgreSQL, Redis, MongoDB
- Reverse proxy Traefik
- Scaling, rolling updates, tolérance de panne

</v-click>



---

# Objectifs pédagogiques

À l'issue de la formation, l'apprenant sera capable de :

<v-clicks>

- Expliquer les concepts clés de l'orchestration de conteneurs
- Créer un cluster Swarm multi-nœuds avec Multipass
- Déployer une application multi-services via une stack
- Gérer la persistance des données en environnement distribué
- Sécuriser les mots de passe avec les secrets Swarm
- Configurer Traefik comme reverse proxy dynamique

</v-clicks>



---

# Prérequis

<v-clicks>

- Docker installé et maîtrisé (images, conteneurs, volumes)
- Expérience de `docker-compose` (fichier YAML, services)
- Notions de réseau TCP/IP (ports, adresses IP)
- Ligne de commande Linux de base (ssh, vim, cat)
- Machine hôte avec 8 Go de RAM minimum
- 20 Go d'espace disque libre

</v-clicks>



---
src: ./slides/step-1/bloc-01.md
---

---
src: ./slides/step-1/bloc-02.md
---

---
src: ./slides/step-1/bloc-03.md
---

---
src: ./slides/step-1/bloc-04.md
---

---
src: ./slides/step-1/bloc-05.md
---

---
layout: left
---

# Fin de l'étape 1

<v-clicks>

**Ce qui est acquis :**

- Concepts Swarm (manager, worker, service, task)
- Cluster multi-nœuds fonctionnel avec Multipass
- Déploiement d'une stack simple
- Compréhension du routing mesh

**La suite :**

- Persistance des données (le piège des volumes)
- Secrets et mots de passe
- Les 3 bases de données et Traefik
- Production : updates, rollbacks, tolérance de panne

</v-clicks>



---
src: ./slides/step-2/intro.md
---

---
src: ./slides/step-2/bloc-07.md
---

---
src: ./slides/step-2/bloc-08.md
---

---
src: ./slides/step-2/bloc-09.md
---

---
src: ./slides/step-2/bloc-10.md
---

---
src: ./slides/step-2/bloc-11.md
---

---
src: ./slides/step-2/bloc-12.md
---

---
src: ./slides/step-2/bloc-13.md
---

---
src: ./slides/step-2/bloc-14.md
---

---
src: ./slides/step-2/bloc-15.md
---


---
layout: center
---

# Synthèse finale

Un cluster Swarm opérationnel en 2 jours :

**3 VMs → 1 cluster → 1 stack → 5 services → haute disponibilité**

<v-clicks>

- Concepts maîtrisés : manager, worker, service, task
- Infrastructure : Multipass + Docker + Swarm init
- Sécurité : secrets, placement, bonnes pratiques
- Production : scaling, updates, rollback, failover

</v-clicks>



---

# Pour aller plus loin

<v-clicks>

- Documentation officielle : docs.docker.com/engine/swarm
- Documentation Traefik : doc.traefik.io
- Documentation Multipass : multipass.run/docs
- Play with Docker : labs.play-with-docker.com
- Swarm in production : github.com/docker/swarmkit
- Migration Swarm → Kubernetes : kompose.io

</v-clicks>



---
layout: end
---

# Merci

## Questions ?

Formation CDA — Docker Swarm


