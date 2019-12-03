{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dcampuzano",
        authored_reviews: [2, 3],
      },
      2: {
        id: 2,
        username: "kingjames",
        authored_reviews: [1]
      }
    },
    businesses: {
      1: {
        id: 1,
        name: "Los Pollos Hermanos",
        address: "ABQ Baby",
        telephone: "1-800-GET-WALT",
        email: "elpadrino@lospollos.com",
        website: "www.lospolloshermanos.com",
        rating: 4.5
      },
      2: {
        id: 2,
        name: "West 4th St. Courts",
        address: "Macdougal St and 6th Ave",
        telephone: "n/a",
        email: "getbuckets@hoops.com",
        rating: 3.5
      }
      3: {
        id: 3,
        name: "Brooklyn Bridge Park Courts",
        address: "Promenade Brooklyn Heights",
        telephone: "n/a",
        email: "brooklynbridgepark@bbp.org",
        rating: 5
      }
    },
    reviews: {
      1: {
        id: 1,
        username: "dcampuzano",
        business_name: "West 4th St. Courts",
        rating: 3,
        body: "too much talking, not enough playing",
        photo: "www.imgur.com/west4th.jpg"
      },
      2: {
        id: 2,
        username: "kingjames",
        business_name: "Los Pollos Hermanos",
        rating: 5,
        body: "best damn chicken i ever had!",
        photo: "n/a"
      }
    }
  }
}