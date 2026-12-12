# Library System

A console-based library management program written in **C++**. It lets a user view the available books, borrow a book, return a book, and automatically calculates late-return fines.

---

## Features

- **Display books**: shows all books with their status (Available / Borrowed).
- **Borrow a book**: prevents borrowing a book that is already borrowed.
- **Return a book**: asks how many days the book was kept and calculates the fine if it was returned late.
- **Fine system**: 5 EGP for each day after the 7-day loan period.
- **High-fine warning**: shown when a single fine exceeds 30 EGP.
- **Input validation**: invalid menu choices, invalid book numbers, and negative days are all handled without crashing.
- **Session summary**: on exit, the total fines collected are displayed.

---

## Program Settings (Constants)

| Constant | Value | Meaning |
|---|---|---|
| `NUM_BOOKS` | 5 | Number of books in the library |
| `LOAN_PERIOD` | 7 | Allowed borrowing days |
| `FINE_PER_DAY` | 5.0 | Fine (EGP) per late day |

---

## Books in the Library

1. C++ Programming
2. Data Structures
3. Database Systems
4. Computer Networks
5. Operating Systems

---

## How to Run

### Visual Studio
1. Create a new **Console App** project.
2. Paste the code into `ConsoleApplication1.cpp`.
3. Press **Ctrl + F5** (Run without debugging).

### g++ (command line)
```bash
g++ ConsoleApplication1.cpp -o library
./library
```

Requires any compiler that supports C++11 or later.

---

## How to Use

```
=====================================
  Welcome to the Library System
=====================================

----------- MENU -----------
1. Display books
2. Borrow a book
3. Return a book
4. Exit
Enter your choice:
```

| Choice | Action |
|---|---|
| 1 | Prints the list of books and their status |
| 2 | Shows the list, asks for a book number (1-5), and borrows it if available |
| 3 | Shows the list, asks for a book number, then the number of days kept, and calculates the fine |
| 4 | Prints total fines and exits |

---

## Fine Calculation

```
lateDays = daysKept - LOAN_PERIOD      (only if daysKept > 7)
fine     = lateDays * FINE_PER_DAY
```

**Example:** a book kept for 12 days -> late by 5 days -> fine = 5 x 5 = **25 EGP**.
If the fine is greater than 30 EGP (more than 6 late days), a warning message is displayed.

---

## Sample Run

```
Enter your choice: 2
Enter book number (1-5): 2
You borrowed "Data Structures".
Please return it within 7 days.

Enter your choice: 3
Enter book number (1-5): 2
How many days did you keep the book? 10
Status: RETURNED LATE by 3 day(s).
Fine = 15 EGP
```

---

## Code Structure

- `string titles[]`: book titles.
- `bool available[]`: availability of each book (`true` = available).
- `do { ... } while (choice != 4)`: main menu loop.
- `switch (choice)`: handles the four menu options plus a `default` case for invalid input.
- `cin.fail()` / `cin.clear()` / `cin.ignore()`: used to recover from invalid input (e.g., letters instead of numbers).

---

## Limitations and Future Improvements

- Data is stored in memory only, so it resets when the program closes.
- No user/member accounts (borrowing is not linked to a specific person).
- The number of days kept is entered manually rather than computed from real dates.
- Possible improvements: file storage, structs/classes for books, adding and removing books, member management, and using real dates.

---

## Author

Project name: **Library System**
Language: **C++**
Tools: Visual Studio / Windows Terminal
