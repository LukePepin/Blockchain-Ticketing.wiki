## Overview

This documentation provides a step-by-step guide on how to test the Ticketing System's core functionality. The focus is on validating and hashing a student's NetID and using it to generate a blockchain-based ticket. By following this guide, you will understand how to ensure the system works as intended, from hashing a valid NetID to creating a verifiable ticket on the blockchain.

## Prerequisites

Before running the tests, ensure the following prerequisites are met:

1. **Python Virtual Environment:** Python 3.x must be installed, and a virtual environment should be set up for managing dependencies.
2. **Node.js and npm:** Required for installing Ganache, a local blockchain emulator.
3. **Brownie:** A Python-based framework for Ethereum smart contract development.
4. **Dependencies:** All necessary Python and Node.js packages should be installed.

## Installs

To set up the environment for testing, follow these steps:

```bash
# Activate the Python virtual environment (macOS/Linux)
source venv/bin/activate

# Install all required Python dependencies:
pip install -r requirements.txt

# Install Ganache globally using npm:
npm install -g ganache
```

Make sure all installations complete successfully before proceeding.

## Instructions to Run the Test
Navigate to the project directory containing the smart contract code and scripts. Then follow these steps:
```bash
# Navigate to the Smart CA Code directory:
cd Smart\ CA\ Code/brownie_project

# Compile the smart contract to ensure it's up-to-date:
brownie compile

# Run the test script to validate, hash, and generate a ticket:
brownie run scripts/test_ticketing_system.py --network development
```








For any questions or further information, please contact:
- Matt Foley: [SEAN.M.FOLEY@UCONN.EDU](mailto:SEAN.M.FOLEY@UCONN.EDU)
- Mohamad Hamadi: [MOHAMAD_ALI.HAMADI@UCONN.EDU](mailto:MOHAMAD_ALI.HAMADI@UCONN.EDU)
- Makenzie Jones: [MAKENZIE.E.JONES@UCONN.EDU](mailto:MAKENZIE.E.JONES@UCONN.EDU)
- Luke Pepin: [LUKE.PEPIN@UCONN.EDU](mailto:LUKE.PEPIN@UCONN.EDU)
- Tyler Wang: [TYLER.WANG@UCONN.EDU](mailto:TYLER.WANG@UCONN.EDU)