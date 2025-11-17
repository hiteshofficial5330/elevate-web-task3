# elevate-web-task3
# Node.js & Express REST API - Web Development Internship Task 3

This repository contains the solution for Task 3 of the Web Development Internship from Elevate Labs. [cite_start]The objective is to build a simple REST API to manage a collection of books using Node.js and Express. [cite: 106] The API performs all CRUD (Create, Read, Update, Delete) operations.

## 🚀 Project Objective

[cite_start]The goal is to create a backend server that exposes several REST API endpoints to manage a list of books. [cite: 109] [cite_start]The book data is stored in memory in a simple array (no database required for this task). [cite: 109, 116]

## 🛠️ Technologies Used

* [cite_start]**Node.js:** The JavaScript runtime environment. 
* [cite_start]**Express.js:** A minimal and flexible Node.js web application framework used for routing and middleware. 

## ✨ Features & Endpoints

[cite_start]The API provides the following endpoints for book management: [cite: 111]

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/books` | [cite_start]Retrieve a list of all books. [cite: 117] |
| `POST` | `/books` | [cite_start]Add a new book to the collection. [cite: 118] |
| `GET` | `/books/:id` | Retrieve a single book by its unique ID. |
| `PUT` | `/books/:id` | [cite_start]Update an existing book's details by its ID. [cite: 120] |
| `DELETE` | `/books/:id` | [cite_start]Remove a book from the collection by its ID. [cite: 121] |

## 💡 Key Concepts Implemented

* [cite_start]**RESTful API Design:** Understanding the principles of REST. [cite: 123]
* [cite_start]**Express Routing:** Using `app.get()`, `app.post()`, `app.put()`, and `app.delete()` to handle different HTTP methods. 
* [cite_start]**Middleware:** Using `express.json()` to parse incoming request bodies. [cite: 129, 135]
* [cite_start]**JSON Handling:** Receiving and sending data in JSON format. [cite: 123]
* [cite_start]**CRUD Operations:** Implementing the full Create, Read, Update, Delete lifecycle. [cite: 135]
* [cite_start]**HTTP Status Codes:** Sending appropriate status codes (e.g., 200, 201, 204, 400, 404) to provide meaningful responses. 

## 🖥️ How to Run Locally

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
    cd your-repo-name
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Start the server:**
    ```bash
    node index.js
    ```
4.  The server will be running on `http://localhost:3000`.

## 🧪 How to Test

[cite_start]You can test the API using a tool like **Postman**  or `curl`.

**Example: Add a new book using Postman**
* **Method:** `POST`
* **URL:** `http://localhost:3000/books`
* **Body:** (select `raw` > `JSON`)
    ```json
    {
        "title": "New Book Title",
        "author": "New Author"
    }
    ```
