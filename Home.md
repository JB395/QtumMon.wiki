**IMPORTANT!**
**When using a web wallet like this one, please make 100% sure that you're entering the right URL which is**

https://qtumwallet.org

There is no other URL being used for the web wallet, please be safe and verify the green padlock with "Secure" which validates the site:

![0. Secure Site](https://i.imgur.com/yaCSQSu.jpg)

Welcome to the Qtum web wallet wiki which will show 

* How to generate a new wallet or restore addresses from other wallets
* How to receive and send QTUM coins
* How to send and receive QRC20 tokens
* How to add a new QRC20 token to the wallet
* (future) How to publish smart contracts

Upon loading the web wallet, we get this very important warning, please take a few seconds and read it.

![Warning](https://i.imgur.com/ZGBb9u6.jpg)

# Generate New Wallet - Restore Wallet

There are 7 ways to generate or restore a wallet.

1. [Generate new Wallet](https://github.com/JB395/QtumMon/wiki#1-generate-new-wallet) – creates a random address and downloads a Key File
2. Create from Mnemonic – creates 12 random seed words and a random address
3. Restore from Mnemonic – restores an address using 12 seed words from a desktop wallet
4. Restore from WIF – restores an address from a private key
5. Restore from Mobile Wallet – restores an address from 12 seed words from a Qtum mobile wallet
6. Restore from Key File – restores an address from a Key File created by the web wallet
7. Restore from Ledger – uses a Ledger hardware wallet to sign and verify transactions

![2. Generate New Wallet](https://i.imgur.com/5LdWl0r.jpg)

### 1. Generate New Wallet

Now let's choose the first option and click on "GENERATE NEW WALLET". 

![3. Enter Password](https://i.imgur.com/6cFzE2p.jpg)

This is pretty straightforward, we will enter a password which will be used to create a series of private keys based on the seed words which will be provided by the web wallet. Write down a new long and strong password, enter the password and click CONFIRM. Next click the large green button to download the Key File.

![4. Download Key File](https://i.imgur.com/MPlJCXK.jpg)

The Key File will download to your computer, save the file in a known location. You will need this Key File and the password to reload the wallet, save them safely offline.

The View Wallet Info page will appear, this is our wallet, here we can see:

1. Address - receiving address for the wallet
2. Balance - confirmed coins
3. Unconfirmed Balance - coins waiting to be confirmed in the next block
4. Private Key - text string which controls this address

![5. View Wallet Info](https://i.imgur.com/nW88f0h.jpg)

### 2. Create from Mnemonic

Click on "Create from Mnemonic", "GENERATE NEW WALLET", enter a password and click "CONFIRM". The wallet will create a new address from 12 random seed words:

![6. Generate Seed Words](https://i.imgur.com/ioGSwbq.jpg)

Please remember to save these seed words, you and only you as a user have access to these seed words (seed words and private keys aren't stored on the server, if you lose these seed words you'll lose access to your funds!).

Next you have to enter the seed words manually to make sure you backed them up. Click on the blue button "I HAVE REMEMBERED ALL. LET'S CHECK", enter your password, re-enter the seed words and click "CONFIRM":

![7. Confirm Seed Words](https://i.imgur.com/1ClZwHq.jpg)

Then you will see the View Wallet Info screen as shown above. You may want to download a backup Key File for the wallet by clicking "Dump as Key File" which will give another way to restore the wallet as described in option 6 below.

### 3. Restore from Mnemonic

For Restore from Mnemonic you will enter the seed words saved in step 2 above to restore the wallet. Make sure you enter the seed words correctly (with no typos or additional blank spaces) and double check the address created.

![8. Enter Seed Words](https://i.imgur.com/DAU5res.jpg)

After entering a new password you will see the View Wallet Info page. You may want to backup the wallet using Dump As Key File.

### 4. Restore from WIF

This choice allows restoring the wallet from a Wallet Input Format (WIF) private key such as from the web wallet, Qtum Core wallet or Qtum Electrum wallet. A WIF private key will be 52 characters long and has error checking and encoding (to reduce size) as compared with an original private key, which would be 64 hexadecimal characters.

Select Restore from WIF, enter the private key and click CONFIRM.

![9. Restore from WIF](https://i.imgur.com/UxnrajH.jpg)

The View Wallet Info page will show. You may want to backup the wallet using Dump As Key File.

### 5. Restore from Mobile Wallet 

Restore from Mobile Wallet allows restoring a wallet address from a Qtum mobile wallet, Qbao wallet, or the Qtum Electrum wallet if it was initialized to be compatible with the Qtum mobile wallets.

Select Restore from Mobile Wallet and enter the 12 seed words from your mobile wallet. Enter the words carefully in lower case (never in UPPERCASE) and make sure there are no blank spaces after the words, and click CONFIRM:

![10. Restore from Mobile Wallet EN](https://i.imgur.com/4BS3jFi.jpg)

Next choose the address to restore, it will probably be the top address unless you were using multiple addresses on your mobile. If you don't see the correct address, reenter the seed words carefully. Click CHOOSE for the desired address:

![11. Choose Address EN](https://i.imgur.com/tUo4mGY.jpg)

The View Wallet Info page will show. You may want to backup the wallet using Dump As Key File.

### 6. Restore from Key File

Click on Restore from Key File, UPLOAD, select the key file to upload and click Open. Enter your password and click CONFIRM. The View Wallet Info page will show.

![12. Restore from Key File EN](https://i.imgur.com/xcaPvzh.jpg)

Save your key files in a safe known location, and back them up offline. The key file name will have a format like "1529379436736.txt" where the number is the file creation time as unix epoch time in milliseconds.  

### 7. Restore from Ledger

To use your Ledger Nano S or Ledger Blue with Qtum, you will first need to run the Ledger Manager and install the Qtum app with these instructions:
https://support.ledgerwallet.com/hc/en-us/articles/115003776913-Install-and-use-Qtum-QTUM-

![13. Qtum App EN](https://i.imgur.com/th4IymV.jpg)

On the web wallet click Restore from Ledger, plugin your Ledger, and on the Ledger enter the PIN code and open the Qtum app, then click CONNECT.

![14. Restore from Ledger EN](https://i.imgur.com/1wSYpgR.jpg)

On the Restore from Ledger page, click on the green padlock icon to select the default path.

![15. Choose Path Default EN](https://i.imgur.com/3IErrFG.jpg)

On the Default path m/44’/88’/0’/0 page choose the address you want to use by clicking on the green padlock icon. This will probably be the top address unless you made other address choices in the Ledger Live wallet.

![16. Choose Address EN](https://i.imgur.com/2M4XSCb.jpg)

The View Wallet Info page will show. Notice that using the Ledger there is not the option to see or copy the private key because the Ledger hardware wallet manages the private keys and does not send any to your computer.

![17. View Wallet Info EN](https://i.imgur.com/LiJRR7C.jpg)

You can send QRC20 tokens to an address managed by the Ledger wallet, such as Ledger Live, but the Ledger wallet does not currently (August 2018) allow display or management of QRC20 tokens. You can use Restore from Ledger with the web wallet to display and manage QRC20 tokens held in your Ledger address, in which case the View Wallet Info page will show these tokens.

![18. View Wallet Info QRC20 EN](https://i.imgur.com/w2L5VPS.jpg)



# Receive and Send QTUM Coins

### Receive

You can receive coins for the web wallet by sending them to the address of the wallet. Before you send any coins to the wallet make sure you can close and reopen the wallet with that same receive address. Using Dump as Key File and Restore from Key File is a safe way to do this. Using Restore from seed words to reopen the wallet is more risky because entering a typo for the seed words or password will create an unexpected random address. 

On the View Wallet Info page click on the address COPY button and then paste this address as the receiving address in the sending wallet or account, and send the coins. Wait a few minutes for the next block to be published and reload the web wallet to see the new balance. You can also click on the menu "View Wallet Txs" to see the receiving transaction. 

![19. View Wallet Txs EN](https://i.imgur.com/xjIFSvx.jpg)

### Send

From your receiving wallet or account, copy the receiving address. On the web wallet menu, click "Send" and paste the receiving address into the “Address*” field, then enter the amount to send in the “Amount*” field. You can leave the Fee set at the default of 0.01 (or set a lower fee if you know a good value) and click CONFIRM.

![20. Send tokens EN](https://i.imgur.com/GpzinKD.jpg)

The “Please enter address again (Double check)” page will show. Copy and paste the receiving address into the “Address” field and click CONFIRM.

![21. Please enter address again... EN](https://i.imgur.com/db4zBHD.jpg)

The “You are going to send…” page will show, click on CONFIRM.

![22. You are going to send... EN](https://i.imgur.com/v3zoaka.jpg)

At the bottom of the screen you will see the green confirmation bar with a link to show the transaction in the Explorer. 

![23. Successful send EN](https://i.imgur.com/fqqIIce.jpg)

The View Wallet Info page will show an Unconfirmed balance for the amount (+ fee) being sent. 
After the transaction is published in the next block you can reload the wallet to see the updated balance and also see the transaction in the “View Wallet Txs” page.



# Send and Receive QRC20 Tokens



# Adding a QRC20 Token




# Publishing Smart Contracts (FUTURE)







You can always back up your private key itself, that's where your funds will go and it's very important. Please make sure to use paper backups

Receive

Restore from backup
Restoring from backup is quite simple, however, please make sure to enter your password correctly (the same one your entered when creating the wallet) if you enter another password, the wallet will create a new address, so please make sure to enter the correct password.

Receive

Here we entered our seed words, and when we click on confirm we're prompted to enter the password, AGAIN please make sure to enter the correct password, otherwise the restore won't work.

Receive

We've successfully recovered the wallet, we can see here the address we had originally.

Receive

