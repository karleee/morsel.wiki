Protip: as long as your queries / mutations are named, you don't need to comment them out!

```
query allUsers {
  users {
  	_id
  	firstName
    lastName
    email
    zipCode
  }
}

mutation seedDatabase {
  seedDb {
    _id
  }
}

mutation Register {
  register(firstName: "Eric", lastName: "Cartman", email: "eric@cartman.com", password: "hunter12", zipCode: 91801) {
    _id
    token
    firstName
    lastName
    email
    loggedIn
    zipCode
  }
}

mutation Login {
  login(email: "todd@chavez.com", password: "hunter12") {
    _id
    token
    firstName
    lastName
    email
    loggedIn
  }
}

mutation VerifyUser {
  verifyUser(token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNTlkNjJjNTYyYTJkNjNiNDgxYmYyYSIsImlhdCI6MTU4Mjk0NjMzOH0.jO6DJaFI3o86g6xORfLzVp7opzlSsFqv_s1xVVHHEXo") {
    loggedIn
  }
}

mutation Logout {
  logout(_id: "5e59d62c562a2d63b481bf2a") {
    token
    loggedIn
    _id
    firstName
    lastName
    email
    zipCode
  }
}
```