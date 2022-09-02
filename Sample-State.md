```
entities:
{
    businesses: {
      1:{
        id:1,
        bizname: "French laundry",
        address: "123 street , SF, CA 99999",
        hours: "MWF 10am - 10pm",
        about: "this is french laundry"
      }
      2:{
        id:2,
        bizname: "Chinese laundry",
        address: "1234 street , SF, CA 99999",
        hours: "MWF 10am - 10pm",
        about: "this is Chinese laundry"
      }
      3:{
        id:3,
        bizname: "Germany laundry",
        address: "12345 street , SF, CA 99999",
        hours: "MWF 10am - 10pm",
        about: "this is Germany laundry"
      }
    },

    reviews: {
      1: {
        id: 1,
        body: "this restaurant is so good",
        bizId: 3,
        reviewerId: 2,
        img_id: 3
      },
      2: {
        id: 2,
        body: "I hate this restaurant",
        bizId: 2,
        reviewerId: 3,
        img_id: 2
      },
      3: {
        id: 3,
        body: "I love this dish",
        bizId: 1,
        reviewerId: 1,
        img_id: 1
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
    Pictures: {
      1: {
        id: 1,
        biz_id: 1, 
        review_id: 3,
        img_url: "this/a/picture"
      },
      2: {
        id: 2,
        biz_id: 2, 
        review_id: 2,
        img_url: "this/a/picture1"
      },
      3: {
        id: 3,
        biz_id: 3, 
        review_id: 1,
        img_url: "this/a/picture2"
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


```