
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
| `description`     | `Text`|` non null`                     |            | 
| `read_status`     | `String`|` non null, unique`             |            |
| `image_url`     | `Text`|` non null`                     |            | 


| `Bookshelves`     | `Type` |`Constraint`                        | `Key`        |
| ----------------|---------|---------------------| -----------|
| `id`         | `Integer`|` non null, unique`                     | `primary`    |
| `book_id`         | `Integer`|` non null, indexed,[:user_id, :book_id] unique: true`                     | `foreign`    |
| `user_id`         | `Integer`|` non null, indexed`                     | `foreign`    |

* foreign key book_id will be used to link books to bookshelves<br>
* foreign key user_id will be used to link users to their bookshelves<br>


| `Reviews`         | `Type`|`Constraint`                         | `Key`        |
| ----------------|--------|----------------------| -----------|
| `id`              | `Integer`|` non null, indexed, unique`      | `primary`    |
| `body`            | `String`|` non null`                     |            |
| `user_id`         | `Integer`|` non null, indexed`                     | `foreign`    | 
| `book_id`         | `Integer`|` non null, indexed,[:user_id, :book_id] unique: true`             | `foreign`    |

* foreign key book_id will be used to reviews to their books<br>
* foreign key user_id will be used to users to their reviews of books<br>


