# Aifory Pro

{% hint style="danger" %}
Before setting up auto payouts, please read the [risk warning!](https://premium.gitbook.io/main/en/basic-settings/merchants-and-auto-payments/auto-payments/risk-warning)
{% endhint %}

{% hint style="info" %}
If you need to update the module on the server, please refer to the [instructions](https://premium.gitbook.io/main/en/basic-settings/faq/updating-script-files-on-the-server/how-to-update-files-on-the-server#merchant-and-auto-payout-modules).
{% endhint %}

### Settings in the Merchant's Personal Account

{% hint style="warning" %}
**Disclaimer**: when connecting your website to any service, please independently assess the potential risks of cooperation.
{% endhint %}

To get started, visit the [Aifory Pro website](https://aifory.pro/business) and click the "**Get API**" button. You will be redirected to a Telegram chat with a service representative.

<figure><img src="../../../.gitbook/assets/image (1075).png" alt=""><figcaption></figcaption></figure>

Contact a service representative to enable bank card payouts via API.

The following credentials are required for the module to operate:

* **API Key**
* **Secret Key**
* **Public Key**

For the module to work correctly, API access must allow retrieving account information and balances, creating payouts, and checking their statuses.

### Module Settings

In the admin panel, create a new auto payout in the "**Merchants**" ➔ "**Add Auto Payout**" section.

Select Aifory Pro from the drop-down list in the "**Module**" field, enter a name for the module, and click "**Save**".

<figure><img src="../../../.gitbook/assets/image (1009).png" alt=""><figcaption></figcaption></figure>

Fill in the specified authorization fields.

<figure><img src="../../../.gitbook/assets/image (1032).png" alt=""><figcaption></figcaption></figure>

**Domain** — do not fill in this field, leave it empty.

**API key** — the API Key used to connect to Aifory Pro.

**Secret key** — the Secret Key used to sign outgoing API requests.

**Public key** — the Public Key used to verify the signatures of incoming notifications from Aifory Pro.

{% hint style="info" %}
The PHP Sodium extension must be installed on your server for the module to work.
{% endhint %}

### Special Fields

<figure><img src="../../../.gitbook/assets/image (1074).png" alt=""><figcaption></figcaption></figure>

**From account** — select the Aifory Pro account from which funds will be debited when processing auto payouts.

{% hint style="info" %}
The list of available accounts is retrieved automatically via API after completing the authorization fields.
{% endhint %}

**Cron file** — [create a task](https://premium.gitbook.io/main/osnovnye-nastroiki/faq/kak-sozdat-zadanie-cron-na-servere) using the specified URL on your server.

{% hint style="info" %}
The notification URL (Webhook) is sent automatically when a payout is created.
{% endhint %}

### Currency Settings

{% hint style="warning" %}
The module supports bank card payouts in Russian rubles.
{% endhint %}

In the "**Receive**" currency settings, enter **RUB** or **RUR** in the "**Currency code**" field.

The customer must enter their bank card number in the "**To account**" field as the recipient's payment details.

{% hint style="warning" %}
Payouts via the Faster Payments System (SBP) using a phone number are not supported by this module.
{% endhint %}

### Continuing the Setup

Additional module settings are performed according to the [general setup instructions](https://premium.gitbook.io/main/en/basic-settings/merchants-and-auto-payments/merchants/general-merchant-settings).
