# Student Performance Analyzer

A beginner-friendly Python project to manage student records, marks, and academic performance.

## About the Project

Student Performance Analyzer is a console-based application developed using Python. It helps manage student information, subject-wise marks, and academic results.

The project supports different classes and streams with automatic subject selection.

## Features

- Add new students
- View all registered students
- Search students using Student ID
- Update student marks
- Delete student records
- Generate individual student report cards
- Calculate total marks and percentage
- Assign grades and calculate Pass/Fail results
- Display class performance summary
- Class-wise and stream-wise subject selection

## Classes and Streams

### Class 10th
- English
- Hindi
- Mathematics
- Science
- Social Science

### Class 11th and 12th

**Science**
- PCM (Mathematics)
- PCB (Biology)

**Commerce**
- Accountancy
- Business Studies
- Economics
- Mathematics

**Arts**
- History
- Political Science
- Geography
- Sociology

English is included in each stream.

## Technologies Used

- Python
- Lists
- Dictionaries
- Loops
- Conditional Statements
- Functions

## How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open the project folder:

```bash
cd Student-Performance-Analyzer
```

3. Run the Python file:

```bash
python student_analyzer.py
```

## Sample Student Records

The project initially contains three sample student records:

- Aman
- Rahul
- Arav

New student records can also be added through the application menu.

## Current Limitations

- Student data is stored temporarily in memory.
- Records are not preserved after restarting the program.
- Class analytics currently include students from all classes together.
- Subject combinations and grading rules are sample configurations.

## Future Improvements

- Store student records permanently using SQLite.
- Add class-wise performance reports.
- Export student reports.
- Develop a web-based dashboard.

## Author

Kanika Ghugtiyal

**Project Status:** Beginner Python Project – Version 3.0