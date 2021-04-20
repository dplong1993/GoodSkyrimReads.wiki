# GoodSkyrimReads

This is a solo-project made using React and Redux in JavaScript for the frontend and Sequelize for the backend. It is based on the Goodreads website using books from the popular Elder Scrolls V Skyrim video game.

## MVP List

This is a Skyrim themed clone of the popular site Goodreads. It will be built using React and Redux for the front-end and Express and Sequelize for the back-end.

### User log-in (9/28/20, 1 day)

* Users with accounts in the database are able to log-in to the site.
* Non-users can access information about different books.
* Users can add books to thier lists and access them via a My Books tab

### New user account creation (9/29/20 1 day)

* Users can create a new account.
* After creating a new account, users can use that account to log-in to the site.

### Demo user account log-in (9/29/20 .5 day)

* A user account that anyone can use to explore the functionality of the site.

### NavBar (9/30/20 .5 days)

* A navbar will be present on all pages besides the login and signup page.
* It will contain different buttons to help the user navigate through the pages of the site.

### Home page (9/30/20, 1 day)

* A page displaying a sidebar and a main section
* The side-bar contains three different sections relating to bookshelves of the current user
* The main section displays a list of books in the database and their information.

### View book information (10/01/20, 1 day)

* Anyone can click on the picture of a book to see information about the book.
* A user can choose to add or remove the book from their shelves.

### Bookshelves (10/2/20, 2 days)

* A user can choose to add a book to their bookshelves.
* The user can then navigate to their bookshelves to look at all the books they have saved.
* The user can delete books from their bookshleves if they no longer want to have them saved.

### Book Browse Page (10/4/20, 1 day)

* The user will be given a list of all the books in the library that are not in the user's shelves.
* The user will have the option to add the book to one of their shelves.
* The user also has the ability to navigate to a book's detail page by clicking the cover of the book.

### Profile (10/5/20, 1 day)

* A user will be able to see their account information.
* A user will be able to update their user information.
* A user will be able to delete their account.
* A user will be able to see a summary of their shelves with book count and will be able to navigate to those shelves via a link.
* A summary of user's activity will be visible showing three books the user has in their shelves as well as the book's title and author and a bar showing which shelf the book is on.
* The user will be able to navigate to one of the books in their activity section by clicking on the book cover.

### Bonus: Reviews

* A user can leave reviews on different books via 5 stars.
* The stars will initialy be grey.
* Once the user leaves their review (from 1-5 stars) the corresponding stars will change to   yellow
* Along with the stars a user will be able to leave a detailed review in the form of comments.

### Bonus: Read Status

* The user will be able to mark books with different statuses using a drop down menu on the book's information page.
* The statuses will be want to read, currently reading, and have read.

### Bonus: Search across multiple models

* Anyone accessing the application will be able to use a search bar to search through the availiable books.
