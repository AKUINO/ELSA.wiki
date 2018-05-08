# Pré-requis
Si installation sur Raspberry Pi, avoir suivi [le guide](https://github.com/AKUINO/ELSA/wiki/Configuration-pour-Rasbperry-Pi) de configuration de la Raspberry Pi.

Python >= 2.7.8. Recommandé : >= 2.7.13


# Installation depuis les sources
## Installation des dépendances

```
sudo apt install python-dev python-pip python-rrdtool
sudo pip install unicodecsv web.py pyownet pyBarcode
```

## Installation d'ELSA
Aller dans le répertoire d'installation souhaité (par exemple : `~/akuino/`) et télécharger la dernière version d'ELSA en faisant :
```
git clone https://github.com/AKUINO/ELSA.git
```

Indiquer la configuration hardware de l'ordinateur sur lequel ELSA est installé créant un fichier `.ini` sur base de [cet exemple](https://github.com/AKUINO/AKUINO-Hardware). Si le fichier se trouve dans `~/akuino/hardware` et porte le nom de la machine (ex: `akuino6002.ini`) alors il sera détecté automatiquement, sinon il faudra le spécifier au lancement.



Poursuivre vers [[l'utilisation|Utilisation]] d'ELSA.