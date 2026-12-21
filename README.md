# Library Management System in C

A simple **Library Management System** developed in C language that allows users to manage books in a library through a menu-driven console application.

The program supports adding books, displaying all books, searching by ID or title, issuing books, and returning books. It also uses file handling to store book records, so the data remains available even after the program is closed.

## Features

- **Add New Book** – Add books with a unique ID, title, and author name.
- **Display All Books** – View all books currently stored in the library.
- **Search Books** – Search for books by ID or title.
- **Issue Books** – Mark a book as issued when it is borrowed.
- **Return Books** – Update the book status when it is returned.
- **File Handling** – Save and load book records using a text file.
- **Duplicate ID Prevention** – Prevent adding books with an existing ID.
- **Input Validation** – Handle invalid menu choices and certain incorrect inputs.
- **Book Availability Status** – Track whether a book is available or issued.

## Technologies Used

- C Programming Language
- Structures
- Functions
- Arrays
- File Handling
- String Handling
- Loops and Conditional Statements

## Project Structure

```text
Library-Management-System/
│
├── library.c
├── library_data.txt
└── README.md
```

- `library.c` – Contains the source code of the application.
- `library_data.txt` – Stores book records and is created automatically when data is saved.
- `README.md` – Project documentation.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Library-Management-System.git
```

### 2. Navigate to the Project Folder

```bash
cd Library-Management-System
```

### 3. Compile the Program

Using GCC:

```bash
gcc library.c -o library
```

### 4. Run the Program

**Windows:**

```bash
library.exe
```

**Linux / macOS:**

```bash
./library
```

## Menu Options

```text
========================================
       LIBRARY MANAGEMENT SYSTEM
========================================
1. Add New Book
2. Display All Books
3. Search Book (by ID or Title)
4. Issue Book
5. Return Book
6. Exit
Enter your choice (1-6):
```

## Data Storage

The application stores book information in a text file named `library_data.txt`.

Each book record contains:

- Book ID
- Issue Status
- Book Title
- Author Name

The program loads previously saved records when it starts and saves changes when books are added, issued, returned, or when the application exits.

## Purpose

This project was developed to practice fundamental C programming concepts and demonstrate how a simple library management application can be implemented using structures, functions, arrays, and file handling.

## Author

**Bilal, Hasan Bhatti, Samad, Yaseen, Arhum Khalid**

## License

This project is open for educational and learning purposes.
