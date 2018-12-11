

**Backend Routes**


GET / StaticPagesController#root
API Endpoints

users
`GET /api/users/:userId` - user indexpage
`GET /api/users/:userId` - returns the user showpage
`POST /api/users` - sign up

session
`POST /api/session` - log in
`DELETE /api/session` - log out

books
`GET /api/books` - returns relevant books (filtered by data/params) . (Books index page)
`GET /api/books/:id` - returns specific book

bookshelves
`POST /api/bookshelf/:book_id` - adds book to the bookshelf of the current user
`DELETE /api/bookshelf/:book_id` - removes book from the bookshelf of the current user
