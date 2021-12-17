# Schema
![alt text](https://github.com/ditrit/gandalf/blob/master/core/images/diagram_logicielle.png "gandalf schéma")
# Cluster
Le Cluster a pour fonctionnalité:
- Le routage des Commands et Events
- Le puit de donnée pour les Commands et Events
- Héberge la base de donnée

# Aggregateur
L'aggregateur a pour fonctionnalité:
- La gestion des tenants
- Le routage Connector/Cluster et Cluster/Connector
- L'intermediaire à la base de donnée
- Héberge l'API

# Connecteur
Le connecteur a pour fonctionnalité:
- Gere les communications entre Gandalf et un produit par communication gRPC
