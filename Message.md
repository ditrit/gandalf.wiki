# Type :
La communication se fait par le biais de trois types de message : 

- Command : Sert à l’envoi de commande à executer par les Workers
- Event : Sert à l’envoi d’event d’information ou de réponse au Command. 
- Config : Sert à l’envoi des configurations des Connecteurs.

# Forme :
Les messages sont tous issus de la même base.

## Base : 
- UUID : l’identifiant du message
- Tenant : le tenant du message
- Token : 
- Timeout : la durée d’existence du message
- Timestamp : la date de création du message
- Payload : le payload du message 
- Next :
- Major : la version majeur
- Minor : la version mineur

## Command :
- Target : Le connecteur cible de la commande
- Command : Le nom de la commande
- Context : le context applicatif de la commande

## Event :
- Topic : Le topic du message
- Event : Le nom de l’event
- ReferenceUUID : la réference à l’UUID d’une commande

## Config : (En cours)
- Target :
- Command :
- Context :