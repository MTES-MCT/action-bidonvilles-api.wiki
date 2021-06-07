```sql
SELECT 
    sc.shantytown_comment_id as "ID du commentaire",  
    sc.fk_shantytown as "ID du site", 
    DATE(sc.created_at) as "Publié le", 
    sc.description as "Description", 
    us.user_id as "ID de l'auteur", 
    sc.private as "Commentaire privé ?", 
    us.first_name as "Prénom", 
    us.last_name as "Nom de famille", 
    og.name as "Structure", 
    dept.name as "Département"
FROM 
    shantytown_comments AS sc
LEFT JOIN 
    users AS us on sc.created_by = us.user_id
LEFT JOIN
    organizations AS og on us.fk_organization = og.organization_id
LEFT JOIN 
    shantytowns as st on sc.fk_shantytown = st.shantytown_id
LEFT JOIN
    cities AS ct on st.fk_city = ct.code 
LEFT JOIN 
    departements as dept on ct.fk_departement = dept.code
ORDER BY sc.created_at desc;
```