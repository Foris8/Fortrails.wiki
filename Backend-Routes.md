# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

`users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

`session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`comments`
* `GET /api/comments` - get all of the comments
* `GET /api/comments/:id` - return specific comment
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment

`trails`
* `GET /api/trails` - get all of the trails
* `GET /api/trails/:id` - return specific trail
* `POST /api/trails` - create a trail
* `PATCH /api/trails/:id` - edit a trail
* `DELETE /api/trails/:id` - remove a trail

`likes`
* POST /api/likes - like a comment
* DELETE /api/likes/:id - unlike a comment

`parks`
* `GET /api/parks` - get all of the parks
* `GET /api/parks/:id` - return a specific park
* `POST /api/parks` - create a park
* `PATCH /api/parks/:id` - edit a park
* `DELETE /api/parks/:id` - remove a park
