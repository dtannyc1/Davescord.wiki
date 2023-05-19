# PostgreSQL Database Schema

## ``users``

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | indexed, not null, unique |
| `password_digest` | string        |                           |
| `session_token`   | string        | indexed, not null, unique |
| `email`           | string        | indexed, not null, unique |
| `profile_picture` | string        |                           |
| `status`          | string        |                           |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ ``users`` has_many ``servers`` (inverse_of ``owner``)
+ ``users`` has_many ``messages`` (inverse_of ``author``)
+ ``users`` has_many ``subscriptions`` (inverse_of ``subscriber``)
+ ``users`` has_many ``subscribed_servers`` (through ``subscriptions``)
+ ``users`` has_many ``friends``
+ ``users`` has many ``private_chats`` 
+ ``users`` has_many ``private_messages``