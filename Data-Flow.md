```mermaid
flowchart TB
    subgraph UI ["User Interface"]
        Student["Student
        - UConn Email/NetID
        - Password
        - Student Status"]
        AdminUI["Admin Interface
        - Event Creation
        - Ticket Allocation
        - Access Control"]
    end

    subgraph Processing ["Application Layer"]
        Auth["Authentication Service (with Duo Mobile)
        - Verifies UConn Credentials (NetID and Password)
        - Checks Student Status
        - Session Management"]
        
        TicketService["Ticket Management Service
        - Generates Ticket IDs
        - Hashes Student Data
        - Validates Eligibility
        - Processes Transfers"]
    end

    subgraph BlockchainStorage ["Blockchain Storage"]
        SmartContract["Smart Contract Data
        - Hashed NetID
        - Ticket ID
        - Event ID
        - Seating Information"]
    end

    subgraph Database ["Off-Chain Database"]
        Users["Users Table
        - NetID (PK)
        - Privilege Level
        - Point Total"]
        
        Events["Events Table
        - Event ID (PK)
        - Event Name
        - Event Date
        - Total Tickets
        - Event Location
        - Tickets Open Date
"]
    end

    %% Student flows
    Student -->|"(1) Login with NetID + Password"| Auth
    Auth -->|"(2) Verify credentials"| Users
    Student -->|"(3) Request ticket for event"| TicketService
    
    %% Ticket processing
    TicketService -->|"(4) Store ticket data:
    - Hashed ID
    - Ticket details"| SmartContract
    
    TicketService -->|"(5) Store transaction data:
    - Ticket Request
    - NetID Reference"| Users
    
    %% Event data flow
    AdminUI -->|"Create/manage events"| Events
    TicketService -->|"Check ticket availability"| Events
    
    %% Verification flow
    Student -->|"(6) Present ticket"| TicketService
    TicketService -->|"(7) Verify student identity"| SmartContract
    TicketService -->|"(8) Confirm event details"| Events
    
    classDef storage fill:#f9f,stroke:#333
    class SmartContract,Users,Events storage
```

# Analysis of the Data Flow in the Blockchain-Based Ticketing System

This system's goal is to prevent black market ticket sales, ensure equitable access to event tickets, and maintain the privacy of student and event information. It integrates blockchain storage, an off-chain database, and a robust processing layer to achieve these goals while offering a seamless user experience through a well-defined User Interface (UI).


## **Overview of the System**

The data flow within this system is designed around four key components:

1. **User Interface (UI):** Provides an interaction point for students and administrators.
2. **Processing Layer (Application Layer):** Manages authentication, ticketing operations, and data processing.
3. **Blockchain Storage:** Records immutable ticket-related data, ensuring security and transparency.
4. **Off-Chain Database:** Stores non-critical but essential student and event information securely in hashed form.

The collaboration of these components ensures a balance of security, scalability, and efficiency.


## **Data Flow Description**

### **1. Login and Authentication Process**

The first interaction occurs when a student accesses the system to log in. The flow proceeds as follows:

1. **Input:**  
   - The student enters their NetID and password into the system.
   
2. **Authentication Service:**  
   - The system forwards these credentials to the Authentication Service.
   - The Authentication Service communicates with the off-chain database to verify the student's credentials.
   - A Duo Mobile integration provides two-factor authentication to add an extra layer of security.

3. **Verification:**  
   - The service checks the hashed NetID against the stored database records.
   - Upon successful validation, the Authentication Service confirms the student’s active status.

4. **Output:**  
   - Once authenticated, the system grants the student access to the ticketing interface.

**Purpose:** This flow ensures only verified users with active UConn status can interact with the ticketing system, preventing unauthorized access.


### **2. Ticket Request and Allocation**

Once logged in, the student can request tickets for a desired event. The steps are as follows:

1. **Input:**  
   - The student selects an event from the list displayed on the UI and submits a ticket request.

2. **Ticket Management Service:**  
   - The request is sent to the Ticket Management Service in the application layer.  
   - The service verifies the student’s eligibility to ensure they meet predefined criteria, such as being an active UConn student.

3. **Event Data Verification:**  
   - The Ticket Management Service communicates with the off-chain Event Data database to check ticket availability.  
   - If tickets are available, the service generates a unique Ticket ID.

4. **Blockchain Integration:**  
   - The service hashes the student’s NetID and links it with the Ticket ID, Event ID, and seating information.  
   - This data is stored immutably on the blockchain.

5. **Database Updates:**  
   - Personal details like the student’s hashed NetID and the transaction record are stored in the off-chain Student Information database upon first login.
   - When a ticket is claimed, the total tickets available for the event is decremented by one in the database and vice versa when a ticket is unclaimed.
   - When a ticket is claimed and validated, a student's point total is increased. When one is claimed, not unclaimed, and not validated, their point total is decreased.

**Purpose:** This data flow ensures that ticket allocation is transparent, secure, and fair. The integration of blockchain prevents ticket duplication and unauthorized modifications.


### **3. Event Creation and Management**

The administrator plays a crucial role in setting up events. This process involves the following:

1. **Input:**  
   - The administrator logs into the Admin UI and creates an event by providing details like event name, date/time, venue, and ticket limits.

2. **Event Data Storage:**  
   - The event details are hashed and stored in the off-chain Event Data database.

3. **Output:**  
   - The event becomes visible to students through the UI, allowing them to request tickets.

**Purpose:** The administrator’s ability to manage events ensures that the system remains dynamic, accommodating new events as needed.


### **4. Ticket Validation at Events**

On the day of the event, students present their tickets for validation. The process is as follows:

1. **Input:**  
   - The student presents the ticket, which contains a Ticket ID and associated QR code or identifier.

2. **Ticket Management Service:**  
   - The Ticket Management Service retrieves the Ticket ID from the blockchain and verifies its authenticity.
   - The service cross-references the student’s hashed NetID on the blockchain with data in the off-chain Student Information database to confirm eligibility.

3. **Verification:**  
   - If the ticket is valid and the student’s status is confirmed, the system grants access to the event.

**Purpose:** This validation process prevents fraudulent or unauthorized ticket use, ensuring that only eligible students gain access.


### **5. Data Flow for Secure Transactions**

The system's data flow incorporates security measures at every stage. Key security features include:

1. **Data Hashing:**  
   - Sensitive data, such as NetIDs and personal details, is hashed before storage. This ensures that raw data is not exposed, even if the database or blockchain is accessed.

2. **Blockchain Immutability:**  
   - Ticket-related data is stored on the blockchain to provide a tamper-proof record of transactions. Any changes to this data are traceable.

3. **Privacy Compliance:**  
   - Only essential, hashed data is stored on the blockchain, while more detailed information is securely stored off-chain.

4. **Session Management:**  
   - Active user sessions are monitored and managed to prevent unauthorized access.


## **Why This Data Flow Design Was Chosen**

The chosen design reflects a careful balance between security, efficiency, and user experience:

1. **Scalability:**  
   - Off-chain storage minimizes the cost and complexity of using blockchain for non-critical data.
   - This hybrid system can accommodate large numbers of students and events without performance degradation.

2. **Privacy and Security:**  
   - By hashing sensitive data, the system adheres to privacy standards while ensuring security.
   - Blockchain immutability prevents tampering and supports accountability.

3. **Integration with Existing Systems:**  
   - The use of Duo Mobile and NetID aligns with UConn’s existing authentication infrastructure, providing familiarity and trustworthiness.

4. **Transparency:**  
   - Blockchain technology ensures that ticket transactions are transparent, enabling stakeholders to verify ownership and transfers.

5. **Efficiency:**  
   - Separating critical and non-critical data between blockchain and off-chain storage optimizes system performance.


## **Strengths of the Data Flow**

1. **Reliability:**  
   - The system ensures that only eligible users can access tickets and events.
   - Data integrity is preserved through blockchain’s immutable ledger.

2. **Ease of Use:**  
   - Students and administrators interact with a straightforward UI, backed by a robust processing layer that automates most tasks.

3. **Fair Ticket Distribution:**  
   - Ticket requests are processed securely, reducing opportunities for exploitation or unfair allocation.

4. **Fraud Prevention:**  
   - The verification process prevents ticket duplication and ensures authenticity at event gates.


## **Conclusion**

The data flow in this blockchain-based ticketing system reflects a thoughtful integration of blockchain technology, off-chain databases, and secure processing mechanisms. By leveraging the strengths of each component, the system achieves its goals of preventing black market ticket sales, ensuring equitable access, and maintaining data privacy. This hybrid design provides a scalable, efficient, and secure solution tailored to UConn Athletics, setting a precedent for modern ticketing systems.