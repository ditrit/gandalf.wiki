## TODO Workers :
Les workers sont la partie fonctionnelle d’un connecteur.

## Démarrage des workers


Les workers sont demarrés par le worker admin apres avoir récupérer ca configuration. Ce qui lui permet de validé ca configuration. De plus la configuration des workers (hors nom logique, adresse de bind gRPC, et le timeout) sont passé par l’entrée standard du worker sous forme de json.

## Récupération des workers

Les workers sont récuperer grâce a une url et sont placé dans un repertoire fournis lors de la configuration d’un connecteur. L’organisation des repertoires de l’url cible doit être : {url}/{connecteurType}/{produit}/{versionMajor}/{versionMinor}/

## Configuration des workers
La configuration des workers est contenu dans des fichiers (.yaml) qui sont passé au connecteur.

# Fonctionnement des workers
Les workers fonctionne grace à trois composants : Un client, une base de worker, et le worker.

## Client gandalf
Voir [Librairie](Librairie)

## Worker base 
Le worker base permet d’abstraire certaines fonctionnalités du worker tel que l’initialisation du client, et l’envoi de commande gérer par le
worker.

Il s’agit d’une structure composé de:
- Version : La version du worker
- Commandes : La liste des commandes gérer par le worker.
- Client : Un client gandalf 
- Deux fonctions surchargeables : 
  - Start func() clientGandalf: Permettant de passé au worker sont nom logique, timeout 	max, et les 	adresses gRPC de ces
connecteurs.
  - SendCommands func(clientGandalf, version, commandes) Permettant d’envoyer a la partie routeur les 	listes des commandes gérer 	par le worker, ce qui lui permettra de validé ca configuration.

# Creation des workers
Pour créer des workers, il est nécessaire d’avoir un client gandalf er une base de worker dans le langage de programmation choisis.


## Client gandalf
[Voir librairie](Librairie)

## Worker base 
[Voir plus haut](#Worker-base)

## Worker produit
Il suffit ensuite de créer un worker produit qui implémente les commande du connecteu. Et de les enregistrer aupres du worker base. Celle ci seront demaré par la fonction Run() du worker base. Il est aussi nécessaire de recuperer la configuration des workers dans l’entrée standard sous forme de json.