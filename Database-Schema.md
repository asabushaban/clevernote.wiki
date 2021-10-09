[[https://github.com/asabushaban/authenticate-me/blob/main/Clevernote%20Schema%202.png]]

# Overview

## Database Schema

## `users`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | int       | primary key, increment    |
| firstName    | varchar   | not null                  |
| lastName     | varchar   | not null                  |
| username     | varchar   | not null                  |
| email        | email     | not null, unique          |
| password     | varchar   | not null                  |
| created_at   | datetime  | not null                  |

##  `notebook`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| name        | varchar   | not null                         |
| user_id     | integer   | foreign key                      |
| created_at  | datetime  | not null                         |
| updated_at  | datetime  | not null                         |

*`user_Id` references `user` table

##  `note`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| name        | varchar   | not null                         |
| user_id     | integer   | foreign key                      |
| notebook_id | integer   | foreign key                      |
| content     | varchar   | not null                         |
| updated_at  | datetime  | not null                         |
| created_at  | datetime  | not null                         |

*`user_Id` references `user` table

*`notebook_Id` references `notebook` table
