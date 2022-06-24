![DB Schema_2 0](https://user-images.githubusercontent.com/98477390/175403704-e4c0da41-eb0c-4ac6-8c2f-4aea1026dd1e.png)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| fullName | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
| created_at | date | not null |

* index on `email, unique: true`

## `parks_list`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| parks_id | integer | not null, foreign key |
| visited | boolean | defaultValue: false |

* `user_id` references `Users` table
* `parks_id` references `Parks` table

## `parks`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| city | string | not null |
| state | string | not null |
| description | text | not null |
| small_dog_area | boolean | defaultValue: false |
| doggie_water_fountain | boolean | defaultValue: false |
| fully_fenced | boolean | defaultValue: false |
| park_size | numeric | not null |
| parking_lot | boolean | defaultValue: false |
| waste_disposal | boolean | defaultValue: false |
| agility_equipment | boolean | defaultValue: false |
| shaded | boolean | defaultValue: false |

## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| body | text | not null |
| rating | integer | not null |
| user_id | integer | not null, foreign key |
| parks_id | integer | not null, foreign key |

* `user_id` references `Users` table
* `parks_id` references `Parks` table
