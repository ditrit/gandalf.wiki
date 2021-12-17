La CLI Gandalf permet de gerer aussi bien le demarrage d'un composant (Cluster/Aggregator/Connector) que la CLI de l'API. Cela se fait a l'aide de la librairie _Verdeter_. Les clés sont configurable par ligne de commande, fichier et/ou variable d'environment.


# Root
Le fichier root contient les clés de plus haut niveau de la CLI Gandalf

## Start
Le fichier start contient les clés de plus haut niveau pour le demarrage d'un composant Gandalf

### Cluster
Le fichier cluster contient les clés propre au demarrage d'un cluster
### Aggregator
Le fichier aggregator contient les clés propre au demarrage d'un aggregator
### Connector
Le fichier connector contient les clés propre au demarrage d'un connector
## Cli
Le fichier cli contient les fonctions d'utilisation de la CLI de l'API