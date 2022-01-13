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

### `/`
If the user IS logged in, the user will see an exploration gallery of photos from all Chonkr users, a logout and an upload button in the header, and navigation options allowing them to toggle between Explore and viewing their own photos. Upon clicking on a single image, the application will render a view speciafically for the selected image where the user can view the image's title, description, date taken, and "taken by" information. If the selected photo belongs to the logged in user, the user will also see delete and edit buttons, which allow the user to delete or to edit the post, respectively. Logged in users can also create, add to, and read albums.

  * `POST /users/logout`

### API Routes on `/`
  * `GET /photos`
  * `POST /photos/:id`
  * `PATCH /photos/:id`
  * `DELETE /photos/:id`
  * `GET /albums`
  * `POST /albums/:id`
  
