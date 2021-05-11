```
SELECT fk_shantytown, user_id,  email, first_name, last_name, shantytown_actors.created_at, themes 
FROM shantytown_actors LEFT join users on fk_user = user_id 
WHERE shantytown_actors.created_at >= '2021-04-25' 
AND shantytown_actors.created_at <= '2021-05-02'
```

**Avec les déparetements:**
```
SELECT
	fk_shantytown, 
	user_id,  
	email, 
	first_name, 
	last_name, 
	shantytown_actors.created_at, 
	themes,
	departements."name" 
FROM 
	shantytown_actors 
LEFT join 
	users on fk_user = user_id
LEFT join
	shantytowns on shantytown_actors.fk_shantytown = shantytowns.shantytown_id 
LEFT JOIN 
	cities on shantytowns.fk_city = cities.code 
LEFT JOIN
	departements on cities.fk_departement = departements.code 
WHERE 
	shantytown_actors.created_at >= '2021-04-25' 
AND 
	shantytown_actors.created_at <= '2021-05-02' ;
```