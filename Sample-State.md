```
entities:
{
    businesses: {
      4:{
        id:4,
        biz_name: 'McDonalds',
        biz_type: 'fast food',
        address: '123 clown street, CA 90024',
        hours: 'M-T-W-Th-F, 10am - 10pm',
        about: 'we make you happy and obese',
        feature: 'disability, air condition, accessible ramp',
        phone: 123456789,
        owner_id: 3,
        long: 100,
        lat: 100
      },
      4:{
        id:4,
        biz_name: 'McDonalds',
        biz_type: 'fast food',
        address: '123 clown street, CA 90024',
        hours: 'M-T-W-Th-F, 10am - 10pm',
        about: 'we make you happy and obese',
        feature: 'disability, air condition, accessible ramp',
        phone: 123456789,
        owner_id: 3,
        long: 100,
        lat: 100
      },
      4:{
        id:4,
        biz_name: 'McDonalds',
        biz_type: 'fast food',
        address: '123 clown street, CA 90024',
        hours: 'M-T-W-Th-F, 10am - 10pm',
        about: 'we make you happy and obese',
        feature: 'disability, air condition, accessible ramp',
        phone: 123456789,
        owner_id: 3,
        long: 100,
        lat: 100
      },
      4:{
        id:4,
        biz_name: 'McDonalds',
        biz_type: 'fast food',
        address: '123 clown street, CA 90024',
        hours: 'M-T-W-Th-F, 10am - 10pm',
        about: 'we make you happy and obese',
        feature: 'disability, air condition, accessible ramp',
        phone: 123456789,
        owner_id: 3,
        long: 100,
        lat: 100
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