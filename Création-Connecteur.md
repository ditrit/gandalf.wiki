# Tutoriel de creation d'un connector Gandalf.

## Structure :
Un connecteur est séparer en deux partie : 
- Le Routeur situé dans gandalf/core/connector s'occupe de la communication avec l'aggregator ainsi que de la gestion et communication Grpc des workers.
- Les workers situer dans gandalf/connectors/ s'occupe de l'interaction avec l'outils

Remarque : La partie routeur est la même pour tous les connectors Gandalf

## Schema :


## Creation d'un nouveau connector : 
- Etape 1 : Creation d'un nouveau projet dans gandalf/connectors/<language><outils>
- Etape 2 : Creation du worker
- Etape 3 : Creation du language pivot dans le repository gandalf-worker/configurations/<type>/<version_major>_<version_minor>_pivot.yaml
```yaml
model:
name: vcs
major: 1
minor: 0
commandtypes:
eventtypes:
resourcetypes: 
- model: 
  name: repository
keys:
- model:
  name: update_mode    
  defaultValue: 
  type: string
  shortname:  
  mandatory: true
- model:
  name: update_time
  defaultValue: 
  type: string
  shortname:  
  mandatory: true 
```

- Etape 4 : Creation du product connector dans le repository gandalf-worker/configurations/<type>/<outils>/<version_major>_<version_minor>_product_connector.yaml
```yaml
model:
name: VCSGithub1.0
major: 1
minor: 0
product:
  name: github
commandtypes:
- model:
  name: CREATE_REPOSITORY
  schema: '{"$schema":"http://json-schema.org/draft-04/schema#","$ref":"#/definitions/CreateRepositoryPayload","definitions":{"CreateRepositoryPayload":{"required":["Token","Name","Description","Private"],"properties":{"Token":{"type":"string"},"Name":{"type":"string"},"Description":{"type":"string"},"Private":{"type":"boolean"}},"additionalProperties":false,"type":"object"}}}'
- model:
  name: CREATE_REPOSITORY_FROM_TEMPLATE
  schema: '{"$schema":"http://json-schema.org/draft-04/schema#","$ref":"#/definitions/CreateRepositoryFromTemplatePayload","definitions":{"CreateRepositoryFromTemplatePayload":{"required":["Token","TemplateOwner","TemplateRepo","Name","Owner","Description","Private"],"properties":{"Token":{"type":"string"},"TemplateOwner":{"type":"string"},"TemplateRepo":{"type":"string"},"Name":{"type":"string"},"Owner":{"type":"string"},"Description":{"type":"string"},"Private":{"type":"boolean"}},"additionalProperties":false,"type":"object"}}}'
- model:
  name: DELETE_REPOSITORY
  schema: '{"$schema":"http://json-schema.org/draft-04/schema#","$ref":"#/definitions/DeleteRepositoryPayload","definitions":{"DeleteRepositoryPayload":{"required":["Token","Owner","Repository"],"properties":{"Token":{"type":"string"},"Owner":{"type":"string"},"Repository":{"type":"string"}},"additionalProperties":false,"type":"object"}}}'
- model:
  name: CREATE_ISSUE
  schema: '{"$schema":"http://json-schema.org/draft-04/schema#","$ref":"#/definitions/CreateIssuePayload","definitions":{"CreateIssuePayload":{"required":["Token","Owner","Repository","Title","Body"],"properties":{"Token":{"type":"string"},"Owner":{"type":"string"},"Repository":{"type":"string"},"Title":{"type":"string"},"Body":{"type":"string"}},"additionalProperties":false,"type":"object"}}}'
- model:
  name: CREATE_PULL
  schema: '{"$schema":"http://json-schema.org/draft-04/schema#","$ref":"#/definitions/CreatePullPayload","definitions":{"CreatePullPayload":{"required":["Token","Owner","Repository","Title","Body","Head","Base"],"properties":{"Token":{"type":"string"},"Owner":{"type":"string"},"Repository":{"type":"string"},"Title":{"type":"string"},"Body":{"type":"string"},"Head":{"type":"string"},"Base":{"type":"string"}},"additionalProperties":false,"type":"object"}}}'
eventtypes:
- model:
  name: COMMIT
  schema: '{"type":"string"}'
- model:
  name: PULL
  schema: '{"type":"string"}'
resourcetypes: 
keys:
- model:
  name: username     
  defaultValue:     
  type: string
  shortname:     
  mandatory: true
- model:
  name: password     
  defaultValue:    
  type: string
  shortname:     
  mandatory: true
```


- Etape 5 : Build le worker avec la commande go build -o worker
- Etape 6 : Packaging du worker dans une archive worker.zip
- Etape 7 : Upload de l'archive dans le repository gandalf-worker/workers/<type>/<outils>/<version_major>/<version_minor>/worker.zip
- Etape 8 : Mise à jours / Creation du fichier gandalf-worker/workers/<type>/<outils>/versions.yaml

## Exemple de création de worker (Etape 2) avec le connecteur Github
- Etape 1 : Initialisation du worker base et recuperation des inputs du routeur
```go
	var major = int64(1)
	var minor = int64(0)

	fmt.Println("VERSION")
	fmt.Println(major)
	fmt.Println(minor)

	input := bufio.NewScanner(os.Stdin)
	input.Scan()
	fmt.Println(input.Text())

	worker := worker.NewWorker(major, minor)
```
- Etape 2 : Connection a l'outil et sauvegarde de la connection dans le context sur worker base
```go
var inputPayload InputPayload
err := json.Unmarshal([]byte(input.Text()), &inputPayload)
if err == nil {
	if inputPayload.Token != "" {
		clientGithub := client.Oauth2Authentification(inputPayload.Token)
		worker.Context["client"] = clientGithub
	} else if inputPayload.Username != "" && inputPayload.Password != "" {
		clientGithub := client.BasicAuthentification(inputPayload.Username, inputPayload.Password)
		worker.Context["client"] = clientGithub
	}

```
>input payload
```go
type InputPayload struct {
	Username         string
	Password         string
	Token            string
	EventTypeToPolls []models.EventTypeToPoll
	//....
}
```

- Etape 3 : Enregistrement des fonctions du worker
Fonction register :
```go
worker.RegisterCommandsFuncs("CREATE_REPOSITORY", CreateRepository)

```
Fonction CreateRepository
```go
func CreateRepository(context map[string]interface{}, clientGandalf *goclient.ClientGandalf, major int64, command msg.Command) int {
	var createRepositoryPayload repository.CreateRepositoryPayload
	err := json.Unmarshal([]byte(command.GetPayload()), &createRepositoryPayload)
	if err == nil {
		var clientGithub *github.Client
		if createRepositoryPayload.Token != "" {
			clientGithub = client.Oauth2Authentification(createRepositoryPayload.Token)
		} else {
			clientGithub = context["client"].(*github.Client)
		}

		err = repository.CreateRepository(clientGithub, createRepositoryPayload.Name, createRepositoryPayload.Description, createRepositoryPayload.Private)
		if err == nil {

			return 0
		}
	}
	return 1
}
```
> La signature de la fonction doit toujours être la même

Fonction repository.CreateRepository
```go
type CreateRepositoryPayload struct {
	Token       string
	Name        string
	Description string
	Private     bool
}

func CreateRepository(client *github.Client, name, description string, private bool) (err error) {
	ctx := context.Background()
	r := &github.Repository{Name: &name, Private: &private, Description: &description}
	_, _, err = client.Repositories.Create(ctx, "", r)

	return
}
```

- Etape 4 : Enregistrement d'un service 
```go
scanService := new(poll.ScanService)
worker.RegisterServicesFuncs("ScanService", scanService.Start)
```


- Etape 5 : Run le worker
```go
worker.Run()
```