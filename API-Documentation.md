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

