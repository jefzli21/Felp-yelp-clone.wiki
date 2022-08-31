```
entities:
{
    business: {
      1:{
        id:1,
        bizname: "French laundry"
      }
      2:{
        id:2,
        bizname: "Chinese laundry"
      }
      3:{
        id:3,
        bizname: "Germany laundry"
      }

      },

    reviews: {
      1: {
        id: 1,
        body: "this restaurant is so good",
        bizId: 3,
        reviewerId: 2
      },
      2: {
        id: 2,
        body: "I hate this restaurant",
        bizId: 2,
        reviewerId: 3
      },
      3: {
        id: 3,
        body: "I love this dish",
        bizId: 1,
        reviewerId: 1
      }
    },

    users: {
      1: {
        id: 1,
        username: "jeff",       
      },
      2: {
        id: 2,
        username: "tiantian",
      },
      3: {
        id: 3,
        username: "boooo",
      }
    }
}
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["review body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```