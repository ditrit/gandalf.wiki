# Description:
La librairie permet de communiquer en gRPC avec la partie router du connecteur.

# Instanciation:
```
NewClientGandalf(identity, timeout string, clientConnections []string)
```
- identity: Nom logique du connector 
- timeout: Timeout maximum d’envoi de message
- clientConnections : Adresses de bind Grpc des connecteurs 
	

# Fonctionnement:
```
SendCommand(request string, options *models.Options) 
```
Permet l’envoie de message de type command
```
SendEvent(topic, event string, options *models.Options)
```
Permet l’envoie de message de type event
``` 
SendReply(topic, event, referenceUUID string, options *models.Options) 
```
Permet l’envoie de message de type event qui fait reference a une commande
```
SendCommandList(version int64, commands []string) 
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
WaitEvent(event, topic, idIterator string)
```
Permet d’attendre un message de type event
```
WaitReplyByEvent(topic, event, referenceUUID, idIterator string) 
```
Permet d’attendre un message de type event qui fait reference a une commande
```
WaitTopic(topic, idIterator string)
```
Permet d’attendre un message d’un topic
```
WaitReplyByTopic(topic, referenceUUID, idIterator string)
```
Permet d’attendre un message d’un topic qui fait réference a une commande
```
WaitAllReplyByTopic(topic,referenceUUID, idIterator string)
```
Permet d’attendre tous les messages d’un topic qui font réference a une commande

# Création : 

## Récuperation du projet protobuf :
https://github.com/ditrit/gandalf/tree/master/libraries/protobuf

## Compilation :
grpc.io/docs/languages/go/quickstart


## Implémentation des fonctions :
Une fois les fichiers protobuf récuperé et compilé, il suffit d’implementer les fonctions une a une.

Remarque :
- Les fonctions  SendCommand,SendReply et SendEvent, vont itérer sur la liste des connections pour envoyer le message. Si aucune validation de réception n’est reçu sur pendant la durée du timeout alors une nouvelle connection est choisis.
- Les autres fonctions itère sur les connections grâce a une fonctionn getClientIndex pour ne pas envoyées tous les messages au même connecteur.