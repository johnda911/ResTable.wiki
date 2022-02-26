```

{
 entities: {
  users: {
  　1: {
     id: 1,
     username: "Person One",
     email: "person1@gmail.com",
     reservationIds: [3, 12, 20],
     savedRestaurantIds: [1, 5, 18]
    },
  　2: {
     id: 2,
     username: "Person Two",
     email: "person2@gmail.com",
     reservationIds: [4, 5, 7],
     savedRestaurantIds: [6]
    },
  　3: {
     id: 3,
     username: "Person Three",
     email: "person3@gmail.com",
     reservationIds: [14],
     savedRestaurantIds: [6]
    },
  },
  restaurants: {
  　1: {
     id: 1,
     name: "Popeyes",
     address: "Address1",
     phone: "Phone1",
     description: "Description1",
     cuisine: "Comfort Food",
     expense: "$$",
     neighborhood: "Chelsea",
     commentIds: [2,5,10,17,19]
    }
  },
  reservations: {
  　3: {
     id: 3,
     date: "1/1/2021",
     time: "8:00 pm",
     partySize: "6",
     phone: "123456",
     restaurantId: 1,
     userId: 1
    },
  　4: {
     id: 4,
     date: "8/8/2020",
     time: "5:00 pm",
     partySize: "2",
     time: "8:00 pm",
     restaurantId: 10,
     userId: 2 
    },
  },
  savedRestaurants: {
  　6: {
     id: 6,
     restaurantId: 4,
     userId: 3
    }
  },
  comments: {
  　2: {
     id: 2,
     body: "This restaurant has a great dining environment.",
     foodRating: 5,
     serviceRating: 5,
     ambienceRating: 5,
     valueRating: 5,
     restaurantId: 1,
     userId: 5
    }
  }
 },
 ui: {
  loading: true/false,
  modalOpen: true/false
 },
 errors: {
  login: ["Incorrect username/password combination"],
  reservationForm: ["Reservation fields cannot be blank"]
 },
 session: { 
  currentUser: {
     id: 1,
     username: "Person One",
     email: "person1@gmail.com"
     }
  }
}