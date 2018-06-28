# Pré-requis
Si installation sur Raspberry Pi, avoir suivi [le guide](https://github.com/AKUINO/ELSA/wiki/Configuration-pour-Rasbperry-Pi) de configuration de la Raspberry Pi.

Python >= 2.7.8. Recommandé : >= 2.7.13


# Installation depuis les sources
## Installation des dépendances

```
sudo apt install python-dev python-pip python-rrdtool
sudo pip install unicodecsv web.py pyownet pyBarcode ConfigParser argparse
```

## Installation d'ELSA
Aller dans le répertoire d'installation souhaité (recommandé : `~/akuino/`). Vous pouvez télécharger la dernière version d'ELSA en faisant :
```
git clone https://github.com/AKUINO/ELSA.git
```

Indiquer la configuration hardware de l'ordinateur sur lequel ELSA est installé créant un fichier `.ini` sur base de [cet exemple](https://github.com/AKUINO/AKUINO-Hardware). Si le fichier se trouve dans `~/akuino/hardware` et porte le nom de la machine (ex: `akuino6002.ini`) alors il sera détecté automatiquement, sinon il faudra le spécifier au lancement.


# Configuration du système
Pour qu'ELSA puisse éteindre l'ordinateur, il faut donner le droit à l'utilisateur qui fera tourner ELSA de lancer la commande `shutdown` via `sudo` sans mot de passe.

Exécuter `sudo visudo` et ajouter cette ligne à **la fin** du fichier :

    pi      ALL = NOPASSWD: /sbin/shutdown

Remplacer `pi` par le nom de l'utilisateur qui sera utilisé pour exécuter ELSA, si nécéssaire.

### Lancement automatique au démarrage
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

    /home/pi/Desktop/ELSA.sh


Poursuivre vers [[l'utilisation|Utilisation]] d'ELSA.