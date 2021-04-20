## Frontend Routes

The components will be organized as such:

* Root
    * Provider
        * App
            - NavBar
            - Main
            - Footer

The following routes will render in our App between the NavBar and Footer.

* /
  * This homepage will be accessible to anyone that visits the site.
  * Shows the Skyrim Logo
  * Has two blurbs about the site
  * Has a navbar with login and signup buttons.
  * Once clicked the login and signup buttons will show modals that allow the user to either log in to an account or to create a new account.

* /
  * This homepage that will be accessible to anyone that has signed into the site.
  * This page will have a list of books in the database.
  * This page has a book cover of one of the books on the user's currRead shelf.
  * This page also has up to three books covers that the user has on their wants to read shelf on the side bar.
  * This page also has a snapshot of the amount of books on each of the user's bookshelves.

* /mybooks
  * This will be a page that has a main element containing a table of all the books the user has in their different bookshelves.
  * There will also be a sidebar that will allow users to navigate to specific bookshelves.

* /mybooks/read
  * This will be a page that has a main element containing a table of all the books the user has in their read bookshelf.
  * There will also be a sidebar that will allow users to navigate to specific bookshelves.

* /mybooks/currentlyReading
  * This will be a page that has a main element containing a table of all the books the user has in their currently reading bookshelf.
  * There will also be a sidebar that will allow users to navigate to specific bookshelves.

* /mybooks/wantToRead
  * This will be a page that has a main element containing a table of all the books the user has in their want to read bookshelf.
  * There will also be a sidebar that will allow users to navigate to specific bookshelves.

* /book/:id
  * This page will render information about a specific book.
  * There are buttons that allow a user to add the book to any of their shelves.
  * If the book is in one of their shelves there will be a button allowing the user to delete that book from that shelf.

* /books
  * This page contains a list of all the books in the library that are not currently in any of the user's shelves.
  * Each book row also contains buttons that allow the user to add the book to one of their shelves.
  * If all the books in the library are added to the user's shelves the page displays a special message to the user instead.

* /profile
  * This page will render the user profile for the currently logged-in user.
  * There is a default user photo that appears.
  * There are ratings and reviews links that will be updated once that feature is added.
  * There is a snapshot of the user's bookshelves with book counts with links that allow the user to go directly to those pages.
  * There is an activity snapshot that displays up to 3 books from the user's shelves. Again, the user can go directly to the book's detail page by clicking on the book cover image.
