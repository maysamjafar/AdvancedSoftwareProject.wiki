This page provides detailed information about APIs endpoints and functionalities.

1)createCollaboration:

*)Endpoint: POST /createCollaboration
*)Purpose: This endpoint allows the creation of a new collaboration entry in the database.
*)Request Body:
project_id: The ID of the project the collaboration is associated with.
user_id: The ID of the user involved in the collaboration.
task_assignment: Details of task assignments for the collaboration.
communication_tools: Tools or platforms used for communication in the collaboration.

*)Functionality:
Validates the size limitations of task_assignment and communication_tools.
Inserts a new collaboration entry into the database.
Responds with a success message if the collaboration is created successfully or an error message if any error occurs.
![Screenshot 2024-03-16 065254](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/0890e123-23c5-4829-ae5e-16b83aa59346)
![Screenshot 2024-03-16 065447](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/efb3e2bd-3280-41aa-bbd1-dc1d5bd525bb)



2)deleteCollaboration:

*)Endpoint: DELETE /deleteCollaboration/:collaborationId
*)Purpose: This endpoint allows the deletion of a collaboration entry from the database.
*)Request Parameter:
collaborationId: The ID of the collaboration entry to be deleted.

*)Functionality:
Deletes the collaboration entry corresponding to the provided collaborationId from the database.
Responds with a success message if the collaboration is deleted successfully or an error message if any error occurs.

3)getCollaboration:

*)Endpoint: GET /getCollaboration/:collaborationId
*)Purpose: This endpoint retrieves details of a specific collaboration entry from the database.
*)Request Parameter:
collaborationId: The ID of the collaboration entry to be retrieved.
![Screenshot 2024-03-18 202329](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/8175088f-0e4f-479f-bb72-53a19423fab9)


*)Functionality:
Fetches the collaboration entry corresponding to the provided collaborationId from the database.
Responds with the details of the collaboration if found, or an error message if the collaboration is not found or any error occurs.

4)updateCollaboration:

*)Endpoint: PUT /updateCollaboration/:collaborationId
*)Purpose: This endpoint allows the updating of an existing collaboration entry in the database.
*)Request Parameter:
collaborationId: The ID of the collaboration entry to be updated.
*)Request Body:
task_assignment: Updated details of task assignments for the collaboration.
communication_tools: Updated tools or platforms used for communication in the collaboration.
![Screenshot 2024-03-18 205703](https://github.com/maysamjafar/AdvancedSoftwareProject/assets/109274766/98148fde-4392-4c2d-a6fc-a78f62478331)

*)Functionality:
Updates the task_assignment and communication_tools fields of the collaboration entry corresponding to the provided collaborationId in the database.
Responds with a success message if the collaboration is updated successfully, an error message if the collaboration is not found, or any error occurs.




## Endpoints

### Craft Projects

#### 1. Retrieve All Craft Projects

- **Endpoint:** `GET /craft-projects`
- **Description:** Retrieves a list of all ongoing craft projects.
- **Request Parameters:** None
- **Response:** 
  - `200 OK` on success with an array of craft project objects.
  - `500 Internal Server Error` if there's an issue with the server.

#### 2. Retrieve a Craft Project by ID

- **Endpoint:** `GET /craft-projects/:id`
- **Description:** Retrieves a specific craft project by its ID.
- **Request Parameters:** 
  - `id`: ID of the craft project to retrieve.
- **Response:** 
  - `200 OK` on success with the craft project object.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.

#### 3. Add a Craft Project

- **Endpoint:** `POST /craft-projects`
- **Description:** Adds a new craft project.
- **Request Body:** 
  - `title`: Title of the project.
  - `description`: Description of the project.
  - `difficulty_level`: Difficulty level of the project.
  - `materials`: Materials required for the project.
  - `group_size`: Size of the group required for the project.
- **Response:** 
  - `200 OK` on success with a success message.
  - `500 Internal Server Error` if there's an issue with the server.

#### 4. Delete a Craft Project

- **Endpoint:** `DELETE /craft-projects/:id`
- **Description:** Deletes a craft project by its ID.
- **Request Parameters:** 
  - `id`: ID of the craft project to delete.
- **Response:** 
  - `200 OK` on success with a success message.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.

#### 5. Update a Craft Project

- **Endpoint:** `PATCH /craft-projects/:id`
- **Description:** Updates a craft project by its ID.
- **Request Parameters:** 
  - `id`: ID of the craft project to update.
- **Request Body:** 
  - `title`: Updated title of the project.
  - `description`: Updated description of the project.
  - `difficulty_level`: Updated difficulty level of the project.
  - `materials`: Updated materials required for the project.
  - `group_size`: Updated size of the group required for the project.
- **Response:** 
  - `200 OK` on success with a success message.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.

### Finished Projects

#### 1. Retrieve All Finished Projects

- **Endpoint:** `GET /finished-projects`
- **Description:** Retrieves a list of all finished craft projects.
- **Request Parameters:** None
- **Response:** 
  - `200 OK` on success with an array of finished project objects.
  - `500 Internal Server Error` if there's an issue with the server.

#### 2. Retrieve a Finished Project by ID

- **Endpoint:** `GET /finished-projects/:id`
- **Description:** Retrieves a specific finished project by its ID.
- **Request Parameters:** 
  - `id`: ID of the finished project to retrieve.
- **Response:** 
  - `200 OK` on success with the finished project object.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.

#### 3. Add a Finished Project

- **Endpoint:** `POST /finished-projects`
- **Description:** Adds a new finished project.
- **Request Body:** 
  - `project_id`: ID of the project.
  - `user_id`: ID of the user who finished the project.
  - `image_url`: URL of the project image.
  - `description`: Description of the finished project.
- **Response:** 
  - `200 OK` on success with a success message.
  - `500 Internal Server Error` if there's an issue with the server.

#### 4. Delete a Finished Project

- **Endpoint:** `DELETE /finished-projects/:id`
- **Description:** Deletes a finished project by its ID.
- **Request Parameters:** 
  - `id`: ID of the finished project to delete.
- **Response:** 
  - `200 OK` on success with a success message.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.

#### 5. Update a Finished Project

- **Endpoint:** `PATCH /finished-projects/:id`
- **Description:** Updates a finished project by its ID.
- **Request Parameters:** 
  - `id`: ID of the finished project to update.
- **Request Body:** 
  - `project_id`: Updated ID of the project.
  - `user_id`: Updated ID of the user who finished the project.
  - `image_url`: Updated URL of the project image.
  - `description`: Updated description of the finished project.
- **Response:** 
  - `200 OK` on success with a success message.
  - `400 Bad Request` if the provided ID is invalid.
  - `500 Internal Server Error` if there's an issue with the server.
## Resource Sharing API Documentation
## Overview
The Resource Sharing API allows users to perform CRUD (Create, Read, Update, Delete) operations on resources stored in a MySQL database. This API provides endpoints for creating, reading, updating, and deleting resources.

-**Endpoints:**
1. Create a Resource
-**URL: /resources**
-**Method: POST**
- Description: Create a new resource entry.
- **Request Body:**
- `user_id` (string): User ID of the resource owner.
- `material_name` (string): Name of the material.
- `quantity `(integer): Quantity of the material.
 - `availability_status` (string): Availability status of the resource.
- **Success Response**:
- **Code:** 201 Created
-**Content:** "Resource inserted successfully"
-**Error Response:**
- **Code:** 500 Internal Server Error
- **Content: **"Error inserting resource"
-**2. Read a Resource**
- URL: /resources/:resource_id
- **Method:** GET
- **Description:** Retrieve details of a specific resource.
URL Parameters:
-`resource_id` (string): Identifier of the resource to retrieve.
- **Success Response**:
- **Code:** 200 OK
- **Content**: JSON object containing resource details.
- **Error Responses** :
- **Code**: 404 Not Found
- **Content**: "Resource not found"
- **Code**: 500 Internal Server Error
- **Content**: "Error retrieving resource"
- **3. Update a Resource
- URL: /resources/:resource_id
- **Method**: PUT
- **Description**: Update details of a specific resource.
- **URL Parameters**:
- `resource_id` (string): Identifier of the resource to update.
- **Request Body:
- `user_id` (string): Updated user ID of the resource owner.
- `material_name` (string): Updated name of the material.
- `quantity (integer)`: Updated quantity of the material.
- `availability_status` (string): Updated availability status of the resource.
- **Success Response**:
- **Code**: 200 OK
- **Content**: "Resource updated successfully"
- **Error Response**:
- **Code**: 500 Internal Server Error
- **Content**: "Error updating resource"
- 4.** Delete a Resource**
- URL: /resources/:resource_id
- **Method:** DELETE
- **Description:** Delete a specific resource.
- **URL Parameters**:
- `resource_id `(string): Identifier of the resource to delete.
- **Success Response**:
- **Code**: 200 OK
- **Content**: "Resource deleted successfully"
- **Error Response**:
- **Code:** 500 Internal Server Error
- **Content:** "Error deleting resource"
## Code Implementation
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const mysql = require('mysql');

const app = express()

const connection = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'advance'
});

connection.connect();

app.use(bodyParser.json());

// CREATE operation
app.post('/', (req, res) => {
  const { user_id, material_name, quantity, availability_status } = req.body;
  const sql = `INSERT INTO resource_sharing (user_id, material_name, quantity, availability_status) VALUES (?, ?, ?, ?)`;
  connection.query(sql, [user_id, material_name, quantity, availability_status], (err, result) => {
    if (err) {
      console.error('Error inserting resource:', err);
      res.status(500).send('Error inserting resource');
    } else {
      console.log('Resource inserted successfully');c
      res.status(201).send('Resource inserted successfully');
    }
  });
});

// READ operation
app.get('/:resource_id', (req, res) => {
  const resourceId = req.params.resource_id;
  const sql = `SELECT * FROM resource_sharing WHERE resource_id = ?`;
  connection.query(sql, [resourceId], (err, result) => {
    if (err) {
      console.error('Error retrieving resource:', err);
      res.status(500).send('Error retrieving resource');
    } else {
      if (result.length === 0) {
        res.status(404).send('Resource not found');
      } else {
        res.json(result[0]);
      }
    }
  });
});

// UPDATE operation
app.put('/:resource_id', (req, res) => {
  const resourceId = req.params.resource_id;
  const { user_id, material_name, quantity, availability_status } = req.body;
  const sql = `UPDATE resource_sharing SET user_id = ?, material_name = ?, quantity = ?, availability_status = ? WHERE resource_id = ?`;
  connection.query(sql, [user_id, material_name, quantity, availability_status, resourceId], (err, result) => {
    if (err) {
      console.error('Error updating resource:', err);
      res.status(500).send('Error updating resource');
    } else {
      console.log('Resource updated successfully');
      res.status(200).send('Resource updated successfully');
    }
  });
});

// DELETE operation
app.delete('/:resource_id', (req, res) => {
  const resourceId = req.params.resource_id;
  const sql = `DELETE FROM resource_sharing WHERE resource_id = ?`;
  connection.query(sql, [resourceId], (err, result) => {
    if (err) {
      console.error('Error deleting resource:', err);
      res.status(500).send('Error deleting resource');
    } else {
      console.log('Resource deleted successfully');
      res.status(200).send('Resource deleted successfully');
    }
  });
});

## Error Handling

In case of errors, appropriate HTTP status codes and error messages are returned to the client to indicate the nature of the problem.
