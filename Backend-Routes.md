[Backend Router Placeholder](https://images.techhive.com/images/article/2017/01/netgear-orbi-back-panel-100706367-orig.jpg)




(reference)

## HTML 
* `GET /` - `StaticPagesController#root`

## API Endpoints 
### `users`
*`GET /api/users` - returns the user information fo displayed chirps and for the User Search feature
*`POST /api/users` - sign up

### `session`
*`POST /api/session` - log in
*`DELETE /api/session` -log out

### `chirps`
*`GET /api/chirps` - returns relevant chirps(filtered by `data`/`params`)
*`GET /api/chirps/:id` - returns specific chirp
*`POST /api/chirps` - create chirp
*`PATCH /api/chirps/:id` - edit chirp
*`DELETE /api/chirps/:id` - delete chirp

### `likes`
*`POST /api/likes` - like a chirp
*`DELETE /api/likes/:id` - unlike a chirp
