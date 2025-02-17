# How Would Dynamic QR Codes Work with the Blockchain?
## 1. Tying the QR Code to the Ticketing Smart Contract
Each QR code should be dynamically linked to an on-chain ticket record, ensuring that:

- The QR code is valid only once.
- The blockchain verifies the ticket owner before granting entry.
- Once scanned, the blockchain marks the ticket as used, preventing double entry.

## 2. Implementation Overview
Here’s how it would work step by step:

### Step 1: Ticket Purchase and Storage on the Blockchain
When a student buys or claims a ticket, the smart contract:
- Mints a new ticket NFT (ERC-721 or ERC-1155) OR updates a mapping to store the user's NetID.
- Stores a unique ticket ID that is associated with their hashed NetID.
```solidity
mapping(bytes32 => uint256) public ticketOwners; // hashedNetID → Ticket ID
mapping(uint256 => bool) public isTicketUsed; // Ticket ID → Redeemed status
```
### Step 2: Generating a Dynamic QR Code
1. When the student accesses their ticket, a one-time-use token is generated off-chain.
2. This token is stored off-chain and linked to their on-chain ticket ID.
3. The QR code encodes
- The ticket ID.
- The temporary token.
- A timestamp.
```python
import hashlib
import time

def generate_qr_code(ticket_id, private_key):
    """Generate a dynamic QR code with a timestamped hash"""
    timestamp = int(time.time())
    raw_data = f"{ticket_id}{timestamp}{private_key}"
    qr_hash = hashlib.sha256(raw_data.encode()).hexdigest()
    return f"https://scanner.com/validate?ticket={ticket_id}&token={qr_hash}&time={timestamp}"
```
### Why include a timestamp?

- Prevents reuse of old QR codes.
- Can expire QR codes after 30 seconds - 1 minute.

### Step 3: Scanning & Verifying the Ticket (Smart Contract Call)
When the event staff scans the QR code:
1. The scanner sends the QR code data to the backend.
2. The backend checks the blockchain:

 - Does the ticket ID exist in the contract?
 - Is the ticket already used?
 - Does the token match what was generated earlier?

3. If valid, the backend calls the smart contract to mark the ticket as used.

```solidity
function validateTicket(bytes32 hashedNetID, uint256 ticketID) public {
    require(ticketOwners[hashedNetID] == ticketID, "Ticket does not match owner");
    require(!isTicketUsed[ticketID], "Ticket has already been used");

    isTicketUsed[ticketID] = true; // Mark ticket as used
}
```
## 3. Blockchain Integration Summary

| **Step**             | **Off-Chain or On-Chain?** | **Purpose**                                      |
|----------------------|--------------------------|--------------------------------------------------|
| Ticket Purchase     | On-Chain (Smart Contract) | Ensures transparency & prevents forgery         |
| QR Code Generation  | Off-Chain                 | Prevents screenshotting and sharing             |
| QR Code Validation  | On-Chain (Smart Contract) | Ensures ticket hasn’t been used before          |
| Mark Ticket as Used | On-Chain (Smart Contract) | Prevents double entry                           |
-------------------------------

# Addressing Potential Concerns
## 1. What if Someone Screenshots the QR Code?
Solution: QR codes expire after 30-60 seconds and require on-chain validation to work.
## 2. Can Someone Modify the QR Code URL?
Solution: The QR code includes a timestamp and a hashed token, making it tamper-proof.
## 3. How Does This Prevent Ticket Scalping?
Solution: Since tickets are linked to NetID hashes, scalpers cannot resell tickets without transferring them on-chain.

# Conclusion
This system ensures that:
- QR codes remain dynamic (preventing screenshots from being reused).
- Tickets are linked to the blockchain, preserving transparency and security.
- The smart contract controls ticket redemption, preventing fraud.

