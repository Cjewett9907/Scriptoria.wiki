```Javascript
{
  entities: {
    books: {
      1: {
        id: 1,
        title: "Huckleberry finn",
        description: "... Book1"
        read_status: "not read"
      },
       2: {
        id: 2,
        title: "the Illiad",
        description: "... Book2"
        read_status: "want to read"
      },
       2: {
        id: 3,
        title: "Republic",
        description: "... Book3"
        read_status: "read"
      },
    },
    users: {
      1: {
        id: 1,
        username: "bob1234",
        password_digest: ivytfkufo6y,
        session_token: kufk5ydtrs
      },
      2: {
        id: 2,
        username: "jane1234",
        password_digest: 75w4rd6of,
        session_token: bjk860fs4
      },
      Bookshelves: {
      1: {
        id: 1,
        bookId: 3
        userId: 1
      },
      2: {
        id: 2,
        bookId: 1
        userId: 2
      },
      Reviews: {
      1: {
        id: 1,
        body: "this could write better"
        userId: 1
        bookId: 2
      },
      1: {
        id: 2,
        body: "life changing"
        userId: 2
        bookId: 2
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