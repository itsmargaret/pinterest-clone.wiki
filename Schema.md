# users 

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `email` | string     |  not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

# boards

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `title`      | string      |   not null |
| `secret` | boolean     |  not null |
| `user_id` | integer     |  not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`

# pins

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `title`      | string      |   not null |
| `url` | string      |  not null |
| `image_url` | string      |   not null |
| `description` | text      |    |
| `author_id` | integer      |  not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`

# follows

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `follower_id`      | integer     |  not null, indexed, foreign key |
| `followed_id` | integer     |  not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `follower_id` references `users`
* `followed_id` references `users`

# board follows

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `follower_id`      | integer     |  not null, indexed, foreign key |
| `board_id` | integer     |  not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `follower_id` references `users`
* `board_id` references `boards`

# pinnings 

| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key |
| `pin_id`      | integer      |   not null, indexed, foreign key |
| `board_id` | integer     |  not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `pin_id` references `pins`
* `board_id` references `boards`