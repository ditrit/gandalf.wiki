Le système d'administration Gandalf

Un système Gandalf est structuré en trois couches distinctes :

Le cluster constitue le coeur du système. Le constitue la couche la plus enfouie d'un système Gandalf. Il a pour rôles :

d'assurer le bon acheminement de l'ensemble des messages vers la bonne destination,

de permettre la gestion des ressources (tenants, utlisateurs, contextes applicatifs, rôles, droits d'accès, agrégateurs, types de connecteurs, connecteurs, ...)

de superviser la configuration des composants du système,

de gérer l'historisation et le stockage des messages au fil de l'eau.

Les agrégateurs sont les seuls composants (à l'exception de la CLI pour les super-administrateurs) qui peuvent communiquer directement avec le cluster d'un système Gandalf. Ils on justement pour rôle de dresser une barrière entre, d'une part, les connecteurs et les utlisateurs, et d'autre part le cluster. Plus précisément, les agrégateurs :

gèrent les communications avec le cluster

effectuent le filtrage de tenant (un agrégateur n'accepte et ne génère du trafic que sur le tenant dont il fait partie)

Les connecteurs sont les composants d'un système Gandalf qui permettent l'échange d'information depuis et vers les produits.

Les différents niveau d'administration Gandalf

Les super administrateurs

Les super-administrateurs sont les utilisateurs de plus haut niveau Gandalf. Ils sont les seuls à pouvoir gérer les tenants. Les comptes super administrateurs ne peuvent être que des comptes locaux de la solution Gandalf. Contrairement aux comptes utlisateurs définis au sein d'un tenant (à l'exception notable des administrateurs de tenant), ils ne peuvent être synchronisés avec un annnuaire d'entreprise où utiliser la délagation d'identité.

Rôles et fonctions :

Les super-administrateurs peuvent :

ajouter / supprimer les tenants ;

réaliser les gestes d'administration technique de niveau cluster, soit :

l'ajout / suppression de nouveaux membres au cluster,

l'arrêt / redémarrage / montée de version d'un cluster Gandalf dans sa globalité,

gérer la configuration du cluster ;

créer / supprimer d'autres super-administrateurs.

Les super-administrateurs ne peuvent pas :

réaliser d'action, quelle qu'elle soit, au sein d'un tenant particulier. Ce rôle est dévolu aux administrateurs et aux utilisateurs de tenant.

Compte de secours du super administrateur

Un système Gandalf comporte toujours au minimum deux comptes de super-administrateurs, de sorte qu'il existe nécessairement un compte desecours au cas de non disponiblité de la personne physique ou du mot de passe associés à un compte de super-administrateur. Il est donc impossible de supprimer un compte de super-administrateur s'il n'en existe pas au moins 3 sur le système.

Gestion des comptes de type super administrateur

Un premier compte super-administrateur est automatiquement créé lors du démarrage du premier membre de cluster d'un système Gandalf:

Ce compte est nommé par défaut superadmin.

Le secret à utliser lors de la première connexion en tant que super-administrateur est affiché sur la sortie standard lors de l'initialisation du membre du premier mmebre du cluster.

Lors de sa première connexion, un super administrateur doit obligatoirement, comme première action, modifier son mot de passe (la dureté du mot de passe est contrôlée).

Une fois son mot de passe modifié, le super-administrateur peut gérer les comptes de super-administrateurs. Il lui est possible de :

modifier son propre mot de passe ;

créer un nouveau compte de type super administrateur en lui affectant l'identifiant de son choix ;

supprimer un compte de type super administrateur s'il y a plus de 2 comptes super-administrateurs existants.

La création d'un compte de type super-administrateur génère un mot de passe temporaire. Comme pour le premier super administrateur, tout nouveau super administrateur doit changer son mot de passe à sa première connexion.

Ajout / suppression des membres du cluster

Un super administrateur peut déclarer l'ajout d"un membre au cluster. Plusieurs membres de cluster peuvent être déclarés sans encore avoir été créés / démarrés. Il est ainsi possible de gérer dynamiquement l'adaptation à la charge du cluster en démarrant seulement certains des membres déclarés.

La déclaration d'un membre de cluster génère un secret dédié à ce membre du cluster. Ce secret devra être inséré dans la configuration du nouveau membre du cluster.

Si le secret indiqué dans la configuration d'un membre de cluster ne correspond à aucun membre de cluster déclaré par un super administrateur ou s'il a déjà été utilisé, son initialisation échoue.

Un super administrateur peut supprimer un membre du cluster. Cette suppression consiste à supprimer sa déclaration (son secret n'est plus reconnu par les autres membres du cluster). Dès lors qu'un membre du cluster est supprimé, il est arrêté automatiquement et aucun message ne peut plus lui être délivré ou accepté de lui.

Il n'est pas possible de supprimer le dernier membre d'un cluster.

Gestion des tenants

Seuls les super-administrateurs peuvent créer et configurer des tenants.

La gestion des tenants n'est possible que si au moins deux comptes de type super administrateurs existent.

Les super-administrateur ne peuvent supprimer un tenant qu'à la condition qu'il ne comporte plus aucun aggrégateur.

Un compte d'administrateur de tenant local est créé automatiquement lors de la création d'un tenant. Son identifiant, au sein du tenant est tenantadmin et un mot de passe temporaire est généré pour ce compte lors de la création du tenant. Ce mot de passe devra être modifié lors de la première connexion (la dureté du mot de passe est contrôlée).

Au sein du tenant, un domaine applicatif racine par défaut est créé. Il correspond au tenant lui-même, c'est à dire au périmètre de l'ensemble des ressources qui constitueront le tenant.

Redémarrage / rechargement d'un cluster Gandalf

Un super administrateur peut provoquer le redémarrage du cluster. Cette action provoquera le redémarrage de chaque membre du cluster l'un derrière l'autre. Lors de son redémarrage, le membre du cluster se met à jour si nécessaire et recharge sa configuration. Ce mécanisme permet de déployer aisément les mises à jour du cluster Gandalf sans interruption de service.

La mise à jour des autres composants Gandalf (agrégateurs et connecteurs) sont effectués au choix par les administrateurs de tenant ou, selon leur configuration, auomatiquement en réaction à la mise à jour du cluster automatiquement. Le même principe de redémarrage en séquence des différentes instances d'un composant (agrégateur ou connecteur) permet d'assurer des mises à jour de version transparentes et sans interruption de services pour les utilisateurs du système.

Les mises à jour peuvent être planifiées de manière ponctuelle ou récurrentes de manière automatique (mécanisme d'auto update).

Configuration de niveau cluster

Les super administrateurs peuvent modifier la configuration du cluster. Il s'agit notamment :

du nom du cluster

de la configuration de la base de données secondaire [non existant pour le MVP]

de l'url de base du repository Gandalf (par défaut le git Gandalf)

Les administrateurs de tenant

Les administrateurs de tenant sont les utilisateurs possédant les droits de plus haut niveau au sein d'un tenant d'un système Gandalf. Ils sont les seuls à pouvoir gérer les agrégateurs du tenant.

A l'exception des super administrateurs, l'ensemble des utilisateurs d'un système Gandalf, administrateurs de tenant compris, n'existent qu'au sein d'un seul et unique tenant.

Le premier compte administrateur de tenant créé pour un tenant (cf. Gestion des tenant ci-dessus) est un compte local dont l'identifiant est "tenantadmin". Ce compte particulier est créé en même temps que le tenant lui même. Son mot de passe doit être changé à la première connexion.

Rôles et fonctions :

Les administrateurs de tenant peuvent :

créer / supprimer d'autres administrateurs de tenant ;

gérer la configuration du tenant ;

gérer les utilisateurs du tenant ;

déclarer et gérer les agrégateurs du tenant ;

redémarrer / mettre à jour les composants Gandalf du tenant dans sa globalité,

Gestion des administrateurs de tenant

Un compte administrateur de tenant permet à celui qui l'utilise de gérer les comptes d'administrateur de tenant du tenant auquel il appartient. Cette gestion respecte les mêmes principes que les comptes de type super administrateur :

les comptes *administrateur de tenant sont des comptes locaux ;

au moins un compte supplémentaire administrateur de tenant de secours doit être créé avant qu'il soit possible de gérer d'autres types de ressources ;

un administrateur de tenant ne peut supprimer un compte administrateur de tenant que si au moins 2 autres comptes administrateurs de tenant existent.

Contrairement aux autres comptes utlisateurs au sein du même tenant, les comptes administrateur de tenant ne peuvent être synchronisés avec un annnuaire d'entreprise où utiliser la délagation d'identité.

Gérer la configuration du tenant

Les administrateurs de tenant peuvent gérer la configuration du tenant. Il s'agit notamment :

du nom du tenant ;

de la configuration de la chaîne d'authentification (local, ldap/ad, délégation) ;

l'url du repository Gandalf pour le tenant (par défaut celle définie au niveau cluster)

Gestion des utilisateurs du tenant

Les administrateurs de tenant peuvent gérer (créer, midifier, supprimer) les utilisateurs du tenant.

Le mode d'authentification et la définition des pièces d'accréditation utilisés pour se connecter par les utilisateurs de tenant dépend du type d'authentification utilisé (cf. chaîne d'authentification).

Par défaut, les utlisateurs créés par les administrateurs de tenant sont des administrateurs racine pour le tenant.

Le rôle d'administrateur racine de tenant permet à un utlisateur :

de définir / modifier / supprimer des domaines applicatifs (qui sont des sous-domaine du domaine racine du tenant) ;

de définir / modifier / supprimer les utlisateurs disposant de droits sur des domaines applicatifs du tenant ;

Si les droits nécessaires lui ont été octroyés, un utlisateur du domaine peut gérer les connecteurs Gandalf.

Par contre, les utilisateurs du domaine ne peuvent en aucun cas créer ou supprimer les agrégateurs. seuls les administrateurs de tenant le peuvent.

Gestion des agrégateurs

Un agrégateur ne peut faire parte que d'un seul tenant et est caractérisé au sein de son tenant par son nom logique;

Un aggrégateur est constitué d'un ensemble d'instances d'agrégateurs. Les instances d'agrégateurs ont toute le mêmle rôle. Uitliser plusieurs instance pour un agrégateur permet simplement d'assurer la résilience, la haure disponiblité et la tenue à la charge de l'agrégateur.

Chaque instance d'agrégateur possède dans sa configuration un secret qui lui est propre et qui doit avoir été déclaré à l'avance.

Plusieurs intances d'agrégateurs peuvent être déclarées sans encore avoir été créées / démarrées. Il est ainsi possible de gérer dynamiquement l'adaptation à la charge du cluster en démarrant seulement certaines des instances déclarées de l'aggrégateur.

Ce sont les administrateurs de tenant qui déclarent l'ajout d"une instance d'agrégateur. Cette déclaration génère le secret de l'instance. Ce secret est inséré dans la configuration de l'instance.

Si le secret indiqué dans la configuration d'une instance d'agrégateur ne correspond à aucune des insantces déclarée pour cet agrégateur ou s'il a déjà été utilisé par une autre instakce, son démarrage échoue.

Un super administrateur de tenant peut supprimer une instance d'agragétaur. Cette suppression consiste à supprimer sa déclaration (son secret n'est plus reconnu par le systèem Gandalf). Dès lors qu'une instance d'agrégateur est supprimée, elle est arrêté automatiquement et aucun message ne peut plus lui être délivré ou accepté d'elle.

Il n'est possible de supprimer la dernière instance d'un agrégateur que aucun connecteur n'est déclaré pour cet agrégateur.

Redémarrage / rechargement d'un tenant

Un administrateur de tenant peut provoquer le redémarrage de l'ensemble des agrégateurs Gandalf de son tenant. Cette action provoquera le redémarrage de chaque instance de chaque agrégateur les uns derière les autres. Lors de son redémarrage, l'instance de l'aggrégateur se met à jour si nécessaire et recharge sa configuration. Ce mécanisme permet de déployer aisément les mises à jour des agrégateurs Gandalf sans interruption de service.

La mise à jour des agrégateur une fois effectuée, la mise à jour des connecteurs peut être effectuée selon le même principe (TODO: creuser les scénarios automatique, via les gestionnaires de connexteurs,e tc.)

Les administrateurs de tenant peuvent planifier de manière ponctuelle ou récurrentes des mises à jour automatiques (mécanisme d'auto update).

Le rôles administrateur au sein d'un tenant

Ils permettent de gèrer les domaines, les utlisateurs, les contextes applicatifs, la définition des habilitations et les connecteurs. En fonction des rôles qui luis sont affectés, un administrateur pourra gérer ou non un type de ressource. Les rôles d'administration définis par défaut dans un système Gandalf sont les suivants :

useradmin : sur son périmètre d'accès (qui est un sous-domaine du tenant), il peut :

créer et gérer des utlisateurs,

créer et gérer des sous-domaines sur son périmètre d'accès

créer et gérer des rôles

affecter des droits d'administration et d'accès sur les domaines de son périmètre d'accès aux utilisateurs.

connectoradmin : il possède les droits lui permettant de déclarer et de gérer (suppression comprise) des connecteurs sur un domaine applicatif dooné. La déclaration, l'initialisation, la mise à jour d'un connecteur suit exactement les mêmes principes que ceux décrits pour les membres du cluster et les instances d'agrégateur.

rootadmin : ce rôle est un sucre syntaxique pour désigner un utilisateur qui possède les rôles suivants sur le tenant :

useradmin avec pour périmètre d'accès le tenant lui-même ;

connectoradmin sur l'ensemble du tenant

il peut déléguer tout ou partie de ses droits aux utilisateurs du tenant