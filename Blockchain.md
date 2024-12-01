# Using Ethereum #

There are many options for what kind of blockchain network we could’ve implemented for this project. Ultimately, we decided to go with Ethereum for a couple of factors, mainly how well established and documented the infostructure for these networks are. This ended up becoming extremely beneficial down the road as getting our own private network set up was very challenging and we probably wouldn’t have been able to do it if it weren’t for very helpful documentation and a large network of other developers who ran into the same challenges we did. 

Another huge benefit for using Ethereum was its compatibility and support with smart contracts. Other network types to support smart contracts, and some are faster and more efficient, but Ethereum is by far the most developer friendly and the best supported option. Smart contracts are crucial to the structure of our blockchain data storage, so choosing a network type that supports these so well was very important to us. 

# Public or Private Network # 

One of the biggest decisions we had to make was weather we were going to go with a public or private network. Initially we were planning on deploying our smart contract to the public Ethereum network as Google’s blockchain node engine fully supports public Ethereum nodes. This would mean we could create our own nodes to have extremely easy access to the Ethereum network making deploying and managing our contract very easy. On paper this seemed like a no brainer as it would allow Google cloud to do most of the heavy lifting for us since none of us have really worked with blockchain technology for us. However, this ease of use would come with a rather large cost coming in the form of gas fees. 

Gas fees are small fees that need to be paid with any sort of interaction with the public Ethereum network. Initially we estimated these gas fees to be relatively low to the point where we’d be paying less than a dollar for each transaction, however as we moved through development on the project two major things happened that increased our gas prices.

First, Ethereum saw a price increase. Throughout the last few months Ethereum has been going up in price and since gas fees are paid in Ethereum this means our gas prices were going to be higher than our initial estimates.

Second, we decided we needed to store more information in the smart contract on the blockchain. Gas prices are directly tied to how much data is transferred for each method call on the smart contract. Initially we were just planning on storing a userID and a ticketID as a key-value pair within the smart contract, however as the project progressed, we realized we were going to need to store some more information on the blockchain. This is because if we went with our initial method, we’d need to have some off chain database that relates a ticketID to all that tickets attributes, like eventID and seatID. We also decided that is very important for users to be able to hold more than one ticket at a time as usually students hold tickets to multiple games at once. 

These two changes were enough to push us to instead create our own private network where gas fees wouldn’t be a factor at all, meaning we would only have to pay for the computing power to host this private network which was something that fit into our budget much easier.

# How the Private Network is Created #
## VPC Setup ## 

The private network is hosted on our own Virtual Private Cloud (VPC). This is very important because this network is completely isolated from the rest of the cloud, meaning we control all the security parameters so we can securely run the VM’s that host our nodes and validators. 

The code used to create the VPC is found in backend/blockchain/VPC-setup.sh. Looking at this file you might realize that it is a bash script rather than something written in JavaScript. This differs from the rest of the project as the creaton of the VPC mainly relies on using the gcloud compute command in many ways. This command is most easily used through a bash script as it is really meant for someone to just execute it in a terminal, which is why bash scripts are used here and the rest of the blockchain network setup. 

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


