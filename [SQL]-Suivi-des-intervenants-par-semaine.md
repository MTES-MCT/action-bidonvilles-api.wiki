```
SELECT fk_shantytown, user_id,  email, first_name, last_name, shantytown_actors.created_at, themes 
FROM shantytown_actors LEFT join users on fk_user = user_id 
WHERE shantytown_actors.created_at >= '2021-04-25' 
AND shantytown_actors.created_at <= '2021-05-02'
```

**Avec les départements:**
```
SELECT
	fk_shantytown AS "Identifiant du site",
	user_id AS "Identifiant de l'utilisateur",
	email AS "Email",
	first_name AS "Prénom",
	last_name AS "Nom de famille",
	TO_CHAR(shantytown_actors.created_at, 'DD/MM/YYYY') AS "Marqué(e) intervenant(e) le", 
	themes AS "Champs d'intervention",
	departements."name" AS "Département",
    COALESCE(organizations.abbreviation, organizations.name) AS "Structure"
FROM 
	shantytown_actors 
LEFT JOIN 
	users ON fk_user = user_id
LEFT JOIN
    organizations ON users.fk_organization = organizations.organization_id
LEFT JOIN
	shantytowns ON shantytown_actors.fk_shantytown = shantytowns.shantytown_id 
LEFT JOIN 
	cities ON shantytowns.fk_city = cities.code 
LEFT JOIN
	departements ON cities.fk_departement = departements.code 
WHERE 
	shantytown_actors.created_at >= '2021-04-29' 
AND 
	shantytown_actors.created_at <= '2021-05-09' ;
```