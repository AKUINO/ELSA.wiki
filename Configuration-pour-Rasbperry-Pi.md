# Pré-requis
Avoir installé la dernière version stable de Raspbian.

# Configuration de l'OS
## Raspi-config
À l'aide de l'utilitaire ligne de commande `sudo raspi-config` ou graphique "Raspberry Pi Configuration", configurer les choses suivantes : 
* Mot de passe
* Internationalisation
  * Locale = fr_BE-UTF8
  * Time zone = Brussels
  * Keyboard
* Advanced options
  * Hostname : nom souhaité de l'ordinateur
  * SSH : enable
  * VNC disabled
  * SPI enabled
  * I2C enabled
  * Serial disabled (login shell)/ enabled (hardware)
  * 1-Wire disabled (sauf si souhaité et que le PCB supplémentaire n'est pas installé)

## Wifi
Installer network manager suivant les instructions de ces deux liens : 
<http://davidxie.net/install-network-manager-on-raspbian>
<https://raspberrypi.stackexchange.com/questions/48307/sharing-the-pis-wifi-connection-through-the-ethernet-port>
## Installation des packages nécéssaires
### Pico UPS
#TODO

### 1-Wire
À faire uniquement si les sondes de température/humidité 1-Wire sont souhaitées.

Installer les packets et créer les fichiers nécéssaires
```
sudo apt-get install owfs ow-shell
sudo mkdir /mnt/1wire
sudo chown pi:pi /mnt/1wire
```
Modifier la configuration d'OWFS `sudo nano /etc/owfs.conf` : 
* Commenter (avec un #) la ligne `server: FAKE = DS18S20,DS2405`
* Ajouter la ligne `device=/dev/i2c-1`
* Décommenter les lignes `mountpoint = /mnt/1wire` et `allow_other`

Modifier la configuration de fuse `sudo nano /etc/fuse.conf` : 
* Décommenter `user_allow_other`

Démarrer le service : `sudo service owserver restart`