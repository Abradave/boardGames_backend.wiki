
- A board_game_project adatbázis leírása.

- Az adatbázis export fájlja: [board_game_project.sql](https://github.com/Abradave/boardGames_backend/blob/main/board_game_project.sql) megtalálható a boardGame_backend repoban.

## Adatbázis diagram

![Adatmodell](https://github.com/Abradave/boardGames_backend/blob/main/board_game_project%20database.jpg)

## Employees

- **id** : A munkavállaló azonosítója.
- **e_name** : A munkavállaló teljes neve.
- **e_email** : A munkavállaló email címe.
- **e_password** : A munkavállaló jelszava, hashelve.
- **created_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.
- **updated_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.

## Board games

- **id** : A társasjáték azonosítója.
- **bg_name** : A társasjáték neve.
- **min_players** : Minimum játékosszáma a társasjátéknak.
- **max_players** : Maximum játékosszáma a társasjátéknak.
- **description** : A társasjáték rövid ismertető leírása.
- **created_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.
- **updated_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.

## Guests

- **id** : A vendég azonosítója.
- **g_username** : A vendég felhasználóneve.
- **g_password** : A vendég jelszava, hashelve.
- **g_name** : A vendég teljes neve.
- **g_email** : A vendég email címe.
- **g_phone_number** : A vendég telefonszáma.
- **created_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.
- **updated_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.

## Appointments

- **id** : Az időpont azonosítója.
- **appointment** : Az időpont dátuma és pontos ideje.
- **employee_id** : Az időponthoz tartozó munkavállaló azonosítója, aki az adott társasjáték esemény game mastere.
- **booked** : Ha szabad az időpont, 0 az értéke, ha foglalt az időpont, akkor 1 az értéke.
- **guest_id** : Az időpontot lefoglaló vendég azonosítója.
- **board_game_id** : Az időponthoz foglalt társasjáték azonosítója.
- **number_of_players** : A foglalt időponton / eseményen résztvevő játékosok száma.
- **created_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.
- **updated_at** : Timestamp, a keretrendszer automatikusan hozzáadja az időpontot.

## Password reset tokens

- A keretrendszer által automatikusan létrehozott tábla.

## Personal access tokens

- A keretrendszer által automatikusan létrehozott tábla.

## Failed jobs

- A keretrendszer által automatikusan létrehozott tábla.

## Migrations

- A keretrendszer által automatikusan létrehozott tábla.
