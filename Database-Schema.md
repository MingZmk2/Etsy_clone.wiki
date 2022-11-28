# Postgres Database Schema

## `users`
| Column name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username`, `email`, and `session_token` are `unique: true`
<br />


## `products`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `seller_id`   | string    | not null, foreign key          |
| `category_id` | string    | not null, indexed, foreign key |
| `name`        | string    | not null, indexed              |
| `description` | string    | not null                       |
| `price`       | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `seller_id` to reference `users` table
- index on `category_id` to reference `categories` table
<br />


## `cart`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `product_id` | string    | not null, indexed, foreign key |
| `user_id`    | string    | not null, indexed, foreign key |
| `quantity`   | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `product_id` to reference `products` table
- index on `user_id` to reference `users` table
<br />


## `reviews`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `author_id`  | string    | not null, indexed, foreign key |
| `product_id` | string    | not null, indexed, foreign key |
| `comment`    | text      | not null                       |
| `rating`     | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `author_id` to reference `users` table
- index on `product_id` to reference `products` table
<br />


## Bonus `categories`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `has_many products` 
<br />


