# Installing and Configuring Electrum (2 Wallets)

{% hint style="info" %}
**System Requirements for the Module Installed on the Server:**

* Operating System: **Ubuntu 20.x** or **22.x**. **Other OS versions are not supported**.
* Control Panel: **ISP Manager 6 Lite**
* **Premium Exchanger v2.4** or higher
* Electrum version **4.4.6** on the server: do not upgrade it, as in versions 4.6 and later, the merchant module does not detect incoming payments, and the restart script fails to load the wallets.

**System Requirements for the Application Installed on the Client Device:**

* Operating System: **Linux/Windows (8.1 and higher)/macOS (10.13 and higher)/Android (5.0 and higher)**
{% endhint %}

***

## Installing Required Modules on the Server via ISP Manager 6 Lite

1. Log in to the ISP Manager control panel using the <mark style="color:red;">**root user**</mark> credentials.
2. Navigate to the "**Administration** -> **Shell Client**" section.
3. Right-click on the blank screen and select "**Paste from browser**" from the context menu.
4. Enter the command below in the opened window, click "**OK**," and then press **Enter** to execute the command:

```
sudo apt-get install libsecp256k1-0 python3-cryptography -y
```

5. Wait for the command to complete.

<figure><img src="../../.gitbook/assets/изображение (38).png" alt=""><figcaption></figcaption></figure>

***

## Verifying Shell Client Access for the Website User

6. Go to the "**Users**" section.
7. Click on the username under which the website operates.
8. In the "**Access**" block, check if the **"Shell Access"** checkbox is selected. If not, select it and save the user settings.

***

## Installing Electrum on Your Computer and Creating Wallets

9. [Download](https://download.electrum.org/4.4.6/) and install Electrum on your computer:

* [electrum-4.4.6-setup.exe](https://download.electrum.org/4.4.6/electrum-4.4.6-setup.exe) — Installer for Windows
* [electrum-4.4.6-portable.exe](https://download.electrum.org/4.4.6/electrum-4.4.6-portable.exe) — Portable version for Windows
* [electrum-4.4.6.dmg](https://download.electrum.org/4.4.6/electrum-4.4.6.dmg) — Installer for macOS
* [electrum-4.4.6.tar.gz](https://download.electrum.org/4.4.6/Electrum-sourceonly-4.4.6.tar.gz) — Installer for Linux

10. Create 2 wallets (or duplicate an existing wallet by copying its file) following the app instructions.

{% hint style="danger" %}
**Warning!** Do not use the **$** symbol in the wallet password, as it may cause script errors.
{% endhint %}

{% hint style="danger" %}
Create wallets intended for use on the server using Electrum **4.4.6** only. A wallet file created or opened even once in a newer version of Electrum is converted to a newer format and cannot be opened by Electrum 4.4.6 on the server.
{% endhint %}



<details>

<summary>Creating a New Wallet</summary>

Select "Standard Wallet"\
![](<../../.gitbook/assets/image (1316)_eng.png>)

Generate a new seed phrase\
![](<../../.gitbook/assets/image (1317)_eng.png>)

Write down the seed phrase and save it in a file\
![](<../../.gitbook/assets/image (1318)_eng.png>)

Enter the seed phrase for verification\
![](<../../.gitbook/assets/image (1319)_eng.png>)

<mark style="color:red;">Important:</mark> Set a password for the wallet (at least 16 characters, using Latin letters and numbers) and save it in a file.\
![](<../../.gitbook/assets/image (1320)_eng.png>)

</details>

11. Create a second wallet in the same way (or use a duplicate).
12. Open the installed Electrum app on your computer and go to the "**File**" -> "**Open**" menu.

<figure><img src="../../.gitbook/assets/image (647).png" alt="" width="403"><figcaption></figcaption></figure>

13. In the folder that opens, locate the wallets you created.\
    \
    Name the wallet for receiving funds **default\_wallet\_in** and the wallet for sending funds **default\_wallet\_out**. (If you don’t plan to use auto-payouts, you don’t need to create a new module copy in the admin panel. The wallet is only required for proper module installation.)

<figure><img src="../../.gitbook/assets/image (632).png" alt=""><figcaption></figcaption></figure>

***

## Uploading Files to the Server

14. Go to the "**Sites**" section in ISP Manager.
15. Select your site and click the **"Login as Owner"** button. You will be logged in as the <mark style="color:green;">user created for the site</mark>.
16. Open the "**File Manager**" section in the sidebar.
17. Upload the files from the **`electrum_installer.zip`** archive (provided after [**module payment**](https://premiumexchanger.com/masspayments/)) and the two Electrum wallet files from the "**electrum\_data**" folder on your computer.

Files to upload:

* `start_or_restart_electrum_daemon2.sh`
* `install_electrum2.sh`
* `default_wallet_in`
* `default_wallet_out`

{% hint style="danger" %}
If the uploaded wallet files have names other than **default\_wallet\_in** and **default\_wallet\_out**, rename them accordingly on both the server and your computer. This is necessary for the automatic transfer of wallet files to the Electrum folder on the server.
{% endhint %}

***

## Installing Electrum on the Server

19. Go to the **"Shell Client"** section, logged in as the <mark style="color:green;">user created for the site</mark>.

{% hint style="danger" %}
Before starting the installation, check the availability of the Electrum servers using the command provided in the "Checking Server Availability" section below. If the primary server `electrum.blockstream.info` is unavailable or lagging behind the network, open the `install_electrum2.sh` file in the File Manager and replace the server specified in the line `ELECTRUM_SERVER="electrum.blockstream.info:50002:s"` with a suitable backup server from the table, using the same format.
{% endhint %}

20. Right-click on the blank screen, select **"Paste from browser"**, enter the command **`bash install_electrum2.sh`**, and click OK. Then press **Enter** to run the command.

<figure><img src="../../.gitbook/assets/image (636).png" alt=""><figcaption></figcaption></figure>

21. After the script finishes, save the data highlighted in red in the screenshot below for further module configuration in the admin panel.

<figure><img src="../../.gitbook/assets/image (637).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
The script configures both wallets to use the Electrum server specified in the `ELECTRUM_SERVER` line at the beginning of the `install_electrum2.sh` file (`electrum.blockstream.info:50002:s` by default). For information on why this is necessary and how to switch to a backup server, see the "Electrum Server" section below.
{% endhint %}

{% hint style="warning" %}
If you are installing Electrum on a server different from the one hosting the Premium Exchanger script, you will need to specify the "API Server" field in the merchant/auto-payout module settings in the admin panel. Enter the IP address of the server where Electrum is installed.

<img src="../../.gitbook/assets/image (1351)_eng.png" alt="" data-size="original">
{% endhint %}

***

## Adding Cron Jobs

22. Copy the first command to configure the Cron task scheduler on the server. Highlight the corresponding line with the left mouse button, right-click, and select "**Copy**."

<figure><img src="../../.gitbook/assets/image (575).png" alt=""><figcaption></figcaption></figure>

23. Go to the **"Cron Scheduler"** section.

{% hint style="danger" %}
Cron jobs must be added under the <mark style="color:green;">user created for the site</mark>, **not** under the <mark style="color:red;">**root user**</mark>!
{% endhint %}

24. Click the **"Create Task"** button, paste the command copied in step 22 into the **"Command"** field, and configure the form as shown in the screenshot below.

<figure><img src="../../.gitbook/assets/image (639).png" alt="" width="375"><figcaption></figcaption></figure>

Click "**Create**."

25. Create a task for the second command.

<figure><img src="../../.gitbook/assets/image (1327)_eng.png" alt="" width="473"><figcaption></figcaption></figure>

***

## Deleting Files on the Server

26. In the "**File Manager**" section, delete 3 of the 4 previously uploaded files from the server:

* `install_electrum2.sh`
* `default_wallet_in`
* `default_wallet_out`

Do **not** delete the file `start_or_restart_electrum_daemon2.sh`.

<figure><img src="../../.gitbook/assets/image (576).png" alt="" width="563"><figcaption></figcaption></figure>

***

## **Restarting the Server**

27. **Make sure** to restart the server after installation.

{% hint style="danger" %}
After installing Electrum or changing the wallet/password, you **must** restart the server.
{% endhint %}

***

## Checking the Connection

28. A few minutes after restarting the server, open the **"Shell Client"** as the <mark style="color:green;">user created for the site</mark> and run the following command:

{% code overflow="wrap" %}
```
cd ~ && electrum_in/Electrum-4.4.6/run_electrum getinfo -P && electrum_out/Electrum-4.4.6/run_electrum getinfo -P
```
{% endcode %}

29. The output for each of the two wallets should contain the following lines:

```
"auto_connect": false,
"connected": true,
"server": "electrum.blockstream.info",
```

If you have switched to a backup server, its address will be displayed in the `server` field. <br>

If `"connected": false` persists for more than a few minutes, the server is most likely inaccessible from your hosting environment. Switch to a backup server by following the instructions in the "Changing the Server" section below. <br>

30\. Verify that both wallets are loaded and synchronized:

{% code overflow="wrap" %}
```
cd ~ && electrum_in/Electrum-4.4.6/run_electrum list_wallets -P && electrum_out/Electrum-4.4.6/run_electrum list_wallets -P
```
{% endcode %}

31. The output for each wallet should contain an entry with the path to `default_wallet` and the line `"synchronized": true`.

An empty response `[]` means that the wallet is not loaded. The most common reason is an incorrect password in the `start_or_restart_electrum_daemon2.sh` file. The `"synchronized": false` response is normal immediately after startup. Repeat the check after a few minutes.

## Electrum Server

Electrum retrieves wallet transaction history and broadcasts transactions through a single primary server. By default, Electrum automatically selects this server from a list of public servers, and the selected server may be malicious. A malicious server can:

* Return a valid transaction ID (TXID) in response to a payout without broadcasting the transaction to the network. The exchange request will receive the "Completed" status even though the customer has not received any funds.
* Display a fake transaction in the wallet history with a destination address that resembles the recipient's address.&#x20;
* Display an incoming payment that never occurred (which is why the required number of confirmations in the merchant module must be at least 1).
* Return a valid transaction ID (TXID) in response to a payout without broadcasting the transaction to the network. The exchange request will receive the "Completed" status even though the customer has not received any funds.
* Display a fake transaction in the wallet history with a destination address that resembles the recipient's address.
* Display an incoming payment that never occurred (which is why the required number of confirmations in the merchant module must be at least 1).

This is the CVE-2026-117601 vulnerability ([description](https://github.com/spesmilo/electrum/security/advisories/GHSA-6jp4-8v48-cc5v)).

An Electrum client connected to a trusted server is not affected by this vulnerability. Therefore, both wallets on the server are configured to use the same selected Electrum server, preventing Electrum from automatically switching to other servers.

Recommended servers:

|                                   |                              |
| --------------------------------- | ---------------------------- |
| electrum.blockstream.info:50002:s | Blockstream (primary)        |
| electrum.bitaroo.net:50002:s      | Bitaroo exchange (Australia) |
| electrum.emzy.de:50002:s          | Emzy (Germany)               |
| fortress.qtornado.com:443:s       | qtornado                     |

{% hint style="info" %}
All four servers are included in Electrum's built-in server list. These are third-party servers. We selected them based on the reputation of their operators, but their trustworthiness cannot be independently verified.&#x20;

A fully trusted option is to run your own Electrum server (Fulcrum or electrs) using your own Bitcoin node.
{% endhint %}

## Checking Server Availability

Before installing Electrum or changing the server, check which servers from the table above are accessible from your hosting environment.&#x20;

Run the following command in the **"Shell Client"** as the <mark style="color:green;">user created for the site</mark> (execution may take up to one minute):

{% code overflow="wrap" %}
```
for s in electrum.blockstream.info:50002 electrum.bitaroo.net:50002 electrum.emzy.de:50002 fortress.qtornado.com:443; do h=$(printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"server.version","params":["check","1.4"]}' '{"jsonrpc":"2.0","id":2,"method":"blockchain.headers.subscribe","params":[]}' | timeout 10 openssl s_client -quiet -connect "$s" 2>/dev/null | grep -o '"height": *[0-9]*' | grep -o '[0-9]*$'); echo "$s ${h:-UNAVAILABLE}"; done
```
{% endcode %}

For each server, the command displays its address and the latest block height, for example:

```
electrum.blockstream.info:50002 977233
electrum.bitaroo.net:50002 977233
electrum.emzy.de:50002 977233
fortress.qtornado.com:443 977233
```

* `UNAVAILABLE` — the server is not responding from your hosting environment. Do not use it.
* The block heights reported by properly functioning servers should be identical or differ by no more than 1–2 blocks. A server reporting a significantly lower block height is lagging behind the network. Do not use it.
* Use the primary server `electrum.blockstream.info` if it is available and up to date. Otherwise, use the first suitable backup server.

If the command returns `openssl: command not found`, install the package as the <mark style="color:red;">**root user**</mark>: `sudo apt-get install openssl -y`.

## Configuring a Fixed Server for an Existing Electrum Installation

If Electrum was installed before this guide was updated, configure a fixed server manually.&#x20;

All commands must be executed in the **"Shell Client"** as the <mark style="color:green;">user created for the site</mark>.&#x20;

Before proceeding, select a server by following the instructions in the "Checking Server Availability" section above. If you select a server other than the primary one, specify it in step 2.&#x20;

Complete steps 1–3 consecutively without pauses. The cron job restarts the wallets every 30 minutes and may restart them between steps using the previous settings.



1. Stop both wallets:

{% code overflow="wrap" %}
```
cd ~ && { electrum_in/Electrum-4.4.6/run_electrum stop -P; electrum_out/Electrum-4.4.6/run_electrum stop -P; }
```
{% endcode %}

A `Daemon stopped` or `Daemon not running` response for each wallet is normal.

2. Configure the fixed server (the command should return six lines containing `true`):

{% code overflow="wrap" %}
```
cd ~ && electrum_in/Electrum-4.4.6/run_electrum setconfig auto_connect false -P --offline && electrum_in/Electrum-4.4.6/run_electrum setconfig oneserver false -P --offline && electrum_in/Electrum-4.4.6/run_electrum setconfig server electrum.blockstream.info:50002:s -P --offline && electrum_out/Electrum-4.4.6/run_electrum setconfig auto_connect false -P --offline && electrum_out/Electrum-4.4.6/run_electrum setconfig oneserver false -P --offline && electrum_out/Electrum-4.4.6/run_electrum setconfig server electrum.blockstream.info:50002:s -P --offline
```
{% endcode %}

The `oneserver false` setting disables single-server mode if it was previously enabled.

3. Start the wallets:

```
cd ~ && bash start_or_restart_electrum_daemon2.sh
```

4. After one minute, check the connection and wallet status using the commands provided in steps 28–31 of this guide.
5. After 30–40 minutes, once the next scheduled cron restart has occurred, repeat the check. The settings should remain unchanged.

If the check returns `"auto_connect": true` or displays a different server, repeat steps 1–4.

{% hint style="warning" %}
If Electrum was installed using a different guide or version, the directories may have different names or be located deeper in the directory structure.&#x20;

The command `ls -d ~/*/Electrum-*/ ~/*/*/Electrum-*/ 2>/dev/null` will display the actual directories. In the commands above, replace `cd ~` with the command to navigate to the directory containing `electrum_in` and `electrum_out` (for example, `cd ~/electrum`), and replace `Electrum-4.4.6` with your installed version.

&#x20;If only one wallet is installed (for example, only `electrum_out` for auto-payouts), remove the parts of the commands related to the missing wallet. Otherwise, the command in step 2 will stop at the first error without applying any changes.
{% endhint %}

## Changing the Server

If the primary server is inaccessible from your hosting environment, follow steps 1–4 in the previous section. In step 2, replace `electrum.blockstream.info:50002:s` with a backup server from the table that has passed the availability check.

## Manual Payout

If an auto-payout has failed and you are sending BTC manually:

* First, check the TXID from the exchange request in a block explorer (for example, [mempool.space](https://mempool.space)) to avoid making a duplicate payout.
* If the TXID cannot be found in the block explorer, do not initiate a new payout until you have determined what happened to the original transaction. The signed transaction may have been retained by the Electrum server and could be broadcast to the network later, resulting in a duplicate payout to the customer.
* Obtain the recipient's address only from the exchange request in the admin panel, not from the Electrum wallet history.
* Verify the entire recipient address, not just the first and last characters, as well as the payout amount.
* Do not increase the transaction fee (RBF) for a transaction that you did not initiate yourself.

## Continuing Configuration

After installing Electrum on the server, configure the connection to the Electrum wallets in the admin panel:

* [Instructions for setting up a merchant to receive BTC](https://premium.gitbook.io/main/en/basic-settings/merchants-and-auto-payments/merchants/electrum)
* [Instructions for setting up a merchant for BTC payouts](https://premium.gitbook.io/main/en/basic-settings/merchants-and-auto-payments/auto-payments/electrum)
