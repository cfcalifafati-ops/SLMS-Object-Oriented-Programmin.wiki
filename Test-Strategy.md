# Test Strategy

## Purpose

The purpose of testing is to verify that the Smart Library Management System works correctly and meets the functional requirements.

## Testing Approach

The system will be tested using manual testing and different test cases for each main function.

The following areas will be tested:

1. Adding a new book.
2. Removing a book.
3. Searching for a book.
4. Displaying all available books.
5. Registering a library member.
6. Borrowing a book.
7. Returning a borrowed book.
8. Displaying library member information.

## Test Cases

### Test Case 1: Add Book

**Input:** Valid book ID, title, and author.

**Expected Result:** The new book should be added successfully and marked as available.

### Test Case 2: Remove Book

**Input:** A valid existing book ID.

**Expected Result:** The selected book should be removed from the library.

### Test Case 3: Search Book

**Input:** A valid book title or ID.

**Expected Result:** The correct book information should be displayed.

### Test Case 4: Borrow Book

**Input:** An available book and a registered member.

**Expected Result:** The book should be marked as unavailable and assigned to the member.

### Test Case 5: Return Book

**Input:** A borrowed book.

**Expected Result:** The book should be marked as available again.

### Test Case 6: Invalid Book Search

**Input:** A book ID that does not exist.

**Expected Result:** The system should display an appropriate message indicating that the book was not found.

## Expected Outcome

All test cases should pass successfully. The system should correctly manage books, library members, borrowing, and returning operations while demonstrating Object-Oriented Programming principles.