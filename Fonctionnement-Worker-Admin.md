Le worker admin permet la gestion des autres workers.

# Communication
Le worker admin communique en gRPC avec le routeur grace au [client gandalf](Librairie)

# Initialisation

Le worker admin s'initialise en plusieurs étapes.

## Configuration

Le worker admin récupere son langage pivot.

## Démarrage des workers

Le worker admin demarre les workers en fonction des versions:
 - Si aucune version, alors il va chercher la derniere version du connecteur
 - Sinon récuperation des versions demandé.

Le demarrage d'un worker s'effectue en quatre étapes:

### Récupération de la configuration du worker
- Le connecteur envoie une commande au cluster pour récupérer sa configuration stockée en base de donnée ainsi que la totalité des langages pivots utilisés par les connecteurs.
- Si la configuration du connecteur n'existe pas en base, il récupére sa configuration ainsi que les clés de configuration sur le repository.
  - La configuration du worker doit être present sur  {url}/{connecteurType}/{produit}/{versionMajor}_configuration.yaml
  - Les clés concernant le type de connecteur doivent être présent sur {url}/{connecteurType}/keys.yaml
  - Les clés concernant le produit doivent être présent sur {url}/{connecteurType}/{produit}/keys.yaml
  - Les clés concernant la version major doivent être présent sur {url}/{connecteurType}/{produit}/{versionMajor}/keys.yaml 
  - Les clés concernant la version minor doivent être présent sur {url}/{connecteurType}/{produit}/{versionMajor}/{versionMinor}/keys.yaml

### Récupération des workers
Le connecteur récuperer les workers grâce a une url (il s’agit de la même url que pour la récupération des clés) : {url}/{connecteurType}/{produit}/{versionMajor}_{versionMinor}_worker.zip.

### Exécutions des workers
- Le connecteur démarre les workers dans le répertoire donné et envoie par l’entrée standard les valeurs des clés de configurations.
- Le démarrage d'un worker entraîne l'envoi d'une commande à destination du connecteur, qui contient la liste des commandes que le worker implémente lui-même.

### Validation de la configuration
Le connecteur valide sa configuration par rapport à celle attendue, et démarre si la configuration est valide. Dans le cas contraire, le connecteur s’arrête.

## Auto Update

Le worker admin met en place la mise à jour selon l'option spécifié:
 - Si auto, le worker admin cherchera a se mettre a jour toute les minutes.
 - Si manual, le worker admin attendra des commandes de mise à jours.
 - Si planned, le worker admin se mettra à jour à l'heure spécifié.

## Mise en place des commandes

Le worker admin enregistre ces commandes.

### ADMIN_GET_WORKER
Permet de récuperer une version d'un worker

### ADMIN_START_WORKER
Permet de start une version d'un worker
### ADMIN_STOP_WORKER
Permet de stop une version d'un worker
### ADMIN_GET_LAST_VERSION_WORKER
Permet de récuperer la dernière version d'un worker
### ADMIN_UPDATE
Permet la mise à jour d'un worker


# Rolling Update
Le worker admin peut à l'aide d'une commande _ADMIN_UPDATE_ mettre à jour un worker. Cette mise à jour se déroule en plusieurs étapes:
- Démarrage de la nouvelle version du worker
- Si le worker demarre correctement, le worker de la précedente version est mis en stand by, c'est à dire qu'il n'accepte plus de nouvelle Command ou Event mais continue d'executer les Commands en cours.
- A la fin de l'execution des Commands en cours, le worker de la version précedente s'arrete.