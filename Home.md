Wiki Page Home
 
  Welcome to the Scriptoria GoodReads App!
  (Contains a link/placeholder for a link to the live page)


???
  All links in the right sidebar should contain each wiki page and link to the correct page
  Correctly formatted
 each wiki page is listed in bullet points
 all links route the correct page
???

Comments
MVP List
  
Users
Books
Bookshelves
Reviews
(optional Likes, Comments)
User Auth 
Heroku
Production README

description sentence of the app:  "This is a good reads clone with fully functional user interface, additional interfaces pending)

  At least one CRUD feature, which states what CRUD operations are planned (creation, reading, updating, deletion):
  User will be able to create a (NEW) account, (EDIT) profile information, which (UPDATE)'s their user profile page, with the option of (DELETE)ing their account.

  Estimates how long it will take the code each MVP:

  -Users: 2-3 days,
  -Books: 2-3 days,
  -Bookshelves: 1 day,
  -Reviews/Comments 2-3 days

  
Comments:

MVP process of Good reads should be straight forward: A user is directed to an index page and is required and redirected to a login page.  The user enters his information and is redirected to the users show page and it asked to select favorite genres.  The User selects the checkboxes of his favorite genres and the database populates a list of those types of books.  the user interacts with the book objects as either "want to read" "or have read" with an appropriate review.  The book that is acted upon is added to the users bookshelf, which can be accessed later.

Database Schema
  Contains correct datatypes

  Contains appropriate constraints/details

 primary key
 not null
 unique
 indexed
 foreign key
  Contains bullet points after the table that state which foreign keys will reference to which table, or references to the associations which will be made

  Correctly formatted

 schema is written in a table format
 the table's name are back_ticked
 the table header column names are bolded
 columns names are lowercased and snaked_cased and back_ticked
Comments
You may need to add bathroom numbers, bed numbers, bedROOM numbers since AirBnB has these!
If you are planning on using the google maps api, consider adding a longitude and latitude coordinates in the listings schema.
AirBnB has a lot of information about each listing: ac? laundry machine? wifi? We should incorporate these as well into the schema.
Thank you for asking questions on the proposal!

We can break up location into address_1, address_2, state, zipcode, etc just like all the forms we've filled out on the internet.
I agree price should be the price per night. We can rename his column to be daily_rate or daily_price.
owner_id should be indexed so we can look up more quickly on the owner table :)
Sample State
  State shape is flat!
  State's keys are camelCased
  All keys within the values in the state are accessible in the schema
  Correctly formatted
 Sample state is rendered with triple backticks, and the language ```javascript...```). This will display the state as a code block instead of a giant line of text
 Top level slices
 entities
 session
 errors (here or in ui)
 ui (if needed)
 Should NOT have nested slices, aka comments inside of posts
Some info from other tables is ok, for instance:
the author username and imageurl for a post. basically any info that the user can't change
like count and a boolean on whether the user likes the post instead of a likes slice
Comments
Backend Routes
  Contains the following sections: HTML, API Endpoints(Backend)
  Each route has a description
  API Endpoint routes contains wildcard variables written in snake_case
  Routes does not contain superfluous routes
  Have API routes that will allow the front end to get all info it needs and does not have unneeded routes:
probably doesn't need a GET likes api endpoint because that info comes through the post show
Comments
We could have a nested route when creating the booking. Instead of POST /api/bookings, we can have POST /api/listings/:id/bookings so we can pass the listing id through the url. Up to you :)
You should still have a GET /api/bookings for search so you can get booking results!
Frontend Routes
  Frontend routes contains wildcard variables written in camelCase
  Correctly formatted
 Routes are displayed with inline coding text (backticks)
Comments
