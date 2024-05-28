![Schema](https://github.com/ErikHervall11/CocktailsSearch/blob/main/react-vite/public/Cocktail%20Search.png)## `users`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key, autoincrement |
| username         | string    | unique, not null           |
| email            | string    | not null, unique           |
| hashed_password  | string    | not null                   |
| profile_image    | string    |                            |
| created_at       | datetime  | not null, default: `now()` |
| updated_at       | datetime  | not null, default: `now()` |

## `cocktails`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key, autoincrement |
| name             | string    | not null                   |
| description      | text      | not null                   |
| instructions     | text      | not null                   |
| image_url        | string    |                            |
| created_at       | datetime  | not null, default: `now()` |
| updated_at       | datetime  | not null, default: `now()` |
| created_by       | integer   | not null, foreign key      |

* `created_by` references `users` table

## `ingredients`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key, autoincrement |
| name             | string    | unique, not null           |

## `cocktail_ingredients`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key, autoincrement |
| cocktail_id      | integer   | not null, foreign key      |
| ingredient_id    | integer   | not null, foreign key      |
| amount           | string    | not null                   |
| unit             | string    | not null                   |

* `cocktail_id` references `cocktails` table
* `ingredient_id` references `ingredients` table

## `favorites`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key, autoincrement |
| user_id          | integer   | not null, foreign key      |
| cocktail_id      | integer   | not null, foreign key      |
| created_at       | datetime  | not null, default: `now()` |

* `user_id` references `users` table
* `cocktail_id` references `cocktails` table