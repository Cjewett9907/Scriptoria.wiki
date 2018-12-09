
Database Schema

| Users           | Type                         | Cool  |
| ----------------|------------------------------| ------|
| id              | non null, idxed, unique      | $1600 |
| username        | non null, idxed, unique      |   $12 |
| password_digest | non null, idxed, unique      |    $1 |



Users
id
username
password_digest
session_token
timestamp

Books
id
title
description
read_status

BookShelves
book_id
user_id

Reviews
id
body
user_id
book_id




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
