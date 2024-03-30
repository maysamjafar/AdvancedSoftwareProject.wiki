# External Feature Integration: WhatsApp Messaging and Email messages

## Overview

The integration with WhatsApp messaging allows users to send and receive messages via WhatsApp using the application. This feature leverages the WhatsApp Web API for communication.
# Sign-Up Endpoint Documentation

This document describes the code implementation of a sign-up endpoint in a Node.js application using Express.js, Nodemailer, bcrypt, and MySQL.
The sign-up endpoint allows new users to register for an account in the application. Upon successful registration, the user's information is stored in a MySQL database, and a welcome email is sent using Nodemailer.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/f751d13f-0202-40bb-af77-6b8ded8453b2)

## Implementation Details

### WhatsApp Client Initialization

The WhatsApp client is initialized using the `whatsapp-web.js` library. This client is responsible for handling communication with the WhatsApp Web API.

```javascript
const { Client } = require("whatsapp-web.js")
const qrcode = require("qrcode-terminal")

const whatsappclient = new Client()

whatsappclient.on("qr", (qr) => qrcode.generate(qr, { small: true }))
whatsappclient.on("ready", () => console.log("Client is ready!"))

whatsappclient.on("message", async (msg) => {
    try {
        if (process.env.PROCCESS_MESSAGE_FROM_CLIENT && msg.from != "status@broadcast") {
            const contact = await msg.getContact()
            console.log(contact, msg.from)
        }
    } catch (error) {
        console.error(error)
    }
})
module.exports = whatsappclient







# Sending Messages
Messages can be sent via the `/message` endpoint using a POST request. The whatsappclient.sendMessage() function is utilized for sending messages.
router.post("/", (req, res) => {
  whatsappclient.sendMessage(req.body.phoneNumber, req.body.message);
  res.send();
})
# Router Configuration
The integration is configured within the main application router. The `/message` endpoint is used to send messages via WhatsApp.

const express = require('express');
const bodyParser = require('body-parser');
const whatsappclient = require("./services/WhatsappClient.js")
const messageRouter = require("./routes/messageRouter.js")

whatsappclient.initialize()

const app = express();
const PORT = 3005;
app.use(bodyParser.json());
app.use("/massage", messageRouter);
app.get("/", (req, res) => {
  console.log("test");
  res.send("Hello from home page");
});
app.listen(PORT, () => console.log(`server running`));



# Sign-Up Endpoint Documentation

This document describes the code implementation of a sign-up endpoint in a Node.js application using Express.js, Nodemailer, bcrypt, and MySQL.

## Overview

The sign-up endpoint allows new users to register for an account in the application. Upon successful registration, the user's information is stored in a MySQL database, and a welcome email is sent using Nodemailer.

## Code Implementation

```javascript
// Import required modules
const nodemailer = require('nodemailer');
const bcrypt = require('bcrypt');
const express = require('express');
const router = express.Router();

// Create nodemailer transporter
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

// MySQL connection
connection.connect(err => {
  if (err) {
    console.error('Error connecting to MySQL:', err);
    return;
  }
  console.log('Connected to MySQL');
});

// Sign-up endpoint
router.post('/', async (req, res) => {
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
