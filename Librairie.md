La librairie permet de communiquer en gRPC avec la partie router du connecteur.

# Instanciation
```
NewClientGandalf(identity, timeout string, clientConnections []string)
```
- identity: Nom logique du connector 
- timeout: Timeout maximum d’envoi de message
- clientConnections: Adresses de bind Grpc des connecteurs 
	

# Fonctionnement
```
SendCommand(connectorType, command, timeout, payload string)
```
Permet l’envoie de message de type command
```
SendAdminCommand(connectorType, command, timeout, payload string)
```
Permet l’envoie de message d'aministration
```
SendStop(major, minor int64)
```
Permet l'envoie de message pour stop une version d'un connecteur
```
SendEvent(topic, event, referenceUUID, timeout, payload string)
```
Permet l’envoie de message de type event
```
SendCommandList(major, minor int64, commands []string)
```
Permet l’envoie de la version et la liste des commandes d’un worker
```
CreateIteratorCommand()
```
Permet la création d’un iterator de type command
```
CreateIteratorEvent()
```
Permet la création d’un iterator de type event
```
WaitCommand(command, idIterator string, version int64)
```
Permet d’attendre un message de type command selon une version
```
WaitEvent(topic, event, referenceUUID, idIterator string)
```
Permet d’attendre un message de type event
```
WaitTopic(topic, referenceUUID, idIterator string)
```
Permet d’attendre un message d’un topic

# Creation

## Recuperation du projet protobuf
Il suffit de clone le projet [protobuff](https://github.com/ditrit/gandalf/tree/master/libraries/protobuf)

## Compilation
Pour compiler le projet il suffit de lire la [documentation](grpc.io/docs/languages/go/quickstart)

Remarque: Il existe une version compilé du projet sur [gogrpc](https://github.com/ditrit/gandalf/tree/master/libraries/gogrpc)

## Implementation des fonctions
Une fois les fichiers protobuf récuperé et compilé, il suffit d’implementer les fonctions une a une.

Remarque :
- Les fonctions  SendCommand,SendReply et SendEvent, vont itérer sur la liste des connections pour envoyer le message. Si aucune validation de réception n’est reçu sur pendant la durée du timeout alors une nouvelle connection est choisis.
- Les autres fonctions itère sur les connections grâce a une fonctionn getClientIndex pour ne pas envoyées tous les messages au même connecteur.