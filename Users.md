# Express User Management API

## Introduction
This wiki document provides an overview of an Express.js API for user management, including user registration, login, logout, and profile management functionalities.

## Dependencies
- **Express**: A Node.js web application framework.
- **bcrypt**: A library for hashing passwords.
- **jsonwebtoken**: A library for generating JSON Web Tokens (JWT) for user authentication.

## Code Overview
This API consists of several endpoints for user management:

1. **Create User Endpoint** (`POST /createUser`):
   - Creates a new user with encrypted password.
   - Returns success message upon successful creation.

2. **Login Endpoint** (`POST /login`):
   - Authenticates user based on email and password.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/5c4eb477-4ba8-4b72-84b1-6a00ae8f8549)

   - Generates JWT token upon successful login.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/4b204586-330f-4038-b3b4-6a79109efe92)

![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/9c5dcf34-83c7-4037-9f62-3720449208d1)

3. **Logout Endpoint** (`POST /logout`):
   - Logs out the current user by invalidating the JWT token.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/c47e6bdb-c75b-4720-bd88-bdbb6c359ab6)
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/6f77c307-13be-4dfc-8794-64253b990242)
logout by username:
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/2fc9d674-6d38-420c-8260-081cdebb9d7c)


4. **Get Users by UserName Endpoint** (`GET /:UserName`):
   - Retrieves user(s) by their username.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/60433403-4458-4bd5-ac15-cd535884b20e)

5. **Update Current User Endpoint** (`PATCH /`):
   - Updates the profile information of the current logged-in user.
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/1bc0b709-87fe-48ab-aa18-2eb36accaabe)

6. **Delete Current User Endpoint** (`DELETE /`):
   - Deletes the profile of the current logged-in user.
delete muna:
![image](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/ee9092ec-5320-4857-852f-ff5ac07d66d1)

## Code Implementation
```javascript
const router = require("express").Router();
const { createUser, deleteCurrentUser, updateCurrentUser, login, logout, getUsersByUserName } = require("./user.controller");
const { checkToken } = require("../../auth/token_validation");

// Define routes
router.post("/", createUser);
router.post("/login", login);
router.post("/logout", checkToken, logout);
router.get("/:UserName", checkToken, getUsersByUserName);
router.delete("/", checkToken, deleteCurrentUser);
router.patch("/", checkToken, updateCurrentUser);

module.exports = router;
