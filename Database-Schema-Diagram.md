
![audioHAZE](https://user-images.githubusercontent.com/20021488/166261484-2861ed91-c1d2-4df9-88eb-015aadf9a2fe.png)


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
  body text [not null]
  userId int [not null, ref: > Users.id]
  songId int [not null, ref: > Songs.id]
}