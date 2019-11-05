Our components are organized as follows:

* Root
  * App
    * NavBar
    * Main Component

The following routes, defined in App, will render components between NavBar and Footer

* `/` (when not logged in)
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/users/:userId` or `/` (when logged in)
  * * Portfolio
  * WatchList
  * Search
  * StockIndex
  * StockIndexItem
* `/stocks/:stockId`
  * StockShow