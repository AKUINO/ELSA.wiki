# Utilisation

## Lancement d'ELSA
ELSA peut être lancé via la commande :
```
python chemin/vers/elsa/elsa_web.py <port>
```

Le numéro de port est obligatoire; 8080 est souvent disponible.

Si le fichier de configuration hardware n'est pas auto-détecté, il est possible de le spécifier comme celà : `python ELSA/elsa_web.py <port> --hw-config <chemin/vers/ma_configuration.ini>`

Laisser la commande tourner. Le log s'affiche.
## Accéder à l'interface web
L'interface web est maintenant accessible depuis n'importe quel appareil sur le même réseau et disposant d'un navigateur web. (Il s'agit de l'adresse IP de l'appareil sur lequel tourne la RPi avec le numéro de port. Par exemple, si ELSA tourne sur l'appareil `192.168.1.20` et que vous avez spécifié le numéro de port `8080`, l'adresse à indiquer dans votre navigateur web est `http://192.168.1.20:8080`)

Le login par défaut est : 
- User : `elsa@destin.be`
- mot de passe : `password`
N'oubliez pas de le changer immédiatement !