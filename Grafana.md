ELSA dispose d'une interface qui permet à Grafana d'accéder aux données d'ELSA. Cela permet la mise en place de graphiques.

## Dans grafana, installer le 'data source' plugin `simpleJSON`. La seule configuration a faire est dans les paramètres de data source de Grafana, indiquer l'url.

Le format de l'URL est `http://adresse.ip.de.elsa:port/api/grafana`. Il est possible d'indiquer la langue dans laquelle les noms sont servis; par exemple : `/api/grafana/nl`.

Un exemple d'url complète : `http://localhost:9100/api/grafana/fr/`

