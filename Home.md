Welcome to the CS690-Project-LibraryManagementSystem wiki!

# The Scenario
## A Day in the Life of Aisha

### Morning

Aisha opens the small community library she manages. The first visitor of the day asks to borrow a novel, but Aisha can’t remember if it’s already checked out. “Let me check my notes,” she says, flipping through a crowded logbook filled with scribbles.


### Late Morning

A parent comes in to ask about the children’s book section. “Do you have any books on space?”they ask. Aisha remembers seeing one last week but doesn’t know if it’s been returned. “I should really keep better track of what’s on the shelves,” she mutters.


### Lunch

Over lunch, Aisha talks to a volunteer, Ravi, about upcoming book donations. “We’re getting a shipment of books next week,” Ravi says. “But we’ll need to figure out where to put them and update our inventory.” Aisha nods, feeling overwhelmed by the lack of organization.


### Afternoon

Later in the day, Aisha receives a message from a regular patron, who asks if they can renew a borrowed book. Aisha struggles to find the due date in her notes and realizes she’s overdue in reminding another patron to return a book. “I need a system to track these better,” she thinks.


### Evening

At the end of the day, Aisha reflects on the library’s challenges. “We’ve built a great community space, but it’s hard to keep everything running smoothly without proper organization,” she sighs.


# Business Requirement

* BR1: We create a software that helps a library manage its books and daily activities in an organized way. The purpose of this Library Management System project is to replace manual record keeping with a software that tracks book availability, borrowing, returns, renewals, and inventory, making library operations easier, more accurate, and efficient.

# Use Cases

* UC 1: Search and Check Book Availability
* UC 2: Borrow and Return a Book
* UC 3: Renew a Borrowed Book
* UC 4: Manage Inventory
* UC 5: Track and Remind Overdue Books

# Functional Requirements

* UC 1: Search and Check Book Availability
    * [FR 1.1:The system must allow users to search books by title, author or topic.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/1)
    * [FR 1.2:The system must display whether a book is available or checked out.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/2)
    * [FR 1.3:The system should display whether a checked-out book is overdue.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/3)
* UC 2: Borrow and Return a Book
    * [FR 2.1:The system must record when a book is borrowed.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/4)
    * [FR 2.2:The system must assign and store a due date for borrowed books.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/5)
    * [FR 2.3:The system must update the book status when a book is returned.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/6)
* UC 3: Renew a Borrowed Book
    * [FR 3.1:The system should allow renewal of a borrowed book.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/7)
    * [FR 3.2:The system should update the due date after renewal.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/8)
* UC 4: Manage Inventory
    * [FR 4.1:The system must allow adding new books to the inventory.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/9)
    * [FR 4.2:The system should allow updating book details such as category or location.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/10)
* UC 5: Track and Remind Overdue Books
    * [FR 5.1:The system must identify overdue books based on stored due dates.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/11)
    * [FR 5.2:The system should display a list of overdue books and borrowers.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/12)
    * [FR 5.3:The system may generate reminders for overdue returns.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/13)

# Non-Functional Requirements
* [NFR 1:Usability - The system should be easily usable for users through console inputs.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/14)
* [NFR 2:Reliability - The system must be reliable in its calculations like due dates.](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/issues/15)

# Constraints

1. The UI will be console-based.
2. You have to use dotnet latest version (10 currently)


# Prototype

[Prototype](https://github.com/ebenezermamidi-bsu/CS690-Project-LibraryManagementSystem/wiki/Prototype)

# Prioritization

The use cases and their functional requirements are prioritized based on how critical they are to the daily needs of the library and how they address the problems described in the scenario. High-priority requirements focus on core tasks such as searching book availability, borrowing and returning books, and identifying overdue items, since these are main problems for Aisha. Medium and low-priority requirements, such as renewals, inventory organization, and reminders, are can improve convenience and efficiency but are not required for basic usability.

Non-functional requirements were given lower priority overall and attached only where necessary, as the system is a simple console application. They focus mainly on usability, and reliability to ensure the system is practical and dependable.


