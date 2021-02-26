# Gandalf
La solution Gandalf (Gandalf is A Natural Devops Application Life-cycle Framework) a pour unique objectif de faciliter l’adoption du DevOps sur tout le cycle de vie DevOps sans imposer de choix ou présupposés technologiques ou de produits.

https://ditrit.io/gandalf/

## Architecture :

### Cluster :
Le cluster Gandalf trace et fait transiter les commandes et les événements.
### Aggregator :
Les agrégateurs Gandalf cloisonnent et simplifient l’architecture réseau.
### Connector : 
Les connecteurs Gandalf assurent la communication avec les briques du SI.


## Content : 
- [Fonctionnement](Fonctionnement)
  - [Fonctionnement Cluster](Fonctionnement-Cluster)
    - [Communication](Fonctionnement-Cluster#Communication)
      - [Type de message](Fonctionnement-Cluster#Type-de-message)
      - [Connectivite](Fonctionnement-Cluster#Connectivite)
      - [Routage](Fonctionnement-Cluster#Routage)
        - [Réception/Envoi d'un message de type event](Fonctionnement-Cluster#Réception/Envoi-d'un-message-de-type-event)
        - [Réception/Envoi d'un message de type command](Fonctionnement-Cluster#Réception/Envoi-d'un-message-de-type-command)
        - [Réception/Envoi d'un message de type config](Fonctionnement-Cluster#Réception/Envoi-d'un-message-de-type-config)
      - [Base de données](Fonctionnement-Cluster#Base-de-données)
      - [Sauvegarde des connexions](Fonctionnement-Cluster#Sauvegarde-des-connexions)
  - [Fonctionnement Aggregator](Fonctionnement-Aggregator)
    - [Communication](Fonctionnement-Aggregator#Communication)
      - [Type de message](Fonctionnement-Aggregator#Type-de-message)
      - [Connectivite](Fonctionnement-Aggregator#Connectivite)
      - [Routage](Fonctionnement-Aggregator#Routage)
        - [Réception/Envoi d'un message de type event](Fonctionnement-Aggregator#Réception/Envoi-d'un-message-de-type-event)
        - [Réception/Envoi d'un message de type command](Fonctionnement-Aggregator#Réception/Envoi-d'un-message-de-type-command)
        - [Réception/Envoi d'un message de type config](Fonctionnement-Aggregator#Réception/Envoi-d'un-message-de-type-config)
  - [Fonctionnement Connector](Fonctionnement-Connector)
    - [Organisation connecteur](Fonctionnement-Connector#Organisation-connecteur)
    - [Communication](Fonctionnement-Connector#Communication)
    - [Initialisation](Fonctionnement-Connector#Initialisation)
    - [Versions](Fonctionnement-Connector#Versions)
  - [Fonctionnement Worker Admin](Fonctionnement-Worker-Admin)
  - [Fonctionnement Worker](Fonctionnement-Worker)
- [Configuration](Configuration)
- [Administration](Administration)
  - [Les super administrateurs](Administration#Les-super-administrateurs)
    - [Roles et fonctions](Administration#Roles-et-fonctions)
    - [Compte de secours](Administration#Compte-de-secours)
    - [Gestion des comptes](Administration#Gestion-des-comptes)
    - [Ajout / suppression des membres du cluster](Administration#Ajout-/-suppression-des-membres-du-cluster)
    - [Gestion des tenants](Administration#Gestion-des-tenants)
    - [Redemarrage / rechargement d'un cluster Gandalf](Administration#Redemarrage-/-rechargement-d'un-cluster-Gandalf)
    - [Configuration de niveau cluster](Administration#Configuration-de-niveau-cluster)
  - [Les administrateurs de tenant](Administration#Les-administrateurs-de-tenant)
    - [Roles et fonctions administrateurs de tenant](Administration#Roles-et-fonctions-administrateurs-de-tenant)
    - [Gestion des administrateurs de tenant](Administration#Gestion-des-administrateurs-de-tenant)
    - [Gerer la configuration du tenant](Administration#Gerer-la-configuration-du-tenant)
    - [Gestion des utilisateurs du tenant](Administration#Gestion-des-utilisateurs-du-tenant)
    - [Gestion des agregateurs](Administration#Gestion-des-agregateurs)
    - [Redemarrage / rechargement d'un tenant](Administration#Redemarrage-/-rechargement-d'un-tenant)
    - [Le roles administrateur au sein d'un tenant](Administration#Le-roles-administrateur-au-sein-d'un-tenant)
- [Message](Message)
  - [Type](Message#Type)
  - [Forme](Message#Forme)
    - [Base](Message#Base)
    - [Command](Message#Command)
    - [Event](Message#Event)
    - [Config](Message#Config)
- [Librairie](Librairie)
  - [Instanciation](Librairie#Instanciation)
  - [Fonctionnement](Librairie#Fonctionnement)
  - [Creation](Librairie#Creation)
    - [Récuperation du projet protobuf](Librairie#Recuperation-du-projet-protobuf)
    - [Compilation](Librairie#Compilation)
    - [Implementation des fonctions](Librairie#Implementation-des-fonctions)