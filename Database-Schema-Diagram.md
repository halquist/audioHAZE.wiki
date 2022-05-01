![dbSchemaMK1](https://user-images.githubusercontent.com/20021488/166167027-2ddb93f1-3c2f-4d09-885d-6562499165d8.png)

table Users {
  id int [not null]
  username varchar(100) [not null]
  email varchar(255) [not null, unique]
  hashedPassword varchar(64) [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
}

table Songs {
  id int [not null]
  title varchar(100) [not null]
  userId int [not null, ref: > Users.id]
  url varchar [not null]
  createdAt timestamp [not null]
  updatedAt timestamp [not null]
 }

table Comments {
  id int [not null]
  userId int [not null, ref: > Users.id]
  songId int [not null, ref: > Songs.id]
}