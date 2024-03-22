# Express MySQL Authentication API

## Introduction
This wiki document provides an overview of a simple Express.js API for user authentication using a MySQL database.

## Dependencies
- **Express**: A Node.js web application framework used for creating server-side applications.
- **Body-parser**: Middleware used for parsing incoming request bodies.
- **MySQL**: A Node.js driver for MySQL database, used for interacting with the MySQL database.
- **Bcrypt**: A library used for hashing passwords.

## Usage
1. **Sign-in Endpoint**: This endpoint authenticates users.
   - **URL**: `/`
   - **Method**: `POST`
   - **Request Body**:
     - `username`: Username of the user
     - `password`: Password of the user
   - **Response**:
     - `200 OK`: Sign in successful
     - `400 Bad Request`: Invalid username or password
     - `500 Internal Server Error`: Error querying MySQL

## Code Explanation
- Import required dependencies: Express, body-parser, MySQL, bcrypt.
- Create an Express router.
- Configure body-parser to parse URL-encoded and JSON request bodies.
- Create a MySQL connection using the provided credentials.
- Implement a sign-in endpoint that queries the MySQL database to verify the username and password.
- If the username and password match, return a success message. Otherwise, return an error message.

## Example
```javascript
// Include the required dependencies
const express = require('express');
const bodyParser = require('body-parser');
const mysql = require('mysql');
const bcrypt = require('bcrypt');

// Create an Express router
const router = express.Router();
router.use(bodyParser.urlencoded({ extended: true }));
router.use(bodyParser.json());

// Create MySQL connection
const connection = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'advance'
});

connection.connect(err => {
  if (err) {
    console.error('Error connecting to MySQL:', err);
    return;
  }
  console.log('Connected to MySQL');
});

// Sign-in endpoint
router.post('/', async (req, res) => {
  const { username, password } = req.body;

  // Check if username exists in the database
  connection.query('SELECT * FROM user_profile WHERE username = ? AND password=?', [username,password], async (err, results) => {
    if (err) {
      console.error('Error querying MySQL:', err);
      return res.status(500).json({ message: 'Internal server error' });
    }

    if (results.length === 0) {
      return res.status(400).json({ message: 'Invalid username or password1' });
    }
    // If both username and password are correct, sign in successful
    res.json({ message: 'Sign in successful' });
  });
});

module.exports = router;
