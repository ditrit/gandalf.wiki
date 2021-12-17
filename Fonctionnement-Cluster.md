Les membres du cluster ont pour fonction de coordonner et de tracer tous les échanges à destination ou en provenance des agrégateurs.

# Communication

## Type de message
Voir [Message](Message)

## Connectivite
Les membres du cluster sont accédés par chacun des agrégateurs d'une solution Gandalf. Le cluster a pour fonction de faire transiter les messages de types event et command en provenance et à destination des agrégateurs d'un même tenant

## Routage

### Réception/Envoi d'un message de type event

- Un message est transmis par une instance d'agrégateur.
- Le message est tracé (stocké dans le puits de donnée au niveau du cluster) 
- Le message est transmis à tous les agrégateurs du tenant (à l'exception de celui qui en était à l'origine). 
	
	
### Réception/Envoi d'un message de type command

- Un message est transmis par une instance d'agrégateur. 
- Le cluster détermine la destination à lui donner : "quel agrégateur et quel connecteur va traiter cette commande (en tenant compte du tenant)".
- Le connecteur destination est insérées dans le message (Target). 
- Le message est tracé (stocké dans le puits de donnée au niveau du cluster) 
- Le message est transmis vers l'agrégateur destination.
	
### Réception/Envoi d'un message de type config

- Un message est transmis par une instance d'agrégateur. 
- Le cluster recupere la configuration et les langages pivots de tous les connecteurs.
- Le message est tracé (stocké dans le puits de donnée au niveau du cluster) 
- Le message est transmis vers l'agrégateur source. 

### Réception/Envoi d'un message de type configuration

- Un message est transmis par une instance d'agrégateur ou de cluster. 
- Le cluster recupere la configuration logique.
- Le message est transmis vers l'agrégateur ou le cluster source. 

### Réception/Envoi d'un message de type configuration database

- Un message est transmis par une instance d'agrégateur. 
- Le cluster recupere la configuration de la base de donnée en fonction du tenant.
- Le message est transmis vers l'agrégateur source. 

### Réception/Envoi d'un message de type secret

- Un message est transmis par une instance d'agrégateur. 
- Le cluster valide le secret.
- Le message est transmis vers l'agrégateur source. 

# Initialisation

Un cluster s'initialise en plusieurs étapes:

## Communication
Le cluster met en place sa Shoset.

## Secret
Le cluster envoie une commande a un autre cluster pour validé son secret (sauf 1er cluster).

## Configuration logique
Le cluster envoie une commande au cluster pour sauvegarder et mettre a jour sa configuration logique (sauf 1er cluster).

## Base de donnée
Le cluster créer et initialise la base de donnée si elle n'existe pas (1er cluster).
Le cluster demarre un noeud cockroach

## API
Le cluster demarre son API


# Base de données
La base de données est embarqué dans les différents noeuds du cluster gandalf. Pour un noeud gandalf il y a un noeud cockroach. 

# Sauvegarde des connexions
Sauvegarde des connexions des clusters pour palier a une interuption de service.

# Puit de donnée
Les Commands et Events qui transite au sein d'un système Gandalf sont enregistré dans un puit de donnée pour assuré une tracabilité