# Schema

![](https://i.gyazo.com/d5b78dda0994ff06aebf6402811afb37.png)

# Tables

## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| username | string | not null, max_length: 40, indexed, unique |
| email | string | not null, indexed, unique |
| hashed_password | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* Index on `email, unique: true`
* Index on `username, unique: true`

## projects
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key|
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users` table

## tasks
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key|
| project_id | integer | not null, foreign key|
| title | string | not null |
| content | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users` table
* `project_id` references `projects` table
