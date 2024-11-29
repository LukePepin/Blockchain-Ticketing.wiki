# Backend for Blockchain Ticketing System

---

## **1. Controllers**

### **1.1 Ticket Controller (`ticketController.js`)**
The `ticketController.js` handles ticket-related operations, ensuring secure ticket creation, validation, and transfers.

#### **Key Functions:**
- **Request Ticket:**  
  Accepts requests for event tickets. Validates student eligibility and available tickets, then generates a new ticket.
  
- **Blockchain Integration:**  
  Stores ticket details (e.g., hashed identifiers) on the blockchain, ensuring data security and integrity.

- **Validation:**  
  Confirms ticket authenticity during event entry by comparing blockchain data with the off-chain database.

---

### **1.2 Student Controller (`studentController.js`)**
The `studentController.js` manages student data, including creation, retrieval, and updates.

#### **Key Functions:**
- **Add Student:**  
  Adds a new student to the database with details like `netID`, `fullName`, and `status`.  
  Example Response:  
  ```json
  { "message": "Student added successfully" }
  ```

- **Get Student:**  
  Retrieves a student by `netID`. If the student does not exist, a 404 response is returned.

- **Update Student:**  
  Updates a student’s record by `netID`. Returns the updated student data on success.

---

## **2. Models**

Models define the structure of the MongoDB database collections. Below are the schemas for events and students.

### **2.1 Event Model**
The `Event` model represents event details.

#### **Schema:**
- `eventID`: Unique identifier for the event.  
- `eventName`: Name of the event.  
- `dateTime`: Date and time of the event.  
- `venue`: Location of the event.  
- `totalTickets`: Total number of tickets.  
- `availableTickets`: Tickets still available.

### **2.2 Student Model**
The `Student` model represents student information.

#### **Schema:**
- `netID`: Unique student identifier.  
- `fullName`: Student’s full name.  
- `peopleSoftID`: University-issued ID.  
- `email`: Email address.  
- `status`: Current status (e.g., "Active").

---

## **3. Routes**
The routes directory defines the API endpoints and maps them to their corresponding controller functions.

### **Ticket Routes:**  
- **`POST /api/tickets/request`**: Handles ticket requests by calling the `requestTicket` function in `ticketController.js`.  
- **`POST /api/tickets/validate`**: Verifies ticket authenticity for event entry.

### **Student Routes:**  
- **`POST /api/students`**: Adds a new student by calling the `addStudent` function in `studentController.js`.  
- **`GET /api/students/:netID`**: Fetches student data by `netID`.  
- **`PUT /api/students/:netID`**: Updates student data by `netID`.

#### **Purpose:**
Routes serve as the entry point for API requests, ensuring a clean and organized interface for external clients.

---

## **4. Additional Files**

### **3.1 `config.js`**
The `config.js` file centralizes configuration variables, including database credentials and environment-specific settings.

#### **Key Variables:**
- `MONGO_URI`: Connection string for MongoDB.  
- `SECRET_KEY`: Secret key for session and token security.  

#### **Purpose:**
This file abstracts sensitive information, making it easier to manage and secure.

### **3.2 `db.js`**
The `db.js` file sets up the database connection and provides utilities for accessing and modifying data. It abstracts database queries to maintain separation of concerns and simplify code across the application.

#### **Key Features:**
- **Database Initialization:**  
  Configures a connection to the MongoDB database, using credentials from `config.js`.

- **Error Handling:**  
  Logs connection errors and retries to ensure stable application performance.

### **3.3 `server.js`**
The `server.js` file is the primary entry point for the backend application. It initializes the server, configures middleware, and binds routes.

#### **Key Features:**
- **Express Setup:**  
  Configures Express.js with middleware for request parsing and error handling.  

- **Route Integration:**  
  Imports and registers ticket and student routes.  

- **Server Initialization:**  
  Starts the server and logs the port it is running on.  

#### **Purpose:**
`server.js` acts as the orchestrator, tying together all backend components into a functional API.

---

## **Conclusion**

This backend structure emphasizes modularity and security. Controllers manage application logic, while models enforce data consistency. Together, these components provide a robust system for handling ticketing and student management with blockchain integration.