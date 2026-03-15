## Books class (header and class file included)
Class Book
    Fields:
        title: string
        author: string
        synopsis: string
        isbn: string
        available: bool
        reservedBy: Member pointer
        reservationDate: date

    Constructor(title, author, isbn, synopsis)
        set title, author, isbn, synopsis
        available = true
        reservedBy = null

    Methods:
        getTitle()
            return title

        getAuthor()
            return author

        getSynopsis()
            return synopsis

        getISBN()
            return isbn

        isAvailable()
            return available

        setAvailability(bool a)
            available = a

        isReserved()
            return reservedBy is not null

        getReservedBy()
            return reservedBy

        getReservationDate()
            return reservationDate

        setTitle(newTitle)
            title = newTitle

        setAuthor(newAuthor)
            author = newAuthor

        setSynopsis(newSynopsis)
            synopsis = newSynopsis

        setISBN(newISBN)
            isbn = newISBN

        reserve(member)
            reservedBy = member
            reservationDate = current date

        clearReservation()
            reservedBy = null


## Member class 

Class Member extends User
    Fields:
        over18: bool
        currentBooks: list of BorrowedBook
        currentBooksWithDueDates: list of BorrowedBook

    Struct BorrowedBook
        book: Book pointer
        dueDate: date

    Constructor(id, username, firstName, lastName, dob, password)
        Call User constructor with id, username, firstName, lastName, dob, password
        updateAgeStatus()

    Methods:
        isOver18()
            return over18

        updateAgeStatus()
            today = current date
            age = today.year - dob.year
            if dob month/day not passed yet this year
                age = age - 1
            over18 = (age >= 18)

        displayInfo()
            // Optional: print member details

        getCurrentBooks()
            return currentBooks

        getCurrentBooksWithDueDates()
            return currentBooksWithDueDates

        borrowBook(book, days = 14)
            if book is null, return false
            if currentBooks.size >= 5, return false
            if book is already in currentBooks, return false
            if book is reserved by another member, return false

            newBorrowedBook = BorrowedBook
            newBorrowedBook.book = book
            newBorrowedBook.dueDate = current date + days

            add newBorrowedBook to currentBooks
            set book availability to false
            if book was reserved by this member
                clear book reservation

            return true

        returnBook(book, library)
            if book is null, return
            remove book from currentBooks
            set book availability to true



## Library class

Class Library
    Fields:
        books: list of Book pointers
        users: list of User pointers

    Struct OverdueEntry
        member: Member pointer
        book: Book pointer
        dueDate: date

    Destructor
        for each book in books
            delete book

    Methods:
        addBook(book)
            if book is not null
                add book to books list

        removeBook(book)
            find book in books list
            if found
                remove it from list

        getBooks()
            return books list

        findBook(title)
            for each book in books
                if book title equals title
                    return book
            return null

        getOverdueBooks()
            overdueBooks = empty list of OverdueEntry
            today = current date

            for each user in users
                if user is a Member
                    for each borrowedBook in member's currentBooksWithDueDates
                        if borrowedBook.dueDate < today
                            add {member, borrowedBook.book, borrowedBook.dueDate} to overdueBooks

            return overdueBooks



## User class 

Class User
    Fields:
        userID: string
        username: string
        firstName: string
        surname: string
        dob: Date (day, month, year)
        passwordHash: string

    Constructor(id, username, firstName, surname, dob, password)
        userID = id
        username = username
        firstName = firstName
        surname = surname
        dob = dob
        passwordHash = hashPassword(password)

    Destructor
        // Nothing special, default

    Methods:
        displayInfo()
            // virtual method for subclasses to implement

        checkPassword(attempt)
            return hashPassword(attempt) == passwordHash

    Private Methods:
        hashPassword(password)
            // convert password to byte array
            // hash using SHA256
            // return hexadecimal string of hash

    Getters:
        getUsername() -> return username
        getUserID() -> return userID
        getFirstName() -> return firstName
        getSurname() -> return surname
        getDOB() -> return dob

    Setters:
        setFirstName(fn) -> firstName = fn
        setSurname(sn) -> surname = sn
        setDOB(d) -> dob = d


