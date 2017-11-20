### Users

Column | Notes
--- | ---
id | not null, primary key; integer
username | not null, unique true; string
email_address | not null, unique true; string
password_digest | not null; string
image_url | optional; string

### Checkins

Columns | Notes
--- | ---
id | not null, primary key; integer
user_id | not null; integer
body | optional; text
rating | integer; integer (possibly float)

### Comments

Columns | Notes
--- | ---
id | not null, primary key; integer
checkin_id | not null; integer
author_id | not null, foreign key; integer
body | not null; string

### Friends

Columns | Notes
--- | ---
user_id | not null, foreign key; integer
friend_id | not null, foreign key; integer

### Whiskeys

Columns | Notes
--- | ---
id | not null, primary_key; integer
name | not null, unique true; string
abv | not null (possibly optional?); float
distillery_id | not null(possibly optional?), foreign key; integer
style_id | not null, foreign key; integer
photo_url | optional; string

### Distilleries

Columns | Notes
--- | ---
id | not null, primary key; integer
name | not null; string
location | not null; string

### Cheers

Columns | Notes
--- | ---
checkin_id | not null, foreign key; integer
user_id | not null, foreign key; integer

### Styles

Columns | Notes
--- | ---
id | not null, primary key; integer
name | not null; string
description | not null; text

* My MVP tables are: users, checkins, whiskeys, distilleries, styles.
* My bonus tables are: friends, comments, cheers, tags (not listed here--need to figure out implementation)
