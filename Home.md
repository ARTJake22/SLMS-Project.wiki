# Functional and Non Functional Requirements

## Functional Requirements:
- Members can log in using a username and password combination made by them previously
- Members are able to search for books and check the books availability
- Members can borrow and return books (5 maximum at any time)
- If a book is borrowed already it can be reserved
- Librarians can edit, add and delete books from the system
- Librarians can handle borrowing and reservation requests
- Librarians can generate reports on overdue books
- Admins can manage all users
- Admins can set library rules
- Books have different status' such as "borrowed", "reserved", etc
- Reservations expire after 3 days

## Non-Functional Requirements:
- All actions taken by an user must process quickly, the system needs to run efficiently
- There should be no memory leaks from the application
- The application should be secure
- The application should handle sensistive data securely (password hashing)