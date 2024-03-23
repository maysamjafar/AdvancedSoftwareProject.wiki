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

## Error Handling

In case of errors, appropriate HTTP status codes and error messages are returned to the client to indicate the nature of the problem.
