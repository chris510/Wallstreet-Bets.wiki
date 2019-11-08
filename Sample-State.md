``` javascript
{
  entities: {
    stocks: {
      1: {
        id: 1,
          name: Apple,
            ticker: AAPL
        description: '... is an American multinational technology company...',
          price: '$50.00'
      },
      2: {
        id: 2,
          name: Facebook,
            ticker: FB,
              description: '... is an American online social media and socialnetworking service...',
                price: '$100.00'
      },
      3: {
        id: 3,
          name: Zoom Video Communications,
            ticker: ZM,
              description: '... that provides remote conferencing services using cloud computing...',
                price: '$60.00'
      }
    },
    watches: {
      1. {
        id: 1,
          stock_id: 3,
            watcher_id: 6,
              user_id: 3,
      }
    },
    news {
      1. {
        source...
      }
    }
    users: {
      14. {
        id: 14,
          username: 'chris123'
      },
    }

    prices: {
      id: 1,
        stock_id: 2,
          price: $4.03,
            date: 12 / 05 / 19
    }
  }
  errors: {
    login: ["Incorrect username/password combination"]
  }
  session: {
    currentUserId: 2
  }
  ui: {
    demoUser: true/false
  },
}
```