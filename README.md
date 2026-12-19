📚 Library Management System

A Console-Based Java Application Using Object-Oriented Programming

---

📌 Project Overview

The Library Management System is a console-based Java application developed using Core Java and Object-Oriented Programming (OOP) principles.

This application provides a menu-driven interface to manage library books efficiently. Users can create, update, delete, search, and display book records through simple console operations.

The project follows a service-based approach by separating the main application logic from library service implementations.

---

🛠️ Technologies Used

- Programming Language: Java
- IDE: Eclipse
- Concepts: Core Java, OOP
- Java Packages: Scanner, User-Defined Packages

---

✨ Features

The application provides the following functionalities:

Option| Functionality| Description
1| Create Book| Add new book details
2| Update Book| Modify existing book information
3| Delete Book| Remove a book using Book ID
4| Find Book| Search for a book using Book ID
5| Display Books| View all available book records
6| Exit| Exit the application

---

🧠 OOP Concepts Implemented

- Abstraction: Uses the "LibraryService" interface to define library operations.
- Polymorphism: Uses the "LibraryService" reference to create an object of "LibraryServiceImpl".
- Encapsulation: Book details are managed through the "Book" class (depending on its field implementation).
- Modularity: Separates application entry point and service functionality into different classes.

---

📂 Project Structure

LibraryManagementSystem
│
└── src
    │
    └── com.LibraryManagement
        │
        ├── LibraryManagement.java
        ├── LibraryService.java
        ├── LibraryServiceImpl.java
        └── Book.java

---

⚙️ How to Run the Project

1. Clone the repository from GitHub.
2. Open Eclipse IDE.
3. Import the project into Eclipse.
4. Make sure the JDK is configured.
5. Open "LibraryManagement.java".
6. Run the program as a Java Application.
7. Select an option from the console menu.

---

💻 Application Menu

-------- Start using our app ----------

1. Create book
2. Update book
3. Delete book
4. Find by book ID
5. Display All books
6. EXIT

Choose any service between (1-6):

---

🎯 Learning Outcomes

- Practical implementation of Java OOP principles.
- Understanding interfaces and their implementations.
- Working with objects and constructors.
- Implementing menu-driven applications using Switch Case.
- Understanding separation of concerns through service-based architecture.
- Developing CRUD operations using Java.

---

👨‍💻 Author

Gopichand Mannuva

Java Full Stack Developer Aspirant

---

⭐ If you find this project useful, feel free to explore the repository!