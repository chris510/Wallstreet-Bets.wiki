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
    users: {
      14. {
        id: 14, 
        username: 'chris123'
      },
      17. {
        id: 17,
        username: 'hello456'
      }
    }
    ui: {
      loading: true / false
    },
    errors: {
      login: ["Incorrect username/password combination"]
    },
    session: { 
      currentUserId: 2 
    } 
  }
}
```