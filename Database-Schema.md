## **users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| fullName   | string(50)      | not null          |
| email      | string(50)     | not null, unique |
| hashedPassword | string.binary | not null
|createdAt | datetime | not null
| updatedAt | datetime | not null

## **shows**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| title   | string(70)      | not null, unique          |
| synopsis      | text     | not null |
| yearReleased | integer | not null
| numberOfSeasons  | integer       | not null |      
| genre      | string    | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## **showShelfs**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| title   | string(30)      | not null          |
| userId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references users table

## **reviews**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| title   | string(50)      | not null          |
| comment   | string      | not null         |
| userId      | integer     | not null, foreign key |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references users table
* showId references shows table

## **ratings**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| rating  | integer     | not null          |
| userId      | integer     | not null, foreign key |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references users table
* showId references shows table

## **showShelfsShows**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | int         | not null, primary key |
| showShelfId  | integer     | not null, foreign key  |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* showShelfId references showShelfs table
* showId references shows table


