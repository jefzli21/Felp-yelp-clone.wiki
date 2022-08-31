# HTML
* GET / - StaticPagesController#root
# API Endpoints
**users**
* GET /api/users/:id - returns the user information
* POST /api/users - sign up
* PATCH /api/users/:id - edit user

**session**
* GET /api/session - current user
* POST /api/session - log in
* DELETE /api/session - log out

**business**
* GET /api/biz?search="query string" - search of biz index
* GET /api/biz/:id -show individual biz - also reviews

longitude and latitude on biz table*

**reviews**
* POST /api/reviews - create reviews
* PATCH /api/reviews/:id - edit reviews
* DELETE /api/reviews/:id - delete reviews