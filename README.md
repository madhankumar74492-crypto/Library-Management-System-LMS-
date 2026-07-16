# 📚 Library Management System (LMS) in C

## Overview

The **Library Management System (LMS)** is a console-based application developed in **C** that helps manage library operations efficiently. It enables librarians to maintain book records, issue and return books, calculate fines for overdue returns, and store data using file handling. The project demonstrates the use of structures, file operations, modular programming, and basic data management in C.

---

## Features

* 📖 Add new books
* ✏️ Update book details
* 🗑️ Remove books
* 🔍 Search books by ID, title, or author
* 📋 View all available books
* 📤 Issue books to users
* 📥 Return books with automatic fine calculation
* 📚 View all issued books
* 💾 Save records using file handling
* 🚪 Exit the application safely

---

## Book Management Menu

```text
+----------------------------------------+
|         Book Management Menu           |
|----------------------------------------|
| 1. Add New Book                        |
| 2. Update Book Details                 |
| 3. Remove Book                         |
| 4. Search Book                         |
| 5. View All Books                      |
| 6. Issue Book                          |
| 7. Return Book                         |
| 8. List Issued Books                   |
| 9. Save                                |
| 10. Exit                               |
+----------------------------------------+
```

---

## Modules

### Book Management

* Add Book
* Update Book
* Delete Book
* Search Book
* View All Books

### Issue & Return Management

* Issue books to users
* Generate issue and due dates automatically
* Return books
* Calculate overdue fines
* Maintain issue history

### File Management

* Store book records
* Store issued book records
* Load existing data when the program starts
* Save updated data before exit

---

## Book Record

| Field    | Description                |
| -------- | -------------------------- |
| Book ID  | Unique book identifier     |
| Title    | Book title                 |
| Author   | Author name                |
| Quantity | Number of available copies |

---

## Issue Record

| Field       | Description         |
| ----------- | ------------------- |
| Issue ID    | Unique issue record |
| Book ID     | Issued book ID      |
| User ID     | Borrower ID         |
| User Name   | Borrower name       |
| Issue Date  | Date of issue       |
| Due Date    | Return due date     |
| Return Date | Actual return date  |
| Fine Amount | Late return fine    |

---

## Fine Calculation

The system automatically calculates fines for overdue books.

```text
Fine = Late Days × ₹5
```

Example:

```text
Late by 3 days
Fine = 3 × ₹5 = ₹15
```

---

## Technologies Used

* C Programming
* Structures
* File Handling
* Functions
* Modular Programming
* Date and Time Functions
* Console-Based Interface

---

## Project Structure

```text
Library-Management-System/
│── main.c
│── book.c
│── book.h
│── issue.c
│── issue.h
│── user.c
│── user.h
│── file.c
│── file.h
│── books.dat
│── issued.dat
│── users.dat
│── README.md
```

---

## Future Improvements

* Admin login system
* User management module
* Case-insensitive and partial search
* Advanced fine policies
* Report generation
* Most borrowed books
* Overdue book reports
* Total fine collection report
* Better input validation
* Improved user interface

---

## Learning Outcomes

This project demonstrates:

* Structure implementation in C
* File handling
* Modular programming
* Menu-driven application design
* Data validation
* Library record management
* Date handling
* Fine calculation logic

---

## How to Run

1. Clone the repository.
2. Open the project in your preferred C IDE or compiler.
3. Compile all source files.

```bash
gcc *.c -o library
```

4. Run the executable.

```bash
./library
```

---

## Author

**Janarthanan**

**Department:** Electronics and Communication Engineering

**Project:** Library Management System using C Programming

---

## License

This project is created for educational and learning purposes. Feel free to use and modify it for academic projects.
