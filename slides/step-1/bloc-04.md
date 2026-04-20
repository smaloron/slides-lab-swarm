---
layout: section
---

# Bloc 4
## Installer Docker sur les VMs



---

# Supprimer les VM actives

```bash
multipass stop -all && multipass delete --all && multipass purge


```



---

# Script d'installation Docker
## avec cloud init

Fichier `cloud-init-docker.yaml`

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
runcmd:
  - curl -fsSL https://get.docker.com | sh
  - usermod -aG docker ubuntu
```



---

# Créer et provisionner les VM


```bash
multipass launch \
  --name manager \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-docker.yaml
```

```bash
multipass launch \
  --name worker-1 \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-docker.yaml
```

```bash
multipass launch \
  --name worker-2 \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-docker.yaml
```

<v-click>

Le provisionning ne s'effectue qu'à la création des VM

</v-click>



---

# Tester Docker dans chaque VM

```bash
# Sur chaque VM
docker run hello-world

# Résultat attendu :
# Hello from Docker!
# This message shows that your installation
# appears to be working correctly.

# Vérifier l'info complète
docker info
```


