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

### Steps for Creating the Network ###

For us to use the Sepolia network in our project we need to accomplish 3 things
1. Deploy a node using google cloud
2. Deploy a smart contract to the network
3. Create an interface to call methods defined by that contract.



# How the Private Network is Created #
## VPC Setup ## 

The private network is hosted on our own Virtual Private Cloud (VPC). This is very important because this network is completely isolated from the rest of the cloud, meaning we control all the security parameters so we can securely run the VM’s that host our nodes and validators. 

The code used to create the VPC is found in `backend/blockchain/VPC-setup.sh`. Looking at this file you might realize that it is a bash script rather than something written in JavaScript. This differs from the rest of the project as the creaton of the VPC mainly relies on using the gcloud compute command in many ways. This command is most easily used through a bash script as it is really meant for someone to just execute it in a terminal, which is why bash scripts are used here and the rest of the blockchain network setup. 

The contents of this script are relatively straightforward, the VPC is created through this command:

```bash
gcloud compute networks create $VPC_NAME --subnet-mode=custom --project=$PROJECT_ID
```
From there a subnet is created and two firewall rules are setup. The first rule is created by the following code:

```bash
gcloud compute firewall-rules create $FIREWALL_NAME \
    --network=$VPC_NAME \
    --allow=tcp:8545,tcp:30303 \
    --source-ranges="10.0.0.0/24" \
    --target-tags="ethereum-node,validator-node" \
    --project=$PROJECT_ID

```
The rule is created to allow Ethereum related traffic on the blockchain nodes through allowing tcp traffic on ports 8545 and 30303 which are typically the ports Ethereum networks use to communicate with each other.

The second rule is created by the following code and is created to allow the use of SSH traffic to the blockchain nodes.

```bash
gcloud compute firewall-rules create allow-ssh-blockchain \
    --network=blockchain-private-network \
    --allow=tcp:22 \
    --source-ranges=0.0.0.0/0 \
    --target-tags=ethereum-node,validator-node \
    --description="Allow SSH access to nodes in blockchain-private-network"
```
This is needed because we need to SSH into the VMs hosting each node to configure the network. Right now you might notice that the SSH is allowed from any IP address which is a security vulnerability but the alternative to this method is rather complex and requires a lot of coordination from our development team and Google Cloud still offers enough security for to make this not a huge concern for the moment while we are just trying to get a MVP up and running.

## Node Setup ## 

The blockchain nodes themselves are setup using VMs hosted in our VPC network in Google Cloud. There isn’t a realistic alternative to this so the choice to use this method was straightforward. 

The code used to create the nodes is found in `backend/blockchain/Node-setup.sh` which for the same reason as the VPC code is a bash script. The code to create the VM instances is relatively straightforward, the most important piece of that code is here --tags="ethereum-node" which tags the VM as an etherum node, allowing for the firewall rules from the VPC to apply to the VMs for the nodes. Another thing you may notice is the sleep command used right after the VMs are created. This is because it takes the network some time to apply the firewall rules to the new VM instance, this was actually a big issue during the development of the code as if you jump into SSHing into the node immediately after its created the firewall won’t recognize that it is actually allowed behavior and the script will crash. From our testing 30 seconds is more time than the firewall needs to recognize the node, but it’s better to stay on the safe side and allow the network plenty of time. 

After the nodes are created all the required software is installed and updated on the VMs which takes around 3-5 minutes for each node but it’s all straightforward and done by SSHing into the VMs and installing through the terminal. 

From here we setup the network with GETH which is a command line tool that allows users to run an Ethereum node, interact with the blockchain, and deploy smart contracts. This process again is straightforward. First a validator Ethereum address is created, this will be the address that validates all the transactions and the address that the smart contract is deployed to. The reason this is so important is that Ethereum needs to be given to this account when the node is created. This isn’t “real” Ethereum as it holds no value since we aren’t on the Ethereum main-net but we use it to pay the gas fees on our network. Earlier we said that switching to a private network eliminates gas fees, which isn’t entirely true, they do still exist, however we can pay them with this non-real Ethereum we allocate to ourselves in the network creation making the gas fees cost us nothing. The networks specific configuration is given in the form of a genesis.json file, which is hardcoded into this script. That file is as follows:

```json
{
    "config": {
      "chainId": 10600,
      "homesteadBlock": 0,
      "eip150Block": 0,
      "eip155Block": 0,
      "eip158Block": 0,
      "byzantiumBlock": 0,
      "constantinopleBlock": 0,
      "petersburgBlock": 0,
      "istanbulBlock": 0,
      "berlinBlock": 0,
      "londonBlock": 0,
      "mergeNets": {
        "mainnet": {
          "timestamp": 0
        }
      },
      "terminalTotalDifficulty": "0",
      "proofOfStake": true
    },
    "alloc": {
      "0x00000": { "balance": "1000000000000000000000" }
    },
    "difficulty": "0",
    "gasLimit": "8000000",
    "nonce": "0x0",
    "timestamp": "0"
  }
```

A lot of these parameters are generic and not worth going too much in depth in. The most important piece of this file is the *chainId* field, which we set to 10600, this is just a random assortment of numbers that isn’t associated with any public network to ensure we don’t accidently connect to some random network we don’t intend to. 

After the network is configured using the *genesis.json* file on each VM, the nodes can be initialized using the command:

```bash
gcloud compute ssh $INSTANCE_NAME --zone=$ZONE --project=$PROJECT_ID --command="nohup geth --networkid 10600 --http --http.addr 0.0.0.0 --http.port 8545 --http.api 'eth,net,web3' --port 30303 --nodiscover > geth.log 2>&1 &"
```

This long command essentially starts the GETH node on ou8r private network and designates it as a background process so that even after the SSH session is closed the node will still be up and running in the background.

## Validator Setup ###

