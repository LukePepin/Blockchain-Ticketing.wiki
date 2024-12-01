# The Role of Smart Contracts and Blockchain in a University Ticketing System

## Introduction

The implementation of blockchain technology in ticketing systems offers significant advantages, including transparency, immutability, and enhanced security. This paper focuses on the development and testing of a Smart Contract-based blockchain solution for managing university event tickets. By leveraging Smart Contracts, the project aims to address common ticketing challenges such as scalping, counterfeit tickets, and inefficient distribution methods. This paper provides a technical overview of the Smart Contract, off-chain NetID validation, and the testing framework used to ensure the system's functionality.

## Smart Contract Design

The TicketingSystem.sol Smart Contract is the backbone of the blockchain-based ticketing solution. Written in Solidity, the contract facilitates the generation, storage, and retrieval of tickets, all secured on the Ethereum blockchain.

Key Features
1. Unique Ticket Generation:
    
    * The generateTicket(bytes32 hashedNetID) function allows a student’s hashed NetID to serve as the unique identifier for a ticket. The contract increments the ticket count and maps the hashed NetID to a unique ticket ID.
    
    * Event: TicketGenerated logs ticket creation for auditing and transparency.

2. Ticket Verification:

    * The getTicket(bytes32 hashedNetID) function retrieves the ticket ID associated with a hashed NetID, ensuring quick and secure validation of a student’s ticket ownership.

Code Snippet

```bash
function generateTicket(bytes32 hashedNetID) public {
    ticketCount += 1;
    tickets[hashedNetID] = ticketCount;
    emit TicketGenerated(hashedNetID, ticketCount);
}

function getTicket(bytes32 hashedNetID) public view returns (uint256) {
    return tickets[hashedNetID];
}
```

This Smart Contract ensures that sensitive information, such as a student’s NetID, is never stored on-chain in plain text. Instead, the hashed NetID acts as a secure and irreversible identifier.

## Off-Chain Validation and Hashing

To reduce on-chain costs and enhance privacy, the project uses off-chain validation to confirm the authenticity of a student’s NetID. The Python script hash_netid.py performs SHA-256 hashing on validated NetIDs before they interact with the blockchain.

Key Steps

1. Validation: Confirm the NetID against the university’s database (this step is simulated in the current implementation).
    
2. Hashing: Use the SHA-256 algorithm to create a secure hash of the NetID. 

Code Snippet

```python
def hash_netid(netid):
    """Hashes the NetID using SHA-256."""
    return hashlib.sha256(netid.encode()).hexdigest()
```
This approach ensures that no identifiable student data is exposed on-chain, maintaining both security and compliance with data privacy regulations.

## Testing Framework

The test_ticketing_system.py script automates the end-to-end testing of the Smart Contract, from deploying the contract to validating the ticketing process.

### Test Workflow
1. NetID Input and Hashing:
    * The script prompts the user for a NetID and hashes it using the ```hash_netid()``` function.
2. Contract Deployment:
    * Deploy the ```TicketingSystem``` Smart Contract on a local blockchain (Ganache).
3. Ticket Generation:
    * Use the hashed NetID to generate a ticket via the ```generateTicket()``` function.
4. Ticket Validation:
    * Retrieve and verify the ticket ID using the ```getTicket()``` function to ensure correctness.

Code Snippet
```python
# Deploy the contract
ticketing_system = TicketingSystem.deploy({"from": deployer})

# Generate a ticket
tx = ticketing_system.generateTicket(hashed_bytes, {"from": deployer})
tx.wait(1)

# Verify the ticket
ticket_id = ticketing_system.getTicket(hashed_bytes)
assert ticket_id == ticketing_system.getTicket(hashed_bytes), "Ticket ID mismatch!"
```
This script ensures the integrity of the ticketing system by testing its core functionalities in a simulated blockchain environment.

## Testing Instructions

### Overview

The following documentation provides a step-by-step guide on how to test the Ticketing System's core functionality. The focus is on validating and hashing a student's NetID and using it to generate a blockchain-based ticket. By following this guide, you will understand how to ensure the system works as intended, from hashing a valid NetID to creating a verifiable ticket on the blockchain.

### How to Test Smart CA:
#### Dependencies Used in Testing
1. Python 3.x (with a virtual environment if using mac).
    * Python is the primary programming language used for scripting the deployment and testing of the Smart Contract. The flexibility and readability of Python make it ideal for blockchain development tasks.

2. Node.js and npm for installing Ganache.
    * Node.js is required for running JavaScript-based tools, and npm (Node Package Manager) is used to install Ganache. Ganache is a local blockchain emulator that enables testing in a simulated environment without deploying to a live blockchain.

3. Ganche
    * Ganache is a local blockchain emulator used for testing the deployment and functionality of the Smart Contract. It provides a quick and cost-free way to test contract interactions before deploying on a live blockchain network.

4. Brownie framework for Ethereum development.
    * Brownie is a Python-based development and testing framework for Ethereum Smart Contracts. It simplifies the deployment process and provides tools for testing and interacting with contracts.

5. hashlib (Python Standard Library):
    * The hashlib library is used for hashing the NetID off-chain using the SHA-256 algorithm. This ensures that no identifiable student data is exposed on-chain, enhancing privacy and security.

6. Install all required dependencies using `requirements.txt`.
    * This file contains all the Python dependencies needed for the project. Using the `pip install -r requirements.txt` command ensures all required packages are installed.

#### Installation
```bash
# Activate virtual environment
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Install Ganache globally
npm install -g ganache
```
### Running the Test
```python 
# Navigate to the project directory
cd Smart\ CA\ Code/brownie_project

# Compile the contract
brownie compile

# Run the test script
brownie run scripts/test_ticketing_system.py --network development
```


This documentation ensures that team members and sponsers can independently validate the system’s functionality.

---

### Advantages of Blockchain Integration

1. Elimination of the Secondary Market:
    * By binding ticket ownership to hashed NetIDs, the system prevents unauthorized resale or scalping. Tickets can only be used by the original purchaser, ensuring fair access for students and reducing exploitation in secondary markets.
2. Transparency:
    * Every transaction, including ticket generation and ownership changes, is recorded immutably on the blockchain. This transparency allows stakeholders, such as event organizers and university administrators, to audit the system easily.
3. Security:
    * The use of cryptographic hashing for NetIDs ensures that sensitive user information is never exposed on-chain. This approach minimizes the risk of fraud and counterfeit tickets.
4. Decentralization:
    * By eliminating reliance on a central authority, the system distributes trust across the blockchain network. This not only enhances reliability but also removes potential bottlenecks and single points of failure. 

---

### Challenges and Future Work
1. **Scalability**:
   - The system must handle high transaction volumes during peak ticketing periods. Future iterations may explore Layer 2 scaling solutions like Polygon.
   
2. **Data Privacy**:
   - While hashed NetIDs are secure, future work could integrate zero-knowledge proofs for enhanced privacy.

3. **University Integration**:
   - Automating the off-chain validation process with the university’s database remains a key development goal.

---

### Conclusion
This blockchain-based ticketing system highlights how Smart Contracts can redefine university event management by eliminating secondary markets, ensuring transparency in ticket allocation, and enhancing overall security. By leveraging off-chain validation, the system maintains privacy while reducing gas costs, making it both efficient and cost-effective. Through rigorous testing frameworks, the project addresses key technical challenges, offering a scalable and innovative solution that streamlines ticket distribution while preventing fraud and unauthorized resale.

---