# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

##API Endpoints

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