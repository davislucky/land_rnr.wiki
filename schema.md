# `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, unique, indexed |
| `birth_date`      | date          | not null
| `joined_date`     | date          |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
  * index on `email, unique: true`
  * index on `session_token, unique: true`
  * `has_many :listings`
  * `has_many :reservations`
  * `has_many :listings`
  * `has_many :reviews`

# `listings`

| **column name**        | **data type** | **details**                    |
|------------------------|---------------|--------------------------------|
| `id`                   | integer       | not null, primary key          |
| `title`                | string        | not null, unique               |
| `description`          | text          | not null                       |
| `num guests`           | integer       | not null                       |
| `type`                 | string        | not null                       |
| `num beds`             | integer       | not null                       |
| `num baths`            | integer       | not null                       |
| `price`                | integer       | not null                       |
| `self_check_in`        | boolean       | not null                       |
| `parking`              | boolean       | not null                       |
| `kitchen`              | boolean       | not null                       |
| `washer`               | boolean       | not null                       |
| `dryer`                | boolean       | not null                       |
| `dishwasher`           | boolean       | not null                       |
| `wifi`                 | boolean       | not null                       |
| `tv`                   | boolean       | not null                       |
| `bathroom_essentials`  | boolean       | not null                       |
| `bedroom_essentials`   | boolean       | not null                       |
| `coffee_maker`         | boolean       | not null                       |
| `location`             | string        | not null                       |
| `location_description` | text          | not null                       |
| `host_id`              | integer       | not null, indexed, foreign key |
| `created_at`           | datetime      | not null                       |
| `updated_at`           | datetime      | not null                       |
| `air_conditioning`     | boolean       | not null                       |
| `heating`              | boolean       | not null                       |
| `work_space`           | boolean       | not null                       |

+ `host_id` references `users`
+ `has_many :reviews`
+ `belongs_to :user`
+ `has_many :bookings`


# `bookings`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `check_in`      | date          | not null                       |
| `check_out`     | date          | not null                       |
| `num_guests`    | integer       | not null                       |
| `listing_id`    | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

+ `listing_id` references `listings`
+ `user_id` references `users`
+ `belongs_to :user`
+ `belongs_to :listing`

# `reviews`

| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `id`                 | integer       | not null, primary key          |
| `check_in`           | integer       | not null                       |
| `review_description` | text          | not null                       |
| `rating`             | integer       | not null                       |
| `listing_id`         | integer       | not null, indexed, foreign key |
| `user_id`            | integer       | not null, indexed, foreign key |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |
| `accuracy`           | integer       | not null                       |
| `cleanliness`        | integer       | not null                       |
| `location`           | integer       | not null                       |
| `value`              | integer       | not null                       |
| `communication`      | integer       | not null                       |

+ `listing_id` references `listings`
+ `user_id` references `users`
+ index on `[listing_id, user_id] unique: true`
+ `belongs_to :user`