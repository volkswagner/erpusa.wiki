Once all the necessary apps are installed, certain DocTypes must be created to make Stripe Plus Settings work. Instructions on how to create them are shown below.

## Setting Up Stripe Settings

The Stripe Settings is required for Frappe to connect with a Stripe account. To set one up, do the following:

1. Create a new Stripe Settings doc.  
2. In the form pop-up, name the Stripe Settings.  
3. For the keys, go to your [stripe.com](http://stripe.com) dashboard.  
4. In the dashboard, navigate to the bottom bar and click the *Developers* button. A menu will appear and from it, select *API Keys*.
5. Click the *Publishable Key Token* value to copy it.  
6. Navigate back to the Stripe Settings pop-up and paste the copied text to the ```publishable_key``` field.  
7. Repeat steps 5 and 6 for the *Secret Key*.  
8. Click **Save**.

## Setting Up Payment Gateway

ERPNEXT simulates online payment from customers through the Payments app. There are various payment gateways offered and Stripe is one of them. To create one, do the following:

1. Create a new Payment Gateway doc.  
2. In the pop-up, click the *Edit Full Form* button to reveal all the necessary fields.  
3. In the form, name the gateway. Select *Stripe Settings* in the ```gateway_settings``` field. Select the Stripe Settings doc you created in the ```gateway_controller``` field.
4. Click **Save**.

## Setting Up Payment Gateway Account

The Payment Gateway Account is used for accounting in ERPNEXT. In Stripe Plus, it is used to determine the Stripe account used in Payment Requests.

1. Create a new Payment Gateway Account doc.  
2. In the form, select the Payment Gateway doc in the ```payment_gateway``` field and select the Account dedicated for Stripe in the ```payment_account``` 
3. Click **Save**.

## Setting Up Basic Stripe Plus Settings

When enabled, the features of Stripe Plus Settings can be applied to Payment Requests.

1. Go to Stripe Plus Settings.  
2. Click the ‘Enable Stripe Plus’ checkbox.
3. Click ‘Save’.

## Setting Up Stripe Payment Method Configuration

Payment method configurations readily available in one’s Stripe account can still be added by importing. New payment method configurations must be added by creating a new Stripe Payment Method Configuration doc. These docs are automatically synced and added to the Stripe account.

#### Importing Stripe Payment Method Configuration

1. Go to the Stripe Payment Method Configuration List.  
2. Click the ‘Import from Stripe Account’ button. This will ask for a Stripe account to use.  
3. Select the Stripe account you want to import Configurations from and proceed. A pop-up will appear with a list of Payment Method Configuration not yet added to your site.  
4. Select the Configurations to import by clicking the checkbox.  
5. Click ‘Import Configurations’.  
6. Optional: go to a Configuration and bind a customer to it by adding a customer in the ‘Affected Customers’ table.
7. Click ‘Save’.

#### Creating a new Stripe Payment Method Configuration:

1. Go to the Stripe Payment Method Configuration List.  
2. Click the ‘Add Stripe Payment Method Configuration’ button.  
3. In the form, select a Stripe Settings and name the configuration. Add at least one payment method.  
4. Optional: bind a customer to it by adding a customer in the ‘Affected Customers’ table.
5. Click ‘Save’.

## Using Stripe Plus in Payment Request

1. Select the Payment Gateway Account for Stripe  
2. Select a Stripe Payment Method Configuration. If the field is empty, the default configuration will be used.

### Customizing the Checkout/Payment Page (Optional)

The header of the Checkout/Payment page displays the company’s name and logo. But in the Stripe Plus Settings, these can be overridden to display a different company name and logo. **To allow overriding, the payment\_page\_company\_name should have a value**. The payment\_page\_company\_logo can be empty and when it’s not provided, the company name will still be overridden.

## Setting Up Advanced Stripe Plus Settings (Optional)

The Advanced Features allows logging, notifications and accounting automation. Logging is automatically active once Advanced Features is enabled while notifications and accounting automation requires additional settings.

#### Enabling Advanced Features

1. Go to your Stripe dashboard. Navigate to the bottom bar and look for the 'Developers' menu button.  
2. Click the button and choose 'Webhooks'. Wait until a pane appears.  
3. From the pane, click the 'Add destination' button.  
4. Select all events related to Charge, Payment Intent, Setup Intent and Payout, then continue.  
5. Choose the destination type to 'Webhook endpoint', then continue.  
6. Choose a destination name and set the endpoint url to https://\<sitename\>/api/method/erpusa.stripe\_plus.api.webhook\_receiver.receive\_stripe\_events.  
7. Finally, create the destination.  
8. Once the destination is created, look for its signing secret and copy it.  
9. In the table below, add a row where the Stripe Settings is the account you used and the Signing Secret is the text you copied.

#### Enabling Email Notifications

1. Click the ‘Turn on email notifications’ checkbox.  
2. Change the notification\_method to ‘Realtime’ to get notified exactly when a payment is made and to ‘Daily Digest’ to get a summarized list of payments based on a schedule.  
3. Add at least one email address in the notification\_recipient field. For multiple recipients, separate the email addresses by a comma (,).  
4. For Daily Digest notifications, populate the Notification Schedule table. Add at least one by choosing an hour and minute precision. Add a label next to the schedule to replace the time string in the email.  
   
#### Enabling Automation for Payment Entry

Sales Invoice and Orders paid through Stripe can automatically be made with a Payment Entry as part of the Advanced Features.

1. Select an Admin or Accounts Manager for the user\_to\_authorize to allow the creation of Payment Entry in the background.  
2. Set a merchant\_fee\_account and a merchant\_fee\_cost\_center.   
3. Based on your preference, check the ‘Autosubmit payment entry’ checkbox to have the Payment Entries submitted upon creation.  
   
#### Enabling Automation for Journal Entry

Bank Deposits made by Stripe (Payouts) can automatically be accounted for via Journal Entry as part of the Advanced Features.

1. Under the ‘ERP-Stripe Accounts’ table, bind a Stripe Payout Account with an ERPNEXT account and bank account:  
   1. Select the dedicated Account for Stripe for erp\_account.  
   2. Select the Bank Account linked to the Account.  
   3. Go to your,   
2. Based on your preference, check the ‘Autosubmit journal entry’ checkbox to have the Journal Entries submitted upon creation.  