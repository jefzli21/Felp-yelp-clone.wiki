```
{
  business: {
    ratings: {

     }
    reviews: {
      1: {
        id: 1,
        body: "this restaurant is so good",
        reviewerId: 3,
      },
      2: {
        id: 2,
        body: "I hate this restaurant",
        reviewerId: 2,
      },
      3: {
        id: 3,
        body: "I love this dish",
        reviewerId: 1,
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
    },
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