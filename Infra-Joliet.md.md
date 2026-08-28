# CIRC Infrastructure: Joliet 

## Prerequsites

### Set Static IP
- [ ] $ `ip a` _to identify IP interfaces_
  - eno1 is likely wired Ethernet
  - wlp1s0 or similar for WiFi
  - lo is loopback, not useful
  - virbr# or similar for bridget, ignore
- [ ] $ `ip route` to identify default gateway
  - for `Schoeman` at CIRC Haus is 192.168.1.1
- [ ] $ `ll /etc/netplan` to identify the configuration YAML file
  - such as `01-network-manager-all.yaml`
  - back it up
- [ ] $ `sudo nano /etc/netplan/01-network-manager-all.yaml`
  - enter: (indentation is important)
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```



192.168.1.19

### OpenSSH

- [ ] $ `sudo apt install openssh-server`
- [ ] $ `sudo systemctl enable --now ssh`
- [ ] $ `sudo ufw allow ssh`
- [ ] $ `sudo ufw reload`
- Edit `/etc/ssh/sshd_config`
  - PermitRootLogin no _Maybe--why?_
  - port 2219
  - Then, $ `sudo systemctl restart ssh`


## Install & Configure

### LXD/LXC

- [ ] $ `sudo snap install lxd`
- [ ] $ `sudo usermod -aG lxd $USER`
- [ ] $ `newgrp lxd`
- [ ] $ `sudo lxd init`

## Use:

- $ `lxc launch ubuntu:24.04` _mycontainer_
- $ `lxc launch ubuntu:24.04` _myvm_ `--vm`
- $ `lxc shell` _mycontainer_
- $ `lxc list`
- _Elsewhere:_ $ `ssh toor@192.168.1.19`







