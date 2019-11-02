## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints

### `users`
- `GET /api/users` - Returns user information on displayed owned stocks and watchs
- `POST /api/users` - Sign Up

### `session`
- `POST /api/session` - Log In
- `DELETE /api/session` - Log Out

### `stocks`
- `GET /api/stocks` - Returns relevant stocks
- `GET /api/stocks/:id` - Returns a Stocks information (Could also be `/api/stocks/ticker`)?

### `watch`
- `GET /api/watch` - Shows the user's watchlist
- `POST /api/watch` - Adds a stock to a user's watchlist
- `UPDATE /api/watch/:id`
- `DELETE /api/watch/:id`

### `order`
- `GET /api/order` - Returns the user's submitted orders
- `POST /api/order` - Creates a buy/sell order by the user
- `POST /api/order/:id` - Returns a specific order


