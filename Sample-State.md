```
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Mickey",
        lastName: "Mouse",
        email: "mickey@email.com",
        reviewId: [1]
      },
      2: {
        id: 2,
        firstName: "Donald",
        lastName: "Duck",
        email: "donald@email.com",
        reviewId: [2]
      },
    },
    businesses: {
      1: {
        id: 1,
        name: "Salt & Straw",
        address: "2201 Fillmore Street",
        website: "saltandstraw.com",
        description: "Classic SF Flavors",
        phoneNumber: "415-829-2803",
        priceRange: "$",
        creditCard: "Yes",
        parking: "No",
        wifi: "No",
        restroom: "No",
        category: "ice cream",
        openTime: "11:00AM",
        closeTime: "11:00PM",
        reviewId: [1]
      },
      2: {
        id: 2,
        name: "Fentons",
        address: "4226 Piedmont Ave",
        website: "fentonscreamery.com",
        description: "ice cream parlor known for sundaes and variety of flavors, featured in UP",
        phoneNumber: "510-658-7000",
        priceRange: "$$",
        creditCard: "Yes",
        parking: "Yes",
        wifi: "No",
        restroom: "Yes",
        category: "ice cream",
        openTime: "11:00AM",
        closeTime: "11:00PM",
        reviewId: [2]
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "This place uses fresh local ingredients",
        rating: 5,
        authorId: 2,
        businessId: 1,
        reviewRatingsId: []
      },
      2: {
        id: 2,
        body: "They serve both ice cream and food here",
        rating: 4,
        authorId: 1,
        businessId: 2,
        reviewRatingsId: []
      }
    },
    review_ratings: {
      1: {
        id: 1,
        userId: 2,
        reviewId: 1,
        rating: "Cool"
      },
      2: {
        id: 2,
        userId: 1, 
        reviewId: 2,
        rating: "Useful"
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      reviewForm: ["review cannot be blank"]
    },
    session: { currentUserId: 1 }
  }
}
```