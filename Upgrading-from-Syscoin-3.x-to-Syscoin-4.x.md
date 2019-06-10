## This upgrade procedure has TWO parts:
1. You will DUMP your existing Syscoin 3 wallet keys from Blockmarket or Syscoin QT 3.x into a text file in your public folder. 
2. You will then need to IMPORT the newly created file into Syscoin Qt 4.x from the same folder. 

If you have already upgraded to Syscoin 4.0.0, you only need to install the latest version of [Syscoin 4.x](https://github.com/syscoin/syscoin/releases) and can skip these steps.

> WARNING: If you have a DATA FOLDER called `Syscoin` from a previous installation of Syscoin 2, you will need to rename it `Syscoin2` or you will encounter errors attempting to read incompatible data. 
>
> But don't worry, Syscoin 4 will create a DATA FOLDER called `Syscoin` if you do not have one. 
>
> To start, open either Blockmarket or Syscoin Qt 3.x and unlock the wallet. You do NOT need to synchronise to the Syscoin 3 chain.

 

### GETTING STARTED (click to expand):

<details>
<summary>Find your DATA FOLDER</summary>

>
The DATA FOLDER is found here:
> * MAC: `/Users/[USERNAME]/Library/Application Support/Syscoin`  
> Note: the Library directory is hidden by default, you can quickly access this directory by pressing: CMD + Shift + G in Finder then typing:  `~/Library/Application Support/Syscoin`
>
> * WINDOWS: `C:\Users[USERNAME]\AppData\Roaming\Syscoin`
>
> * LINUX: `/home/[USERNAME]/.Syscoin` or '~/.bitcoin/'
> You may need to do a "ls -a" to see directories that start with a dot.

</details>

<details>
<summary>Getting your system ready</summary>

>
If you have already installed Syscoin Qt 4, Spark 4 or Fusion 4, you can skip these steps.
> * Rename any existing `Syscoin` DATA FOLDER from Syscoin 2.x to `Syscoin2`.
> * If you do not have a `Syscoin` DATA FOLDER, Syscoin 4 will create one for you when run.
> * Syscoin 3 uses a DATA FOLDER called `SyscoinCore` which should be one level higher in your folders list - _leave this folder alone_ or you will not be able to run your current Syscoin 3.x wallet!


</details>

### 1. DUMPING YOUR WALLET TO A FILE (choose your existing wallet):

<details>
<summary>Dumping your wallet from Blockmarket</summary>

>
> * Unlock your wallet
>
> * Go to Wallet and select ‘Dump Wallet’ (Top left) and enter path to save the file:
>
> On WINDOWS type: 
> `C:\Users\Public\sys3dump.bmwalletdump`
> And press SAVE
>
> On MAC type:
> `/Users/[USERNAME]/Public/sys3dump.bmwalletdump`
> And press SAVE 

* Once complete, you are done Step 1. Please move on to CHECK YOUR WORK
</details>



<details>
<summary>Dumping your wallet from Syscoin Qt 3.x</summary>

>
> * Unlock your wallet: Settings->Unlock wallet
>
> * Open the console, Go to Tools->Debug Console
>
> On WINDOWS type:
> `dumpwallet "C:\Users\Public\sys3dump.bmwalletdump"`
> And press ENTER
>
> On MAC type: 
> `dumpwallet "/Users/[USERNAME]/Public/sys3dump.bmwalletdump"`
> And press ENTER
> * On some versions of QT you will get ‘null’ this means it has worked.
* Once complete, you are done Step 1. Please move on to CHECK YOUR WORK
</details>

<details>
<summary>CHECK YOUR WORK</summary>

>
Navigate to where you saved your `sys3dump.bmwalletdump` file.
>
> On WINDOWS, navigate to:
> `C:\Users\Public`
> You should see the `sys3dump.bmwalletdump` file.
>
> On MAC, navigate to
> `/Users/[USERNAME]/Public/`
> You should see the `sys3dump.bmwalletdump` file.
>
* If you see the `sys3dump.bmwalletdump` file, you have completed this step and may move on to Step 2: IMPORTING YOUR DUMP FILE.
</details>

### 2. IMPORTING YOUR DUMP FILE (choose your upgrade wallet):
<details> <summary> Importing into Syscoin Qt 4.x </summary>

>
Install and Run the latest version of [Syscoin 4.x](https://github.com/syscoin/syscoin/releases)
>
> * Allow it to fully sync.
>
> * Open the Console, Go to Window->Console
>
>On WINDOWS type:
>`importwallet "C:\Users\Public\sys3dump.bmwalletdump"`
>
>On MAC type:
>`importwallet "/Users/xxxxx/Public/sys3dump.bmwalletdump"`
>
Add press ENTER
>
> * This import will take a while (can be 10 minutes or so)and you will see ‘null’ in the console when finished.
>
* You can now move to FINISHING UP!
</details>

<details> <summary> Importing into Spark </summary>

>
If you have any existing syscoin.conf in your DATA FOLDER, rename it or remove it. Spark will write a new configuration file. The new configuration file is compatible with Syscoin-QT.
>
> * Install and Run the latest version of [Spark](https://github.com/blockchainfoundryinc/syscoin-spark-wallet/releases)
>
> * Allow it to fully sync.
> 
> * Go to Wallet->Import Wallet and navigate to the `sys3dump.bmwalletdump` file you created in Step 1.
>
> On WINDOWS, navigate to:
> `C:\Users\Public\sys3dump.bmwalletdump`
 >And press ENTER
>
> On MAC, navigate to:
> `/Users/xxxxx/Public/sys3dump.bmwalletdump"`
> And press ENTER
>
> * This import will take a while (can be 10 minutes or so)and you will see ‘null’ in the console when finished.
> 
* You can now move to FINISHING UP!
</details>
<details> <summary> Importing into Fusion </summary>

>
Install and Run the latest version of [Fusion](https://github.com/syscoin/Syscoin-Fusion/releases)
>
> * Allow it to fully sync.
> 
> * Go to Tools->Wallet Tools->Import Wallet and navigate to the `sys3dump.bmwalletdump` file you created in Step 1.
>
> On WINDOWS, navigate to:
> `C:\Users\Public\sys3dump.bmwalletdump`
> And press ENTER
>
> On MAC, navigate to:
> `/Users/xxxxx/Public/sys3dump.bmwalletdump"`
> Add press ENTER
>
> * This import will take a while (can be 10 minutes or so)and you will see ‘null’ in the console when finished.
>
* You can now move to FINISHING UP!
</details>

<details><summary> FINISHING UP </summary>

>
> * Check that your Syscoin balance is correct!
>
> * You should now creat a new address and send your entire balance to this new address to ensure that your HD seed is up-to-date.
> 
> * Delete the `sys3dump.bmwalletdump` file that you created in Step 2. It is an openly readable text file that displays your private keys. Be sure to remove it from your Trash (MAC) or Recycle Bin (WINDOWS)
>
* You are done!
</details>