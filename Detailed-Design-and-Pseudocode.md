

# Detailed Design and Pseudocode

## Main Objects

The Smart Library Management System uses the following main objects:

1. Book
2. Member
3. Library
4. Main Program

## Book Class

```text
CLASS Book

    PRIVATE bookID
    PRIVATE title
    PRIVATE author
    PRIVATE available

    CONSTRUCTOR Book(newBookID, newTitle, newAuthor)

        bookID ← newBookID
        title ← newTitle
        author ← newAuthor
        available ← TRUE

    END CONSTRUCTOR

    METHOD getBookID()

        RETURN bookID

    END METHOD

    METHOD getTitle()

        RETURN title

    END METHOD

    METHOD isAvailable()

        RETURN available

    END METHOD

    METHOD borrowBook()

        IF available = TRUE THEN

            available ← FALSE
            RETURN TRUE

        ELSE

            RETURN FALSE

        END IF

    END METHOD

    METHOD returnBook()

        available ← TRUE

    END METHOD

END CLASS