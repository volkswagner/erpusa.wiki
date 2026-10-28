### Logging
Stripe events are logged through the doctype **Stripe Log**. The data saved in this doctype are `datetime_received`, `event_id`, `event_type` and `event_data`. If the webhook receiver encounters any issue, Stripe Log can help in diagnosing and troubleshooting.

In addition, Stripe Log is registered as a log-type doctype. So, Stripe Logs can be automatically cleaned up by Frappe's scheduler. To allow automatic cleanup:
  1. Open Log Settings.
  2. Add a row in the table.
  3. Choose Stripe Log and set your frequency (default is 30).
  4. Click **Save**.

### Accounting Automation: Stripe Objects
Stripe objects sent to the webhook receiver are recorded in the database and saved accordingly:
  1. Charge: Stripe Transaction
  2. Payment Intent: Stripe Transaction
  3. Payout: Stripe Payout

The objects saved depend on the configuration set for the webhook destination.

### Accounting Automation: Payment Entry
The entire accounting of a single Stripe transaction is recorded through the doctype **Merchant Payment**. Fields `source`, `payment_status`, `payment_method`, 'customer`, 'associated_payment_request`, `associated_sales_order`, `associated_sales_invoice`, `associated_subscription`, `associated_payment entry` are found in the doctype

Merchant Payment is based on the Stripe object [Balance Transaction](https://docs.stripe.com/api/balance_transactions) so fields `created`, `available_on`, `gross_amount`, `net_amount` and `merchant_fee` are also part of it.

### Accounting Automation: Journal Entry
Whenever Stripe sends out a Payout object, a counterpart Journal Entry is created. During creation, Stripe Plus checks for the account's minimum balance and then makes its own calculation for the total based on the saved Stripe Transaction in the database. If the Stripe payout and calculation totals match, a Journal Entry will be successfully made. If they don't match, an email will be sent to the admin with varying content depending on the minimum balance amount:
   1. If minimum balance is greater than zero, the amount will be specified in the email.
   2. If minimum balance is zero, a tabulation of the calculation will be presented including the totals of the Fees, Charges, Refunds and Adjustments.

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

### Auto Repeat with Stripe Plus
In Auto Repeat, Stripe Plus automates the workflow by sending a Payment Request email instead of the default templated email. The Payment Request can be customized further to use a payment gateway account, similar to manually made requests.The advantage of using Auto Repeat with Stripe Plus is the hands-free accomplishment of (1) generating a recurring Sales Invoice, (2) making a Payment Request, and (3) creating a Payment Entry.

To set up an Auto Repeat with Stripe, read [Setting Up Auto Repeat with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-auto-repeat-with-stripe-plus).

### Subscription with Stripe Plus
Once a Subscription is set up, Stripe Plus creates a counterpart subscription in stripe.com. A successful sync of the subscriptions (depending if enabled in the settings) registers the customer as a portal user. Thereafter, Stripe Plus automates the payment for every invoice created for it. If there are no unpaid Sales Invoices, an Advance Payment will be created instead and will be allocated later on. 

Advance Payments are linked in the Connections tab under Selling. Clicking on the hyperlink will redirect to the Payment Entry list with filters:
  - `status` = Submitted
  - `reference_no`like pi%
  - `payment_entry_reference` is null
  - `party` = [customer]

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

To set up a Subscription with Stripe, see [Setting Up Subscription with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-subscription-with-stripe-plus).

#### Feature: Redisplay Payment Method
The subscription payment method of a customer can be reused for single payment checkout through **Redisplay Payment Method**. By default the payment details entered for the subscription auto-charging is hidden. Clicking the button allows it to be visible and reusable in all future checkouts without the need for re-entering the details. To use the feature, click the Tools dropdown and select **Redisplay Payment Method**.

#### Feature: Look for Unallocated Payments
If there are Stripe payments that are not accounted for in Advance Payments or unassigned to a Sales Invoice, **Look for Unallocated Payments** can come in handy. This feature queries Stripe Transactions that are not referenced in any Payment Entry, displays it to the user, and gives the option to allocate them. To use the feature:
  1. Click the Tools dropdown and select **Look for Unallocated Payments**.
  2. A pop-up will appear with a table of Stripe Transactions.
  3. Tick the transactions you want to account for and click **Allocate Payments**.
  4. Automatically, payments are created and are allocated to unpaid invoices. If there's none, they will be recorded as Advance Payments.

### Auto Repeat and Subscription Stripe Plus
With Stripe Plus, accounting in both Auto Repeat and Subscription can be streamlined. Each doctype can be uniquely configured to use Stripe and automate generation of Payment Request or Payment Entries.

Auto Repeat is best for billings where the customer prefers to manually approve/pay. Subscription is best used for consistent billing and automatic recurring payments.




