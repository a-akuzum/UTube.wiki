
# **Database Schema**

***
## users

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `username` |  `string` | _not null, indexed, unique_ |
| `email` |    `string`   |   _not null, indexed,unique_ |
| `password_digest` | `string` |    _not null_ |
| `session_token`|  `string` | _not null, indexed, unique_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `username`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`
***
## videos

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `uploader_id` |  `integer` | _not null, indexed, foreign key_ |
| `title` |    `string`   |   _not null, indexed_ |
| `description` | `text` |     |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `uploader_id`references `users`
* index on `title`
***
## comments

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `author_id` |  `integer` | _not null, indexed, foreign key_ |
| `body` |    `text`   |   _not null_ |
| `commentable_id` | `bigint` |    _not null, indexed,foreign key_ |
| `commentable_type`|  `string` | _not null, indexed, unique_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `author_id` references `users`
* index on `[commentable_type, commentable_id]`,` polymorphic: true`, references `videos` or `comments` 
***
## likes

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `liker_id` |  `integer` | _not null, indexed, foreign key_ |
| `likable_id` |    `bigint`   |   _not null, indexed, foreign key_ |
| `likable_type` | `string` |    _not null, indexed_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `liker_id` references `users`
* index on `[likable_type, likable_id]`, `polymorphic: true`, references `videos` or `comments`
***

## dislikes

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `disliker_id` |  `integer` | _not null, indexed, foreign key_ |
| `dislikable_id` |    `bigint`   |   _not null, indexed, foreign key_ |
| `dislikable_type` | `string` |    _not null, indexed_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `disliker_id` references `users`
* index on `[dislikable_type, dislikable_id]`, `polymorphic: true`, references `videos` or `comments`
***
## subscriptions(bonus)

| Column Name  |      Type      |  Details |
|----------|:-------------:|------:|
| `id` |  `integer` | _not null, primary key_ |
| `subscriber_id` |  `integer` | _not null, indexed, foreign key_ |
| `channel_id` |    `integer`   |   _not null, indexed_ |
| `created_at` |    `datetime`   |   _not null_ |
| `updated_at` | `datetime` |    _not null_ |

* index on `subscriber_id, channel_id`
***

