# Requirements

## Smart Library Management System (SLMS)

The Smart Library Management System is an Object-Oriented Programming project designed to manage library resources and users.

## Functional Requirements

The system shall allow the librarian to:

1. Add a new book to the library.
2. Remove a book from the library.
3. Search for a book.
4. Display all available books.
5. Register a library member.
6. Borrow a book.
7. Return a borrowed book.
8. Display information about library members.

## System Requirements

The system should:

- Use Object-Oriented Programming principles.
- Demonstrate encapsulation.
- Demonstrate inheritance.
- Demonstrate polymorphism.
- Store and manage books and library members.
- Track whether a book is available or borrowed.
- Validate user input where appropriate.

## Main Objects

The main classes required for the system are:

- `Book`
- `Library`
- `User`
- `Student`
- `Staff`

The `Library` class will manage the collection of books and users. The `User` class will act as a base class, while `Student` and `Staff` will demonstrate inheritance.

## Core Operations

The main program will provide a menu that allows the user to select operations such as:

1. Add Book
2. Remove Book
3. Search Book
4. Display Books
5. Register User
6. Borrow Book
7. Return Book
8. Exit