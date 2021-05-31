```sql
SELECT 
    sc."shantytown_comment_id" as "ID du commentaire",  
    sc."fk_shantytown" as "ID du site", 
	sc."created_at" as "Publié le", 
    sc.description as "Description", 
	us.user_id as "ID de l'auteur", 
	sc.private as "Commentaire privé ?", 
    us.first_name as "Prénom", 
    us.last_name as "Nom de famille", 
    og."name" as "Structure", 
    dept."name" as "Département"
FROM 
    shantytown_comments AS sc
left join 
    users AS us on sc.created_by = us.user_id
left join 
    organizations AS og on us.fk_organization = og.organization_id
left join 
    shantytowns as st on sc.fk_shantytown = st.shantytown_id
left join 
    cities AS ct on st.fk_city = ct.code 
left join 
    departements as dept on ct.fk_departement = dept.code ;
```