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
| buy_price | float | not null |
| sell_price | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* //why do we want to index foreign key?
* watchlist_id references Watchlists
* index on watchlist_id

### Cryptocurrencies
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| watchlist_id | integer | not null, foreign key |
| buy_price | float | not null |
| sell_price | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |