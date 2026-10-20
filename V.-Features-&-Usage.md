### Logging
Stripe events are logged through the doctype **Stripe Log**. The data saved in this doctype are `datetime_received`, `event_id`, `event_type` and `event_data`. If the webhook receiver encounters any issue, Stripe Log can help in diagnosing and troubleshooting.

In addition, Stripe Log is registered as a log-type doctype. So, Stripe Logs can be automatically cleaned up by Frappe's scheduler. To allow automatic cleanup:
  1. Open Log Settings.
  2. Add a row in the table.
  3. Choose Stripe Log and set your frequency (default is 30).
  4. Click **Save**.

### Accounting Automation
The entire accounting of a single Stripe transaction is recorded through the doctype **Merchant Payment**. Fields `source`, `payment_status`, `payment_method`, 'customer`, 'associated_payment_request`, `associated_sales_order`, `associated_sales_invoice`, `associated_subscription`, `associated_payment entry` are found in the doctype

Merchant Payment is based on the Stripe object [Balance Transaction](https://docs.stripe.com/api/balance_transactions) so fields `created`, `available_on`, `gross_amount`, `net_amount` and `merchant_fee` are also part of it.

#### Troubleshooting: Missing Information
If the automation fails to complete the information (missing `merchant_transaction_id`, `gross_amount`, `net_amount`, etc.) the button Update Transaction Details is available to help automatically fill in the missing fields. To use the button:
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

### Subscription
Once a Subscription is set up, Stripe Plus automates the payment for every invoice created for it. If there are no unpaid sales invoices, an advance payment will be created instead and will be allocated later on. 

#### Feature: Subscriptions Portal (for Customers)
Customers can access view and modify their subscriptions via the portal. In the portal, the customer can change their payment method, request for a plan change, subscription cancellation or renewal. The payment method change can be immediately done by the customer in the portal but the requests require admin approval.

#### Feature: Apply an Update Request
In the Subscription doc, an admin can approve or decline an update request. 

