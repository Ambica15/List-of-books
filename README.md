Books REST API
A simple REST API built with Node.js and Express to manage a list of books stored in memory. Supports CRUD operations (Create, Read, Update, Delete) for book objects with id, title, and author fields.
Prerequisites

Node.js: Version 22.15.0 or higher (download from nodejs.org).
npm: Included with Node.js.
Postman: For testing API endpoints (download from postman.com).
VS Code (optional): For editing code.

Setup Instructions

Clone or Create the Project Directory:

Create a directory (e.g., labs) or clone this project.
Navigate to the directory:cd path/to/labs




Initialize the Project:

Run the following command to create a package.json file:npm init -y


If you encounter a PowerShell execution policy error, set the policy to RemoteSigned:Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned




Install Dependencies:

Install Express:npm install express




Add the API Code:

Create a file named index.js in the project directory and copy the provided index.js code into it. This file contains the Express server and API endpoints.


Run the Server:

Start the server with:node index.js


The server will run on http://localhost:3000. You should see:Server running at http://localhost:3000





API Endpoints
The API manages books stored in memory with the following endpoints:

GET /books

Returns all books in the collection.
Example: http://localhost:3000/books
Response: [{ "id": 1, "title": "The Great Gatsby", "author": "F. Scott Fitzgerald" }, ...]


POST /books

Adds a new book.
Request Body: { "title": "New Book", "author": "John Doe" }
Example: http://localhost:3000/books
Response (201): { "id": 3, "title": "New Book", "author": "John Doe" }
Error (400): { "error": "Title and author are required" } if fields are missing.


PUT /books/:id

Updates a book by ID.
Request Body: { "title": "Updated Book", "author": "Jane Doe" }
Example: http://localhost:3000/books/1
Response: { "id": 1, "title": "Updated Book", "author": "Jane Doe" }
Error (400): { "error": "Title and author are required" } if fields are missing.
Error (404): { "error": "Book not found" } if ID doesn’t exist.


DELETE /books/:id

Deletes a book by ID.
Example: http://localhost:3000/books/1
Response: { "id": 1, "title": "The Great Gatsby", "author": "F. Scott Fitzgerald" }
Error (404): { "error": "Book not found" } if ID doesn’t exist.



Testing with Postman

Open Postman and create a new request.
Set the request type (GET, POST, PUT, DELETE) and URL (e.g., http://localhost:3000/books).
For POST and PUT, add a JSON body in the "Body" tab (select "raw" and "JSON"):{
    "title": "New Book",
    "author": "John Doe"
}


Send the request and verify the response.

Notes

Data Persistence: Books are stored in memory, so data resets when the server restarts.
Error Handling: The API includes basic validation for missing fields and non-existent IDs.
Troubleshooting:
If npm install express fails, ensure an internet connection and try npm cache clean --force.
If node index.js shows MODULE_NOT_FOUND, verify node_modules exists and contains express.
If endpoints return unexpected results, ensure the server is running and the request format is correct.



Project Structure
labs/
├── index.js          # Express server and API logic
├── package.json      # Project metadata and dependencies
├── package-lock.json # Dependency lock file
└── node_modules/     # Installed dependencies
