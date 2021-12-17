# Schema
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
Le connecteur est divisé en 2 parties: 
Le routeur

Le connecteur a pour fonctionnalité:
- Gere les communications entre Gandalf et un produit par communication gRPC
