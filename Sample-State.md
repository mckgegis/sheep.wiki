``` entities: {
    sneakers: {
      1: {
        id: 1,
        name: "Air Monarch",
        description: "Description",
        release_date: "1980-07-26",
        colorway: "White, Metalic Silver",
        brand: "Nike",
        silhouette: "Air Monarch",
        technology: "Air",
        designer: "Martine Rose"
      },
      2: {
        id: 1,
        name: "Adidas Yeezy 500 Stone",
        description: "Description",
        release_date: "2019-05-31",
        colorway: "Stone/Stone/Stone",
        brand: "Adidas",
        silhouette: "Yeezy 500",
        technology: "Boost",
        designer: "Kanye West"
      },
    },
    listings: {
      84: {
        id: 84,
        sneaker_id: 1,
        size: 14.0,
        price: 250,
        condition: "New"     
      },
    listings: {
      42: {
        id: 42,
        sneaker_id: 2,
        size: 12.0,
        price: 740,
        condition: "New"     
      },
    users: {
      11: {
        id: 11,
        email: "yaoming@goat.com"        
      },
      8: {
        id: 8,
        email: "kobe@goat.com"
      },
      23: {
        id: 23,
        email: "goat@goat.com"
      }
    },
    shoppingCart: {
      4: {
        userID: 11,
        listingID: 84,
      },
      22: {
        userID: 8,
        listingID: 42,
         }
       }
     },
    session: { currentUserId: 8 },
    errors: {
      login: ["Incorrect username/password combination"]
      }
    }
```