## Sample State:

```javascript
  {
    entities: {
      check-in: {
        id: 5,
        body: 'Such a great whiskey!',
        author_id: 1,
        cheers: (not sure on how to do this...),
        flavor-profile(tags): ['oaky', 'smooth'] (bonus--not sure on implementation yet),
        photo_url: 'www.somewhiskeyphoto.com',
        whiskey_id: 3,
        rating: 3,
        location(bonus): 'San Jose, CA',
        timestamp:
      },
      users: {
        id: 1,
        username: 'gardenfiend',
        email_address: 'email@email.com',
        password_digest: '89879876986487hhfahfp8er0380',
        image_url: 'www.someotherimage.com',
        timestamp:
      },
      comments: {
        id: 4,
        checkin_id: 5,
        user_id: 1,
        body: 'Ohh, nice one!',
        timestamp:
      },
      friends: {
        friend_id: 1,
        user_id: 2
      },
      cheers: {
        checkin_id: 5,
        user_id: 2
      },
      whiskies: {
        id: 1,
        name: 'Jim Beam',
        abv: 45,
        distillery_id: 1,
        style_id: 1,
        image_url: 'www.yetsomeotherimage.com'
      },
      distilleries: {
        id: 1,
        name: 'Jim Beam',
        location: 'Louisville, Kentucky'
      }
    },
    ui: {
      loading(boolean): true/false
    },
    errors: {
      login: ['Username or password incorrect'],
      checkin: ['Checkin rating cannot be empty'],
      comment:
    },
    session: {
      id: 5,
      username: 'gardenfiend',
      image_url: 'www.image.come'
    }
  };
  ```