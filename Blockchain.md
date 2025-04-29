# Using Ethereum #

There are many options for what kind of blockchain network we could’ve implemented for this project. Ultimately, we decided to go with Ethereum for a couple of factors, mainly how well established and documented the infostructure for these networks are.Another huge benefit for using Ethereum was its compatibility and support with smart contracts. Other network types do support smart contracts, and some are faster and more efficient, but Ethereum is by far the most developer friendly and the best supported option. Smart contracts are crucial to the structure of our blockchain data storage, so choosing a network type that supports these so well was very important to us. 


# Ethereum Network Implementation # 

One of the biggest decisions we had to make was whether we were going to go with a public or private network. Initially we were planning on deploying our smart contract to the public Ethereum network as Google’s blockchain node engine fully supports public Ethereum nodes. This would mean we could create our own nodes to have extremely easy access to the Ethereum network making deploying and managing our contract very easy. On paper this seemed like the best decision as it would allow Google cloud to do most of the heavy lifting for us since none of us have really worked with blockchain technology for us. However, this ease of use would come with a rather large cost coming in the form of gas fees. 

Gas fees are small fees that need to be paid with any sort of interaction with the public Ethereum network. Initially we estimated these gas fees to be relatively low to the point where we’d be paying less than a dollar for each transaction, however as we moved through development on the project two major things happened that increased our gas prices.

First, Ethereum saw a price increase. Throughout the last few months Ethereum has been going up in price and since gas fees are paid in Ethereum this means our gas prices were going to be higher than our initial estimates.

Second, we decided we needed to store more information in the smart contract on the blockchain. Gas prices are directly tied to how much data is transferred for each method call on the smart contract. Initially we were just planning on storing a userID and a ticketID as a key-value pair within the smart contract, however as the project progressed, we realized we were going to need to store some more information on the blockchain.

These high gas costs meant that using the public Ethereum network was not feasible for our project. With the high gas costs using a single function in the smart contract (like claiming a ticket) could cost upwards of $10. These costs simply would've been too high to warrant this solution

This left us with a few other options for the blockchain portion of our application
* Using a Ethereum test network like Sepolia
* Creating our own Ethereum network
* Simulating an Ethereum network

Initially we decided to try and use the Sepolia network as it seemed like the most straightforward as we could still use the Google Cloud Blockchain Node Engine to interact with this network. For some background the Sepolia network functions exactly the same as the normal public Ethereum network. The only difference is that the ether on this network (currency that directly transfers to gas) is worth basically nothing as it has been deemed a test network. The problem that arose is that the ether was still not cheap enough to warrant using this solution. The cost per smart contract function call dropped to around 0.50$ which is much better than using the public network but considering we wanted to simulate several ticket drops with hundreds of tickets these costs would still be too high.

In a production environment, the ideal setup would involve deploying a real private Ethereum network to support our application as we would have full control over it and make it as secure as we need it to be. However, for a senior design project with a limited budget, this was not possible. A proper private network requires several machines, either physical or virtual with significant computational resources and management overhead.

This left us with one last solution, simulating a blockchain network, so we deployed a simulated Ethereum network using a tool called Ganache within a Google Cloud VM. Ganache provides a development blockchain (devNet) that mimics the behavior of a real Ethereum network. This setup allows us to build and test our blockchain-based application using the same interfaces and workflows as we would with a real private network.

Importantly, this design makes it easy to swap out the devNet for a real Ethereum network in the future—our backend simply needs to point to a different IP address or RPC endpoint.

## Setting up the Ganache network ##

The Ganache network is hosted in a Google Cloud VM. Exact instructions for deploying the network can be found [here](https://github.com/lpep64/Blockchain-Ticketing/wiki/Ganache-network-instructions). The setup process is very straightforward and didn't require a lot of technical decision making.

There is one portion of the setup process that is worth breaking down, this command:
```bash
nohup ganache -d -p 8545 -h 0.0.0.0  --account="$ACCOUNT_KEY,10000000000000000000000000" > ganache.log 2>&1 &
```
This command is what starts the ganache network inside the VM. The ```nohup``` and ```&``` allow this command to run in the background after the SSH session this command was run in closes.

The ```-p 8545``` flag designates Ganache to listen on port 8545 which is the standard port for all Ethereum related traffic.

```-h 0.0.0.0``` means that Ganahce will accept requests coming from any IP address. This may seem like a security vulnerability but the VM Ganache is running in already has measures set up to only allow approved IP addresses to connect to it, meaning that security is handled elsewhere. 

```--account="$ACCOUNT_KEY,10000000000000000000000000"``` is the most important piece of this command. It designates the Ganache network to be initialized with one account with en extremely high ether balance. This is the account that we will interact with the smart contract through, and giving that account such a high ether balance means that gas prices will not be a concern. When this code is actually ran ```$ACCOUNT_KEY``` is replaced with a real account key that needs to be kept private for security reasons.

After this command is ran and the rest of the [Ganache network setup instructions](https://github.com/lpep64/Blockchain-Ticketing/wiki/Ganache-network-instructions) have been followed, the simulated network is up and running and ready to be interacted with.

## Deploying the smart contract ##

Now that we have our Ganache network set up we can deploy a smart contract to it. The code for this can be found in [`backend/blockchain/deployContract.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/backend/blockchain/deployContract.js) and is relatively straightforward. First the network connected to through its IP address and a  `Web3` endpoint is created. `Web3` is a library that supports blockchain based network traffic, allowing us to send blockchain based requests through NodeJS code. Using `Web3` here allows for very easy interaction with the network on the backend. Here is how that endpoint is created and connection to the network is established:

```javascript
const web3 = new Web3(`http://${networkIP}:8545`)

web3.eth.net.isListening()
  .then(() => console.log('Connected to Ethereum node'))
  .catch(e => console.error('Connection failed', e));
```

The contract is then compiled through the `solc JS` extension and the contract’s ABI and bytecode are extracted. These 2 components of the contract are what gets sent to the Ethereum network to describe how the contract works. They are also saved in `contractABI.json` and `contractBytecode.txt` as other the node interface code will need them to operate.

From here these are used to send a `Web3` request to our node to deploy the contract through the following code:
```javascript
async function deployContract() {
    const deployTx = contract.deploy({
      data: bytecode,
    });
  
    const gas = await deployTx.estimateGas({ from: account });
    const gasPrice = await web3.eth.getGasPrice();
  
    const tx = {
      from: account,
      to: null,
      data: deployTx.encodeABI(),
      gas,
      gasPrice,
    };

    const signedTx = await web3.eth.accounts.signTransaction(tx, accountKey);
    const receipt = await web3.eth.sendSignedTransaction(signedTx.rawTransaction);
    console.log('Contract deployed at address:', receipt.contractAddress);
    address = receipt.contractAddress
}
```
This function generates a transaction where the contract is deployed to the network. It then asks the account on the Ganache network to sign that transaction, signaling that it will pay the gas fees associated with this transaction. Finally that signed transaction is sent to the network, updating the state of the blockchain and deploying the contract.

## Node Interface ##

The final and most important part of our blockchain code is the interface to interact with the smart contract in other parts of the codebase. This interface can be found in [`backend/blockchain/nodeInterface.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/backend/blockchain/nodeInterface.js).

This is the most complex aspect of the blockchain part of our codebase, so I’ll break it down step by step.
Much of the code before the ```callWithFailover``` is responsible for setting up parameters to facilitate calling methods on our smart contract. Things like API keys, wallet information for paying gas for transactions, and getting the endpoints of our node in the cloud. The most important segment in this portion of the code is the following lines
```javascript
let web3Nodes = [];
for(let i = 0; i< nodeCount; i++){
    const connection = new Web3(new Web3.providers.HttpProvider(`https://${endpoints[i]}?key=${key}`));
    web3Nodes.push(connection);
}
```
These lines establish a connection with the node that remains open throughout the whole time the backend of our app is running. This is because these connections are made through Web3 objects that are initiated outside of any function in this file, meaning the exists a long as this file is being referenced by another file that is still active. Since our ```index.js``` file in our backend references this file, these connections are maintained if our backend server is up and running. This greatly improves the speed at which our backend serves API requests since we don’t need to reestablish a connection to the node every time. 
### callWithFailOver ###
This function serves the purpose of giving the rest of our codebase the opportunity to interact with our smart contract on the blockchain. You can use this function to call any available method on the smart contract, for example if I want to call the ```generateTicket()``` method defined by the smart contract I’d use:
```javascript
callWithFailover('generateTicket', hashedNetID, eventID, seatInfo);
```
The function is designed in a way where it can handle being connected to a variable number of nodes meaning we could scale up to as many blockchain nodes as we want, and this would still work fine. This function is also designed with fail over in mind, which means if it attempts to connect to a node and that node is unresponsive or busy instead of throwing an error it moves on to the next available node. This will be very beneficial during times of high traffic when our nodes become busy handling other transactions. 
The way the function calls methods on the smart contract is through the following lines of code,
```javascript
const result = await ticketContracts[i].methods[methodName](...args).call();
const tx = ticketContracts[i].methods[methodName](...args).encodeABI();
const gas = await ticketContracts[i].methods[methodName](...args).estimateGas({ from: senderAccount });
const gasPrice = await web3Nodes[i].eth.getGasPrice();
const txData = {
     from: senderAccount,
     to: contractAddress,
     data: tx,
     gas: gas,
     gasPrice: gasPrice
};
const signedTx = await web3Nodes[i].eth.accounts.signTransaction(txData, accountKey);
const receipt = await web3Nodes[i].eth.sendSignedTransaction(signedTx.rawTransaction);
```
We begin here by calling the given method on the smart contract instance we created earlier in the file. You can think of this instance as a local copy of the smart contract that gets updated whenever the actual smart contract changes. However, when we update this local copy, we need to spend gas to update the actual contract on the blockchain.  
 
So, we update the local copy and then using the ```encodeABI()``` and ```estimateGas();``` methods we prepare to update the contract on the blockchain. We then do that by signing the transaction through the ```signTransaction()```method which authorizes that we do indeed want to make this transaction. Finally the transaction is sent through the ``` sendSignedTransaction()```method which pushes our local contract instance to the blockchain and updates the real contract. The blockchain network then verifies this transaction and we are sent a receipt if it all goes through.

### Blockchain API ###
Finally we need to set up a way for the frontend to use the ```callWithFailOver``` function, which we do through an API in our [`index.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/index.js) file. Right now the backend only supports 2 API calls to the blockchain, ``` /api/generate-ticket``` and ``` /api/transfer-ticket```. These API’s are very simple, they assume the API will be called with JSON data containing arguments for the method they are referring to. So, ``` /api/generate-ticket``` expects a netID, a eventID, and a seatInfo field in the request. They then unpack those fields and call the ``` callWithFailOver``` function to complete the request. 

In the front end these requests are made with simple axios post requests. An example can be found in [`vue-app/src/components/ GenerateTicket.vue`]( https://github.com/lpep64/Blockchain-Ticketing/blob/main/vue-app/src/components/GenerateTicket.vue).
```javascript
const response = await axios.post('/api/generate-ticket', {
        netID: netid.value,
        eventID: eventid.value,
        seatInfo: seatid.value
    });
```
As you can see calling the API is as simple as sending a post request with some JSON data obtained from environmental variables.