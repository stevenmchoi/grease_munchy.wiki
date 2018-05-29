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

## meal_orders


***

https://www.tablesgenerator.com/markdown_tables#