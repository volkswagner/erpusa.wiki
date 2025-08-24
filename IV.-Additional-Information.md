### Stripe Plus Automation Workflows
There are two automation workflows that Stripe Plus facilitates—one for customer payments and one for payouts.

#### Customer Payment Workflow
The Customer Payment workflow starts with a Payment Request that is sent via email. The email has a link where the customer will pay through Stripe. Once the customer completes the payment, Stripe will notify your site in the form of a webhook. This webhook event will then be logged through Stripe Log and will be recorded as a Stripe Transaction doc. If multiple events refer to the same transaction, the Stripe Transaction doc will just be updated instead of being created again. Afterwards, a confirmation email will be sent to the customer if the transaction concerns a Charge; otherwise, no succeeding action will be done. After the email is sent, a Merchant Payment doc will be made/updated. And if the Charge has the status succeeded, it will proceed to the accounting workflow. The Charge will be checked if it’s a payment for a Sales Invoice or a Sales Order. If it’s the former, a Payment Entry will be created and no further action will ensue. If it’s the latter, the Payment Request will be checked if do_not_create_sales_invoice is enabled. If it is, Payment Entry will be created and if it’s not, a Sales Invoice will be created first.


<img width="601" height="1621" alt="Customer Payment Workflow" src="https://github.com/user-attachments/assets/85843e51-f7a0-441c-97ac-8adeb0d21762" />

#### Stripe Payout Workflow
When a Stripe Payout is close to being paid, Stripe will notify your site in the form of a webhook. The webhook event is logged through Stripe Log and will be recorded as a Stripe Payout doc. Then, if the Payout status is paid, all the Stripe Transaction docs involved in the payout will be updated. Afterwards, a computation will be performed to determine if there are additional charges and adjustments that Stripe Plus may not have accounted for. The computation will then be compared to the total sent by Stripe. If the totals match, a Journal Entry will be created. If there are discrepancies in the totals, the user will be notified of it through email.

<img width="621" height="952" alt="Stripe Payout Workflow" src="https://github.com/user-attachments/assets/4e9e7f6b-de3d-4e5a-ad82-4a6f07b43019" />

