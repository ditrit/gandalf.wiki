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
```
type Worker struct {
	major             int64
	minor             int64
	identity          string
	timeout           string
	connections       []string
	clientGandalf     *goclient.ClientGandalf
	OngoingTreatments *gomodels.OngoingTreatments
	WorkerState       *gomodels.WorkerState
	CommandsFuncs     map[string]func(clientGandalf *goclient.ClientGandalf, major int64, command msg.Command) int
	EventsFuncs       map[gomodels.TopicEvent]func(clientGandalf *goclient.ClientGandalf, major int64, event msg.Event) int
	//Start             func() *goclient.ClientGandalf
	Stop         func(clientGandalf *goclient.ClientGandalf, major, minor int64, workerState *gomodels.WorkerState)
	SendCommands func(clientGandalf *goclient.ClientGandalf, major, minor int64, commandes []string) bool
	//Execute      func()
}
```

## Worker
Le worker contient l'implémentation des fonctions voulu pour le connecteur.

# Creation des workers
Pour créer des workers, il est nécessaire d’avoir un client gandalf er une base de worker dans le langage de programmation choisis.


## Client gandalf
[Voir librairie](Librairie)

## Worker base 
[Voir plus haut](#Worker-base)

## Worker produit
Il suffit ensuite de créer un worker produit qui implémente les commande du connecteu. Et de les enregistrer aupres du worker base. Celle ci seront demaré par la fonction Run() du worker base. Il est aussi nécessaire de recuperer la configuration des workers dans l’entrée standard sous forme de json.