# API Routes

Audiohaze uses the following API routes to dynamically update the page

## Users

* Add user to the database 

`POST /users`

## Session/Login

* Logs user in with given credentials

`POST /session`

* Logs user out 

`DELETE /session`

* Restores session user

`GET /session`

## Songs

* Returns all songs in the database

`GET /songs`

* Returns one specific song 

`GET /songs/:id`

* Add song to the database 

`POST /songs`

* Edit song info (song link url, song title, artwork image url)

`PUT /songs`

* Delete one song

`DELETE /songs`

## Comments

* Returns all songs in the database

`GET /songs`

* Returns one specific song 

`GET /songs/:id`

* Add song to the database 

`POST /songs`

* Edit song info (song link url, song title, artwork image url)

`PUT /songs`

* Delete one song

`DELETE /songs`

** Messages

* Get all comments for a particular song

`GET /comments/:id`

* Add new comment

`POST /comments`

* Delete a comment

`DELETE /comments`
