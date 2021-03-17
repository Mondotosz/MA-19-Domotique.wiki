# Mise en service

## Installation raspberry pi

### Configuration de timezone

Europe/Zurich

### Configuration réseau

-   IP : 10.229.40.193
-   DNS1 : 10.229.28.22
-   DNS2 : 10.229.28.2
-   GATEWAY : 10.229.32.1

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

### Installation des controllers

sous Setup>Hardware

Ajouter un appareil Open Zwave usb pour une gateway Zwave

Device : normalement /dev/acmX (X=[0-9])

Ajouter une appareil EnOcean USB (ESP3)

Device : normalement /dev/serial/by-id/usb-enocean

### Appairage des appareils

Z-wave : Setup>Hardware>Z-wave>Setup>Node management>Include node

EnOcean : Setup>Devices repérer avec les id et réponses

### Scenarios

-   Scenario 1

![Script](img/Scenario1.png)

-   Scenario 4

![Script](img/Scenario4.png)
