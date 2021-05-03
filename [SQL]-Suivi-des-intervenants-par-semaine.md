```
SELECT fk_shantytown, user_id,  email, first_name, last_name, shantytown_actors.created_at, themes 
FROM shantytown_actors LEFT join users on fk_user = user_id 
WHERE shantytown_actors.created_at >= '2021-04-25' 
AND shantytown_actors.created_at <= '2021-05-02'
```