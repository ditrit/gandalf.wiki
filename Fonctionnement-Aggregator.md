L'agrégateur a pour fonction d'agréger les différents connecteurs en fonction de
la topologie réseau et de cloisonner les tenants.


# Communication
## Type de message

Voir [Message](Message)

## Connectivité
Un agrégateur est connecté directement aux membres d'un cluster Gandalf et il est accédé par un ensemble de connecteurs (via leur routeurs).


## Routage

### Réception/Envoi d'un message de type event
Le message et sa provenance (sa connexion d'origine) sont lus sur la queue des événements 
- Si le tenant indiqué dans l'événement n'est pas celui défini pour l'agrégateur, l'événement n'est pas transmis. Par contre, un événement de type "erreur" est envoyé (uniquement vers le cluster ?). 

Le message est envoyé simultanément sur chacune des connexions de la shoset, à part sur celle dont il provient. 
	
	
### Réception/Envoi d'un message de type command
Le message, le type de sa provenance ("connecteur" ou "cluster") et sa provenance (sa connexion d'origine) sont lus sur la queue des commandes. 
- Si le tenant indiqué dans l'événement n'est pas celui défini pour l'agrégateur, la commande n'est pas transmise. Par contre, un événement de type "erreur" est envoyé (uniquement vers le cluster ?). 
- Si la provenance de la commande est de type "connecteur", les connexions à destination du cluster sont sélectionnées. 
- Si la provenance de la commande est de type "cluster", la destination (nom logique du connecteur vers lequel acheminer le message) est extraite du message et les connexions vers cette destination sont sélectionnées. 
	
On itère sur les connexions sélectionnées (de la même manière que dans le cas des connecteurs) :
 - Envoi de la commande sur la connexion et attente (quel délai.?) d'un event en réponse
 - Si pas de réponse dans le délai, tentative sur la connexion suivante. 
	

### Réception/Envoi d'un message de type config

Le message, le type de sa provenance ("connecteur" ou "cluster") et sa provenance (sa connexion d'origine) sont lus sur la queue des configs.
- Si le tenant indiqué dans l'événement n'est pas celui défini pour l'agrégateur, la config n'est pas transmise. Par contre, un événement de type "erreur" est envoyé (uniquement vers le cluster ?). 
- Si la provenance de la configs est de type "connecteur", les connexions à destination du cluster sont sélectionnées. 
- Si la provenance de la configs est de type "cluster", la destination (nom logique du connecteur vers lequel acheminer le message) est extraite du message et les connexions vers cette destination sont sélectionnées. 
- Envoi de la config sur une connexion.


### Réception/Envoi d'un message de type configuration

Le message, le type de sa provenance ("connecteur" ou "cluster") et sa provenance (sa connexion d'origine) sont lus sur la queue des configurations.
- Si la provenance de la configuration est de type "connecteur", les connexions à destination du cluster sont sélectionnées. 
- Si la provenance de la configuration est de type "cluster", la destination (nom logique du connecteur vers lequel acheminer le message) est extraite du message et les connexions vers cette destination sont sélectionnées. 
- Envoi de la config sur une connexion.

### Réception/Envoi d'un message de type configuration database

L'aggregateur reçoit la configuration et créer une connexion a la base de données.


### Réception/Envoi d'un message de type secret
Le message, le type de sa provenance ("connecteur" ou "cluster") et sa provenance (sa connexion d'origine) sont lus sur la queue des secrets.
- Si la provenance du secret est de type "connecteur", les connexions à destination du cluster sont sélectionnées. 
- Si la provenance du secret est de type "cluster", la destination (nom logique du connecteur vers lequel acheminer le message) est extraite du message et les connexions vers cette destination sont sélectionnées. 
- Envoi de la config sur une connexion.

# Initialisation
Un aggregateur s'initialise en plusieurs étape :

## Communication
 L'aggregateur met en place sa Shoset, et se connecte aux instances du cluster.
## Secret
L'aggregateur envoie une commande au cluster pour validé son secret.
## Configuration logique
L'aggregateur envoie une commande au cluster pour sauvegarder et mettre a jour sa configuration logique.
## Base de donnée
L'aggregateur envoie une commande au cluster pour récupérer les informations de connection a la base de données.
##  API
L'aggregateur demarre son API