## Principe
ELSA permet d'intégrer des données automatiquement (via des senseurs) ainsi que manuellement (via le concept de points de contrôle)

Les senseurs enregistrent automatiquement toutes les minutes les points de données.

## Fonctionnement
### Paramètres des capteurs
- L'**acronyme** : nom unique représentant un senseur. Gardez-le court
- Le **nom** : nom complet du capteur, dans les différentes langues
- Le **composant** : la pièce, équipement ou encore récipient auquel le capteur est lié
- La **mesure** : Permet de spécifier l'unité, le nombre de décimales à garder, etc.
-  Les paramètres d'alarme (min ---, min, typique, max, max+++) : Permet de spécifier les bornes auxquelles on veut être averti
- Les délais : sont liés aux alarmes
- Le **canal** : indique le type de senseur, du point de vue matériel
- Les **senseur** et **sous-senseur** : liés au type de canal
- Le **type de valeur** : permet de spécifier à quel type de valeur le senseur sort. (Doit rester sur float à priori.)
- La **formule** : permet de spécifier une formule à appliquer au résultat du capteur
- Le **code barre** : 
- La **remarque** : Un commentaire pour aider l'opérateur à s'y retrouver. Ne sera pas utilisé par ELSA.
- **Actif** : Les capteurs désactivés sont cachés du menu et ne collectent pas de données.


### Différents canaux
#### wire
Les capteurs 1-wire ou one-wire sont des petits capteurs digitaux utilisant 2 (ou 3) fils pour transmettre aussi bien les données que l'électricité nécéssaire au fonctionnement du capteur.

- Senseur : spécifier l'identifiant du capteur 1-wire. Uniquement des chiffres et des lettres. Par exemple : `26D707A0010000`.
- Sous-senseur : Spécifier le champ de donnée à regarder. Par exemple : `VAD` ou `humidity`

#### http
ELSA peut récupérer des données en faisant un HTTP GET.

- Senseur : spécifier l'url à laquelle ELSA peut faire un HTTP GET afin d'obtenir le JSON. Par exemple : `http://my.datacenter.be/some/service/`
- Sous-senseur : idem JSON

#### json
ELSA peut récupérer des données sous format JSON.

- Senseur : spécifier l'url à laquelle ELSA peut faire un HTTP GET afin d'obtenir le JSON. Par exemple : `http://my.datacenter.be/some/service/`
- Sous-senseur : spécifier le nom de variable à interpréter, en sachant que les données sont sockées dans *info*. Par exemple : `info[0]['t_dessus']`

#### cputemp
*(Raspberry pi 3 uniquement)* Retourne la température du cpu. Devrait rester inférieur à ~70-80°C. Il n'est pas nécéssaire de la surveiller, mais ça peut être utile comme démo.

- Senseur & sous-senseur : pas utilisé

### Formule
Permet d'appliquer une fonction mathématique sur la valeur mesurée par le capteur (stockée dans la variable `valeur`). Par exemple : `(valeur*1.02)+3`