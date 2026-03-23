This document shows how to run and use the Library Management System. This is a console-based application developed using .NET. The system allows users to search for books, view book availability and perform borrowing and returning transactions.

## Run the application
* You can follow the steps in the [deployment document](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/wiki/Deployment-Documentation) to run it in your local.

## Usage
 ### Main Menu
* When the application starts, the system displays a welcome message and shows the main menu.

   <img width="1011" height="213" alt="image" src="https://github.com/user-attachments/assets/0a46f6ae-622b-4a9b-86bb-a095680c3559" />

* The main menu provides the following options:

      Search Book 
      Login 
      Exit

 * _Users can search for books without logging in. However borrowing, returning books require login._


***


 ### Searching for Books

* The search feature allows users to find books in the library catalog.

* Select "Search Book" from the main menu.

* The system will display "Search By" options. Users can search using:

      Book Title
      Book Author
      Book Category
      All

   <img width="1017" height="156" alt="image" src="https://github.com/user-attachments/assets/a463f75e-6b3f-46c2-803a-99dd95d927d6" />

* When users select either "Title" or "Author", system will ask users to enter search keyword. 

   <img width="1010" height="91" alt="image" src="https://github.com/user-attachments/assets/4ce04dbe-eb01-4af2-b8e9-315321f23eb1" />

* Users need to enter the search word of the book they are trying to find. If there are matches, they are displayed as a table.

* The results will display:

      Book ID
      Book Title
      Book Author
      Book Category
      Book Location
      Book Availability status
      Book Due Date (If borrowed)

   <img width="1083" height="326" alt="image" src="https://github.com/user-attachments/assets/9f71dc70-9a92-47f0-a7fb-4a33279adf9e" />


* Above example searches for all the books with Author names having letter "e". Search is case insensitive. Other example search keys can be "Jane" or "George" etc.
* If there are no matches, a message "No books found." will be displayed. 

   <img width="1014" height="103" alt="image" src="https://github.com/user-attachments/assets/22c76843-bfe9-49f6-973b-731a6d24bef9" />

* When users select "Category", system will display a list of Categories, from which users can select one.

   <img width="600" height="259" alt="image" src="https://github.com/user-attachments/assets/a22b6b43-7a4c-427e-9dd8-f74bed835079" />


* When users select "All" option in search menu, all the books in the system are displayed.

   <img width="1228" height="327" alt="image" src="https://github.com/user-attachments/assets/55c42110-96a1-4710-beeb-a199bb54bdd5" />

* Book Availability Status

      Available - Book is available for borrowing.
      Borrowed - Bool is already borrowed. Book is not available for borrowing.
      Overdue - Book is borrowed and past the due date, still not returned.

***


 ### Login


* To access features Borrowing, Returning, users must log in as Staff/Librarian.
* To access feature Renewing, users must log in as Member/Patron.
* System will automatically detect the user role when logged in, and show appropriate menu.

* Select "Login" from the main menu. System will prompt to enter Username and Password. 

      Librarian/Staff Login
      ----------------------
      Enter your username as admin
      Enter your password as 123

      Member/Patron Login
      ----------------------
      Enter your username as ebby
      Enter your password as 123

   <img width="236" height="67" alt="image" src="https://github.com/user-attachments/assets/e07f2862-7ee5-498a-9d42-9d97335eedbb" />
   <img width="250" height="71" alt="image" src="https://github.com/user-attachments/assets/f7c72d19-f61b-480c-8f63-7d2687082c21" />

   * _Please note that these are the default username password. They can be changed and new user accounts can be created from the application in future releases._
* Staff Login : The system will verify the credentials and display the below Librarian menu:

      Search Book
      Borrow Book
      Return Book
      Manage Book
      View Overdue Books
      Generate Reminders
      Logout

   <img width="478" height="199" alt="image" src="https://github.com/user-attachments/assets/fcd2dcab-41c1-4e48-8162-5c817f382ce9" />

* Member Login : The system will verify the credentials and display the below Patron/Member menu:

      Search Book
      Renew Book
      Logout
   
   <img width="291" height="120" alt="image" src="https://github.com/user-attachments/assets/3a58a27e-4a16-4c25-88a9-23b6b4ab6c1d" />


***


 ### Borrowing a Book

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.
* Select "Borrow Book" to start borrowing for a patron. System displays a list of Library patrons/members as options, so that user can choose who is the currently borrowing the book.

   <img width="286" height="103" alt="image" src="https://github.com/user-attachments/assets/93051e93-7c45-4646-bf85-cab148caa1d8" />

* After choosing the borrowing member, enter the Book ID of the book being borrowed. You can go back to search menu and find the Book ID if needed.

   <img width="355" height="75" alt="image" src="https://github.com/user-attachments/assets/a235386a-a63b-4b1d-977b-6efef6142571" />

* If the book is available (not already borrowed), then the system marks the book as "Borrowed", a new due date (14 days from now) is set and displays a success message.

   <img width="565" height="76" alt="image" src="https://github.com/user-attachments/assets/91716777-8d23-43cd-8889-4123a850b857" />

* If the book is not available, then the system displays a error message.

   <img width="363" height="77" alt="image" src="https://github.com/user-attachments/assets/e11dfdb0-6db4-4efd-a217-0d01bad39fd0" />


***


 ### Returning a Book

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.

* Please refer to above "Borrowing a book" for help on Login and Librarian Menu.

* Select "Return Book" to start returning a book. System will prompt for Book ID. You can go back to search menu and find the Book ID if needed. If the entered book ID is correct, system marks the book as available and displays success message.

   <img width="506" height="61" alt="image" src="https://github.com/user-attachments/assets/e6d88a03-314d-49c3-8340-6a47a837169b" />

* If the entered book ID is invalid are not currently borrowed, system displays an error message.

   <img width="607" height="118" alt="image" src="https://github.com/user-attachments/assets/2c04ec05-c343-4fb9-8100-a4e21cb26d20" />


***


 ### Renewing a Book

* Users must login as Member/Patron to access this option. Please refer to the "Login" section for help on logging in.
* Users can renew only the books that are not overdue. They can renew only two times.
* Select "Renew Book" to start renewing a book. System will show a list of all the books that you have already borrowed. 

   <img width="387" height="117" alt="image" src="https://github.com/user-attachments/assets/28953b0a-54ca-4682-af6d-6dbaa98069a7" />

* If the renewal is success, due date is extended by another 7 days and displays success message.

   <img width="417" height="40" alt="image" src="https://github.com/user-attachments/assets/96614d03-e3dd-462a-bbbe-849b844bbaab" />

* If the selected book ID is already overdue, system displays an error message.

   <img width="375" height="132" alt="image" src="https://github.com/user-attachments/assets/1100be44-8340-4a24-ac59-f2639e2e73a4" />
   <br/>
   <br/>
   <img width="677" height="40" alt="image" src="https://github.com/user-attachments/assets/c24c8ba3-a7c7-411c-aa7a-65ca4f54a4c1" />

* If the selected book ID is already renewed two times, system displays an error message.

   <img width="549" height="41" alt="image" src="https://github.com/user-attachments/assets/14f17ae6-20cd-43af-84d8-205f6155a8d6" />


***


 ### Manage Book -> Add Book

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.

   <img width="459" height="142" alt="image" src="https://github.com/user-attachments/assets/55ad5f40-420b-40ae-a383-1bc6636ea55c" />

* Select "Add Book" to add a new book to the Library database. System will ask to input various book attributes like Title, Author, Category, Location etc. and displays a success message.

   <img width="709" height="155" alt="image" src="https://github.com/user-attachments/assets/9b3bbf97-55f7-4046-b701-447e9b13e44b" />

 ### Manage Book -> Update Book

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.

   <img width="378" height="118" alt="image" src="https://github.com/user-attachments/assets/184ad537-b4e5-481d-a9f3-a619e3b95ded" />

* Select "Update Book" to update Category or Location of an existing book in the Library database. System will ask to input Book ID, new Category, and new Location, and displays a success message.

   <img width="683" height="115" alt="image" src="https://github.com/user-attachments/assets/a89039dc-aa35-4aee-b460-10604735d793" />


***


 ### View Overdue Reminders

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.
   
   <img width="373" height="176" alt="image" src="https://github.com/user-attachments/assets/3d46840e-653e-4a8d-9cf3-cff8c1717783" />

* Select "View Overdue Reminders" to view a list all current overdue books. System displays Book Name, name of the member borrowed and the due date.

   <img width="315" height="108" alt="image" src="https://github.com/user-attachments/assets/4ec22b27-4baf-4110-8be9-bb33e2c8ef04" />


 ### Generate Reminders

* Users must login as Staff/Librarian to access this option. Please refer to the "Login" section for help on logging in.

   <img width="448" height="177" alt="image" src="https://github.com/user-attachments/assets/f94d4c8d-ebe8-41fa-a156-af79aa7e914f" />

* Select "Generate Reminders" so the system can generate reminder text which can be shared with the patron members.
* This feature will be enhanced to automatically send the messages to members via email when this option is selected.   

   <img width="583" height="41" alt="image" src="https://github.com/user-attachments/assets/2c93076f-138b-4a93-94f4-a51891ee0d11" />


***


 ### Logout
* Select "Logout" to logout as Librarian or Member and return to main menu. 

   <img width="553" height="119" alt="image" src="https://github.com/user-attachments/assets/f46daa15-2d27-423f-b598-7a3c0bfc8750" />

 ### Exit
* Select "Exit" to terminate the application. 

