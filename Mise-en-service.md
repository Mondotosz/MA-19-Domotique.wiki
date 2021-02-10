# Mise en service

## Installation raspberry pi

### Configuration de timezone

Europe/Zurich

### Configuration réseau

- IP : 10.229.40.193
- DNS1 : 10.229.28.22
- DNS2 : 10.229.28.2
- GATEWAY : 10.229.32.1

### Activation du ssh

```bash
# Start ssh on boot
sudo systemctl enable ssh
# Start ssh for this session
sudo systemctl start ssh
```

### Mise a jour

```bash
# Update mirror list
sudo apt-get update
# Upgrade packages
sudo apt upgrade
```

### Installation de Domoticz

```bash
# Run install script
sudo curl -L install.domoticz.com | bash
# Reboot
sudo reboot
```

port http : 8080
port https : 443

### Installation d'un controller
sous Setup>Hardware

Ajouter un appareil Open Zwave usb pour une gateway Zwave

Normalement sous /dev/amc0
