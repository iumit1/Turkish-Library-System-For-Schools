# Turkish Library System for Schools (Legacy Edition)

## Project Overview

The Legacy Edition is the original implementation of a desktop library management system created in response to a real need at a school. The project was requested by my mathematics teacher to help the school manage everyday library operations and book records.

This foundation version uses a simple Tkinter interface connected to a local SQLite database. It provides the essential workflows for cataloging books, finding them, and tracking loans and returns.

## Features

- Add books with title, author, genre, publisher, shelf, and borrower information.
- Track the number of copies recorded for a title.
- Search the catalog by title, genre, author, publisher, or shelf.
- List catalog entries and view recent loans.
- Record a loan with borrower details and a loan timestamp.
- Mark a book as returned.
- Assign a book to a shelf and remove a book record.
- Store catalog data in a local SQLite database (`kutuphane.db`), creating or updating the table when needed.

## Technologies Used

- Python
- Tkinter for the desktop graphical interface
- SQLite through Python's built-in `sqlite3` module
- Object-oriented organization around book records, library operations, and the GUI

## Screenshots

Add screenshots of the Legacy Edition here.

```md
![Legacy Edition main window](screenshots/legacy-main.png)
```

## Installation

### Requirements

- Python 3
- Tkinter, which is included with many standard Python installations (some Linux distributions package it separately)

### Run from source

1. Place `Kişisel_Kütüphane_Denetim_Sistemi.py` in the directory where you want the database file to be created or used.
2. Run:

   ```bash
   python "Kişisel_Kütüphane_Denetim_Sistemi.py"
   ```

The program opens or creates `kutuphane.db` in the current working directory. Keep that file to preserve the catalog between runs.

## Usage

Use the buttons in the main window to add books, search by catalog field, list books, review recent loans, assign shelves, record loans and returns, or delete a record. The application prompts for the information needed by each operation and displays results in the interface or a dialog.

## Project Structure

```text
.
├── Kişisel_Kütüphane_Denetim_Sistemi.py  # Legacy application: data operations and Tkinter GUI
├── kutuphane.db                           # SQLite database (created at runtime if absent)
└── README-LEGACY.md                       # This documentation
```

The source file contains the `Kitap` record class, the `Kutuphane` database and catalog operations, and the `KutuphaneGUI` desktop interface.

## Future Improvements

- Separate the database, catalog logic, and interface into independently maintained modules.
- Add input validation and clearer handling for database errors and duplicate titles.
- Support multiple copies of a title as individually borrowable items.
- Add automated tests and document backup and migration procedures.
- Improve accessibility and provide a consistent English or Turkish language option.

## Author

Created by **[Your Name]** as a student project to address a practical library-management need in a school. Replace the placeholder with your name and add profile links when publishing the repository.
