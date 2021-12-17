# Architecture du code gandalf
## Connectors 
- gandalf/connectors: Contient les projets connecteurs Gandalf

## Core
- gandalf/core: Contient le projet Gandalf

### Aggregator
- gandalf/core/aggregator: Contient le code des aggregators Gandalf
- gandalf/core/aggregator/api: Contient le code de l'api des aggregator Gandalf
- gandalf/core/aggregator/database: Contient le code concernant la connexion a la base de donnée 
- gandalf/core/aggregator/shoset: Contient le code de communication Shoset pour l'aggregateur
- gandalf/core/aggregator/aggregator.go: Contient le main de l'aggregator

### Cluster
- gandalf/core/cluster: Contient le code des noeuds du cluster Gandalf
- gandalf/core/cluster/database: Contient le code concernant de creation et d'initialisation de la base de donnée du cluster
- gandalf/core/cluster/shoset: Contient le code de communication Shoset pour le cluster
- gandalf/core/cluster/cluster.go: Contient le main du cluster

### Connector :
- gandalf/core/connector: Contient le code du routeur du connector Gandalf
- gandalf/core/connector/admin: Contient le code du worker admin s'occupant de la gestion des workers 
- gandalf/core/connector/grpc: Contient le code de communication gRPC entre le routeur de les workers
- gandalf/core/connector/shoset: Contient le code de communication Shoset pour le connecteur

### Cli
- gandalf/core/cli: Contient les services de communication utilisé par la CLI gandalf pour communiquer avec l'API

### Configuration
- gandalf/core/configuration/root.go: Contient le code root de la configuration Gandalf utilisé que ce soit la CLI ou un START Gandalf
- gandalf/core/configuration/cli.go: Contient le code pour la CLI de gandalf qui utilise les services contenu dans le repertoire gandalf/core/cli
- gandalf/core/configuration/start.go: Contient le code de la configuration partager par tous les composants Gandlaf
- gandalf/core/configuration/cluster.go: Contient le code de la configuration utilisé par la cluster
- gandalf/core/configuration/aggregator.go: Contient le code de la configuration utilisé par l'aggregateur
- gandalf/core/configuration/connector.go: Contient le code de la configuration utilisé par le connecteur

## Models
- gandalf/core/models: Contient les structures de données de Gandalf

## Librairie
- gandalf/libraries: Contient les librairies Grpc

## Verdeter
- gandalf/verdeter: Contient la librairie pour la configuration de Gandalf