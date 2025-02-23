# Starting with a VM Already made # 
Unless the ```eth-network``` VM in Google Cloud is shut down unintentionally it should always be in the ```VM-instances``` page in the Google Cloud console. Navigate to the ```VM-instances``` page and select ```eth-network``` from there select the ```start/resume``` option. If the VM is already running, it means it is either already in use and the network is currently running or it wasn't shut down properly. 

Starting the VM may take a few minuets, once it is started under the ```connect``` connect in the table displaying all available VMs select ```ssh```. This will open a new window in your browser opening a bash terminal connected to the VM. Once at this step run the following commands
### 1. Update Everything in the VM ### 
```bash 
sudo apt update && sudo apt upgrade -y
```
### 2. Install NVM ### 
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
source ~/.bashrc
```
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
In this step ```bash $ACCOUNT_KEY```