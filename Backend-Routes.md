
## HTML 
* `GET /` - `StaticPagesController#root`

## API Endpoints 
### `users`
*`GET /api/users` - (logged in) returns the user to the 'home' page that shows recently played playlists/artists/songs
*`POST /api/users` - sign up new user

### `session`
*`POST /api/session` - log in session
*`DELETE /api/session` -log out session

### `song`
*`GET /api/songs/:id` - return specified song

### `album`
*`GET /api/albums/:id` - return specified album

### `artist`
*`GET /api/artist/:id` - return specified artist
*`GET /api/artist/:id/albums` - return specified artist albums

### `playlist`
*`GET /api/playlists` - returns all playlists
*`GET /api/playlists/:id` - returns specific playlist
*`POST /api/playlists` - create new playlist (user)
*`PATCH /api/playlists/:id` - edit playlist (user)
*`DELETE /api/playlists/:id` - delete playlist (user)



Notes: 
- I would like to talk through db schema and backend routes to ensure I am on the right track.  
- Specifically, the structure of has_many/belongs_to and the relationship to routes 

Do I need a 'likes' and 'follows' structure as a db table?
`likes`
*`POST /api/likes` - like a chirp
*`DELETE /api/likes/:id` - unlike a chirp
