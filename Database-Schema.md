Database Schema:
  -users have many checkins
  -users have many friends(users)
  -users belong to many friends(users)
  -checkins belong to a user
  -checkins have many comments
  -comments belong to a checkin
  -comments have many tags
  -tags belong to checkins
  -distilleries have many whiskeys
  -whiskeys belong to distilleries
  -whiskies have many checkins
  -checkins belong to whiskies

  ? checkins have many cheers
  ? cheers belong to a checkin
