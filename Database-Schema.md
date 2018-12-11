
Database Schema

| `Users`           | `Type` |`Constraint`                         | `Key`        |
| ----------------|---------|---------------------| -----------|
| `id`              | `Integer`|`non null, indexed, unique`      | `primary`    |
| `username`        | `String`|` non null, unique`             |            |
| `password_digest` | `String `|`non null, unique`             |            | 
| `session_token`   | `String`|` non null, unique`             |            |




| `Books`           | `Type`|`Constraint`                         | `Key`        |
| ----------------|---------|---------------------| -----------|
| `id`              | `Integer `|`non null, indexed, unique`      | `primary`    |
| `title`           | `String `|`non null`                     |            |
| `description`     | `String`|` non null`                     |            | 
| `read status`     | `String`|` non null, unique`             |            |


| `Bookshelves`     | `Type` |`Constraint`                        | `Key`        |
| ----------------|---------|---------------------| -----------|
| `id`         | `Integer`|` non null, unique`                     | `primary`    |
| `book_id`         | `Integer`|` non null, indexed`                     | `foreign`    |
| `user_id`         | `Integer`|` non null, indexed`                     | `foreign`    |


| `Reviews`         | `Type`|`Constraint`                         | `Key`        |
| ----------------|--------|----------------------| -----------|
| `id`              | `Integer`|` non null, indexed, unique`      | `primary`    |
| `body`            | `String`|` non null`                     |            |
| `user_id`         | `Integer`|` non null, indexed`                     | `foreign`    | 
| `book_id`         | `Integer`|` non null, indexed`             | `foreign`    |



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
