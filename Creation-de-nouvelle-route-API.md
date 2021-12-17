# Tutoriel creation de nouvelle route pour l'API


## Structure:
L'api est repartie en plusieur fichiers

gandalf/core/aggregator/api/api_[_models_].go
Contient les fonctions (create/update/list/read/delete/etc...) utiliser par les routes de routers.go

gandalf/core/aggregator/api/middleware.go
Contient la fonction IsAuthorized() qui permet la verification du token JWT. Actuellement on ne verifie que l'authentification de l'utilisateur. 
> TODO: Gestion des habilitations dans la fonction IsAuthorized()

gandalf/core/aggregator/api/logger.go
Contient le code pour logger les appels de l'API

gandalf/core/aggregator/api/routers.go
Contient les routes et le routeurs utilisé par l'API

gandalf/core/aggregator/api/apiServer.go
Contient le code pour le serveur de l'API

gandalf/core/aggregator/api/dao/[_models_]DAO.go
Contient les fonctions de liaison avec l'ORM GORM.

gandalf/core/models
Contient les structures de données de gandalf
Remarque: La plupart des structures de données Gandalf utilise la structure Model.go qui permet d'ajouter les champs (ID, CreatedAt, UpdatedAt, DeletedAt) a la structure.

## Creation d'une nouvelle route API:
- Etape 1 : Creation du models si besoin (gandalf/core/models) et mise à jours du fichier (gandalf/core/cluster/database/databaseConnection.go)
- Etape 2 : Creation du DAO si besoin (gandalf/core/aggregator/api/dao)
- Etape 3 : Creation du fichier api_[_models_].go (gandalf/core/aggregator/api)
- Etape 4 : Ecriture des fonctions necessaires au fonctionnement dans le fichier api_[_models_].go
- Etape 5 : Ajout des routes dans le fichier gandalf/core/aggregator/routers.go utilisants les fonctions precedemment ecrite dans le fichier api_[_models_].go
- Etape 6 : Mise à jours de la documentation Swagger (https://app.swaggerhub.com/apis/ditrit/Gandalf/1.0.0-oas3) ainsi que celle situé dans le fichier gandalf/core/aggregator/api/swagger.yaml


## Example d'une nouvelle route API Toto:
- Etape 1 : Creation du models toto.go dans gandalf/core/models et mise à jour du AutoMigrate des fonctions "_InitGandalfDatabase_" et "_InitTenantDatabase_" dans gandalf/core/cluster/database/databaseConnection.go
```go
package models

type Toto struct {
	Model
	Name             string `gorm:"unique;not null"`
}

```

```go
// InitGandalfDatabase : Gandalf database init.
func (dc DatabaseConnection) InitGandalfDatabase(gandalfDatabaseClient *gorm.DB, logicalName, bindAddress string) (login []string, password []string, err error) {
	gandalfDatabaseClient.AutoMigrate(&models.State{}, &models.Event{}, &models.Tenant{}, &models.SecretAssignement{},
		&models.Command{}, &models.Authorization{}, &models.Role{}, &models.User{}, &models.Domain{},
		&models.Pivot{}, &models.ProductConnector{}, &models.ConnectorProduct{}, &models.Key{}, &models.CommandType{}, &models.EventType{},
		&models.ResourceType{}, &models.Resource{}, &models.KeyValue{}, &models.LogicalComponent{}, &models.EventTypeToPoll{}, &models.Heartbeat{},
		&models.Tag{}, &models.Library{}, &models.Product{}, &models.Environment{}, &models.EnvironmentType{}, &models.Toto{})
...
```

- Etape 2 : Creation du DAO totoDAO.go dans gandalf/core/aggregator/api/dao
```go
package dao

import (
	"errors"

	"github.com/ditrit/gandalf/core/aggregator/api/utils"
	"github.com/google/uuid"

	"github.com/ditrit/gandalf/core/models"
	"github.com/jinzhu/gorm"
)

func ListToto(database *gorm.DB) (totos []models.Toto, err error) {
	err = database.Find(&totos).Error

	return
}

func CreateToto(database *gorm.DB, toto *models.Toto) (err error) {
	admin, err := utils.GetState(database)
	if err == nil {
		if admin {
			err = database.Create(&toto).Error
		} else {
			err = errors.New("Invalid state")
		}
	}

	return
}

func ReadToto(database *gorm.DB, id uuid.UUID) (toto models.Toto, err error) {
	err = database.Where("id = ?", id).First(&toto).Error

	return
}

func UpdateToto(database *gorm.DB, toto models.Toto) (err error) {
	err = database.Save(&toto).Error

	return
}

func DeleteToto(database *gorm.DB, id uuid.UUID) (err error) {
	admin, err := utils.GetState(database)
	if err == nil {
		if admin {
			var toto models.Toto
			err = database.Where("id = ?", id).First(&toto).Error
			if err == nil {
				err = database.Unscoped().Delete(&toto).Error
			}
		} else {
			err = errors.New("Invalid state")
		}
	}

	return
}

```

- Etape 3 et 4 : Creation du fichier api_toto.go dans gandalf/core/aggregator/api
```go
package api

import (
	"database/sql"
	"encoding/json"
	"net/http"

	"github.com/ditrit/gandalf/core/aggregator/api/dao"
	"github.com/ditrit/gandalf/core/models"
	"github.com/google/uuid"

	"github.com/ditrit/gandalf/core/aggregator/api/utils"
	"github.com/gorilla/mux"
)

func CreateToto(w http.ResponseWriter, r *http.Request) {

	database := utils.DatabaseConnection.GetTenantDatabaseClient()
	if database != nil {
		var toto *models.Toto
		decoder := json.NewDecoder(r.Body)
		if err := decoder.Decode(&toto); err != nil {
			utils.RespondWithError(w, http.StatusBadRequest, "Invalid request payload")
			return
		}
		defer r.Body.Close()

		if err := dao.CreateToto(database, toto); err != nil {
			utils.RespondWithError(w, http.StatusInternalServerError, err.Error())
			return
		}

		utils.RespondWithJSON(w, http.StatusCreated, toto)
	} else {
		utils.RespondWithError(w, http.StatusInternalServerError, "tenant not found")
		return
	}
}

func DeleteToto(w http.ResponseWriter, r *http.Request) {

	vars := mux.Vars(r)
	database := utils.DatabaseConnection.GetTenantDatabaseClient()
	if database != nil {
		id, err := uuid.Parse(vars["totoId"])
		if err != nil {
			utils.RespondWithError(w, http.StatusBadRequest, "Invalid Product ID")
			return
		}

		if err := dao.DeleteToto(database, id); err != nil {
			utils.RespondWithError(w, http.StatusInternalServerError, err.Error())
			return
		}

		utils.RespondWithJSON(w, http.StatusOK, map[string]string{"result": "success"})
	} else {
		utils.RespondWithError(w, http.StatusInternalServerError, "tenant not found")
		return
	}
}

func GetTotoById(w http.ResponseWriter, r *http.Request) {

	vars := mux.Vars(r)
	database := utils.DatabaseConnection.GetTenantDatabaseClient()
	if database != nil {
		id, err := uuid.Parse(vars["totoId"])
		if err != nil {
			utils.RespondWithError(w, http.StatusBadRequest, "Invalid ID supplied")
			return
		}

		var toto models.Toto
		if toto, err = dao.ReadToto(database, id); err != nil {
			switch err {
			case sql.ErrNoRows:
				utils.RespondWithError(w, http.StatusNotFound, "User not found")
			default:
				utils.RespondWithError(w, http.StatusInternalServerError, err.Error())
			}
			return
		}

		utils.RespondWithJSON(w, http.StatusOK, toto)
	} else {
		utils.RespondWithError(w, http.StatusInternalServerError, "tenant not found")
		return
	}
}

func ListToto(w http.ResponseWriter, r *http.Request) {

	database := utils.DatabaseConnection.GetTenantDatabaseClient()
	if database != nil {
		totos, err := dao.ListToto(database)
		if err != nil {
			utils.RespondWithError(w, http.StatusInternalServerError, err.Error())
			return
		}

		utils.RespondWithJSON(w, http.StatusOK, totos)
	} else {
		utils.RespondWithError(w, http.StatusInternalServerError, "tenant not found")
		return
	}
}

func UpdateToto(w http.ResponseWriter, r *http.Request) {

	vars := mux.Vars(r)
	database := utils.DatabaseConnection.GetTenantDatabaseClient()
	if database != nil {
		id, err := uuid.Parse(vars["totoId"])
		if err != nil {
			utils.RespondWithError(w, http.StatusBadRequest, "Invalid ID supplied")
			return
		}

		var toto models.Toto
		decoder := json.NewDecoder(r.Body)
		if err := decoder.Decode(&toto); err != nil {
			utils.RespondWithError(w, http.StatusBadRequest, "Invalid resquest payload")
			return
		}
		defer r.Body.Close()
		toto.ID = id

		if err := dao.UpdateToto(database, toto); err != nil {
			utils.RespondWithError(w, http.StatusInternalServerError, err.Error())
			return
		}

		utils.RespondWithJSON(w, http.StatusOK, toto)
	} else {
		utils.RespondWithError(w, http.StatusInternalServerError, "tenant not found")
		return
	}
}

```

- Etape 5 : Ajout des routes dans le fichier routers.go situé dans gandalf/core/aggregator/api
```go
	Route{
		"CreateToto",
		strings.ToUpper("Post"),
		"/ditrit/Gandalf/1.0.0/toto",
		IsAuthorized(CreateToto),
	},

	Route{
		"DeleteToto",
		strings.ToUpper("Delete"),
		"/ditrit/Gandalf/1.0.0/toto/{totoId:[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}}",
		IsAuthorized(DeleteToto),
	},

	Route{
		"GetTotoById",
		strings.ToUpper("Get"),
		"/ditrit/Gandalf/1.0.0/toto/{totoId:[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}}",
		IsAuthorized(GetTotoById),
	},

	Route{
		"ListToto",
		strings.ToUpper("Get"),
		"/ditrit/Gandalf/1.0.0/toto",
		IsAuthorized(ListToto),
	},

	Route{
		"UpdateToto",
		strings.ToUpper("Put"),
		"/ditrit/Gandalf/1.0.0/toto/{totoId}",
		IsAuthorized(UpdateToto),
	},

```

- Etape 6 : Mise à jours de la documentation Swagger 

- Etape 7 : Enjoy
