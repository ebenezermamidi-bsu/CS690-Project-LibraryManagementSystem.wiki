This document shows how to run and use the Library Management System. This is a console-based application developed using .NET. The system allows users to search for books, view book availability and perform borrowing and returning transactions.

## Run the application
* You can follow the steps in the [deployment document](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/wiki/Deployment-Documentation) to run it in your local.

## Usage
* When the application starts, the system displays a welcome message and shows the main menu.

   <img width="1011" height="213" alt="image" src="https://github.com/user-attachments/assets/0a46f6ae-622b-4a9b-86bb-a095680c3559" />

* The main menu provides the following options:

      Search Book 
      Login 
      Exit

 * _Users can search for books without logging in. However borrowing, returning books require login._

 ### Searching for Books

* The search feature allows users to find books in the library catalog.

* Select "Search Book" from the main menu.

* The system will display "Search By" options. Users can search using:

      Book Title
      Book Author
      Book Category
      All

   <img width="1017" height="156" alt="image" src="https://github.com/user-attachments/assets/a463f75e-6b3f-46c2-803a-99dd95d927d6" />

* When users select either "Title" or "Author" or "Category", system will ask users to enter search keyword. 

   <img width="1010" height="91" alt="image" src="https://github.com/user-attachments/assets/4ce04dbe-eb01-4af2-b8e9-315321f23eb1" />

* Users need to enter the Title of the book they are trying to find. If there are matches, they are displayed as a table.

* The results will display:

      Book ID
      Book Title
      Book Author
      Book Category
      Book Availability status

   <img width="1010" height="233" alt="image" src="https://github.com/user-attachments/assets/16b66af4-ad6d-4d47-899f-03697c710e47" />

* Similarly, users can select "Author" or "Category" and enter the keyword to search.
* If there are no matches, a message "No books found." will be displayed. 

   <img width="1014" height="103" alt="image" src="https://github.com/user-attachments/assets/22c76843-bfe9-49f6-973b-731a6d24bef9" />


* When users select "All" option in search menu, all the books in the system are displayed.

   <img width="1003" height="323" alt="image" src="https://github.com/user-attachments/assets/34bfa999-b564-4d54-ac87-852164579213" />

 ### Login

* To access features like Borrowing, Returning, users must log in.

* Select "Login" from the main menu. System will prompt to enter Username and Password. 

      Enter your username as admin
      Enter your password as 123

   <img width="236" height="67" alt="image" src="https://github.com/user-attachments/assets/e07f2862-7ee5-498a-9d42-9d97335eedbb" />

   * _Please note that this is the default username password. This can be changed and new user accounts can be created from the application in future releases._
* The system will verify the credentials and display the below Librarian menu:

      Search Book
      Borrow Book
      Return Book
      Logout

   <img width="399" height="139" alt="image" src="https://github.com/user-attachments/assets/3fbd15c4-dfe3-4730-9b2b-2624b1a02ca6" />

 ### Borrowing a Book

* Users must login to access this option. Please refer to the "Login" section for help on logging in.
* Select "Borrow Book" to start borrowing for a patron. System displays a list of Library patrons/members as options, so that user can choose who is the currently borrowing the book.

   <img width="286" height="103" alt="image" src="https://github.com/user-attachments/assets/93051e93-7c45-4646-bf85-cab148caa1d8" />

* After choosing the borrowing member, enter the Book ID of the book being borrowed. You can go back to search menu and find the Book ID if needed.

   <img width="355" height="75" alt="image" src="https://github.com/user-attachments/assets/a235386a-a63b-4b1d-977b-6efef6142571" />

* If the book is available (not already borrowed), then the system marks the book as "Borrowed" and displays a success message.

   <img width="479" height="80" alt="image" src="https://github.com/user-attachments/assets/2b18249e-bb03-4c19-91ac-9fd729410019" />

* If the book is not available, then the system displays a error message.

   <img width="363" height="77" alt="image" src="https://github.com/user-attachments/assets/e11dfdb0-6db4-4efd-a217-0d01bad39fd0" />

 ### Returning a Book

* Users must login to access this option. Please refer to the "Login" section for help on logging in.

* Please refer to above "Borrowing a book" for help on Login and Librarian Menu.

* Select "Return Book" to start returning a book. System will prompt for Book ID. You can go back to search menu and find the Book ID if needed. If the entered book ID is correct, system marks the book as available and displays success message.

   <img width="506" height="61" alt="image" src="https://github.com/user-attachments/assets/e6d88a03-314d-49c3-8340-6a47a837169b" />

* If the entered book ID is invalid are not currently borrowed, system displays an error message.

   <img width="607" height="118" alt="image" src="https://github.com/user-attachments/assets/2c04ec05-c343-4fb9-8100-a4e21cb26d20" />

 ### Logout
* Select "Logout" to logout as Librarian and return to main menu. 

   <img width="553" height="119" alt="image" src="https://github.com/user-attachments/assets/f46daa15-2d27-423f-b598-7a3c0bfc8750" />

 ### Exit
* Select "Exit" to terminate the application. 

