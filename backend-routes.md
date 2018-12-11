

**Backend Routes**<br><br>


GET / StaticPagesController#root<br>
API Endpoints<br><br>

**users**<br><br>
`GET /api/users/:user_id` - user indexpage<br>
`GET /api/users/:user_id` - returns the user showpage<br>
`POST /api/users` - sign up<br>

**session**<br><br>
`POST /api/session` - log in<br>
`DELETE /api/session` - log out<br>

**books**<br><br>
`GET /api/books` - returns relevant books (filtered by data/params) . (Books index page)<br>
`GET /api/books/:id` - returns specific book<br>

**bookshelves**<br><br>
`POST /api/bookshelf/:book_id` - adds book to the bookshelf of the current user<br>
`DELETE /api/bookshelf/:book_id` - removes book from the bookshelf of the current user<br>
