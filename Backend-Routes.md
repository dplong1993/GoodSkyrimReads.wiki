## Backend Routes

### **_API Endpoints_**

* Will be updated in the future to add routes for reviews and ratings

#### users

* _POST api/users_
  * Sign-up for an account
* _PATCH api/users_
  * Updates user account information
* _DELETE api/users/:id_
  * Deletes a user account based on wildcard id.
* _GET api/users/:id/bookshelves_
  * Gets all the bookshelves for the user based on the wildcard id.

#### session

* _POST api/session_
  * Log-in to your account.
* _DELETE api/session_
  * Log-out of your account.
* _GET api/session_
  * Restores user account.

#### books

* _GET api/books_
  * Returns all books.
* _GET api/books/:id_
  * Returns a book based on wildcard id.

#### shelves

* _POST api/shelves/read_
  * Adds a new entry to the read shelf with the current user id and current book id.
* _POST api/shelves/currread_
  * Adds a new entry to the currRead shelf with the current user id and current book id.
* _POST api/shelves/toread_
  * Adds a new entry to the toRead shelf with the current user id and current book id.
* _DELETE api/shelves/read/:id_
  * Uses a hyphenated id in the form of "1-1" to delete a record from the read shelf.
* _DELETE api/shelves/currread/:id_
  * Uses a hyphenated id in the form of "1-1" to delete a record from the currRead shelf.
* _DELETE api/shelves/toread/:id_
  * Uses a hyphenated id in the form of "1-1" to delete a record from the toRead shelf.
