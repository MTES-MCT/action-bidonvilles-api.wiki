```sql
SELECT
    email AS "Courriel",
    INITCAP(first_name) AS "Prénom",
    UPPER(last_name) AS "Nom de famille",
    CASE
        WHEN fk_status = 'active' THEN 'Actif'
        WHEN lua.expires_at < NOW() THEN 'Envoyé et expiré'
        ELSE 'Envoyé et toujours valide'
    END AS "Statut"
FROM
    users u
LEFT JOIN
    last_user_accesses lua ON lua.fk_user = u.user_id
WHERE lua.user_access_id IS NOT NULL AND fk_status <> 'inactive'
ORDER BY used_at ASC, expires_at DESC;
```