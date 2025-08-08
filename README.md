# 📚 Task 3: Book Management REST API

A simple REST API built with **Node.js** and **Express.js** to manage a list of books. Data is stored **in-memory** (no database).

## ✅ Features

- View all books (`GET /books`)
- Add a new book (`POST /books`)
- Update an existing book (`PUT /books/:id`)
- Delete a book (`DELETE /books/:id`)

---

## 📁 Project Structure

books-api/
├── server.js
├── package.json
└── node_modules/

yaml
Copy
Edit

---

## 🚀 Getting Started

### 1. Clone or Download the Repository

```bash
git clone https://github.com/your-username/books-api.git
cd books-api
2. Install Dependencies
bash
Copy
Edit
npm install
3. Start the Server
bash
Copy
Edit
node server.js
The server will start on:

arduino
Copy
Edit
http://localhost:3000
🔁 API Endpoints
GET /books
Returns the list of all books.

POST /books
Adds a new book.

Body (JSON):

json
Copy
Edit
{
  "id": "1",
  "title": "The Alchemist",
  "author": "Paulo Coelho"
}
PUT /books/:id
Updates a book by ID.

Body (JSON):

json
Copy
Edit
{
  "title": "Updated Title"
}
DELETE /books/:id
Deletes a book by ID.

🧪 Testing with Postman
Download Postman

Use the above endpoints to test CRUD operations

Set body type to raw → JSON for POST and PUT

📌 Notes
Data is not persistent — books will reset when the server restarts.

Ensure you send Content-Type: application/json headers with your requests.

🛠️ Built With
Node.js

Express.js

Postman – for testing
