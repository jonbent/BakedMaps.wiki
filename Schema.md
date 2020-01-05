# `users`
| **column name** | **data type** | **details** |
|---|---|---|
| id | bigint | primary_key |
| username | string | indexed |
| email | string | indexed |
| password_digest | string | |
| session_token | string | indexed, unique |

# `dispensaries`

| **column name** | **data type** | **details** |
|---|---|---|
| id | bigint | primary_key |
| name | string | indexed |
| slug | string | indexed, unique |
| rating | decimal | |

# `products`

| **column name** | **data type** | **details** |
|---|---|---|
| id | bigint | primary_key |
| name | string | indexed |
| slug | string | indexed, unique |
| dispensary_id | bigint | |
| product_type | string | indexed, unique |

# `deals`
| **column name** | **data type** | **details** |
|---|---|---|
| id | bigint | primary_key |
| title | string | |
| body | text | |
| expires_in | bigint | |
| slug | string | indexed unique |

# `reviews`
| **column name** | **data type** | **details** |
|---|---|---|
| id | bigint | primary_key |
| title | string | |
| body | text | |
| user_id | bigint | indexed, foreign_key | 
| reviewable_id | bigint | indexed, polymorphic |
| reviewable_type | string | |

# `favorites`
| **column name** | **data type** | **details** |
|---|---|---|
| user_id | bigint | indexed, foreign_key |
| favoriteable_id | bigint | indexed, polymorphic |
| favoriteable_type | string | |

# `following`
| **column name** | **data type** | **details** |
|---|---|---|
| follower_id | bigint | indexed, foreign_key |
| user_id | bigint | indexed, polymorphic |
