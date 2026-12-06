### Advanced Features
When the Stripe account is connected to Stripe Plus' webhook receiver, additional features will be unlocked such as logging, notifications and accounting automation (automatic payment entry and payout journal entry).

#### Enabling Advanced Features
  1. Go to your Stripe dashboard. Navigate to the bottom bar and look for the *Developers* menu button.  
  2. Click the button and choose *Webhooks*. Wait until a pane appears.  
  3. From the pane, click the **Add destination** button.  
  4. Select all events related to Charge, Payment Intent, Setup Intent and Payout, then click **Continue**.  
  5. Choose the destination type to *Webhook endpoint*, then continue.  
  6. Set a destination name and set the endpoint url to ```https://<sitename>/api/method/erpusa.stripe_plus.api.webhook_receiver.receive_stripe_events```.  
  7. Finally, create the destination.  
  8. Once the destination is created, look for its signing secret and copy it.
  9. Go back to your site and open Stripe Plus Settings. Click the Advanced Features tab.
  10. In the Signing Secret List table, add a row where the Stripe Settings is the account you used and the Signing Secret is the text you copied.

***

### Email Notifications
When Email Notifications is enabled, the admin will be notified of the customer payment updates and journal entry errors. The admin may receive the following notifications:
  1. successful customer payment (realtime or scheduled digest)
  2. failed accounting automations
  3. failed customer payment
  4. failed journal entry creation

#### Enabling Email Notifications
  1. Click the *Turn on email notifications* checkbox.  
  2. Change the ```notification_method``` to *Realtime* to get notified exactly when a payment is made or to *Daily Digest* to get a summarized list of payments based on a schedule.  
  3. Add at least one email address in the ```notification_recipient``` field. For multiple recipients, separate the email addresses with a comma (,).  
  4. For Daily Digest notifications, populate the Notification Schedule table. Add at least one by choosing an hour and minute precision. Add an optional label next to the schedule to replace the time string in the email.

***

### Logging
Stripe events are logged through the doctype **Stripe Log**. The data saved in this doctype are `datetime_received`, `event_id`, `event_type` and `event_data`. If the webhook receiver encounters any issue, Stripe Log can help in diagnosing and troubleshooting. Note: Logging is enabled by default and cannot be disabled.

In addition, Stripe Log is registered as a log-type doctype. So, Stripe Logs can be automatically cleaned up by Frappe's scheduler. To allow automatic cleanup:
  1. Open Log Settings.
  2. Add a row in the table.
  3. Choose Stripe Log and set your frequency (default is 30).
  4. Click **Save**.

***

### Accounting Automation: Stripe Objects
Stripe objects sent to the webhook receiver are recorded in the database and saved accordingly:
  1. Charge: Stripe Transaction
  2. Payment Intent: Stripe Transaction
  3. Payout: Stripe Payout

The objects saved depend on the configuration set for the webhook destination.

### Accounting Automation: Payment Entry
The entire accounting of a single Stripe transaction is recorded through the doctype **Merchant Payment**. Fields `source`, `payment_status`, `payment_method`, 'customer`, 'associated_payment_request`, `associated_sales_order`, `associated_sales_invoice`, `associated_subscription`, `associated_payment entry` are found in the doctype

Merchant Payment is based on the Stripe object [Balance Transaction](https://docs.stripe.com/api/balance_transactions) so fields `created`, `available_on`, `gross_amount`, `net_amount` and `merchant_fee` are also part of it.

#### Enabling Automation for Payment Entry
Sales Invoice and Orders paid through Stripe can automatically have a Payment Entry as part of the Advanced Features.

1. Select an Admin or Accounts Manager for the ```user_to_authorize``` to allow the creation of Payment Entry in the background.  
2. Set a ```merchant_fee_account``` and a ```merchant_fee_cost_center```.   
3. Depending on your preference, check the *Autosubmit payment entry* checkbox to have the Payment Entries submitted upon creation.

#### Troubleshooting: Missing Information
If the automation fails to complete the information (missing `merchant_transaction_id`, `gross_amount`, `net_amount`, etc.) the button **Update Transaction Details** is available to help automatically fill in the missing fields. To use the button:
  1. In the action bar, click Update Transaction Details.
  2. If the update is successful, a success message will appear and the fields will be successfully set; otherwise, an error will pop up.

#### Troubleshooting: Missing Payment Entry
If the automation fails to create a Payment Entry, the button **Retry PE** is available to help automatically create one. To use the button:
  1. Go to the Merchant Payment list.
  2. Filter the list according to either the Associated Payment Request, Sales Order or Sales Invoice, depending on the information you have.
  3. Select the first result in the list.
  4. In the action bar, click Retry PE.
  5. There can be three outcomes in retrying the payment:
     - The Payment Entry already exists so it will just be linked to the doc.
     - The Payment Entry does not exist so it will be created and linked to the doc.
     - The creation failed.

***

### Accounting Automation: Journal Entry
Whenever Stripe sends out a Payout object, a counterpart Journal Entry is created. During creation, Stripe Plus checks for the account's minimum balance and then makes its own calculation for the total based on the saved Stripe Transaction in the database. If the Stripe payout and calculation totals match, a Journal Entry will be successfully made. If they don't match, an email will be sent to the admin with varying content depending on the minimum balance amount:
   1. If minimum balance is greater than zero, the amount will be specified in the email.
   2. If minimum balance is zero, a tabulation of the calculation will be presented including the totals of the Fees, Charges, Refunds and Adjustments.

#### Enabling Automation for Journal Entry
Bank Deposits made by Stripe (Payouts) can automatically be accounted for via Journal Entry as part of the Advanced Features. This requires an existing payout in your Stripe dashboard.

   1. Under the ERP-Stripe Accounts table, bind a Stripe Payout Account with an ERPNEXT account and bank account:  
      - Select the dedicated Account for Stripe for ```erp_account```.  
      - Select the Bank Account for ```erp_bank_account```.  
      - Go to your Stripe dashboard and select a Payout
      - In the Payout details, look for the bank account ID (format: ```ba_xxxxxxxxxx```) and copy it.
      - Paste the copied ID to the ```stripe_payout_account```.
   2. Depending on your preference, check the *Autosubmit journal entry* checkbox to have the Journal Entries submitted upon creation.

***

### Subscription with Stripe Plus
A Subscription can be autocharged via Stripe Subscription or Setup Intent. Both methods requires the customer to set up a payment method but the way the payments are applied to Sales Invoices are different.

In Subscription method, Stripe Plus creates a counterpart subscription in stripe.com. A successful sync of the subscriptions (depending if enabled in the settings) registers the customer as a portal user. Thereafter, Stripe Plus automates the payment for every invoice created for it. If there are no unpaid Sales Invoices, an Advance Payment will be created instead and will be allocated later on. 

In Setup Intent, Stripe Plus creates an off-session charge after the creation of the current period's Sales Invoice.

Advance Payments are linked in the Connections tab under Selling. Clicking on the hyperlink will redirect to the Payment Entry list with filters:
  - `status` = Submitted
  - `reference_no` like pi%
  - `payment_entry_reference` is null
  - `party` = [customer]

#### Configuring Subscription with Stripe Plus
**Important**: Integrating Stripe Plus to Subscription locks the fields ```generate_invoice_past_due_date```, ```submit_generated_invoice``` and ```generate_invoice_at```. This ensures compatibility and error-free accounting.
  1. Set up the Subscription.
  2. Go to the Stripe Plus section.
  3. Set a friendly_name. *This will override the Subscription ID in emails and in the portal page.*
  4. Check *Autocharge with Stripe*. This serves as the trigger to create the Subscription in [Stripe.com](http://stripe.com/).
  5. Choose between *Subscription* and *Setup Intent* for the *Autocharge Method*.
  6. Choose a *Payment Method*. Note: Selecting one automatically populates both the Payment Method and Payment Gateway Account fields if they are linked.
  7. Choose a *Payment Gateway Account*.
  8. Choose a *Payment Method Configuration*,
  9. Choose a Contact doc for the *User Account Representative*. Note: The Contact doc by default is autopopulated by the Customer's default Contact.
  10. Click **Save**.

After saving, the Stripe Subscription will be created in the background and refreshing the page will reveal the Email Status and Payment URL. The Customer will then receive an email to set up a default payment method. To prevent issues with the accounting automation, the email will be sent on the day when the Subscription starts.

When the Customer successfully makes the initial payment, the ERPNext Subscription will finally be synced with Stripe. The Stripe Subscription ID and Status fields will be exposed and an intro message will appear that indicates the current Subscription status.

#### Feature: Subscriptions Portal (for Customers)
Customers can access, view and modify their subscriptions via the **portal**. In the portal, the customer can change their payment method, request for a plan change, a subscription cancellation or renewal. The payment method change can be immediately done by the customer in the portal but the requests require admin approval.

#### Feature: Apply an Update Request
In the Subscription doc, an admin can approve or decline a customer's update request. Pending update requests are linked in the Connections section under Management. Clicking the hyperlink redirects to the list of Subscription Update Requests for the Subscription.

To apply an Update Request, click the Tools dropdown and select **Apply Update Request**. A table of requests will be displayed with rows showing details for each request. Choose a request to apply by clicking the Apply button found in each row. Depending on the type of request, the button behaves differently:
  1. Cancellation:
      a. If the `cancellation_date` is on the day or past the `subscription_end_date`, the subscription will be cancelled immediately.
      b. If the `cancellation_date` is in the future, the `subscription_end_date` will be changed and the tab will automatically scroll to the field.
  2. Resubscription
      a. If the `resubscription_date` is on the day or past the `subscription_start_date`, the subscription will be renewed immediately.
      b. If the `resubscription_date` is in the future, the `subscription_start_date` will be changed and the tab will automatically scroll to the field.
  3. Plan Change
      [No additional actions]

In addition, a prompt will appear where the admin can add approval notes before the update is applied.

To set up a Subscription with Stripe, see [Configuring Subscription with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-subscription-with-stripe-plus).

#### Feature: Redisplay Payment Method
The subscription payment method of a customer can be reused for single payment checkout through **Redisplay Payment Method**. By default the payment details entered for the subscription auto-charging is hidden. Clicking the button allows it to be visible and reusable in all future checkouts without the need for re-entering the details. To use the feature, click the Tools dropdown and select **Redisplay Payment Method**.

#### Feature: Look for Unallocated Payments
If there are Stripe payments that are not accounted for in Advance Payments or unassigned to a Sales Invoice, **Look for Unallocated Payments** can come in handy. This feature queries Stripe Transactions that are not referenced in any Payment Entry, displays it to the user, and gives the option to allocate them. To use the feature:
  1. Click the Tools dropdown and select **Look for Unallocated Payments**.
  2. A pop-up will appear with a table of Stripe Transactions.
  3. Tick the transactions you want to account for and click **Allocate Payments**.
  4. Automatically, payments are created and are allocated to unpaid invoices. If there's none, they will be recorded as Advance Payments.

#### Feature: Migrate to Setup Intent
An ERPNext Subscription autocharged with Stripe Subscription can be changed to Setup Intent via **Migrate to Setup Intent**. The migration obtains the customer and the payment method information, and transfers it to a new Setup Intent. The Setup Intent will then be bound to the ERPNext Subscription while the Stripe Subscription will be cancelled.

There are two prerequisites to ensure that no complications will be encountered after the migration. The Subscription must not have:
  1. unpaid Sales Invoices; and
  2. unallocated Advance Payments

To use the feature:
  1. Click the Tools dropdown and select **Migrate to Setup Intent**.
  2. The screen will freeze will migration is undergoing.
  3. If the migration is successful, a pop up will appear.

### Auto Repeat vs. Subscription Stripe Plus
With Stripe Plus, accounting in both Auto Repeat and Subscription can be streamlined. Each doctype can be uniquely configured to use Stripe and automate generation of Payment Request or Payment Entries.

Auto Repeat is best for billings where the customer prefers to manually approve/pay. Subscription is best used for consistent billing and automatic recurring payments.