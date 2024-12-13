# Using Ethereum #

There are many options for what kind of blockchain network we could’ve implemented for this project. Ultimately, we decided to go with Ethereum for a couple of factors, mainly how well established and documented the infostructure for these networks are. This ended up becoming extremely beneficial down the road as getting our own private network set up was very challenging and we probably wouldn’t have been able to do it if it weren’t for very helpful documentation and a large network of other developers who ran into the same challenges we did. 

Another huge benefit for using Ethereum was its compatibility and support with smart contracts. Other network types to support smart contracts, and some are faster and more efficient, but Ethereum is by far the most developer friendly and the best supported option. Smart contracts are crucial to the structure of our blockchain data storage, so choosing a network type that supports these so well was very important to us. 

# Public or Private Network # 

One of the biggest decisions we had to make was weather we were going to go with a public or private network. Initially we were planning on deploying our smart contract to the public Ethereum network as Google’s blockchain node engine fully supports public Ethereum nodes. This would mean we could create our own nodes to have extremely easy access to the Ethereum network making deploying and managing our contract very easy. On paper this seemed like a no brainer as it would allow Google cloud to do most of the heavy lifting for us since none of us have really worked with blockchain technology for us. However, this ease of use would come with a rather large cost coming in the form of gas fees. 

Gas fees are small fees that need to be paid with any sort of interaction with the public Ethereum network. Initially we estimated these gas fees to be relatively low to the point where we’d be paying less than a dollar for each transaction, however as we moved through development on the project two major things happened that increased our gas prices.

First, Ethereum saw a price increase. Throughout the last few months Ethereum has been going up in price and since gas fees are paid in Ethereum this means our gas prices were going to be higher than our initial estimates.

Second, we decided we needed to store more information in the smart contract on the blockchain. Gas prices are directly tied to how much data is transferred for each method call on the smart contract. Initially we were just planning on storing a userID and a ticketID as a key-value pair within the smart contract, however as the project progressed, we realized we were going to need to store some more information on the blockchain. This is because if we went with our initial method, we’d need to have some off chain database that relates a ticketID to all that tickets attributes, like eventID and seatID. We also decided that is very important for users to be able to hold more than one ticket at a time as usually students hold tickets to multiple games at once. 

This may all seem like it private networks are a great solution to this problem. However, there is a big problem with private networks, ease of use. This issue comes from the fact that none of our members have experience with this kind of technology. We didn’t know how complicated setting up a private Ethereum network was when we started to attempt is but after running into roadblock after roadblock, we made the decision that this part of the project would not be done in time for our MVP demonstration. We hope to get this feature up and running by the time the final version comes out but as of right now this portion of the project is being put on hold while we address getting the rest of it working.
So, we can’t use a private network, and we can’t use a public one either, what are our other options? The most straightforward answer to that question is using the Sepolia test network for Ethereum. This sub-network mimics the Ethereum public network almost exactly however the key difference is that Ethereum on this network is worth basically nothing so gas prices are much cheaper to the point where it’s very manageable for us to deploy our contract and call some basic methods on it for testing and demonstration purposes.

# Steps for Creating the Network #

For us to use the Sepolia network in our project we need to accomplish 3 things
1. Deploy a node using google cloud
2. Deploy a smart contract to the network
3. Create an interface to call methods defined by that contract.


## Deploying a Node ##

Google Cloud offers two ways to deploy nodes, the first of which is a manual way that allows users to easily create nodes on the Google Cloud website. The second is to do it through an API request. We opted for using an API request, this is because when doing it on their website the future clients needs to know a lot of information about blockchain to fill in the required fields for the node parameters. The way we have it set up now all a future clients would need to do is run a script and the node would be created automatically.

The script in question can be found in [`backend/blockchain/nodeSetup.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/backend/blockchain/nodeSetup.js). The script begins by setting up some imports which I won’t go into detail explaining, but immediately after you will see the line:

```javascript
const accessToken = execSync('gcloud auth print-access-token').toString().trim();
```

This line is incredibly important and will be used in future code in this section. What it does is executes a child process asking for a Google Cloud access token. This access token is what allows us to make requests to the API locally and it gives the added benefit of a lot of extra security. Since this uses the gcloud command, whoever runs this code will have their google cloud account validated to make sure they have permission on our project. That means if someone were to run this code from outside our project network they would be denied access to the API and wouldn’t be able to create unwanted nodes either maliciously or accidentally. 

The next important piece of this script is asking the future clients how many nodes they would like to create. Since these are still private nodes they only handle transaction requests coming from our project, meaning the only real reason to increase the node count is if there is reason to believe there will be a high amount of ticket transactions coming through. For our MVP only one node is necessary since very few transactions will be made during testing.

We then create the API request itself, structured as follows:

```javascript
const request_data = {
      blockchainType: "ETHEREUM",
      privateServiceConnectEnabled: false,
      ethereumDetails: {
        consensusClient: "LIGHTHOUSE",
        executionClient: "GETH",
        apiEnableAdmin: false,
        apiEnableDebug: false,
        network: "TESTNET_SEPOLIA”
        nodeType: "full"
      },
      labels: {
        environment: "development"
      },
    }

```

As you can see this specifies the type of blockchain as Ethereum, which as described above was the best option for our project. Next we set ```“privateServiceConnectEnabled”``` to false, which allows the node to have public endpoints. These endpoints still require secure API keys to access so the node still isn’t necessarily a public node.It also describes lighthouse and geth (go-ethereum) for consensus and execution clients. The decision to go with these over other options was relatively straightforward as not only are they recommended by Google, but they are also the most widely used and well documented options. The last important aspect is the network field which we designate to Sepolia for the reasons described above.

After this API request is formulated, it is sent to the URL with the access token we obtained as a header and the node is created. It’s worth noting that the node takes about 30 minutes to actually be created which really isn’t too bad but where the problem lies is the time it takes to sync with the network. The node can take a good 10-12 hours to fully sync with the rest of the Sepolia network and there really isn’t anything we can do to speed that process up. During this syncing time most requests to interact with the network either wont behave as intended or will be outright denied. That’s why it’s important for this script to be thought of separately from the rest of the projects codebase as it needs ran well ahead of time for the project to function at all.

## Deploying the smart contract ##

Now that we have our node set up we can deploy a smart contract to the network. Once again we have some options as to how we can go about this, we can either deploy it through a third party like metamask or we can go through the node(s) we have created and deploy it that way. Once again we opted for the option that is a little more complicated, but a lot easier on the future clients, that being deploying through our node.

The code for this can be fround in [`backend/blockchain/deployContract.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/backend/blockchain/deployContract.js) and is relatively straightforward. The main thing to highlight is that the user is actually prompted for the API key here. This decision was reluctantly made because the google cloud API doesn’t offer any way to fetch an API key without jumping through a lot of hoops, and hardcoding an API key in code is never a good idea so this was the best option. It is easy for a future client to obtain an API key however, they can very easily find it on the Google Cloud console and either write it down or store it in another secure place as it never changes.

Next, a node is connected to through its `web3` endpoint and the connection is verified via this block of code:

```javascript
const web3 = new Web3(new Web3.providers.HttpProvider(`https://${endpoint}?key=${key}`));

web3.eth.net.isListening()
  .then(() => console.log('Connected to Ethereum node'))
  .catch(e => console.error('Connection failed', e));
```

The contract is then compiled through the `solc JS` extension and the contract’s ABI and bytecode are extracted. These 2 components of the contract are what gets sent to the Ethereum network to describe how the contract works. They are also saved in `contractABI.json` and `contractBytecode.txt` as other the node interface code will need them to operate.

From here these are used to send a web3 request to our node to deploy the contract. It’s worth noting that a Ethereum wallet registered on the Sepolia network is required for this step as that is where gas fees will be taken from. Web3 request then returns the contract’s address which is stored to be used in the node interface.

## Node Interface ##

The final and most important part of our blockchain code is the interface to interact with the smart contract in other parts of the codebase. This interface can be found in [`backend/blockchain/nodeInterface.js`](https://github.com/lpep64/Blockchain-Ticketing/blob/main/backend/blockchain/nodeInterface.js).

This is the most complex aspect of the blockchain part of our codebase, so I’ll break it down step by step.
Much of the code before the ```callWithFailover``` is responsible for setting up parameters to facilitate calling methods on our smart contract. Things like API keys, wallet information for the wallet paying gas for transactions, and getting the endpoints of our node in the cloud. The most important segment in this portion of the code is the following lines
```javascript
let web3Nodes = [];
for(let i = 0; i< nodeCount; i++){
    const connection = new Web3(new Web3.providers.HttpProvider(`https://${endpoints[i]}?key=${key}`));
    web3Nodes.push(connection);
}
```
These lines establish a connection with the node that remains open throughout the whole time the backend of our app is running. This is because these connections are made through Web3 objects that are initiated outside of any function in this file, meaning their lifetime lasts if this file is being referenced by another file that is still active. Since our ```index.js``` file in our backend references this file, these connections are maintained if our backend server is up and running. This greatly improves the speed at which our backend serves API requests since we don’t need to reestablish a connection to the node every time. 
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
We begin here by calling the given method on the smart contract instance we created earlier in the file; you can think of this instance as a local copy of the smart contract that gets updated whenever the actual smart contract changes. However, when we update this local copy, we need to spend gas to update the actual contract on the blockchain.  
 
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
