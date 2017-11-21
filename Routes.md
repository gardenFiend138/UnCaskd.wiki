## Frontend Routes
* `/login`
* `/signup`
* `/home` friend checkins
* `/lounge` all user checkins
* `/whiskies` whiskey index
* `/whiskies/new` add a new whiskey
* `/whiskies/:whiskey_id` whiskey show page
* `/whiskies/:whiskey_id/edit` edit a whiskey profile
* `/distilleries` distillery index page
* `/distilleries/:distillery_id` distillery show page
* `/distilleries/:distillery_id/edit` edit a distillery page
* `/users/:user_id` user profile
* `/checkins/new` create a new checkin
* `/checkins/:checkin_id` checkin show page
* `/checkins/:checkin_id/edit` edit a checkin
* `/checkins/:checkin_id/comment` comment on a checkin
* `/users/friends` friends index



## API Endpoints
### `users`
* `GET /api/users` user show page (profile)
* `POST /api/users` sign up

### `whiskies`
* `GET /api/whiskies` returns relevant whiskies (filtered by `params` /`data`)
* `POST /api/whiskies` adds a new whiskey
* `GET /api/whiskies/:id` returns a whiskey show page
* `PATCH /api/whiskies/:id` edits a whiskey

### `distilleries`
* `GET /api/distilleries` returns relevant distilleries (filtered by `params` /`data`)
* `POST /api/distilleries` adds a new distillery
* `GET /api/distilleries/:id` returns a distillery show page
* `PATCH /api/distilleries/:id` edits a distillery

### `checkins`
* `GET /api/checkins` returns relevant checkins (filtered by `params` /`data`)
* `POST /api/checkins` adds a new checkin
* `GET /api/checkins/:id` returns a checkin show page
* `PATCH /api/checkins/:id` edits a checkin
* `DELETE /api/checkins/:id` deletes a checkin

### `comments`
* `GET /api/checkins/:id` returns checkin show page, along with comments
* `POST /api/checkins/:id/comments` creates a new comment on a checkin
* `PATCH /api/checkins/:id/comments` edits a checkin
* `DELETE /api/checkins/:id/comments` deletes a checkin

### `friends`
* `GET /api/users/:id/friends` shows a user's friends
* `POST /api/users/:id/friends` send friend request
* `DELETE /api/users/:id/friends` deletes a user's friend

### `cheers`
* `POST /api/cheers` cheers a checkin
* `DELETE /api/cheers` delete a cheers on a checkin

