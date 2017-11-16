Sample State:
  {
    entities: {
      check-in: {
        id,
        body,
        author,
        cheers,
        flavor-profile(tags),
        photo_url,
        type,
        brand,
        rating,
        location(bonus),
        timestamp
      },
      users: {
        id,
        username,
        image_url
      },
      comments: {
        id,
        checkin-id,
        user_id,
        body
      },
      distilleries: {
        id,
        whiskey_id,
        image_url
      },
      whiskies: {
        id,
        image_url
      }
    },
    ui: {
      loading(boolean)
    },
    errors: {
      login,
      checkin,
      comment
    },
    session: {
      id,
      username,
      image_url
    }
  };
