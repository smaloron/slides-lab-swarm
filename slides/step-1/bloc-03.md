---
layout: section
---

# Bloc 3
## Préparer l'environnement avec Multipass



---

# Qu'est-ce que Multipass ?

<v-clicks>

- Outil Canonical pour lancer des VMs Ubuntu rapidement
- Multiplateforme : Linux, macOS, Windows
- Backends : KVM (Linux), Hyper-V, VirtualBox
- En ligne de commande, proche de `docker`
- Gratuit et open source
- Idéal pour simuler un cluster en local

</v-clicks>



---

# Installation Multipass — Linux

```bash
# Installation via snap (Ubuntu, Debian récent)
sudo snap install multipass

# Vérification
multipass version

# Premier test : liste des images disponibles
multipass find
```



---

# Installation Multipass — Windows

```powershell
# Option 1 : via winget
winget install Canonical.Multipass

# Option 2 : téléchargement direct
# https://multipass.run/install

# Vérification
multipass version
```

<v-click>

**Important :** Hyper-V requis (Windows Pro/Entreprise)

Windows Home → fallback VirtualBox à configurer manuellement

</v-click>



---

# Installation Multipass — macOS

```bash
# Via Homebrew
brew install --cask multipass

# Vérification
multipass version
```

<v-click>

Sur Apple Silicon (M1/M2/M3), Multipass utilise QEMU.
Sur Intel, il peut utiliser HyperKit ou QEMU.

</v-click>



---

# Commandes Multipass essentielles

| Commande                      | Description                          |
|-------------------------------|--------------------------------------|
| `multipass launch`            | Créer une nouvelle VM                |
| `multipass list`              | Lister les VMs                       |
| `multipass shell <nom>`       | Se connecter en ssh à la VM          |
| `multipass stop <nom>`        | Arrêter une VM                       |
| `multipass start <nom>`       | Redémarrer une VM                    |
| `multipass delete <nom>`      | Supprimer (à purger ensuite)         |



---

# Création des 3 VMs du cluster

```bash
# Manager (2 Go RAM, 2 CPU, 5 Go disque)
multipass launch --name manager --memory 2G --cpus 2 --disk 5G

# Worker 1
multipass launch --name worker1 --memory 2G --cpus 2 --disk 5G

# Worker 2
multipass launch --name worker2 --memory 2G --cpus 2 --disk 5G

# Vérification
multipass list
```



---

# Vérification et connexion SSH

```bash
# Lister les VMs avec leurs IP
multipass list
# Name       State     IPv4             Image
# manager    Running   192.168.64.2     Ubuntu 22.04 LTS
# worker1    Running   192.168.64.3     Ubuntu 22.04 LTS
# worker2    Running   192.168.64.4     Ubuntu 22.04 LTS

# Se connecter au manager
multipass shell manager

# Depuis l'intérieur : vérifier l'utilisateur
whoami
# ubuntu
```


