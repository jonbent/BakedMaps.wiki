```javascript
{
  entities: {
    bakeries: {
      // key is bakery id from api
      1: {
        _id: 1, 
        slug: "bakery-name",
        name: "Bakery Name",
        state: "California",
        city: "San Francisco",
        address: "123 Easy Street",
        zip: 12345,
        lat: float,
        lng: flaot,
        rating: float,
        timezone: "America/Los Angeles",
        todays_hours: "10:00AM-8:00PM",
      }
    },
    cookies: {
      // key is cookie id from api
      1: {
        id: 1,
        
        name: "Sugar Cookie",
        slug: "sugar-cookie",
        avatar-image: "/path/sugar-cookie.jpg",
        prices: {
          ounce: [{
            price: 35, 
            units: "1/8"
          }],
          grams_per_eighth: 3.5
        },
        price_stats: {
          min: 45,
          max: 45
        }
        
      }
    }
  },
  session: {
    id: int
  },
  ui: {
    loading: true/false
  },
  errors: ["invalid credentails", "etc..."]
}
```