# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string(255)   | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Photos
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| description   | text          | not null  |
| url           | string(1000)  | default false  |
| title         | string(50)      | not null |
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `Users` table

# Albums
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  | 
| name  | string(50)          | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `Users` table

# Join
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| albumId       | integer       | not null, foreign key  | 
| photoId  | integer          | not null, foreign key  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `albumId` references `Albums` table
* `photoId` references `Photos` table