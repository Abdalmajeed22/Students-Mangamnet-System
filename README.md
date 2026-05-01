# Advanced Student Management System (GUI) 

## Overview
A comprehensive desktop application built with **Java Swing** for the frontend and **MySQL** for the backend. This system provides a user-friendly Graphical User Interface (GUI) to manage student records in real-time, utilizing **JDBC** for seamless database connectivity. It demonstrates a solid understanding of CRUD operations, event-driven programming, and relational database management.

## Key Features
*   **Interactive GUI:** Built with Java Swing to provide an intuitive experience for administrative tasks.
*   **Real-time Database Integration:** Uses **JDBC** to perform live Create, Read, Update, and Delete (CRUD) operations on a MySQL database.
*   **Modular Functionality:**
    *   **Registration:** Add new students with detailed records (`addAstudent.java`).
    *   **Dynamic Search:** Query the database to find students instantly (`searchStudent.java`).
    *   **Record Management:** Modify grades (`modifyGrades.java`) or remove entries (`deleteStudent.java`) with immediate database sync.
*   **Data Persistence:** Ensures all student information is safely stored and retrieved from a relational database.

## Tech Stack
*   **Language:** Java (Core)
*   **UI Framework:** Java Swing (GUI)
*   **Database:** MySQL
*   **Connectivity:** JDBC (Java Database Connectivity)

## Prerequisites & Setup 🗄️
To run this application, you need to have a MySQL server environment (like **XAMPP** or **MySQL Workbench**) configured.

### Database Configuration:
1.  **Create Database:** Create a schema named `student_db` (or the name specified in your connection string).
2.  **Table Structure:** Ensure the `students` table exists with columns matching the application's requirements (e.g., ID, Name, Grade).
3.  **JDBC Driver:** Make sure the `mysql-connector-java.jar` is added to your project's build path/libraries.

## How to Run
1.  Start your MySQL server (via XAMPP or local service).
2.  Open the project in your IDE (e.g., NetBeans, IntelliJ, or VS Code).
3.  Ensure the JDBC driver is linked.
4.  Run `StudentsManaging.java` to launch the main dashboard.

