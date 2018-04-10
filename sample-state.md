    {
      errors: {
        // logged-in user
        session: []

        // with errors:
        session: ["Not logged in!"]
      },
      session: {
        currentUser: {
          id: 1,
          username: 'user1'
        }
      },
      ui: {
        loading: true/false
      },
      entities: {
        users: {
          1: {
            id: 1,
            username: user1,
            email: user1@user1,
            mealPlan: {
              address: {
                addressLine1: "",
                addressLine2: "",
                city: "",
                state: "",
                zipCode: "",
                specialInstructions: ""
              },
              // allergiesId: [], // Maybe a bonus
              // Each subarray is the set of weekly meals delivered.
              // Shift every week. Empty array is a skipped delivery.
              mealIds: [ [1, 3], [6, 12], [], [7, 9] ];
            },
          },
          2: {
          },
          3: {
          }
        },
        //allergies: {
        //  1: {
        //  },
        //  2: {
        //  }
        //},
        meals: {
          1: {
            id: 1,
          },
          2: {
          },
          3: {
          }
        }
      }
    }