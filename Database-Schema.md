## **Users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| fullName   | string(50)      | not null          |
| email      | string(50)     | not null, unique |
| hashedPassword | string.binary | not null
|createdAt | datetime | not null
| updatedAt | datetime | not null

## **Shows**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title   | string(70)      | not null, unique          |
| synopsis      | text     | not null |
| yearReleased | integer | not null
| numberOfSeasons  | integer       | not null |      
| genre      | string(255)    | not null |
| imageURL   | string(255)    | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
| youtubeVideoURL | string(255) | | 

## **ShowShelves**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| title   | string(30)      | not null          |
| userId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references Users table

## **Reviews**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| title   | string(50)      | not null          |
| comment   | text     | not null         |
| userId      | integer     | not null, foreign key |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references Users table
* showId references Shows table

## **ratings**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| rating  | integer     | not null          |
| userId      | integer     | not null, foreign key |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* userId references Users table
* showId references Shows table

## **showShelvesShows**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer       | not null, primary key |
| showShelvesId  | integer     | not null, foreign key  |
| showId      | integer     | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* showShelveId references ShowShelves table
* showId references Shows table


