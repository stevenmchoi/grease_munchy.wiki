# Grease Munchy Schema
## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| is_subscribed   | boolean   | default: false            |
## meals
| column name  | data type | details                                    |
|--------------|-----------|--------------------------------------------|
| id           | integer   | not null, primary key                      |
| name         | string    | not null, indexed, unique with restaurant |
| description  | text      |                                            |
| imageUrl     | string    |                                            |
| restaurant   | string    | not null, indexed, unique with name       |
| instructions | string    | array: true                                |
| servings     | integer   |                                            |
| ingredients  | string    | array: true                                |
## meal_orders
| column name | data type | details                                                      |
|-------------|-----------|--------------------------------------------------------------|
| id          | integer   | not null, primary key                                        |
| user_id     | integer   | not null, indexed, foreign key, unique with meal_id and date |
| meal_id     | integer   | not null, indexed, foreign key, unique with user_id and date |
| date        | string    | not null, indexed, unique with user_id and meal_id           |

***

https://www.tablesgenerator.com/markdown_tables#