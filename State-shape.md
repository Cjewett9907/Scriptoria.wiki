```Javascript
{
  entities: {
    books: {
      1: {
        id: 1,
        title: "Huckleberry finn",
        description: "... Book1"
        read status: "not read"
      },
       2: {
        id: 2,
        title: "the Illiad",
        description: "... Book2"
        read status: "want to read"
      },
       2: {
        id: 3,
        title: "Republic",
        description: "... Book3"
        read status: "read"
      },
    },
    users: {
      1: {
        id: 1,
        username: "bob1234",
        bookshelf: [{book1}, {book2}],
      },
      2: {
        id: 2,
        username: "jane1234",
        bookshelf: [{book3}],
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    SearchForm: ["Search body can not be blank"],
  },
  session: { currentUserId: 2 }
}
```