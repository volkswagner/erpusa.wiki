### Logging
Stripe events are logged through the doctype Stripe Log. The data saved in this doctype are DateTime Received, Event ID, Event Type and Event Data. If the webhook receiver encounters any issue, Stripe Log can help in diagnosing and troubleshooting.

In addition, Stripe Log is registered as a log-type doctype. So, Stripe Logs can be automatically cleaned up by Frappe's scheduler. To allow automatic cleanup:
  1. Open Log Settings.
  2. Add a row in the table.
  3. Choose Stripe Log and set your frequency (default is 30).
  4. Click **Save**.
