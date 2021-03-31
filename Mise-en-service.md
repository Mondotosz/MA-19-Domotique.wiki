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

### Recuperation du mot de passe de sécurité

```ps1
$res = Invoke-WebRequest -Method GET "http://10.229.40.193:8080/json.htm?type=settings" -UseBasicParsing
echo $res.Content
```

SecPassword : d41d8cd98f00b204e9800998ecf8427e

## Scenarios

### Scenario 1 ✅

Si le smart switch détecte une puissance consommée supérieure à 0.5W et qu’il est entre 6h00 et
12h00, alors le smart switch se désactive après 10 secondes

![Script](img/Scenario1.png)

### Scenario 2 ✅

Lorsqu’une personne entre dans l’appartement en se servant du lecteur de badge, la lampe du salon
s’allume. (A créer en tant que « Scène »)

![Script](img/scenario2.png)

### Scenario 3 : Télécommande ✅

1. Le bouton « rond plein » de la télécommande allume la lumière de la chambre au maximum
   et en blanc.

![Plein](img/scenario3plein.png)

2. Le bouton « rond vide » de la télécommande éteint la lumière de la chambre

![Plein](img/scenario3vide.png)

3. Le bouton « + » de la télécommande allume la lumière de la chambre en vert à 10% de
   luminosité

![Plein](img/scenario3plus.png)

4. Le bouton « - » de la télécommande allume la lumière de la chambre en bleu à 75% de
   luminosité

![Plein](img/scenario3moins.png)

(A créer en tant que « Scène »)

### Scenario 4 ✅

La partie gauche de l’interrupteur commande la lumière de la cuisine (allumer et éteindre)
La partie droite de l’interrupteur commande la lumière du salon (allumer et éteindre)
(A créer à partir d’un événement uniquement)

![Script](img/Scenario4.png)

### Scenario 5 ✅

Lorsque la personne utilise le lecteur de badge et quitte l’appartement, toutes les lumières de
l’appartement s’éteignent.

A créer à l’aide d’une scène. Il ne doit y avoir que 2 activations et non 3 pour éteindre toutes les
lumières.

![Script](img/scenario5.png)

### Scenario 6 ✅

Si la luminosité baisse suffisamment, que quelqu’un est dans l’appartement et que l’heure courante
est supérieure au crépuscule ou supérieure à 20h00, leslumières du salon et de la cuisine s’allument.

En revanche, toujours dans le cas où une personne est présente dans l’appartement, si la luminosité
est bonne (seuil à estimer) et que l’heure courante se situe entre l’aube et le crépuscule, alors les
lampe du salon et de la cuisine s’éteignent

(A créer en tant qu’événement)

![Script](img/scenario6-code.png)

### Scenario 7 ✅

Si le détecteur d’ouverture détecte une ouverture du balcon alors que personne n’est dans
l’appartement, l’ampoule de la chambre s’allume en rouge.

Ce scénario est à créer en utilisant un événement et une scène

![Scenario](img/scenario7.png)
![Script](img/scenario7-code.png)

### Scenario 8 ✅

Lorsque la température du capteur de température (Fibaro) monte au-dessus de 25° C, le Smart
Switch (6) s’allume automatiquement et met ainsi marche le ventilateur. Lorsque la température
redescend en dessous de 25°C, le ventilateur s’éteint. L’écart entre le moment où la température
franchit le seuil (25°C) et le moment ou le ventilateur change d’état doit être au maximum de 30
secondes.

(A créer en tant qu’événement)

![Script](img/scenario8.png)

### Scenario 9

Mettre en place un scénario de votre choix qui utilise deux capteurs et un actionneur.

![Script](img/scenario9-code.png)
![Scene](img/scenario9-scene.png)

### Scenario 10

Mettre en place un scénario de votre choix qui utilise deux capteurs et un actionneur.

### Scenario X

Mettre en place le nouveau relais …

Lorsque le bouton de la sonnette est activé, la caméra filme la personne devant la porte

… envoi d’email avec la photo de la personne en attaché

.. déconnecter le transfo et reliez le Bouton carillon (B) à l’entrée AlarmeIN de la caméra
