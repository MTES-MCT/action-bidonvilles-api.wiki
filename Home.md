## I. Pour démarrer
- [[Installer l'environnement de dév|Setup de l'environnement de dev]]

## II. Requêtes SQL
- [[% de complétion des sites|[SQL] % de complétion des sites]]
- [[Nombre de sites complétés|[SQL] Nombre de sites complétés]]
- [[Nombre de sites fermés|[SQL] Nombre de sites fermés]]
- [[Nombre de sites résorbés|[SQL] Nombre de sites résorbés]]
- [[Supprimer un dispositif|[SQL] Supprimer un dispositif]]
- [[Export des utilisateurs actifs|[SQL] Export des utilisateurs actifs]]

## III. Mise en production
### 1. Préparer master
- merger toutes les PRs désirées dans `develop`
- récupérer le résultat du merge localement
```
git checkout develop
git pull --ff-only origin develop
```
- éventuellement faire une passe de QA pour valider tous les changements ensembles
- merger develop dans master
```
git checkout master
git pull --ff-only origin master
git merge --no-ff develop
```

### 2. Déterminer le numéro de la prochaine release
On suit le format de release classique `X.Y.Z` où :
- `X` est la majeure
- `Y` est la mineure
- `Z` est la corrective

Pour identifier le numéro de la nouvelle release :
- aller sur la liste des releases pour relever le numéro de la dernière release en date : https://github.com/MTES-MCT/action-bidonvilles-api/releases
- incrémenter la dernière release en suivant la règle (subjective) suivante :
  - si la release contient une nouvelle fonctionnalité notable : augmenter d'une mineure (et, forcément, repasser la corrective à 0)
  - sinon : augmenter d'une corrective

### 3. Publier la release
Le process de release pour l'api est plus light que le front : on pose un tag sur le dernier commit, et on push.
```
git tag X.Y.Z
git push origin X.Y.Z
```

### 4. Mettre à jour la production
- on se connecte en ssh à la machine de production avec son compte personnel, puis on se connecte en `rbadmin` :
```
su rbadmin
```
- on se déplace dans le bon dossier et on récupère le tag de release
```
cd /home/rbadmin/resorption-bidonvilles/api
git fetch --all
git checkout x.y.z
```
- depuis la racine (`/home/rbadmin/resorption-bidonvilles`), on met à jour les dépendances 
```
docker-compose exec rb_api yarn install
```
- depuis la racine, on met à jour la base de données, si besoin
```
docker-compose exec rb_api yarn sequelize db:migrate
docker-compose exec rb_api yarn sequelize db:seed --seed ./db/seeders/XXXXXX-mon-seeder.js
```
- on met à jour la config, si besoin
```
nano api/server/config.js
```
- enfin, on redémarre le container pour appliquer la mise à jour
```
docker-compose restart rb_api
```

On vérifie en production que tout est ok, s'il y a un problème il faut :
- annuler les changements de config, s'il y en a
- annuler les seeds, s'il y en a
```
docker-compose exec rb_api yarn sequelize db:seed:undo --seed ./db/seeders/XXXXXX-mon-seeder.js
```
- annuler les migrations, s'il y en a
```
docker-compose exec rb_api yarn sequelize db:migrate:undo
```
- checkout le tag de la release précédente
```
git checkout A.B.C
```
- remettre à jour les dépendances
```
docker-compose exec rb_api yarn install
```
- redémarrer le processus
```
docker-compose restart rb_api
```

### 5. L'administratif
Voir cette partie sur le wiki du front : https://github.com/MTES-MCT/action-bidonvilles/wiki#5-ladministratif