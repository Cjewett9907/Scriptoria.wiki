
Database Schema

| `Users`           | `Type`                         | `key`        |
| ----------------|------------------------------| -----------|
| `id`              | `non null, idxed, unique`      | `primary`    |
| `username`        | `non null, unique`             |            |
| `password_digest` | `non null, unique`             |            | 
| `session_token`   | `non null, unique`             |            |
| `password_digest` | `non null`                     |            | 



| `Books`           | `Type`                         | `key`        |
| ----------------|------------------------------| -----------|
| `id`              | `non null, idxed, unique`      | `primary`    |
| `title`           | `non null`                     |            |
| `description`     | `non null`                     |            | 
| `read status`     | `non null, unique`             |            |


| `Bookshelves`     | `Type`                         | `key`        |
| ----------------|------------------------------| -----------|
| `book_id`         | `non null`                     | `foreign`    |
| `user_id`         | `non null`                     | `foreign`    |


| `Reviews`         | `Type`                         | `key`        |
| ----------------|------------------------------| -----------|
| `id`              | `non null, idxed, unique`      | `primary`    |
| `body`            | `non null`                     |            |
| `user_id`         | `non null`                     | `foreign`    | 
| `book_id`         | `non null, unique`             | `foreign`    |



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
