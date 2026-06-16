# Task Management and Data Pipeline System
A comprehensive task management system and data pipeline simulator, showcasing a blend of programming languages, frameworks, and libraries to demonstrate enterprise-level software development.

## Project Description
This project encompasses two primary components: a Task Management System and a Data Pipeline Simulator. The Task Management System is a Java-based application that utilizes object-oriented programming principles, concurrency structures, and advanced Java features to manage tasks with varying priorities and statuses. The Data Pipeline Simulator, written in Python, generates mock sales data, aggregates metrics, and outputs the results, simulating a real-world data extraction, transformation, and loading (ETL) pipeline. Additionally, a Node.js server provides a RESTful API for user management, demonstrating a complete web API server with in-memory storage and error handling.

## Tech Stack
* **Programming Languages:** Java, Python, C, C++, JavaScript
* **Frameworks and Libraries:** Java Util, Java Time, Python Logging, Python Dataclasses, Node.js HTTP, Node.js URL
* **Tools and Formats:** JSON, CSV, Markdown

## Directory Structure
```markdown
.
├── TaskManagementSystem.java
├── StringProcessor.cpp
├── data_pipeline.py
├── file_io.c
├── main.c
├── item.h
├── server.js
├── .gitignore
├── inventory.h
├── file_io.h
├── Makefile
├── utils.c
├── utils.h
├── item.c
└── inventory.c
```

## Installation and Startup
1. Clone the repository using `git clone`.
2. Navigate to the project directory.
3. Compile the C and C++ files using `make` or a compatible compiler.
4. Run the Java Task Management System using `java TaskManagementSystem`.
5. Run the Python Data Pipeline Simulator using `python data_pipeline.py`.
6. Start the Node.js server using `node server.js`.

## Usage and API Examples
### Task Management System
* Create a new task: `Task task = new Task(1, "Example Task", "This is an example task", TaskPriority.MEDIUM);`
* Update task status: `task.setStatus(TaskStatus.IN_PROGRESS);`
* Print task details: `System.out.println(task.toString());`

### Data Pipeline Simulator
* Generate mock sales data: `DataPipeline pipeline = new DataPipeline(); pipeline.generate_data();`
* Process and aggregate data: `pipeline.process_data();`

### Node.js Server
* Get all users: `GET /users`
* Get user by ID: `GET /users/:id`
* Create new user: `POST /users` with JSON payload `{ "name": "John Doe", "role": "Developer" }`

## Contributing
Contributions are welcome and encouraged. Please submit pull requests with clear and concise commit messages. Ensure that all code changes are properly tested and documented.

## Licensing
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.