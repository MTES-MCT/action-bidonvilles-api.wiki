```
SELECT sc.*, us.first_name, us.last_name, og."name"
FROM shantytown_comments AS sc
left join users AS us on sc.created_by = us.user_id
left join organizations AS og on us.fk_organization = og.organization_id
```