# Database Schema

# Grind sessions
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | INTEGER   | NOT NULL, PRIMARY KEY |
| user_id        | INTEGER   |                       |
| location       | STRING    |                       |
| class          | STRING    |                       |
| ap             | INTEGER   |                       |
| dp             | INTEGER   |                       |
| time           | TIME      | NOT NULL              |
| hourly_silver  | INTEGER   | NOT NULL              |
| hourly_trash   | INTEGER   | NOT NULL              |
| created_at     | DATETIME  | NOT NULL              |
| updated_at     | DATETIME  | NOT NULL              |


# users
| Column Name    | Data Type      | Details                 |
|----------------|----------------|-------------------------|
| id             | INTEGER        | NOT NULL, PRIMARY KEY   |
| username       | STRING         | NOT NULL, UNIQUE        |
| email          | STRING         | NOT NULL, INDEX, UNIQUE |
| hashed_password| STRING, BINARY | NOT NULL                |
| created_at     | DATETIME       | NOT NULL                |
| updated_at     | DATETIME       | NOT NULL                |

* Referenced by characters.user_id 


# characters
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| name        | STRING    | NOT NULL              |
| user_id     | INTEGER   | NOT NULL, FOREIGN KEY |
| class       | STRING    | NOT NULL              |
| AP          | INTEGER   | NOT NULL              |
| DP          | INTEGER   | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References users.id