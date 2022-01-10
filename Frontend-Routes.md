# User-facing routes

### `/login`

This page displays a login form with email and password

  * `GET /login`
  * `POST /login`

### `/signup`

This page displays a signup form with username, email, and password

  * `GET /signup`
  * `POST /signup`

### `/`

If user is not logged in, the user login and sign up buttons will display on a splash page. If the user IS logged in, they will be redirected to a '/' view for logged in users.

  * `GET /`

### `/ (logged in)`
If the user IS logged in, the user will see a list of all of their tasks, a log-out button(this will terminate the users session and redirect to the homepage), and a navbar containing their lists and contacts. On this page as a logged in user, the user will be able to add, edit, and delete tasks, lists, comments, and contacts without refreshing/reloading the page.
  * `GET /app`
  * `POST /users/logout`

### API Routes on `/app`
  * `GET /tasks`
  * `POST /tasks`
  * `PUT /tasks/:id`
  * `PATCH /tasks/:id`
  * `DELETE /tasks/:id`
  * `POST /lists`
  * `PUT /lists/:id`
  * `DELETE /lists/:id`
  * `GET /tasks/:id/comments`
  * `POST /comments`
  * `PUT /comments/:id`
  * `DELETE /comments/:id`
  * `GET /contacts`
  * `POST /contacts`
  * `DELETE /contacts/:id`

