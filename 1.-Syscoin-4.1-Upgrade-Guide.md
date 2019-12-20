## Back up FIRST!

1. Based on your OS, locate your wallet.dat within your **Data Folder**. This file contains your private key information so please back up this file before proceeding.  

* **For Windows**, the **Data Folder** is located at  
`%APPDATA%\Syscoin`  
or  
`C:\Users\YourUserName\Appdata\Roaming\Syscoin`

* **For Linux**, the **Data Folder** is located at  
`~/.syscoin`

* **For MacOS**, the **Data Folder** is located at  
`~/Library/Application Support/Syscoin`

2. Copy the wallet.dat to somewhere safe

### Linux + MacOS
On Linux and MacOS, you can choose to use the pre-built binary or build from source code.

##### Compiling from source code
If you ran 4.0.3 before, please do the following first before checking out the latest code:

`cd ~/syscoin`  
`git checkout v4.0.3`  
`sudo make uninstall`  
`make clean`  

This uninstall the 4.0.3 binaries from /usr/local/bin and then clean up the repo.  

Proceed as usual after:

`git checkout v4.1.0`  
`./autogen.sh`  
`./configure`  
`make`  
`sudo make install`  

### Windows
On Windows, please download the pre-built binaries.  
If you used the installer for installing 4.0.3 before, you'll need to uninstall 4.0.3 first.  
If you can't locate the uninstaller, go to Settings -> Apps & Features and locate Syscoin Core and click on Uninstall.  
The uninstallation process will not remove your Syscoin data directory.

After Syscoin 4.0.x is uninstalled, please proceed to installing 4.1.0 normally

## Troubleshooting
1. If `getblockchaininfo` shows that `geth_sync_status` stuck at waiting, check if the following processes are running:  
`sysgeth.nod`  
`sysrelayer.nod`   

* If `sysrelayer.nod` is not running, please find the **Installation Folder** for Syscoin Core.  

* Default **Installation Folders** are found here:  
**Windows:** `C:\Program Files\Syscoin`  
**MacOS:** `/Applications/Syscoin-Qt.app/Contents/MacOS/`  
**Linux:** `/usr/local/bin`  

2. Check if a file named scrypt.node exists in your **Installation Folder**. If yes, remove this file and restart Syscoin.

3. If syncing stops altogether, delete your `geth` folder from within your **Data Folder** and re-syc from scratch.

4. No Peers: If you have issues finding peers add:  
`addnode=52.203.169.241`  
to your `syscoin.conf` file which can be found in your **Data Folder**.

