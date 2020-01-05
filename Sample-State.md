```javascript
{
  entities: {
    bakeries: {
      // key is bakery id from api
      [slug]: {
        id: 1
        _id: 123, 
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
    products: {
      // key is product id from api
      [slug]: {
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
      },
      // etc...
    },
    deals: {
      [slug]: {
        _id: 1,
        slug: "deal-name",
        name: "Deal Name",
        listing: {
          slug: "bakery-name",
          name: "Bakery Name",
          _id: 123,
          state: "California",
          city: "San Francisco",
          listing_type: "delivery",
          lat: float,
          long: float
        }
      },
      /// etc...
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