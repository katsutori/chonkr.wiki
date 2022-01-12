# API-Routes
This web app uses the following API routes to dynamically update views for logged in users on this Single Page Application (SPA).

## Photos
* A logged in user may get, add, edit, and delete one of their own tasks without causing a refresh/redirect.
  * `GET /api/photos`
  * `POST /api/photos`
  * `PATCH /api/photos/:id`
  * `DELETE /api/photos/:id`
  * `GET /api/photos/:id`

## Albums
* A logged in user may get and add albums without causing a refresh/redirect.
  * `GET /api/albums`
  * `GET /api/albums/:id`
  * `POST /api/albums`