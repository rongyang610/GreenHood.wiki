### Users
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| fname | string | not null |
| lname | string | not null |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on email, unique: true
* index on session_token, unique: true

### Cryptocurrencies
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| watchlist_id | integer | not null, indexed, foreign key |
| name | string | not null |
| symbol | string | not null |
| buy_price | float | not null |
| sell_price | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* //why do we want to index foreign key?
* watchlist_id references Watchlists
* index on watchlist_id

### Watchlist
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 

### Trade History
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| crypto_id | integer | not null, indexed, foreign key |
| buy_price | float | can be null |
| sell_price | float | can be null |
| crypto_amount | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 

## Bonus
### Stocks
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| watchlist_id | integer | not null, foreign key |
| name | string | not null |
| symbol | string | not null |
| buy_price | float | not null |
| sell_price | float | not null |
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

