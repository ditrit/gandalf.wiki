# Gandalf
La solution Gandalf (Gandalf is A Natural Devops Application Life-cycle Framework) a pour unique objectif de faciliter l’adoption du DevOps sur tout le cycle de vie DevOps sans imposer de choix ou présupposés technologiques ou de produits.

https://ditrit.io/

## Architecture :

### Cluster :
Le cluster Gandalf trace et fait transiter les commandes et les événements.
### Aggregator :
Les agrégateurs Gandalf cloisonnent et simplifient l’architecture réseau.
### Connector : 
Les connecteurs Gandalf assurent la communication avec les briques du SI.


## Content :
- [Architecture Logiciel](Architecture-Logiciel)
- [Fonctionnement](Fonctionnement)
  - [Fonctionnement Cluster](Fonctionnement-Cluster)
    - [Communication](Fonctionnement-Cluster#Communication)
    - [Initialisation](Fonctionnement-Cluster#Initialisation)
    - [Base de données](Fonctionnement-Cluster#Base-de-données)
    - [Sauvegarde des connexions](Fonctionnement-Cluster#Sauvegarde-des-connexions)
  - [Fonctionnement Aggregator](Fonctionnement-Aggregator)
    - [Communication](Fonctionnement-Aggregator#Communication)
    - [Initialisation](Fonctionnement-Aggregator#Initialisation)
  - [Fonctionnement Connector](Fonctionnement-Connector)
    - [Organisation connecteur](Fonctionnement-Connector#Organisation-connecteur)
    - [Communication](Fonctionnement-Connector#Communication)
    - [Initialisation](Fonctionnement-Connector#Initialisation)
    - [Versions](Fonctionnement-Connector#Versions)
  - [Fonctionnement Worker Admin](Fonctionnement-Worker-Admin)
    - [Communication](Fonctionnement-Worker-Admin#Communication)
    - [Initialisation](Fonctionnement-Worker-Admin#Initialisation)
  - [Fonctionnement Worker](Fonctionnement-Worker)
    - [Fonctionnement des workers](Fonctionnement-Worker#Fonctionnement-des-workers)
    - [Creation des workers](Fonctionnement-Worker#Creation-des-workers)
  - [Fonctionnement Cli](Fonctionnement-Cli)
- [Configuration](Configuration)
  - [Configuration Cluster](Configuration-Cluster)
    - [Command](Configuration-Cluster#Command)
    - [Options](Configuration-Cluster#Options)
  - [Configuration Aggregator](Configuration-Aggregator)
    - [Command](Configuration-Aggregator#Command)
    - [Options](Configuration-Aggregator#Options)
  - [Configuration Connector](Configuration-Connector)
    - [Command](Configuration-Connector#Command)
    - [Options](Configuration-Connector#Options)
  - [Configuration Cli](Configuration-Cli)
- [Administration](Administration)
  - [Les super administrateurs](Administration#Les-super-administrateurs)
  - [Les administrateurs de tenant](Administration#Les-administrateurs-de-tenant)
- [Message](Message)
  - [Type](Message#Type)
  - [Forme](Message#Forme)
- [Librairie](Librairie)
  - [Instanciation](Librairie#Instanciation)
  - [Fonctionnement](Librairie#Fonctionnement)
  - [Creation](Librairie#Creation)
- [Tutoriel API](Creation-de-nouvelle-route-API)
- [Tutoriel Connecteur](Creation-connecteur)