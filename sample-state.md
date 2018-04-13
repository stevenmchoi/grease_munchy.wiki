    {
      errors: {
        // logged-in user
        session: [],

        // with errors:
        session: ["Not logged in!"],
      },
      session: {
        currentUser: {
          id: 1,
          username: 'user1',
        },
      },
      entities: {
        meals: {
          1: { // if 'show' called, stored in state, like Pokedex
            id: 1,
            name: "Big Mac",
            description: "Tasty!",
            imageUrl: "<something>",
            restaurant: "McDonald's",
          },
          2: { // 'index' calls only these three attr for faster loading
            id: 2,
            name: "Large Fries",
            restaurant: "McDonald's",
          },
          3: {
            id: 3,
            name: "McFlurry",
            restaurant: "McDonald's",
          },
        },
        mealOrders: { // [user_id, meal_id, date], unique: true
          1: {
            id: 1,
            user_id: 2,
            meal_id: 3,
            date: <ex: {Date.parse("Sat").to_s}>, // "2018-04-14"
          },
          2: {
          },
          3: {
          },
        },
        users: { // May not need; will have to see
          1: {
            id: 1,
            username: user1,
            email: user1@user1,
    //      address: {       // bonus
    //        addressLine1: "",
    //        addressLine2: "",
    //        city: "",
    //        state: "",
    //        zipCode: "",
    //        specialInstructions: "",
    //      },
    //      allergiesId: [], // bonus
          },
          2: {
            id: 2,
            username: user2,
            email: user2@user2,
          },
          3: {
            id: 3,
            username: user3,
            email: user1@user3,
          },
        },
    //  allergies: { // bonus
    //    1: {
    //    },
    //    2: {
    //    },
    //  },
      },
    //ui: { // bonus
    //  loading: true/false,
    //},
    }