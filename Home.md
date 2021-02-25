# Gandalf Core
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
- [Configuration](Configuration)
- [Administration](Administration)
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
        - [Implementation des fonctions](Librairie#Implémentation-des-fonctions)