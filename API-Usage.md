## API Endpoints and Their Usage

### GET /api/tasks

- **Description**: Retrieves the mock results associated with a Job ID
- **Usage**: Send a GET request to this endpoint to retrieve mock results.
- **Parameter**: `{joId}` - Specifies the Job ID used to fetch mock results.
- **Response**: A JSON array containing the mock results.

### Sample Request
<img src="https://res.cloudinary.com/xxsavage/image/upload/v1710905950/microservices-api/2024-03-20_04-38.png">

### Sample Response
<img src="https://res.cloudinary.com/xxsavage/image/upload/v1710906010/microservices-api/2024-03-20_04-39.png">

### POST /api/tasks

- **Description**: Creates a new task, adds a mock result action to a queue for asynchronous processing, returns a Job ID, and stores the Job in a database.
- **Usage**: Send a POST request to this endpoint with the necessary input data to create a new task.
- **Input**: The request body should contain the necessary data to create a new task.
- **Response**: If successful, returns a successful JSON response.

### Sample Request
<img src="https://res.cloudinary.com/xxsavage/image/upload/v1710906258/microservices-api/2024-03-20_04-43.png">

### Sample Response
<img src="https://res.cloudinary.com/xxsavage/image/upload/v1710906265/microservices-api/2024-03-20_04-44.png">