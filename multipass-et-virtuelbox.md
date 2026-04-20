1. Création d'un adaptateur réseau

```
PsExec64.exe -s "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" hostonlyif create
```

test

```
PsExec64.exe -s "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list hostonlyifs
```

2. Lancer les VM

3. Attacher l'adaptateur à chaque VM

```
multipass stop manager worker1 worker2
```

```
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
foreach ($vm in "manager","worker1","worker2") {
  PsExec64.exe -s $vbm modifyvm $vm --nic2 hostonly `
    --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
}
```

```
multipass start manager worker1 worker2
```

4. Activer l'adaptateur dans chaque VM

```
multipass shell [vm]
```

```
sudo tee /etc/netplan/60-extra-interfaces.yaml > /dev/null <<'EOF'
network:
  ethernets:
    enp0s8:
      optional: yes
      dhcp4: yes
      dhcp4-overrides:
        route-metric: 200
EOF
sudo chmod 600 /etc/netplan/60-extra-interfaces.yaml
sudo netplan apply
ip -4 addr show enp0s8
```

