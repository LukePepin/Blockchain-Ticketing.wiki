# W.I.P. # 
* ### Step 1: Update Everything in the VM ### 
```bash 
sudo apt update && sudo apt upgrade -y
```
* ### Step 2: Install NVM ### 
```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
source ~/.bashrc
```
* ### Step 3: Install and use the latest version of node.js
```bash
nvm install --lts
nvm use --lts
```
* ### Step 4: Install ganache ### 
```bash
npm install -g ganache
```
* ### Step 5: Run ganache ### 
```bash
nohup ganache -d -p 8545 -h 0.0.0.0 > ganache.log 2>&1 &
```