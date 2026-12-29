# Receipt check OnlyPDF

The OnlyPDF module is designed to automatically check PDF payment receipts for signs of forgery using the external OnlyPDF service.

The module allows you to:

* Require customers to upload original PDF receipts for selected exchange directions.
* Automatically check the authenticity of uploaded receipts.
* Restrict payment confirmation depending on the check result.
* Detect the reuse of identical receipts across different orders.
* Manually check PDF receipts from the administration panel.
* View the history of receipt checks.

### Enabling the module

To use OnlyPDF, activate the following two modules in the **Modules** section:

* Payment checks.
* Receipt check OnlyPDF.

<figure><img src="../../.gitbook/assets/image (994).png" alt=""><figcaption></figcaption></figure>

An OnlyPDF API token is required to connect the service. Contact OnlyPDF through its Telegram bot [@onlypdf\_robot](https://t.me/onlypdf_robot) to obtain the token.

In the bot, subscribe to the required channels, purchase a check package, and select “API” → “Get token” (Получить токен). Without the required subscriptions, the service will not perform checks, even if your package is active.

We recommend using a separate OnlyPDF account for each exchange website. If several websites use the same token, they share the package expiration date and check limit.

For more information, see the [OnlyPDF API documentation](https://telegra.ph/API-bota-onlypdf-robot-11-13).

### Module configuration

Go to **Modules → OnlyPDF**.

<figure><img src="../../.gitbook/assets/image (996).png" alt=""><figcaption></figcaption></figure>

The following settings are available:

| Setting                                       | Description                                                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Token                                         | The API token obtained from OnlyPDF.                                                                                      |
| Action if the result is "fake, not a receipt" | Determines the system's response when a forged receipt or a file that is not recognized as a payment receipt is detected. |
| Action if the result is "undefined"           | Determines the system's response when the service cannot establish the authenticity of a receipt.                         |
| Number of files for upload                    | The maximum number of upload attempts when a file is not recognized as a receipt. Available values range from 1 to 5.     |
| Text: Upload files                            | The message displayed to the customer in the receipt upload form.                                                         |
| Text: Hide button "Paid"                      | The message displayed when the payment confirmation button is hidden as a result of a receipt check.                      |

Two actions are available for the "fake, not a receipt" and "undefined" results:

* **Hide button "Paid"** — the customer cannot mark the order as paid using the corresponding button.
* **Admin notification** — the result itself does not prevent the customer from clicking the button, and a notification is sent to the administrator if notifications have been configured.

After configuring the settings, click **Save**.

By default, the payment confirmation button is hidden for “fake, not a receipt” results, while “undefined” results trigger an administrator notification without restricting the button. The default number of upload attempts is 2, including the initial upload. If the last file is still not recognized as a receipt, the action configured for a fake receipt is applied.

#### Checking the connection

The **Work status** section is located at the bottom of the settings page.

Click **Check**. If the connection is successful, the system displays information about the connected OnlyPDF package, the available check limit, and its expiration date.

### Configuring an exchange direction

OnlyPDF receipt checking is enabled individually for each exchange direction.

1. Go to **Exchange directions**.
2. Open the required exchange direction.
3. Go to the **Payment checks** tab.
4. Select the order statuses in which customers are allowed to upload payment receipts.
5. Set **Disable "I paid" button before loading receipt** to **Yes**.
6. Set **OnlyPDF** to **Yes**.
7. Save the changes.

<figure><img src="../../.gitbook/assets/image (998).png" alt=""><figcaption></figcaption></figure>

OnlyPDF is recommended for exchange directions where customers make transfers themselves and then confirm payment by clicking the "I paid" button.

For the initial upload, exchange directions with OnlyPDF enabled accept PDF files up to 5 MB. The website's overall upload limit may further restrict the maximum file size.

#### Configuring Cron

While the customer remains on the order page, the result is checked automatically. If the customer closes the page after uploading the receipt, Cron is required to continue the check.

1. In the administration panel, go to Settings → Cron and find the OnlyPDF task.
2. Leave the server execution setting at its default value (execution on request). If the website’s general Cron is working correctly, the last execution time should update every minute.
3. If the execution time is missing or outdated, configure the job on the server to run once per minute. Use the general URL `https://your_website/cron.html` or the individual URL `https://your_website/cron-onlypdf_cron.html`.
4. Click the Cron file button and copy the full URL from the administration panel, including the hcron parameter if present.

For detailed instructions, see [How to Create a Cron Job on a Server?](https://premium.gitbook.io/main/en/basic-settings/faq/how-to-create-a-cron-job-on-a-server)

### How receipt checking works

After creating an order and making a transfer, the customer must upload the original PDF receipt obtained from their bank or payment service.

Once uploaded, the file is automatically submitted to OnlyPDF for verification.

While the check is in progress, a processing message is displayed to the customer and the "I paid" button is hidden.

The subsequent behavior of the system depends on the check result and module settings.

| Check result  | Description                                                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| genuine       | The service has identified the receipt as genuine. OnlyPDF does not restrict payment confirmation.                                                       |
| fake          | Signs of forgery have been detected. The corresponding action configured in the module settings is applied.                                              |
| not a receipt | The uploaded file has not been recognized as a payment receipt. The customer may be prompted to upload another file within the configured attempt limit. |
| undefined     | The service could not determine the authenticity of the receipt. The corresponding configured action is applied.                                         |
| wait check    | The receipt check is still in progress.                                                                                                                  |
| not check     | The check could not be completed successfully, for example due to a technical error.                                                                     |

**Important:** checking the authenticity of a PDF receipt does not confirm that funds have actually been received. The operator must verify receipt of funds before completing an exchange.

In the event of a technical error or a prolonged service response, the payment confirmation button may become available without a successfully completed receipt check.

If the service does not respond for about a minute, the check limit has been exhausted, or the required bot channel subscriptions are missing, the “I paid” button may become available even when the check has not finished or has not been performed. There is no separate configurable action for the “Not checked” result; the reason can be viewed in the order.

OnlyPDF does not compare the payment amount or recipient details against the order, does not automatically change the order status, and does not automatically check receipts for orders created via the API. The operator must independently confirm that the funds have been received.

Use an original PDF from the bank or payment service app. A re-saved or converted PDF may be identified as forged. Every check, including repeated checks and checks of files that turn out not to be receipts, consumes the package limit.

### Viewing check results in an order

Receipt check results are available in the **Orders** section, within the corresponding order.

Depending on the service response, the **OnlyPDF** section may display:

* Check result.
* Bank name.
* Risk percentage.
* Service comments and detected signs of forgery.
* Information about payments found.
* IDs of other orders in which an identical file has previously been checked.

If the same file has been used in multiple orders, the OnlyPDF section displays a corresponding warning along with the IDs of those orders.

To perform another check of an uploaded PDF receipt, click **Check** in the OnlyPDF section.

The operator can also view or delete the attached payment receipt.

### Manual receipt checking

The module allows operators to check PDF receipts directly from the administration panel, regardless of whether the receipts were uploaded by customers on the website.

Go to **Orders → OnlyPDF**.

To check a receipt:

1. Select a PDF receipt up to 5 MB in the **File** field.
2. If necessary, enter an existing order ID in the **Order ID** field.
3. Click **Check**.
4. Wait for the result to appear in the check log.

Entering an order ID is optional. A receipt can be checked without associating it with a specific order.

A manual receipt check does not change the order status or automatically confirm payment.

### Check log

The history of performed checks is available in **Orders → OnlyPDF**.

The following information is displayed for each record:

* Check date.
* Check source.
* Associated order ID, if specified.
* File name.
* Check result.

Records can be filtered by order ID, date range, and check result.

### Configuring notifications

To receive administrator notifications about problematic automatic receipt checks, configure the corresponding notification template.

Notifications are optional: results are saved in the order and the check log regardless of whether notifications are enabled. Both email and Telegram are supported. For Telegram, open the Telegram templates section under Messages, select the OnlyPDF administrator notification, enter the message text, and enable sending. Notifications for problematic automatic check results may be sent regardless of the configured action for the “I paid” button. If another upload is permitted because the file was not recognized as a receipt, no notification is sent until the final result.

To configure email notifications:

1. Go to **Messages → E-mail templates**.
2. Select **OnlyPDF** from the administrator notification list.
3. Enable notifications.
4. Specify the email subject, message body, and recipient address if necessary.
5. Save the changes.

The following tags are available in the notification message:

* `[bid_id]` — order ID.
* `[text]` — OnlyPDF check result.

### Troubleshooting

If receipt checking does not work:

* Make sure both required modules are activated.
* Check the API token and available check limit in the Work status section.
* Make sure OnlyPDF is enabled for the relevant exchange direction.
* Verify the order statuses for which receipt uploads are enabled.
* Check the uploaded file format and size.
* If a check remains pending for an extended period, verify that Cron is running and that the OnlyPDF API is accessible from the exchange server.
