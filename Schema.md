
# **Database Schema**

***
## **_users_**

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `username` |  `string` | _not null, indexed_ |
| `email` |    `string`   |   _not null, indexed_ |
| `password_digest` | `string` |    _not null_ |
| `session_token`|  `string` | _not null, indexed, unique_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |


***

