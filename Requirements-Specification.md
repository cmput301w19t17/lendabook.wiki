US 01.01.01
As an owner of books, I want to be able to store the books I own on the app so I can keep track of them and have them available for anyone who wishes to borrow them.
---|---|
|Use Case Name | Add Book|
|Participating Actors | Lender/Owner|
|Goal | Add a book to the list of books the owner has|
|Trigger | Owner clicks the add book button|
|Precondition | Logged in, must have a book to add in|
|Postcondition | Book is added|
|Basic Flow |1) The user logs in to the app <br> 2) The user clicks on the add book button <br> 3) The user picks between adding the book by camera(scanning) or manually entering the details to search for a book <br> 4) If a book is not found, an error is returned and the user is sent back to the search screen


US 01.02.01
As an owner of a book, I want to be able to have the description of the book generated for me from scanning the ISBN so I don't have to search for the book manually, saving me time.
---|---|
|Use Case Name | Generate Description
|Participating Actors | Owner
|Goal | Generate a description from an ISBN Code
|Trigger | Owner chooses ISBN Scanner
|Precondition | Owner has a working camera and a book with an ISBN code on it
|Postcondition | The barcode is scanned and returns the description of the book that is scanned
|Basic Flow | 1) The owner logs into the app <br> 2) The owner clicks the add book button <br> 3) the Owner chooses to scan <br> 3) The book is scanned and a description of the book is presented in a new window


US 01.03.01
As a user of the app(both borrower and user), I want to know which books are available for lending, which books I have already requested and are pending approval from another user, which books are borrowed, and which books are accepted so that I can keep track of where all my books are.
---|---|
|Use Case Name | Set Status
|Participating Actors | User
|Goal | Set the status of the book
|Trigger | Requesting to borrow, borrowing, lending or returning a book
|Precondition | The user is logged in and has books stored on the app
|Postcondition | The books status is updated


US 01.04.01
As an owner of books, I want to be able to see a list of my books, the status of my books, their descriptions, and current borrowers so that I can easily keep up to date with where my books are and find information on them.
---|---|
|Use Case Name | View Info
|Participating Actors | Owner
|Goal | Find information about my book
|Trigger | Clicking on a book thumbnail
|Precondition | The owner owns books
|Postcondition | The details are available to view in a new window

US 01.05.01
As an owner of books, I want to be able to view my books, filtered by status so that I can quickly see which books I have loaned out and which are available.
---|---|
|Use Case Name | Sort books
|Participating Actors | Owner
|Goal | See a list of books according to their status
|Trigger | Clicking the "Sort by" button
|Precondition | Books must have a status attached to them
|Postcondition | Books are sorted by the desired status

US 01.06.01
As an owner of books, I want to be able to view and edit my book description so that I can fix any errors I made when I initially set the description.
---|---|
|Use Case Name | Edit Description
|Participating Actors | Owner
|Goal | To view and edit the book description
|Trigger | Clicking on one of the text boxes that hold the description
|Precondition | The owner has books saved in the app
|Postcondition | The description is edited and viewable

US 01.07.01
As an owner of books, I want to delete a book from my books because I don't want one of my books there anymore.
---|---|
|Use Case Name | Delete Book
|Participating Actors | Owner
|Goal | To delete a book from the book list of Owner
|Trigger | Pressing the delete button while viewing the book details
|Precondition | The book to delete exists as the Owners book, not a borrowed book
|Postcondition | The book is deleted from the Owner's app








 

 


