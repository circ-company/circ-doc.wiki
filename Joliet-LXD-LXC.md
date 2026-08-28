# CIRC Infrastructure
## Joliet LXD/LXC

## Prerequsites

- [ ] Set static IP: 192.168.1.19

## Install & Configure

- [ ] $ `sudo snap install lxd`
- [ ] $ `sudo usermod -aG lxd $USER`
- [ ] $ `newgrp lxd`
- [ ] $ `sudo lxd init`

## Use:

- $ `lxc launch ubuntu:24.04` _mycontainer_
- $ `lxc launch ubuntu:24.04` _myvm_ `--vm`
- $ `lxc shell` _mycontainer_
- $ `lxc list`






