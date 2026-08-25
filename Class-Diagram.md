# Class Diagram

The Smart Library Management System uses the following classes:

## LibraryUser (Parent Class)

- userID : String
- name : String

+ login()
+ getRole()

## Member (Child Class)

Inherits from LibraryUser.

- borrowedBooks : List
- MAX_BOOKS : 5

+ borrowBook()
+ returnBook()
+ getRole()

## Librarian (Child Class)

Inherits from LibraryUser.

+ addBook()
+ removeBook()
+ getRole()

## Book

- bookID : String
- title : String
- author : String
- available : Boolean

+ borrow()
+ returnBook()
+ displayInfo()

## Relationships

LibraryUser
├── Member
└── Librarian

Member ---- borrows ----> Book
Librarian ---- manages ----> Book

## Object-Oriented Features

### Inheritance
Member and Librarian are specialised classes that inherit common attributes and methods from the LibraryUser parent class.

### Encapsulation
Each class contains its own data attributes and operations. Attributes are kept private and accessed through appropriate methods.

### Polymorphism
The getRole() method is defined differently in Member and Librarian. When getRole() is called, the appropriate version of the method is used depending on the object type.