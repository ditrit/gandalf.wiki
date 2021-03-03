Les connecteurs ont pour fonction d’executer des commandes sur des outils.

# Organisation connecteur
Les connecteurs sont structurés en deux niveaux:

- Le routeur du connecteur réceptionne et met à disposition des messages dans une file d'attente. 
	
- Les workers accèdent et émettent des messages par l'intermédiaire du routeur en utilisant grpc.
   - Le routage n'a donc de sens qu'au niveau du routeur.
   - Un routeur (et donc un connecteur) particulier possède une unique shoset.


# Communication
## Type de message
Voir [Message](Message) 

## Connectivité
Un routeur est connecté directement à une ou plusieurs instances d'agrégateur de même nom logique (permet d'assurer la disponibilité et la résilience au niveau agrégateurs).

## Routage

Les messages reçus (soit de type event, soit de type command) sont simplement stockés en fil d'attente dans le but d'êtreconsommés éventuellement par un worker. Pas de routage à mettre en œuvre. 
	
Les messages envoyés (a priori par un worker et donc à travers un appel grpc) sont soit des command, soit des event.

### Envoi d'un message de type event
- La shoset du connecteur n'est connectée qu'aux instances d'un unique agrégateur.
- Le message est envoyé simultanément sur chacune des connexions de la shoset;
- Le message est aussi stocké dans la fil d'attente locale du routeur de sorte à pouvoir être consommé par les workers du connecteur si besoin. 
	

### Reception d'un message de type event

- Le message est receptionné. 
- Le message est stocké dans la file d’attente du routeur.


### Envoi d'un message type command
- La shoset est connectée aux différentes instances d'un unique agrégateur.
- On identifie l'ensemble des connexions correspondant à ces instances : il s'agit de l'ensemble des connexions de la shoset.	
- On itère (en ordre aléatoire) sur ces connexions :
- Envoi de la commande sur la connexion et attente (pendant un certain temps : timeout / nombre de connexions) d'un event en réponse
- Si pas de réponse dans le délai, tentative sur la connexion suivante. 
	

L'attente de la réponse s'effectue via un appel une fonction d'attente dans la file d'attente des événements avec un filtre sur l'uuid de la commande référencée.


### Reception d'un message type command

- Le message est receptionné.
- Envoie d’un message de reception au connecteur source.
- Le message est stocké dans la file d’attente du routeur.
	

### Envoi d'un message type config
- La shoset est connectée aux différentes instances d'un unique agrégateur.
- On identifie l'ensemble des connexions correspondant à ces instances :il s'agit de l'ensemble des connexions de la shoset.
- Envoi de la config sur une connexion

### Reception d'un message type config

- Le message est receptionné. Récupération du payload de la réponse. 
- Mise à jour de la configuration et des langages pivots.

### Envoi d'un message type configuration

- La shoset est connectée aux différentes instances d'un unique agrégateur.
- On identifie l'ensemble des connexions correspondant à ces instances :il s'agit de l'ensemble des connexions de la shoset.
- Envoi de la configuration sur une connexion

### Reception d'un message type configuration
- Le message est receptionné. Récupération du payload de la réponse.
- Mise à jour de la configuration logique.

### Envoi d'un message type secret

- La shoset est connectée aux différentes instances d'un unique agrégateur.
- On identifie l'ensemble des connexions correspondant à ces instances :il s'agit de l'ensemble des connexions de la shoset.
- Envoi du secret sur une connexion

### Reception d'un message type secret
- Le message est receptionné
- Récupération du payload de la réponse qui valide ou non le secret.

# Initialisation
Un connecteur s'initialise en plusieurs étape :


## Communication
Le connecteur met en place sa Shoset, son serveur gRPC, et se connecte aux instances d'agrégateurs.

## Secret
Le connecteur envoie une commande au cluster par le biai de son aggregateur pour validé son secret.

## Configuration Logique
Le connecteur envoie une commande au cluster par le biai de son aggregateur pour sauvegarder et mettre a jour sa configuration logique.

## Worker Admin
Le connecteur demarre son worker admin.

# Versions
Un connecteur possède une ou plusieurs versions de worker. Ces version influts sur la validation de la configuration d’un connecteur mais aussi sur les fonctions d’attente d’une commande.
