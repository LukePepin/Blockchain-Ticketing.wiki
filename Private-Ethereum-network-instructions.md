# Starting with a VM Already made # 
Navigate to the ```VM-instances``` page and select the check box next to ```eth-network``` from there select the ```start/resume``` option. If the VM is already running, it means it is either already in use and the network is currently running or it wasn't shut down properly. If for whatever reason the ```eth-network``` VM isn't there navigate to the ```Starting from scratch (no VM or VPC)``` section of this wiki page and follow those instructions. 

Starting the VM may take a few minuets, once it is started under the ```connect``` connect in the table displaying all available VMs select ```ssh```. This will open a new window in your browser opening a bash terminal connected to the VM. Once at this step run the following commands
### 1. Update Everything in the VM ### 
```bash 
sudo apt update && sudo apt upgrade -y
```
This step may take some time to run
### 2. Install NVM ### 
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
source ~/.bashrc
```
The second command here is important so the terminal recognizes that NVM is installed 
### 3. Install and use the latest version of node.js
```bash
nvm install --lts
nvm use --lts
```
### 4. Install ganache ### 
```bash
npm install -g ganache
```
### 5. Run ganache ### 
```bash
nohup ganache -d -p 8545 -h 0.0.0.0  --account="$ACCOUNT_KEY,10000000000000000000000000" > ganache.log 2>&1 &
```
In this step ```$ACCOUNT_KEY``` needs to be replaced with our secret account key. This can be found in the Google Cloud Secret Manager in the Google Cloud console. Upon reaching the secret manager page click on ```eth-private-key```. From there, select the 3 dots in the ```actions``` column and select ```view secret value```. A box will pop up with a value in the form ```0xabc...123```, copy that whole value including the ```0x``` and paste it in for ```$ACCOUNT_KEY``` in the bash command above. This value needs to be kept secure as it is integral to the security of the Ethereum network. It shouldn't change going forward so keeping it in a secure location on your own device is okay. You'll notice that in all backend code this key is hidden and only accessed through the Google Cloud Secret Manager API and any future code should adhere to these practices.

After running the final command the blockchain network is up and running and you can send requests to it using the VM's external IP on port ```8545```.

Currently the network shuts itself down after a couple minuets of the SSH session being closed. This is not intended behavior but for right now just leave the SSH window open in the background while using the network. Hopefully I can get this fixed soon. 

If any unexpected behavior comes from the network you can view the network logs by running:
```bash 
cat ganache.log
```
(sudo may be required)
### 6. Deploy the Smart Contract ###
From the root directory of the codebase run 
``` bash
node backend/blockchain/deployContract.js
```
## Shutting down the network ##
When you're done using the network and are ready to shut it down navigate back to the ```VM-instances``` page in the Google Cloud console. Select the check box next to ```eth-network``` from there select the ```stop``` option.

# Starting from scratch (no VM or VPC) #
If you navigate to the ```VM-instances``` and don't see a VM called ```eth-network``` then you will need to create a VM. Follow the following steps to create a VM appropriate for hosting an Ethereum network.
### 1. Check for a VPC ### 
Navitage to the ```vpc``` menu in the Google Cloud console. If you see a VPC titled ```blockchain-devnet-vpc``` or something similar you can skip this step. Otherwise, create a bash script file and copy the following contents in it:
```bash 
#!/bin/bash
# This code creates a VPC (virtual private cloud) for our VM to run on. 
VPC_NAME="blockchain-devnet-vpc"
SUBNET_NAME="subnet"
REGION="us-central1"
SUBNET_RANGE="10.0.0.0/24"
FIREWALL_RULE="allow-ganache"

echo "Creating VPC: $VPC_NAME..."
gcloud compute networks create $VPC_NAME \
    --subnet-mode=custom

echo "Creating subnet: $SUBNET_NAME in $REGION..."
gcloud compute networks subnets create $SUBNET_NAME \
    --network=$VPC_NAME \
    --range=$SUBNET_RANGE \
    --region=$REGION

echo "Allowing SSH access..."
gcloud compute firewall-rules create allow-ssh \
    --network=$VPC_NAME \
    --allow=tcp:22

echo "Allowing Ganache (port 8545) access..."
gcloud compute firewall-rules create $FIREWALL_RULE \
    --network=$VPC_NAME \
    --allow=tcp:8545 \
    --source-ranges=0.0.0.0/0 \
    --description="Allow external access to Ganache"

echo "VPC Setup Complete!"
```
This file needs to be executed in a terminal with the Google Cloud SDK installed and set up with a Google account with valid credentials.
### 2. Create the VM ###
* Navigate to the VM instances page in the Google Cloud console. Select ```Create Instance```.
* Under name type ```eth-network```, backend code relies on the VM being titled exactly this.
* On the left side of the page you will see some tabs, select ```OS and Storage```.
* Under the ```Operating system and storage``` header you will see a ```change``` button, click it and select ```Ubunto``` then hit ```Select``` at the bottom of the screen.
* Back to the tabs on the left side of the screen select ```Networking```.
* Under the ```Network instances``` header you will see a dropdown arrow, click it and change the ```*Network``` field from ```default``` to ```blockchain devent VPC``` this will allow all Ethereum traffic.
* Finally all the way at the bottom of the screen you will see a ```Create`` button, click it and the VM will begin to initalize, it usually takes a couple minutes for the VM to start up, so give it some time.

Once VM is created you can begin the network, navigate back to the top of this wiki page and follow the instructions under ```Starting with a VM Already made```.