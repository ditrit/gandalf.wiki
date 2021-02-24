# Fonctionnement connecteur :


Les connecteurs ont pour fonction d’executer des commandes sur des outils.

## Configuration :
Voir configuration

## Organisation connecteur :
Les connecteurs sont structurés en deux niveaux :

- Le routeur du connecteur réceptionne et met à disposition des messages dans une file d'attente. 
	
- Les workers accèdent et émettent des messages par l'intermédiaire du routeur en utilisant grpc.
   - Le routage n'a donc de sens qu'au niveau du routeur.
   - Un routeur (et donc un connecteur) particulier possède une unique shoset.
	
	

Communication
:
Type
de message :
Voir
message 

Connectivité
:
Un routeur est connecté
directement à une ou plusieurs instances d'agrégateur de même nom
logique (permet d'assurer la disponibilité et la résilience au
niveau agrégateurs).
Routage :

	Les
	messages reçus (soit de type event,
	soit de type command)
	sont simplement stockés en fil d'attente dans le but d'être
	consommés éventuellement par un worker. Pas de routage à mettre
	en œuvre. 
	
	Les messages envoyés
	(a priori par un worker et donc à travers un appel grpc) sont soit
	des command,
	soit des event.
	
	













Envoi d'un
message de type event
:
La shoset
du connecteur n'est connectée qu'aux instances d'un unique
agrégateur.

	Le
	message est envoyé simultanément sur chacune des connexions de la
	shoset;
	
	
	Le message est aussi
	stocké dans la fil d'attente locale du routeur de sorte à pouvoir
	être consommé par les workers du connecteur si besoin. 
	

Reception
d'un message de type event
:

	Le message est
	receptionné.
	Le message est stocké
	dans la file d’attente du routeur.





Envoi d'un
message type command
:
La shoset
est connectée aux différentes instances d'un unique agrégateur.

	On
	identifie l'ensemble des connexions correspondant à ces instances :
	il s'agit de l'ensemble des connexions de la shoset.
	
	
	On itère (en ordre
	aléatoire) sur ces connexions :
2.1. Envoi de la commande sur
	la connexion et attente (pendant un certain temps : timeout / nombre
	de connexions) d'un event en réponse
2.2. Si pas de réponse
	dans le délai, tentative sur la connexion suivante. 
	

L'attente de la réponse
s'effectue via un appel une fonction d'attente dans la file d'attente
des événements avec un filtre sur l'uuid de la commande référencée.




Reception
d'un message type command :

	Le message est
	receptionné.
	Envoie d’un message
	de reception au connecteur source.
	Le message est stocké
	dans la file d’attente du routeur.
	

Envoi d'un
message type config :
La shoset est
connectée aux différentes instances d'un unique agrégateur.

	On
	identifie l'ensemble des connexions correspondant à ces instances :
	il s'agit de l'ensemble des connexions de la shoset.
	
	
	Envoi de la config sur
	une connexion

Reception
d'un message type config :

	Le message est
	receptionné.
	Récupération du
	payload de la réponse.
	Mise à jour de la
	configuration et des langages pivots.


	
		
			
		
	





Versions :
Un connecteur possède une
ou plusieurs versions de worker. Ces version influts sur la
validation de la configuration d’un connecteur mais aussi sur les
fonctions d’attente d’une commande.




Fonctionnement
:
Un connecteur s'initialise
en plusieurs étape :



Communication
Le connecteur met en place
sa Shoset, son serveur gRPC, et se connecte aux instances
d'agrégateurs.
Récupération
de la configuration et des langages pivots
Le connecteur envoie une
commande au cluster pour récupérer sa configuration stockée en
base de donnée ainsi que la totalité des langages pivots utilisés
par les connecteurs.




Récupération
des clés de configuration et validation
Le connecteur récuperer les
clés de configuration grâce a une url, type de connecteur, produit.
Le clés concernant le type de connecteur doivent être présent sur
{url}/{connecteurType}, celle concernant le produit sur
{url}/{connecteurType}/{produit} et celle concernant la version sur
{url}/{connecteurType}/{produit}/{version} .  Ensuit il verifie qu’il
possède bien tous les elements pour demarré.




Récupération
des workers
Le connecteur récuperer les
workers grâce a une url, type de connecteur, produit (il s’agit de
la même url que pour la récupération des clés) :
{url}/{connecteurType}/{produit}/{version}.




Exécutions
des workers
Le connecteur démarre les
workers dans le répertoire donné et envoie par l’entrée standard
les valeurs des clés de configurations.
Le démarrage d'un
worker entraîne l'envoi d'une commande à destination du connecteur,
qui contient la liste des commandes que le worker implémente
lui-même.
Validation
de la configuration
Le connecteur valide sa
configuration par rapport à celle attendue, et démarre si la
configuration est valide. Dans le cas contraire, le connecteur
s’arrête.

Workers :
Les workers sont la partie
fonctionnelle d’un connecteur.
Démarrage
des workers :




Les workers sont demarrés
par la partie routeur d’un connecteur apres avoir récupérer ca
configuration. Ce qui lui permet de validé ca configuration. De plus
la configuration des workers (hors nom logique, adresse de bind gRPC,
et le timeout) sont passé par l’entrée standard du worker sous
forme de json.
Récupération
des workers :




Les workers sont récuperer
grâce a une url et sont placé dans un repertoire fournis lors de la
configuration d’un connecteur. L’organisation des repertoires de
l’url cible doit être : {url}/{connecteurType}/{produit}/{version}
Configuration
des workers : 





La configuration des workers
est contenu dans des fichiers (.yaml) qui sont passé au connecteur.




Fonctionnement
des workers : 

Les workers fonctionne grace
à trois composants : Un client, une base de worker, et un worker
type.




Client
gandalf :
Voir librairie




Worker base
:  

Le worker base permet
d’abstraire certaines fonctionnalités du worker tel que
l’initialisation du client, et l’envoi de commande gérer par le
worker.
Il s’agit d’une
structure composé de :

	Version : La version du
	worker
	Commandes : La liste
	des commandes gérer par le worker.
	Client : Un client
	gandalf
	Deux fonctions
	surchargeables : 
	

	-Start func() clientGandalf
: 

	Permettant de passé au
worker sont nom logique, timeout 	max, et les 	adresses gRPC de ces
connecteurs.
	-SendCommands
func(clientGandalf, version, commandes)
	Permettant d’envoyer a la
partie routeur les 	listes des commandes gérer 	par le worker, ce
qui lui permettra de validé ca configuration.




Worker type
:




Le worker type hérite des
fonctionnalités du worker base et permet à l’aide d’une
interface de forcer l’implementation de certaine fonction standard
au bon fonctionnement des workers du type en question. 

Il s’agit d’une
structure composé de :

	Worker base : Un worker
	base.
	Fonctions standards :
	Fonctions standards définit par l’interface.
	Fonction Run() :
	Appellant la fonction Run() du worker base, ainsi que les fonctions
	standards.

Creation
des workers :




Pour créer des workers, il
est nécessaire d’avoir un client gandalf, une base de worker, et
un worker type dans le langage de programmation choisis.




Client
gandalf :
Voir librairie
Worker base
:  

Voir plus haut
Worker type
:
Voir plus haut
Worker
produit :
Il suffit ensuite de créer
un worker produit qui implémente les commande du connecteur type
sous forme de thread. Celle ci seront demaré par la fonction Run()
du connecteur type. Il est aussi nécessaire de recuperer la
configuration des workers dans l’entrée standard sous forme de
json.