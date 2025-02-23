# Starting with a VM Already made # 
Unless the ```eth-network``` VM in Google Cloud is shut down unintentionally it should always be in the ```VM-instances``` page in the Google Cloud console. Navigate to the ```VM-instances``` page and select the check box next to ```eth-network``` from there select the ```start/resume``` option. If the VM is already running, it means it is either already in use and the network is currently running or it wasn't shut down properly. 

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