[[https://github.com/asabushaban/authenticate-me/blob/main/Clevernote%20Schema%202.png]]

# Overview

## Database Schema

## `users`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | int       | primary key, increment    |
| firstName    | varchar   | not null                  |
| lastName     | varchar   | not null                  |
| email        | email     | not null, unique          |
| password     | varchar   | not null                  |

##  `languages`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| name        | varchar   | not null                         |

##  `lists`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment           |
| name        | varchar   | not null                         |
| user_id     | integer   | foreign key                      |

*`userId` references `users` table

##  `tasks`
| column name    | data type | details                          |
|----------------|-----------|----------------------------------|
| id             | integer   | primary key, increment           |
| task_name      | varchar   | not null                         |
| lang_id        | integer   | foreign key                      |
| list_id        | integer   | foreign key                      |
| est_time       | integer   |                                  |
| start_date     | datetime  |                                  |
| complete       | boolean   |                                  |
* `langId` references `languages` table
* `listId` references `lists` table