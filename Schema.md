**`Users`**
| column name     | data type| details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

**`Shoes`**

| column name  | data type| details                   |
|--------------|----------|---------------------------|
| id           | integer  | not null, primary key     |
| product_id   | integer  | not null, foreign key     |
| name         | string   | not null, indexed, unique |
| description  | string   | not null                  |
| size         | integer  | not null                  |
| color        | string   | not null                  |
| release_date | datetime | not null                  |
| brand        | string   | not null                  |
| silhouette   | string   | not null                  |
| designer     | string   | not null                  |
| technology   | string   | not null                  |
| nickname     | string   | not null, indexed         |
| material     | string   | not null                  |
* index on name, unique: true
* index on nickname

**`Apparel`**

| column name  | data type| details                   |
|--------------|----------|---------------------------|
| id           | integer  |not null, primary key      |
| product_id   | integer  |not null,index foreign key |
| name         | string   |not null, indexed, unique  |
| description  | string   |not null                   |
| size         | integer  |not null                   |
| color        | string   |not null                   |
| brand        | string   |not null                   |

* index on product_id, unique: true
* index on name


**`Listings`**

| column name   | data type | details           |
|---------------|-----------|-------------------|
| product_id    | integer   | not null, indexed |
| seller_id     | integer   | not null, indexed |
| date_uploaded | datetime  | not null          |
| price         | integer   | not null          |
| retail price  | integer   | not null          |
| condition     | string    | not null          |
| box_condition | string    | not null          |
|               |           |                   |
* index on product_id
* index on seller_id

**`Cart`**

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| listings_id | datetime  | not null          |
| price       | integer   | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
|             |           |                   |
|             |           |                   |
|             |           |                   |
|             |           |                   |
|             |           |                   |
