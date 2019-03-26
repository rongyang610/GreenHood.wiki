## Backend Routes
### HTML
* `GET /` `StaticPagesController#root

### `API Endpoints`
* `GET /api/users/user_id` - shows dashboard and watchlist
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### `Crypto`
* `GET /api/cryptos` - render list of cryptos
* `GET /api/cryptos/crypto_id` - shows specified crypto
* `POST /api/cryptos` - Add new cryptos(don't allow user to add)

### `Watchlist`
* `POST /api/watchlists/watchlist_id/crypto_id` - adds a crypto to watchlist
* `DELETE /api/watchlists/watchlist_id/crypto_id` - deletes a crypto from watchlist