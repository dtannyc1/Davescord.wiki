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

## ``servers``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `server_name`   | string        | indexed, not null     |
| `owner_id`      | bigint        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ ``servers`` belongs_to ``owner``
+ ``servers`` has_many ``categories``
+ ``servers`` has_many ``channels`` (through ``categories``)
+ ``servers`` has_many ``subscriptions``
+ ``servers`` has_many ``subscribers`` (through ``subscriptions``)

## ``categories``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `category_name` | string        |                       |
| `server_id`     | bigint        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ ``categories`` has_many ``channels``
+ ``categories`` belong_to ``server``

## ``channels``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `channel_name`  | string        | not null              |
| `category_id`   | bigint        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ ``channels`` has_many ``messages``
+ ``channels`` belongs_to ``category``
+ ``channels`` has_one ``server`` (through ``category``)

## ``messages`` 

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `author_id`     | bigint        | indexed, not null     |
| `channel_id`    | bigint        | indexed, not null     |
| `body`          | string        |                       |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ ``messages`` belongs_to ``author``
+ ``messages`` belongs_to ``channel``

## ``private_chats``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `user_1_id`     | bigint        | indexed, not null     |
| `user_2_id`     | bigint        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

``private_chats`` belongs_to ``user_1``
``private_chats`` belongs_to ``user_2``

## ``private_messages`` 

| **column name**   | **data type** | **details**           |
|-------------------|---------------|-----------------------|
| `id`              | bigint        | not null, primary key |
| `author_id`       | bigint        | indexed, not null     |
| `private_chat_id` | bigint        | indexed, not null     |
| `body`            | string        |                       |
| `created_at`      | datetime      | not null              |
| `updated_at`      | datetime      | not null              |

+ ``private_messages`` belongs_to ``author``
+ ``private_messages`` belongs_to ``private_chat``

# Join Tables 

## ``subscriptions``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `subscriber_id` | bigint        | indexed, not null     |
| `server_id`     | bigint        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ ``subscriptions`` belongs_to ``subscriber``
+ ``subscriptions`` belongs_to ``server``

## ``friends``

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `friender_id`   | bigint        | indexed, not null     |
| `friendee_id`   | bigint        | indexed, not null     |
| `status`        | string        | indexed, not null     |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

+ index on [``friender_id``, ``friendee_id``], unique
+ ``friends`` belongs_to ``friender``
+ ``friends`` has_one ``friendee``