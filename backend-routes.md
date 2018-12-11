

**Backend Routes**


GET / StaticPagesController#root
API Endpoints

**users**<br>
`GET /api/users/:userId` - user indexpage<br>
`GET /api/users/:userId` - returns the user showpage<br>
`POST /api/users` - sign up<br>

**session**
`POST /api/session` - log in<br>
`DELETE /api/session` - log out<br>

**books**
`GET /api/books` - returns relevant books (filtered by data/params) . (Books index page)<br>
`GET /api/books/:id` - returns specific book<br>

**bookshelves**
`POST /api/bookshelf/:book_id` - adds book to the bookshelf of the current user<br>
`DELETE /api/bookshelf/:book_id` - removes book from the bookshelf of the current user<br>
