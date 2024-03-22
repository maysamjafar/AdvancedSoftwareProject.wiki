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
   - Generates JWT token upon successful login.

3. **Logout Endpoint** (`POST /logout`):
   - Logs out the current user by invalidating the JWT token.

4. **Get Users by UserName Endpoint** (`GET /:UserName`):
   - Retrieves user(s) by their username.

5. **Update Current User Endpoint** (`PATCH /`):
   - Updates the profile information of the current logged-in user.

6. **Delete Current User Endpoint** (`DELETE /`):
   - Deletes the profile of the current logged-in user.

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
