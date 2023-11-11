# Library Management System Project

## Overview

The Library Management System project is a C++ application designed to manage books, users, and transactions in a library setting. It incorporates object-oriented programming principles for modularity and maintainability.

## Features

1. **Book Management:** Allows adding new books with details such as title, author, and ISBN.
2. **User Management:** Facilitates the addition of new users with a unique ID and name.
3. **Issue and Return:** Enables users to borrow and return books, updating book availability accordingly.
4. **Librarian Authentication:** Implements a basic librarian authentication system.
5. **Dues Tracking (Future Enhancement):** Plans to integrate a feature for tracking dues owed by users.

## Project Structure

- `main.cpp`: Contains the main program and user interface logic.

## Upcoming Features

1. **Dues Tracking:**
   - **Description:** A dues tracking system will be added to keep records of fines owed by users for overdue books.
   - **Implementation Plan:** Introduce a `dues` attribute in the `User` class, updating it based on return dates.

2. **Graphical User Interface (Future Enhancement):**
   - **Description:** A graphical interface for improved user interaction.
   - **Implementation Plan:** Investigate GUI frameworks (e.g., Qt) and integrate them for a user-friendly experience.

## Getting Started

1. Clone the repository: `git clone <repository_url>`
2. Compile the code: `g++ main.cpp -o LibrarySystem`
3. Run the executable: `./LibrarySystem`

## Contributions

Contributions to enhance existing features or add new ones are welcome! Please follow the contribution guidelines outlined in the repository.

## Acknowledgments

Thanks to contributors and open-source libraries that may be utilized in future enhancements.
