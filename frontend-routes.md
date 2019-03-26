### Frontend Routes
## Components are organized as follows:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`
    * `Login`
        * `Main`

## The following routes defined in App will render components between `NavBar` and `Footer`.

* `/`
    * `Splash` (logged out)
* `login`
    * `SessionForm`
* `signup
    * `SessionForm`
* `/users/:userId
    * `ProfileComponent`
        * `Dashboard`
        * `Nav bar`
            * `Logo`
            * `Search Bar`
            * `Home`
            * `Notifications`
            * `Account`
                * `Deposit`
                * `Trade History`
                * `Log Out`
        * `Watchlist`
            * `Cryptocurrency`
        * `Crypto`(lists of all the cryptos)