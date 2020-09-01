## I. Installation locale
### 1. Pré-requis
Vous devez disposer sur votre machine de [Docker](https://www.docker.com/get-started) et [Docker Compose](https://docs.docker.com/compose/install/)

### 2. Schéma général
![Schéma général](https://raw.githubusercontent.com/MTES-MCT/action-bidonvilles-api/dette_technique/assets/doc/schema.png)

### 3. Instructions
- Cloner le dépôt : `git clone git@github.com:MTES-MCT/action-bidonvilles-api.git`

- Créer un fichier de configuration pour la base de données sur la base du sample fourni : `cp db/config/config.js.sample db/config/config.js`

- Créer un fichier de configuration pour l'API sur la base du sample fourni : `cp server/config.js.sample server/config.js`

- Démarrer les containers (un container pour l'API, un container pour la base de données) : `docker-compose up`
> 💡 _À propos :_
> 
> - _Le container `api` démarre l'application nodejs (un serveur http écrit avec Express)_
> - _le container `database` crée une base de données PostgreSQL "resorption_bidonvilles" vide_

- Démarrer une session bash sur le container `database` en vue d'initialiser la base de données : `docker exec -it rb_api /bin/bash`

- Initialiser la structure de la base de données : `yarn sequelize db:migrate`

- Insérer des données de test : `yarn sequelize db:seed:all`