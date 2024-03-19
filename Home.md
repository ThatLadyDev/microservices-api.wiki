## About This Application

### API Functionality

**POST Endpoint**

1. Endpoint to receive POST requests containing a text and a list of tasks (array format).
2. Validate the received text against a predefined maximum length.
3. Validate the tasks against a specific set of task enums (available tasks: `call_reason`, `call_actions`, `satisfaction`, `call_segments`, `summary`).
4. On successful validation, add a mock result action to a queue and return a Job ID.
5. Store the Job in a database (model is composed of an uuid and timestamps).

**Asynchronous Task Processing**

1. Develop an action to provide a mock result for each task.
2. This action should be processed asynchronously.

**GET Endpoint**

1. Implement a GET route to retrieve the mock results.
2. This route should accept a Job ID and return the corresponding mock results.

### Application Requirements

**Test-Driven Development**

1. Employ TDD methodologies throughout the development.
2. Use Pest for writing and running tests.
3. Ensure comprehensive test coverage for all functionalities.

**Docker Integration via Laravel Sail**

1. Ensure the application is containerized and can be run using Docker.
2. Utilize Laravel Sail for easy Docker management.
3. Include Swoole within the Docker setup for Octane.