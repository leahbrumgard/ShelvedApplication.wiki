**Add book/full shelf**
* Primary actors: User, Shelved
* Preconditions: User account has been created, user is logged in, user has given camera permission 
* Postcondtions: The destination bookshelf contains book/shelf

1. User selects camera tab
2. User chooses whether to take a photo or import photo from library
3. If user has chosen to take a photo, user chooses whether to scan an ISBN barcode, take a picture of a bookshelf, or take a picture of a book cover
4. Shelved asks user to validate or edit each book's title
5. Shelved asks user to choose/create destination shelf (see Use Cases - Create Bookshelf)
6. Shelved allocates the books to the correct bookshelf. Shelved indicates success and asks user whether they want to view the bookshelf
7. If user chooses to view the bookshelf, user is taken to that bookshelf and now can edit all books' options (see Use Cases - Edit Book Options) or change books' location

**Create Bookshelf**
* Primary actors: User, Shelved
* Preconditions: User account has been created, user is logged in, and asks to create a bookshelf 
* Postcondition: A bookshelf has been created

1. Shelved asks user for desired name, number and color configuration of new bookshelf
2. Shelved creates bookshelf to user's specification
3. Shelved asks user if they want to add book/full shelf (See Use Cases - Add book/full shelf)

**Edit Book Options**
* Primary actors: User, Shelved
* Preconditions: User account has been created, user is logged in, user has clicked on a book 
* Postcondition: The book options are edited 

1. Shelved displays a page in which user may edit options (bookmark, public, for lending, for selling (with prices), add to Booklist, add personal ratings and reviews)  
2.  Shelved changes the book's details

**Borrowing books**
* Primary actors: User1, Shelved, User's connections (i.e User2)
* Preconditions: User1 account has been created, User1 is logged in, User1 has clicked on Connections tab
* Postcondition: User1 successfully contact User2

1. User1 browses to see available books nearby/within connections
2. User1 clicks on a book and sees that User2 is the owner of the book
3. If User2 is not yet a connection, User1 must add User2 as a contact to continue. User2 must also accept User1 to continue
4. User1 may now message User2 indicating their interest in the book, and User2 may reply

**Search for books**
* Primary actors: User, Shelved
* Preconditions: User account has been created, User is logged in, User has clicked on Search tab
* Postcondition: User successfully finds the book they want

1. User types in the book name into the search tab 
2. User chooses whether to search by Author, Title or Genre 
3. Shelved shows the results according to user's keywords





