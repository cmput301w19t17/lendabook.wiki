US "Wow" Feature 1
As an advertiser, I want to be able to advertise my company on your app so that the company I represent can gain more traffic.
---|---|
|Use Case Name | Advertise Company
|Participating Actors | Advertiser, User
|Goal | Show an ad while the app is running
|Trigger | Upon starting the app
|Precondition | User starts the app
|Postcondition | The user will see an ad as the app starts
|Basic Flow | 1) The user starts the app <br> 2) The user will see an ad 

US "Wow" Feature 2
As an advertiser, I want to be able to access an exclusive screen for my advertisements so that I can modify my ad.
---|---|
|Use Case Name | Modify Advertisement
|Participating Actors | Advertiser
|Goal | Edit ad
|Trigger | Clicking on the button exclusive to advertisers only
|Precondition | Logged in to an advertiser account
|Postcondition | The ad will be changed according to the advertiser's need
|Basic Flow | 1) Log in to the advertiser account <br> 2) Touch the advertiser menu button <br> 3) Edit details



US 01.01.01
As an owner of books, I want to be able to store the books I own on the app so I can keep track of them and have them available for anyone who wishes to borrow them.
---|---|
|Use Case Name | Add Book|
|Participating Actors | Lender/Owner|
|Goal | Add a book to the list of books the owner has|
|Trigger | Owner clicks the add book button|
|Precondition | Logged in, must have a book to add in|
|Postcondition | Book is added|



US 01.02.01
As an owner of a book, I want to be able to have the description of the book generated for me from scanning the ISBN so I don't have to search for the book manually, saving me time.
---|---|
|Use Case Name | Generate Description
|Participating Actors | Owner
|Goal | Generate a description from an ISBN Code
|Trigger | Owner chooses ISBN Scanner
|Precondition | Owner has a working camera and a book with an ISBN code on it
|Postcondition | The barcode is scanned and returns the description of the book that is scanned



US 01.03.01
As a user of the app(both borrower and user), I want to know which books are available for lending, which books I have already requested and are pending approval from another user, which books are borrowed, and which books are accepted so that I can keep track of where all my books are.
---|---|
|Use Case Name | Set Status
|Participating Actors | User
|Goal | Set the status of the book
|Trigger | Requesting to borrow, borrowing, lending or returning a book
|Precondition | The user is logged in and has books stored on the app
|Postcondition | The book's status is updated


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

US 02.01.01
As a user of the app, I want an account with a unique username and my contact information so that my books and data is still available the next time I open the app and I don't need to re-enter it.
---|---|
|Use Case Name |  Create an account
|Participating Actors | User
|Goal | Create an account
|Trigger | Clicking create account button
|Precondition | App installed
|Postcondition | User account created, able to log in using unique username and password


US 02.02.01
As a user of the app, I want to be able to edit my contact information so that I can keep my personal information up to date
---|---|
|Use Case Name | Edit Contact Info
|Participating Actors | User
|Goal | To edit and save the user's contact information
|Trigger | Clicking edit details when viewing profile
|Precondition | The user is logged in
|Postcondition | The user's contact information is edited

US 02.03.01
As a user of the app, I want to be able to view another user's profile so that I can keep up with other users
---|---|
|Use Case Name | View User Profile
|Participating Actors | User
|Goal | Viewing another user's profile
|Trigger | Clicking another user's name
|Precondition | Signed in to the app
|Postcondition | A screen with another user's information

US 03.01.01
As a borrower of books, I want to be able to search for available books by keyword so that I can borrow them
---|---|
|Use Case Name | Search for Books
|Participating Actors | User
|Goal | Find a book by keyword
|Trigger | Entering a phrase in the search bar
|Precondition | Signed in to the app
|Postcondition | A list of available books confined to the keyword and availability pops up

US 03.02.01
As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status so that I can have a clear idea of who I'm borrowing from and insight into the book
---|---|
|Use Case Name | View Details from Search
|Participating Actors | User
|Goal | See details about returned books from a search query
|Trigger | Searching for a book using a keyword
|Precondition | User searches for a book, the user is signed in
|Postcondition | The results from the search show the book's description, the owner's username, and the current status

US 04.01.01
As a borrower of books, I want to request a book that is not currently accepted or borrowed so that I can read it.
---|---|
|Use Case Name | Borrow Book
|Participating Actors | Borrower
|Goal | Borrow an available book
|Trigger | Click the "request  to borrow" button
|Precondition | The book is not accepted or borrowed status
|Postcondition | The user has sent a request to the owner to borrow the book

US 04.02.01
As a borrower of books, I want to view a list of books I have requested, each book with its description, and owner username so that I can check what I've requested and from who.
---|---|
|Use Case Name | View Requested Books
|Participating Actors | Borrower
|Goal | View the books that have already been requested
|Trigger | From the borrower tab, click the "Requested books" button
|Precondition | Logged into the app
|Postcondition | A list of requested books, along with the description and owner username is displayed

US 04.03.01
As an owner, I want to be notified of a request to borrow my books so that other users aren't kept waiting
---|---|
|Use Case Name | Request Notification
|Participating Actors | Owner, Borrower
|Goal | Receive a notification that one of the owner's books was requested to be borrowed
|Trigger | Borrower sends a request to borrow the book
|Precondition | Owner logs in to the app
|Postcondition | A notification pops up that a user wants to borrow the book


US 04.04.01
As an owner, I want to view all the requests on one of my books so I can decide which borrower I want to lend it to
---|---|
|Use Case Name | View Request
|Participating Actors | Owner
|Goal | View all the requests made for a specific book
|Trigger | Borrower wants to borrow a book
|Precondition | Owner has a book a borrower wants to borrow
|Postcondition | A list of requests for a specific book are shown


US 05.01.01
As an owner, I want to accept a request on one of my books so I can let the person who requested it know that they can get the book. (Any other requests are declined.)
---|---|
|Use Case Name | Accept request
|Participating Actors | Owner, Borrower
|Goal | Accept a specific request from a list of borrowers who have requested the book
|Trigger | Lender wants to accept a book borrow request
|Precondition | Owner has requests from users who want to borrow a book
|Postcondition | Owner accepts a request

US 05.02.01
As an owner, I want to decline a request on one of my books so the user knows the book is unavailable or has been lent
---|---|
|Use Case Name | Decline Request
|Participating Actors | Book Owner
|Goal | Decline a request from a user that has asked to borrow a book
|Trigger | Book owner wants to decline a request on one of his/her books
|Precondition | Owner has requests from users who want to borrow a book he/she can decline
|Postcondition | Owner declines a request on one of his/her books


US 05.03.01
As a borrower, I want to be notified of an accepted request so I know that my request has been accepted 
---|---|
|Use Case Name | Request Accept
|Participating Actors | Borrower
|Goal | Get notified when my request has been accepted
|Trigger | Borrower has a book that has been accepted
|Precondition | Owner has accepted a request
|Postcondition | Borrower is notified when a request is accepted


US 05.04.01
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username so I know which books I have requested (to analyze)
---|---|
|Use Case Name | View List of Books I requested and are Accepted
|Participating Actors | Borrower
|Goal | Accept a specific request from a list of borrowers who have requested the book
|Trigger | Borrower wants to view the list of books that are accepted
|Precondition | Borrower has previously requested books and they have been accepted
|Postcondition | Borrower views the books that have he/she has requested and were accepted by the owner





US 06.01.01
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed so other users know the book has been taken.
---|---|
|Use Case Name | Hand Over Book By Scanning ISBN
|Participating Actors | Owner, User
|Goal | Scan the book ISBN and mark book as borrowed
|Trigger | Owner wants to lend a book
|Precondition | Owner has accepted book request from a user
|Postcondition | Owner has book marked as borrowed 


US 06.02.01
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it so I can assure that I can receive it.
---|---|
|Use Case Name | Verify Book Has Been Accepted by Scanning ISBN
|Participating Actors | Borrower
|Goal | Recieve accepted book by scanning the ISBN
|Trigger | Borrower wants to receive the accepted book
|Precondition | Borrower request has been accepted
|Postcondition | Borrower receives accepted book by scanning the ISBN


US 06.03.01
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username so I know who I am borrowing it from and have detail on the book I just borrowed
---|---|
|Use Case Name | View List of Books I am borrowing
|Participating Actors | Borrower
|Goal | View list of books I am borrowing with a description of the book and the owner username
|Trigger | Borrower wants to view the list of books they are currently borrowing
|Precondition | Borrower has books that he/she is borrowing
|Postcondition | Borrower can view books they're borrowing with the books description and owner's username


US 07.01.01
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available so it can allow other users to borrow it
---|---|
|Use Case Name | Hand over a book borrowed
|Participating Actors | Borrower
|Goal | Hand over a book borrowed to its rightful owner
|Trigger | Borrower wants to hand over a book he/she borrowed
|Precondition | Borrower has books that he/she has borrowed
|Postcondition | Borrowers can hand over a book they borrowed by scanning the book ISBN and denote the book as available



US 07.02.01
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available so I can get my book back and decide whether to make it available for other users to borrow
---|---|
|Use Case Name | Recieve returned book
|Participating Actors | Owner
|Goal | Recieve a returned book by scanning ISBN code and confirm availability
|Trigger | Owner wants to receive a returned book
|Precondition | Owner has a book that they have lent
|Postcondition | Owner receives a returned book by scanning the book ISBN and confirms it available























 

 


