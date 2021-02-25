## TODO WORKER ADMIN
## Récupération de la configuration et des langages pivots
Le connecteur envoie une commande au cluster pour récupérer sa configuration stockée en base de donnée ainsi que la totalité des langages pivots utilisés par les connecteurs.


## Récupération des clés de configuration et validation
- Le connecteur récuperer les clés de configuration grâce a une url, type de connecteur, produit.
- Le clés concernant le type de connecteur doivent être présent sur {url}/{connecteurType}, celle concernant le produit sur {url}/{connecteurType}/{produit} et celle concernant la version sur {url}/{connecteurType}/{produit}/{version} .  Ensuit il verifie qu’il possède bien tous les elements pour demarré.


## Récupération des workers
Le connecteur récuperer les workers grâce a une url, type de connecteur, produit (il s’agit de la même url que pour la récupération des clés) : {url}/{connecteurType}/{produit}/{version}.

## Exécutions des workers
- Le connecteur démarre les workers dans le répertoire donné et envoie par l’entrée standard les valeurs des clés de configurations.
- Le démarrage d'un worker entraîne l'envoi d'une commande à destination du connecteur, qui contient la liste des commandes que le worker implémente lui-même.

## Validation de la configuration
Le connecteur valide sa configuration par rapport à celle attendue, et démarre si la configuration est valide. Dans le cas contraire, le connecteur s’arrête.
