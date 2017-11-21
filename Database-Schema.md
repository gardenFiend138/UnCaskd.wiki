## users

Column | Data Type | Notes
--- | --- | ---
id | integer | not null, primary key
username | string | not null, unique, indexed
email_address | string | not null, unique
password_digest | string | not null
session_token | string | not null, unique, indexed
image_url | string | not null; default image
created_at | datetime | not null
updated_at | datetime | not null

****

## checkins

Columns | Data Type | Notes
--- | --- | ---
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
body | text| optional
rating | float | not null
created_at | datetime | not null
updated_at | datetime | not null

****

## comments

Columns | Data Type | Notes
--- | --- | ---
id | integer| not null, primary key
checkin_id | integer | not null, foreign key, indexed
author_id | integer | not null, foreign key, indexed
body | string| not null
created_at | datetime | not null
updated_at | datetime | not null

  * `author_id` references `users`

****

### cheers
Columns | Data Type | Notes
--- | --- | ---
id | integer | primary key, not null
checkin_id | integer | foreign key, indexed, not null
user_id | integer | foreign key, indexed, not null

****

## friends

Columns | Data Type | Notes
--- | --- | ---
user_id | integer | not null, foreign key, indexed
friend_id | integer | not null, foreign key, indexed
created_at | datetime | not null
updated_at | datetime | not null

  * `user_id` references `users` (user that sent the friend request)
  * `friend_id` references `users` (user that accepted the friend request)

****

## whiskies

Columns | Data Type | Notes
--- | --- | ---
id | integer | not null, primary_key
name | string | not null, unique
abv | float | not null (possibly optional?)
distillery_id | integer | optional, foreign key, indexed
style_id | integer | not null, foreign key, indexed
photo_url | string | not null (default picture)
created_at | datetime | not null
updated_at | datetime | not null

****

## distilleries

Columns | Data Type | Notes
--- | --- | ---
id | integer | not null, primary key
name | string | not null
location | string | not null
image_url | string | not null (default image)
created_at | datetime | not null
updated_at | datetime | not null

****

## styles

Columns | Data Type| Notes
--- | --- | ---
id | integer | not null, primary key
type | string | not null
description | text | not null
created_at | datetime | not null
updated_at | datetime | not null

  * My MVP tables are: users, checkins, whiskeys, distilleries, styles.
  * My bonus tables are: friends, comments, cheers, tags (not listed here--need to figure out implementation)

