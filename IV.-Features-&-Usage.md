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

#### Button: Retry PE