# Postgres Database Schema

## `Users`
|Column Name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email`|string|not null, unique, indexed|
|`zipcode`|integer|not null|
|`bookings`|array|optional|
|`password_digest`|string|not null|
|`session_token`|string|not null, unique, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `email, unique: true`
* index on `session_token, unique: true`

## `Spots`
|Column Name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary_key|
|`description`|text|not null|
|`longitude`|string|not null, indexed|
|`latitude`|string|not null, indexed|
|`photos`|array|not null|
|`spot_type`|string|not null|
|`details`|hash|not null|
|`activities`|array|optional|
|`host_id`|integer|not null, foreign_key, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `host_id` references `users`
* index on `host_id` and `location`

## `Reviews`
|Column Name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary_key|
|`title`|string|not null|
|`body`|text|not null|
|`recommended`|boolean|not null|
|`author_id`|integer|not null, foreign_key, indexed|
|`spot_id`|integer|not null, foreign_key, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `author_id` references `users`
* `spot_id` references `spots`
* index on `author_id` and `spot_id`

## `Bookings`
|Column Name|Data Type|Details|
|---|---|---|
|`id`|integer|not null, primary_key|
|`start_date`|date|not null|
|`end_date`|date|not null|
|`user_id`|integer|not null, foreign_key, indexed|
|`spot_id`|integer|not null, foreign_key, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* `spot_id` references `spots`
* index on `user_id` and `spot_id`
