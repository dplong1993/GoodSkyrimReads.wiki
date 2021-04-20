## Schema

### Users

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null, unique |
| hashedPassword | bytea | not null |
| firstName | string | not null |
| lastName | string | not null |

* has_many Read
* has_many CurrRead
* has_many ToRead
* belongs_to Book

### Books

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null |
| description | text | not null |
| author | string | not null |
| bookSeries | string | not null |
| coverPhotoUrl | string | not null |

* has_many Read
* has_many CurrRead
* has_many ToRead
* belongs_to User

### Read

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| bookId | integer | not null, foreign key |
| shelfName | string | not null |

* belongs_to User
* belongs_to Book

### CurrRead

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| bookId | integer | not null, foreign key |
| shelfName | string | not null |

* belongs_to User
* belongs_to Book

### ToRead

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| bookId | integer | not null, foreign key |
| shelfName | string | not null |

* belongs_to User
* belongs_to Book