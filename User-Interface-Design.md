* Start Application
  * ## System Displays Main Menu options
    * Select Option > Search Book, Login or Exit
      * ## Search Book
      * System displays "Search By" options
          * Select Option > Title, Author, Category
            * Enter your choice:
            * System displays matching books information    
            * System displays No Results if there are no matches
            * System returns to Main Menu.
      * ## Login
      * System prompts for Username and password
          * Enter Username and Password
          * If the credentials are invalid, system displays error message
          * If the credentials are valid, system allows login
             * System identifies user role (Member or Librarian/Staff) after Successful Login
             * The menu runs in a loop until Logout is selected
                * ## Member Menu : System displays Patron Menu
                * Select option > Search Book, View Borrowed Books, Renew Book, Logout
                  * ### Search Book
                    * System displays "Search By" options
                       * Select Option > Title, Author, Category
                         * Enter your choice:
                         * System displays matching books information    
                         * System displays No Results if there are no matches
                         * System returns to Member Menu.
                  * ### View Borrowed Books
                     * System displays list of active loans.
                         * User views the displayed active loans
                         * System returns to Member Menu.
                  * ### Renew Book
                     * System prompts:
                     * Enter Book ID to renew:
                     * System checks if the book overdue
                         * If renewal is allowed:
                         * Extend Due Date
                         * System displays Book renewed successfully & New Due Date
                         * User can Logout or go Back
                         * If renewal is not allowed:
                         * System displays Book renewed failed
                         * System returns to Member Menu.
                  * ### Logout
                     * Member/Patron logs out and returns to main menu
                * ## Staff Menu : System displays Librarian Menu
                  * Select option > Search Book, Borrow Book, Return Book, View Overdue Books, Manage Inventory, Logout
                  * ### Search Book
                    * System displays "Search By" options
                       * Select Option > Title, Author, Category
                         * Enter your choice:
                         * System displays matching books information    
                         * System displays No Results if there are no matches
                         * System returns to Staff Menu.
                  * ### Borrow Book
                     * System prompts:
                     * Enter Book ID to borrow:
                     * System checks availability
                         * If book is available Create Loan record
                         * Set Due Date (14 days from today)
                         * Mark Book as Borrowed
                         * System displays Book borrowed successfully & Due Date.
                         * If the book is not available:
                         * System displays Book is currently borrowed.
                         * System returns to Staff Menu.
                  * ### Return Book
                     * System prompts > Enter Book ID:
                         * System Updates Loan as Returned
                         * Marks Book as Available
                         * System displays Book returned successfully.
                         * System returns to Staff Menu.
                  * ### View Overdue Books
                     * View Overdue Books
                     * System checks all active loans and compares Due Date with current date.
                     * System displays:
                         *  Member Name  
                         *  Book Title  
                         *  Due Date  
                         *  Number of Days Overdue  
                     * System returns to Staff Menu.
                   * ### Manage Inventory
                     * Staff Select Option > Add Book, Update Book or Remove Book
                        * ### Add Book
                        * System prompts > Enter Title, Enter Author, Enter Category:
                        * System saves book to file.
                        * System displays Book added successfully.
                        *  ### Update Book
                        * System prompts > Enter Book ID:
                           * Staff modifies details.
                        * System displays Book updated successfully.
                        *  ### Remove Book
                        * System prompts > Enter Book ID:
                        * System displays Book removed successfully.
                     * System returns to Staff Menu.
                  * ### Logout
                     * Staff/Librarian logs out and returns to main menu
      * ## Exit
      * System displays:
         * Thank you for using Library Management System.
         * Application terminates.

