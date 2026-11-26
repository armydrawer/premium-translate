# Using Electrum on a Computer (Wallet Synchronization)

If you want to use the **Electrum** wallet on your computer as well, keep the following points in mind:

* The wallet on the server and the wallet on your computer do not automatically synchronize incoming transactions. For example, if new addresses are created on the server wallet and funds are received there, these addresses will not automatically appear on the computer wallet. If you need detailed information about incoming transactions on your computer wallet, you’ll need to manually synchronize it. Instructions on how to do this are provided below.
* The balance displayed in the computer wallet may be incorrect until a spending transaction is made directly from the exchange. While this issue is not widespread or fully confirmed, it has been observed during testing.

To use Electrum on your computer, download Electrum **4.8.4** for your operating system from the [official website](https://download.electrum.org/4.8.4/), for example, [electrum-4.8.4-portable.exe](https://download.electrum.org/4.8.4/electrum-4.8.4-portable.exe) for Windows.&#x20;

Version 4.8.4 fixes the CVE-2026-117601 vulnerability: a fake transaction spending funds from the wallet can no longer appear in its transaction history.&#x20;

However, a malicious server can still display a fake unconfirmed incoming payment in version 4.8.4. Therefore, an incoming payment should only be considered received once it has been confirmed in a block.

{% hint style="warning" %}
Version 4.8.4 is intended for use on your computer only. Electrum 4.4.6 must remain installed on the exchange server, and wallets intended for use on the server must be created using version 4.4.6 (step 9 of the [installation guide](https://premium.gitbook.io/main/en/basic-settings/electrum-module/installing-and-configuring-electrum-2-wallets)).
{% endhint %}

Install Electrum 4.8.4 and open a copy of the server wallet by following the instructions below.

## Wallet Synchronization

1. In the ISP Manager control panel, go to the **"Sites"** section, select the desired site with a single click, and click on **"Log in as owner"**.
2. Open the **"File Manager"** section.
3.  Navigate to the wallet directory: `electrum_in/Electrum-4.4.6/electrum_data/wallets/` for the receiving wallet or `electrum_out/Electrum-4.4.6/electrum_data/wallets/` for the payout wallet (if Electrum was installed using the old installation guide, the directory is `Electrum/Electrum-X.X.X/electrum_data/wallets/`, where `X.X.X` is the Electrum version).

    <figure><img src="../../.gitbook/assets/image (1475)_eng.png" alt=""><figcaption></figcaption></figure>
4.  Download the `default_wallet` wallet file to your computer and rename it to distinguish between the receiving and payout wallets, for example, `default_wallet_in` and `default_wallet_out`.

    <figure><img src="../../.gitbook/assets/image (1476)_eng.png" alt=""><figcaption></figcaption></figure>
5. Close **Electrum** on your computer, save the downloaded file to a convenient folder, and launch Electrum again. Open the saved file using the **"File"** -> **"Open"** menu. After that, the wallets will be synchronized.

{% hint style="danger" %}
A wallet file opened in Electrum 4.8.4 is converted to a newer format.&#x20;

Do not upload it back to the server: Electrum 4.4.6 on the server will not be able to open it.&#x20;

Use the original wallet files created in Electrum 4.4.6 for the server.
{% endhint %}

## Server Configuration

Configure Electrum on your computer to use one of the servers listed in the "Electrum Server" section of the [installation guide](https://premium.gitbook.io/main/en/basic-settings/electrum-module/installing-and-configuring-electrum-2-wallets). It does not have to be the same Electrum server used by your exchange.

1. Open the **"Tools"** -> **"Network"** menu.&#x20;
2. In the **"Connection mode"** field, select **"Manual server selection"** (in Electrum 4.4.6, uncheck **"Select server automatically"** instead).&#x20;
3. In the **"Server"** field, enter the selected server, for example, `electrum.blockstream.info:50002:s`, press **Enter**, and close the window.&#x20;
4. 4\. Open the **"Network"** window again and make sure the setting has been saved.

Do not select the **"Connect only to a single server"** mode: according to the Electrum documentation, it is intended only for use with your own server.

## Manual Payout

If an auto-payout has failed and you are sending BTC manually from your computer:

* First, check the TXID from the exchange request in a block explorer (for example, [mempool.space](https://mempool.space)) to avoid making a duplicate payout.
* If the TXID cannot be found in the block explorer, do not initiate a new payout until you have determined what happened to the original transaction. The signed transaction may have been retained by the Electrum server and could be broadcast to the network later, resulting in a duplicate payout to the customer.
* Obtain the recipient's address only from the exchange request in the admin panel, not from the Electrum wallet history.
* Verify the entire recipient address, not just the first and last characters, as well as the payout amount.
* Do not increase the transaction fee (RBF) for a transaction that you did not initiate yourself.
