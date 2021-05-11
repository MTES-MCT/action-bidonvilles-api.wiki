```
SELECT sc.*, us.first_name, us.last_name, og."name"
FROM shantytown_comments AS sc
left join users AS us on sc.created_by = us.user_id
left join organizations AS og on us.fk_organization = og.organization_id
```

**Avec les départements:**
```
SELECT 
    sc."fk_shantytown" as "bidonville", 
    sc.description as "description", 
    us.first_name as "prenom", 
    us.last_name as "nom", 
    og."name" as "organisation", 
    dept."name" as "departement"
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