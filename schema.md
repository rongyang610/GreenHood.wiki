### Users
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| fname | string | not null |
| lname | string | not null |
| email | string | not null, indexed, unique |
| username | string | not null, indexed, unique |
| session_token | string | not null, unique |
| password_digest | string | not null |
| portfolio_value | float | not null |
| buy_power | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on email, unique: true
* index on session_token, unique: true

### Crypto
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| name | string | not null, unique |
| symbol | string | not null, unique |
| change | string | not null |
| perc_change | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### Watchlists
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key, unique |
| crypto_id | integer | not null, indexed, foreign key, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* user_id unique: true
* crypto_id references Cryptos
* crypto_id is unique
* stores all crypto_id for each watchlist

### CryptoWatch (Joins Table)
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| crypto_id | integer | not null, indexed, foreign key, unique |
| watchlist_id | integer | not null, indexed, foreign key, unique |
* need this join table to make sure there is only a unique crypto for a unique watchlist
* crypto_id references crypto
* watchlist_id references watchlist
* [:watchlist_id, :crypto_id], unique: true

### CryptoUser (Joins Table)
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| crypto_id | integer | not null, indexed, foreign key, unique |
| user_id | integer | not null, indexed, foreign key, unique |
* need this join table to make sure there is only a unique crypto for a unique user
* crypto_id references crypto
* user_id references user
* [:user_id, :crypto_id], unique: true

### History
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| crypto_id | integer | not null, indexed, foreign key |
| price | float | not null |
| date | date | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* crypto_id references crypto

### Trade History
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| crypto_id | integer | not null, indexed, foreign key |
| buy_price | float | can be null |
| sell_price | float | can be null |
| crypto_amount | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 

## Bonus
### Stocks
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, foreign key, index |
| watchlist_id | integer | foreign key, index, unique |
| name | string | not null |
| symbol | string | not null |
| change | string | not null |
| perc_change | string | not null |
| description | text | not null |
| ceo | string | not null |
| employees | integer | not null |
| headquarters | string | not null |
| founded | integer | not null |
| market_cap | float | not null |
| price_earnings_ratio | float | not null |
| dividend_yield | float | not null |
| average_volume | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* watchlist_id references Watchlists
* index on watchlist_id
* watchlist_id is unique

