# onlinelibrarysysystem
An Online Library Management System is a web-based application that allows users to search, issue, and return books online while helping librarians manage books and student records efficiently.
##Stakehoders:Admin
Student
Librarian
##User Stories:
US-1: As a student, I want to search books, so that I can find required study material quickly.
US-2: As a student, I want to register and log in so that I can access the library system.
US-3: As a librarian, I want to add, update, and delete books so that I can manage the book collection.
US-4: As a librarian, I want to issue and return books so that I can maintain borrowing records.
US-5: As an admin, I want to manage student and librarian accounts so that I can control system access.
US-6: As an admin, I want to monitor library activities so that I can ensure the system runs smoothly.

##Acceptance Criteria:
Given: the student is logged in
when: student search for a book
Then: matching books should be display
Exception Criteria for US-1: Search Books

Exception Acceptance Criteria

1. Student not logged in

- Given the student is not logged in,
- When the student tries to search for a book,
- Then the system should display a message asking the student to log in.

2. No matching books found

- Given the student is logged in,
- When the student searches for a book that does not exist,
- Then the system should display "No books found matching your search."

3. Empty search field

- Given the student is logged in,
- When the student clicks the search button without entering any text,
- Then the system should display "Please enter a book name or keyword."

4. Invalid search input

- Given the student is logged in,
- When the student enters invalid or unsupported characters,
- Then the system should display an appropriate validation message.

5. Book unavailable

- Given the student is logged in,
- When the student searches for a book that exists but is currently unavailable,
- Then the system should display the book details with its availability status as "Not Available."

6. Database or server error

- Given the student is logged in,
- When the student searches for a book but the server or database is unavailable,
- Then the system should display "Unable to process your request. Please try again later."

7. Search result loading failure

- Given the student is logged in,
- When the search results cannot be loaded,
- Then the system should display an error message and provide an option to retry.
