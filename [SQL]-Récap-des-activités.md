## Export des sites ouverts, fermés, mises à jour, commentaire par département 

```sql


SELECT
	COUNT(closedShantytowns) as nb_closed,
	COUNT(newShantytowns) as nb_new,
	COUNT(shantytownsWithComments) as nb_comments,
	COUNT(shantytownHistories) as nb_updates,
	array_to_string(array_agg(DISTINCT closedShantytowns), ',') closed_shantytown_ids,
	array_to_string(array_agg(DISTINCT newShantytowns), ',') new_shantytown_ids,
	array_to_string(array_agg(DISTINCT shantytownsWithComments), ',') comments_shantytown_ids,
	array_to_string(array_agg(DISTINCT shantytownHistories), ',') updates_shantytown_ids,
	fk_departement
FROM
(
    -- Retrieve new shantytowns
	SELECT
	CAST(NULL AS bigint) as closedShantytowns, shantytown_id as newShantytowns, CAST(NULL AS bigint) as shantytownsWithComments,  CAST(NULL AS bigint) shantytownHistories, null as comment, fk_departement
	FROM shantytowns
	LEFT JOIN cities AS city ON shantytowns.fk_city = city.code
	WHERE shantytowns.created_at >= '2021-04-01'
	AND shantytowns.created_at <= '2021-05-01'

	UNION

    -- Retrieve closed shantytowns
	SELECT
	shantytown_id as closedShantytowns, CAST(NULL AS bigint) as newShantytowns, CAST(NULL AS bigint) as shantytownsWithComments,  CAST(NULL AS bigint) shantytownHistories, null as comment, fk_departement
	FROM shantytowns
	LEFT JOIN cities AS city ON shantytowns.fk_city = city.code
	WHERE shantytowns.closed_at >= '2021-04-01' 
	AND shantytowns.closed_at <= '2021-05-01'

	UNION

	-- Retrieve shantytowns with public or covid comments
    SELECT
    CAST(NULL AS bigint) as closedShantytowns, CAST(NULL AS bigint) as newShantytowns, shantytowns.shantytown_id as shantytownsWithComments, CAST(NULL AS bigint) shantytownHistories, shantytown_comments.description as comment, fk_departement
    FROM shantytown_comments
    LEFT JOIN shantytowns on shantytown_comments.fk_shantytown = shantytowns.shantytown_id
    LEFT JOIN cities AS city ON shantytowns.fk_city = city.code
    WHERE shantytown_comments.created_at >= '2021-04-01'
    AND shantytown_comments.created_at < '2021-05-01'
    AND (shantytown_comments.private is false
    OR shantytown_comments.shantytown_comment_id in (SELECT fk_comment from shantytown_covid_comments))

	UNION

    -- Retrieve shantytowns updates and exclude creation/close
    SELECT
    CAST(NULL AS bigint) as closedShantytowns, CAST(NULL AS bigint) as newShantytowns, CAST(NULL AS bigint) shantytownsWithComments, shantytown_id as shantytownHistories, null as comment, fk_departement
    FROM "ShantytownHistories"
    LEFT JOIN cities AS city ON "ShantytownHistories".fk_city = city.code
    WHERE "ShantytownHistories".updated_at >= '2021-04-01'
	AND "ShantytownHistories".updated_at < '2021-05-01'
	AND "ShantytownHistories".updated_at != "ShantytownHistories".created_at  
	AND "ShantytownHistories".closed_at is NULL
) t
GROUP BY fk_departement
ORDER BY fk_departement ASC
```

## Export des utilisateurs
```sql
SELECT email, organizations.fk_departement
FROM USERS
LEFT JOIN organizations on users.fk_organization=organizations.organization_id
WHERE fk_status='active' AND organizations.fk_departement IS NOT NULL
ORDER BY fk_departement, email
```
