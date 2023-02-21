# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `display_name`    | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, display_name, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many workspaces`
+ `has_many messages`
+ `has_many admined_channels`
  
## `subscriptions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `subscribeable_id`   | bigint    | not null, foreign key          |
| `subscribeable_type` | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `Subscribeable_type: Workspaces, Channels, Group Chats, Threads, Direct Messages
+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `belongs_to subscribable
  
## `workspaces`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `belongs_to owner`
+ `belongs_to user`
+ `has_many subscriptions`
+ `has_many members through subscriptions`
+ `has_many channels`
+ `has_many direct chats`
+ `has_many group chats`
+ `has_many threads`

## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `admin_id`        | bigint    | not null, indexed, foreign key |
| `workspace_id`    | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `belongs_to workspace`
+ `belongs_to user`

## `direct_messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `description`     | string    | not null                       |
| `workspace_id`    | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to workspace`
+ `belongs_to admin`
+ `has_many subscriptions`
+ `has_many members through subhscriptions`
+ `has_many messages`

To be fixed later