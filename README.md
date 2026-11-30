# Library Book Return & Fine Tracker

A menu-driven Python console program that records book issues and returns, calculates late-return fines using slab rules, and generates library reports. Data is stored in CSV files.

Built for the Computational Thinking and Programming course (2026CSAE100) at Bennett University.

## Features

- Add books, register members (Student or Faculty), view and search the catalogue
- Issue and return books with automatic due dates (Student 14 days, Faculty 30 days)
- Slab-based late fine: Rs.2/day (days 1-7), Rs.5/day (days 8-14), Rs.10/day (day 15 onwards), capped at Rs.500
- Borrowing rules: borrow limit, blocked for overdue books or unpaid fines of Rs.200 or more
- Member reliability score out of 100
- Reports: overdue books, fine summary with text bar chart, most borrowed books, summary report file
- Input validation, so wrong input does not crash the program

## Files

| File | Purpose |
|------|---------|
| `library_tracker.py` | Main program |
| `books.csv` | Book catalogue |
| `members.csv` | Registered members |
| `transactions.csv` | Issue and return records |

## How to run

1. Install Python 3
2. Keep all four files in the same folder
3. Run: `python library_tracker.py`

## Python concepts used

Functions, lists, dictionaries, tuples, loops, conditionals, file handling (csv), exception handling, datetime, sorting with lambda.

## Team

- Keshav Chhonkar (Team Leader)
- Lakshya Sharma
- Harshit Jain
- Devang Rajkumar Pandit

## Note

An AI assistant was used for learning and explanation. The team reviewed, tested and understands all the code.
