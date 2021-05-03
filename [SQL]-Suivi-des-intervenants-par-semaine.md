```
SELECT fk_shantytown, user_id,  email, first_name, last_name, shantytown_actors.created_at, themes from shantytown_actors LEFT join users on fk_user = user_id where shantytown_actors.created_at >= '2021-04-25' and shantytown_actors.created_at <= '2021-05-02'
```