
## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null, binary|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Events Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| title | string | not null, unique |
| location | string | not null |
| time | datetime | not null |
| summary| text | not null |
| image | text | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## UserToEvents Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| eventId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `userId` references the `Users` Table
* `eventId` references the `Events` Table