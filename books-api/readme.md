Create a REST API to Manage a List of Books

## 📌 Project Overview

This project is a simple RESTful API built using Node.js and Express.js. It allows users to perform CRUD (Create, Read, Update, Delete) operations on a list of books stored in memory (array). [cite_start]This task was completed as part of the Web Development Internship[cite: 1, 3].

## 🛠️ Tech Stack

- [cite_start]**Node.js**: Runtime environment[cite: 7].
- [cite_start]**Express.js**: Web framework for handling routes[cite: 8].
- [cite_start]**VS Code**: Code editor[cite: 7].

## 🚀 How to Run the Project

Follow these steps to set up and run the server locally:

1.  **Clone or Download** this repository.
2.  **Install Dependencies**: Open your terminal in the project folder and run:
    ```bash
    npm install
    ```
3.  **Start the Server**: Run the following command:
    ```bash
    node index.js
    ```
4.  [cite_start]**Verify**: The server will start on Port 3000[cite: 12].
    - URL: `http://localhost:3000`

## 🔌 API Endpoints & Usage

[cite_start]You can test these endpoints using Postman[cite: 7].

### 1. Get All Books

Retrieves the list of all books currently stored.

- [cite_start]**Method**: `GET` [cite: 14]
- **Endpoint**: `/books`
- **Response**: JSON array of book objects.

### 2. Add a New Book

Adds a new book to the collection.

- [cite_start]**Method**: `POST` [cite: 15]
- **Endpoint**: `/books`
- **Body (JSON)**:
  ```json
  {
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald"
  }
  ```

### 3. Update a Book

Updates an existing book's details by its ID.

- [cite_start]**Method**: `PUT` [cite: 17]
- **Endpoint**: `/books/:id` (e.g., `/books/1`)
- **Body (JSON)**:
  ```json
  {
    "title": "The Great Gatsby (Updated Edition)",
    "author": "F. Scott Fitzgerald"
  }
  ```

### 4. Delete a Book

Removes a book from the list by its ID.

- [cite_start]**Method**: `DELETE` [cite: 18]
- **Endpoint**: `/books/:id` (e.g., `/books/1`)
