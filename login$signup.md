# Express MySQL Authentication and User Registration API

## Introduction
This wiki document provides an overview of an Express.js API for user authentication using a MySQL database. Additionally, it includes functionality for user registration and sending a welcome email upon successful registration.

## Dependencies
- **Express**: A Node.js web application framework used for creating server-side applications.
- **Body-parser**: Middleware used for parsing incoming request bodies.
- **MySQL**: A Node.js driver for MySQL database, used for interacting with the MySQL database.
- **Bcrypt**: A library used for hashing passwords.
- **Nodemailer**: A module for sending emails from Node.js applications.

## Usage
1. **Sign-in Endpoint**: This endpoint authenticates users.
   - **URL**: `/`
   - **Method**: `POST`
   - **Request Body**:
     - `username`: Username of the user
     - `password`: Password of the user
   - **Response**:
     - `200 OK`: Sign in successful
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/47d174d1-0fe0-4b01-a348-519711657b43)

     - `400 Bad Request`: Invalid username or password
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/a2921097-924c-4c27-a75b-9c07c9040db3)
     - `500 Internal Server Error`: Error querying MySQL
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/fef0f026-92d7-45b4-9d22-33dcaf4e5972)

2. **Sign-up Endpoint**: This endpoint registers new users and sends a welcome email upon successful registration.
   - **URL**: `/signup`
   - **Method**: `POST`
   - **Request Body**:
     - `username`: Username of the user
     - `email`: Email address of the user
     - `password`: Password of the user
     - `craft_skills`: Skills related to crafts
     - `craft_interests`: Interests related to crafts
   - **Response**:
     - `200 OK`: Sign up successful
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/f04f4ac5-4559-4fdc-99ce-581e06ff348b)

     - `400 Bad Request`: Username already exists
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/16db6d16-a6e1-43fb-ace9-9fe3169d90c0)

     - `500 Internal Server Error`: Error inserting into MySQL or sending email

## Code Explanation
- Import required dependencies: Express, body-parser, MySQL, bcrypt, and nodemailer.
- Create an Express router.
- Configure body-parser to parse URL-encoded and JSON request bodies.
- Create a MySQL connection using the provided credentials.
- Create a Nodemailer transporter for sending emails.
- Implement a sign-in endpoint to authenticate users.
- Implement a sign-up endpoint to register new users and send a welcome email.
- Hash the user's password before storing it in the database.
- Check if the username already exists before inserting a new user into the database.
- Send a welcome email to the user upon successful registration.

## Example
```javascript
// Include the required dependencies
const express = require('express');
const bodyParser = require('body-parser');
const mysql = require('mysql');
const bcrypt = require('bcrypt');
const nodemailer = require('nodemailer');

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

// Create Nodemailer transporter
const transporter = nodemailer.createTransport({
  service: "Gmail",
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    user: "ruahuwari@gmail.com",
    pass: "wumndvgkltfmjkdd",
  },
});

connection.connect(err => {
  if (err) {
    console.error('Error connecting to MySQL:', err);
    return;
  }
  console.log('Connected to MySQL');
});

// Sign-up endpoint
router.post('/signup', async (req, res) => {
  const { username, email, password, craft_skills, craft_interests } = req.body;

  // Hash the password
  const hashedPassword = await bcrypt.hash(password, 10);

  // Check if username already exists
  connection.query('SELECT * FROM user_profile WHERE username = ?', [username], async (err, results) => {
    if (err) {
      console.error('Error querying MySQL:', err);
      return res.status(500).json({ message: 'Internal server error' });
    }

    if (results.length > 0) {
      return res.status(400).json({ message: 'Username already exists' });
    }

    // Insert new user into the database
    connection.query(
      'INSERT INTO user_profile (username, email, password, craft_skills, craft_interests, created_at, updated_at) VALUES (?, ?, ?, ?, ?, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP)',
      [username, email, hashedPassword, craft_skills, craft_interests],
      (err, results) => {
        if (err) {
          console.error('Error inserting into MySQL:', err);
          return res.status(500).json({ message: 'Internal server error' });
        }
        // Send welcome email to the user
        transporter.sendMail({
          from: 'maysam.jafar@2001@gmail.com',
          to: email,
          subject: 'Welcome to Our Application',
          text: `Hello ${username},\n\nWelcome to our application! You have successfully signed up.\n\nRegards,\nThe Team`
        }, (error, info) => {
          if (error) {
            console.error('Error sending email:', error);
            // Handle error
          } else {
            console.log('Email sent:', info.response);
            // Handle success
          }
        });
        res.json({ message: 'Sign up successful' });
      }
    );
  });
});

module.exports = router;





