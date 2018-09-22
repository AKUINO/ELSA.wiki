# Pre-requisite
If installing ELSA on a Raspberry Pi, please follow [these instructions](https://github.com/AKUINO/ELSA/wiki/Configuration-pour-Rasbperry-Pi) to configure it.

Python >= 2.7.8. Recommended : >= 2.7.13

Please install [GRAFANA](https://github.com/AKUINO/ELSA/wiki/Grafana) too, if you wish nice graphs...
```
sudo apt-get install grafana
```
# Prepare directories
Using the main user executing programs launched at startup (for example "pi" for the RaspberryPi):
```
cd
mkdir akuino
cd akuino
git clone https://github.com/AKUINO/ELSA.git
git clone https://github.com/AKUINO/AKUINO-Hardware.git
mv AKUINO-Hardware hardware
```

# Install dependencies
```
sudo apt install owfs ow-shell rrdtool python-dev python-pip python-rrdtool python-ownet
sudo pip2 install unicodecsv web.py pyownet pyBarcode ConfigParser argparse
```

# Hardware configuration
In ~/akuino/hardware, you should create a `.ini` file with the same name than your computer or (more dangerous) modify `DEFAULT.ini`.

# Execution priviledges
ELSA allows to shutdown (or reboot) the computer. To execute `shutdown` via `sudo` you need to edit a special file:

1. Execute `sudo visudo`

2. add one line at the **end** of the opened file :
```
    pi      ALL = NOPASSWD: /sbin/shutdown
```
* Replace `pi` above by the user name executing ELSA.

# Auto-launch at startup
Créer un fichier (sur le bureau par exemple) qui sera exécuté au démarrage de l'ordinateur et lancera ELSA.

    nano ~/Desktop/ELSA.sh

Y mettre le contenu suivant (adapter les chemins/numéro de port/arguments d'ELSA si nécessaire):

    #!/bin/sh
    cd ~/akuino/ELSA
    #autoriser python à répondre au port "80" sur le réseau (serveur Web):
    sudo setcap 'cap_net_bind_service=+ep' /usr/bin/python2.7
    /usr/bin/python ELSA/elsa_web.py 80

Rendre ce fichierexécutable:

    chmod +x ~/Desktop/ELSA.sh

Finalement, ajouter la ligne suivante au fichier `/home/pi/.config/lxsession/LXDE-pi/autostart` pour exécuter le script au démarrage:
```
    /home/pi/Desktop/ELSA.sh
```