# CIRC Infrastructure: Joliet 

## Prerequsites

### Set static IP: 192.168.1.19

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







