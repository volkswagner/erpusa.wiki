### Stripe Plus Checkout
**Stripe Plus** extends the features of the Payments app by allowing other payment methods aside from card payment, and customizing the checkout page. 

#### Enabling Stripe Plus
  1. Go to Stripe Plus Settings.  
  2. Click the *Enable Stripe Plus* checkbox.
  3. Click **Save**.

When Stripe Plus is enabled, the following fields will be available in Payment Request:
  1. `do_not_create_invoice` By default, the accounting automation creates a Sales Invoice for a Sales Order and then allocate the created Payment Entry to it. To disable the behavior, uncheck the field so no Sales Invoice will be made and the Payment Entry is allocated to the Sales Order. (Requires Advanced Features to be set up)
  2. `payment_method_configuration` A set of payment methods that will appear in the customer's checkout page. If the field is empty, the default payment method configuration of the Stripe account will be used. (For more information, see [Payment Method Configuration])(https://docs.stripe.com/payments/payment-method-configurations))

#### Customizing the Checkout/Payment Page (Optional)
The header of the Checkout/Payment page displays the company’s name and logo. But in the Stripe Plus Settings, these can be overridden. To override them, set a value for the ```payment_page_company_name``` and ```payment_page_company_logo``` fields.

***

### Stripe Payment Method Configuration
A **Stripe Payment Method Configuration** is a collection of payment methods. It is customizable and can be chosen for a specific Customer or Payment Request.

Configurations readily available in one’s Stripe account (in stripe.com) can still be added by importing and Configurations created in ERPNext are automatically synced and added to stripe.com.

Note: Configurations modified in the stripe.com dashboard isn't automatically synced with Stripe Plus' Stripe Payment Method Configuration.

#### Importing Stripe Payment Method Configuration
  1. Go to the Stripe Payment Method Configuration List.  
  2. Click the *Import from Stripe Account* button. This will ask for a Stripe account to use.  
  3. Select the Stripe account you want to import configurations from and proceed. A pop-up will appear with a list of Configurations not yet added to your site.  
  4. Select the Configurations to import by clicking the checkbox.  
  5. Click **Import Configurations**.
  6. Optional: Go to a Configuration and bind a customer to it by adding a customer in the Affected Customers table.

#### Creating a new Stripe Payment Method Configuration
  1. Create a new Stripe Payment Method Configuration.
  2. In the form, select a Stripe Settings and name the configuration. Then, add at least one Payment Method.  
  3. Optional: Bind a customer by adding a customer in the Affected Customers table.
  4. Click **Save**.

#### Syncing a Stripe Payment Method Configuration
  1. Go to the Stripe Payment Method Configuration List.  
  2. Select a Configuration.
  3. In the action bar, click the **Re-sync** button
  4. If the syncing is successful, a message will be displayed; otherwise, an error will be shown.

***

### Auto Repeat with Stripe Plus
In **Auto Repeat with Stripe Plus**, Stripe Plus automates the workflow by sending a Payment Request email instead of the default templated email. The Payment Request can be customized further to use a payment gateway account, similar to manually made requests. The advantage of using Auto Repeat with Stripe Plus is the hands-free accomplishment of (1) generating a recurring Sales Invoice, (2) making a Payment Request, and (3) creating a Payment Entry.

To set up an Auto Repeat with Stripe, read [Configuring Auto Repeat with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-auto-repeat-with-stripe-plus).

### Configuring Auto Repeat with Stripe Plus
Once the Auto Repeat is initially set up, do the following.
  1. Click the Notification tab.
  2. Navigate to the Stripe Plus section.
  3. Check `send_payment_request`. Doing so will automatically check `notify_by_email`.
  4. Enter the recipients, subject and message of the email. Remember to include the ```{{ payment_url }}``` string.
  5. Go back to the Stripe Plus section and set a Payment Gateway Account if needed,
  6. If it’s for Stripe, choose a Payment Method Configuration.
  7. Click **Save**.

***

### Custom Payment Gateway
There are a lot of advantages in using a Payment Gateway Account. Apart from allowing customers to pay online, Payment Gateway allows (1) associating a Ledger Account, (2) setting a default communication channel, and (3) configuring an email template to a Payment Gateway Account doc. These added features come in handy in simplifying and standardizing Payment Requests. 

These features can still be used without using the built-in Payment Gateway Platforms through a **Custom Payment Gateway**. Custom Payment Gateway is a Stripe Plus setup that emulates a standard Payment Gateway Account. It can be used in Payment Requests like a standard Payment Gateway Account without the complications of payment_url and checkout page—only the added features. Below are the chronological instructions to setup a Custom Payment Gateway.

#### I. Configuring Custom Gateway Settings
A user-made Gateway Settings is the foundation and the most crucial. This imitates the DocTypes Stripe Settings, Razorpay Settings, etc:
  1. Create a new DocType.
  2. Name it with a **Settings **suffix. (For example, **Check Settings**)
  3. Add a Data-type field named **settings_name ** and make it mandatory.
  4. In the settings of the DocType, 
     - Check the Custom? field. This is crucial as this will recognize the doctype as a Custom Gateway Setting.
     - Set the naming convention to fieldname and write ‘settings_name’.
  5. Click **Save**.

#### II. Configuring Doc for the Custom Gateway Settings
  1. Similar to configuring a Stripe Settings, a doc must be created to set up a Payment Gateway:
  2. Create a doc for the Custom Gateway Settings.
  3. Name the custom Settings.
  4. Click **Save**.

#### III. Configuring Custom Payment Gateway:
  1. Create a new Payment Gateway doc.
  2. In the pop-up, click the *Edit Full Form* button to reveal all the necessary fields.
  3. In the form, 
     - Name the gateway. 
     - Select the Custom Gateway Settings for `gateway_settings` field
     - Select the doc you created in the `gateway_controller` field.
  4. Click **Save**.

#### IV. Configuring Custom Payment Gateway Account
  1. Create a new Payment Gateway Account doc.
  2. In the form, select the Custom Payment Gateway doc in the `payment_gateway` field and select the associated Account in `payment_account`.

When the setup is done, it can now be used for Payment Request.
 ### Stripe Plus Checkout
**Stripe Plus** extends the features of the Payments app by allowing other payment methods aside from card payment, and customizing the checkout page. 

#### Enabling Stripe Plus
  1. Go to Stripe Plus Settings.  
  2. Click the *Enable Stripe Plus* checkbox.
  3. Click **Save**.

When Stripe Plus is enabled, the following fields will be available in Payment Request:
  1. `do_not_create_invoice` By default, the accounting automation creates a Sales Invoice for a Sales Order and then allocate the created Payment Entry to it. To disable the behavior, uncheck the field so no Sales Invoice will be made and the Payment Entry is allocated for the Sales Order. (Requires Advanced Features to be set up)
  2. `payment_method_configuration` A set of payment methods that will appear in the customer's checkout page. If the field is empty, the default payment method configuration of the Stripe account will be used. (For more information, see [Payment Method Configuration])(https://docs.stripe.com/payments/payment-method-configurations))

#### Customizing the Checkout/Payment Page (Optional)
The header of the Checkout/Payment page displays the company’s name and logo. But in the Stripe Plus Settings, these can be overridden. To override them, set a value for the ```payment_page_company_name``` and ```payment_page_company_logo``` fields.

***

### Stripe Payment Method Configuration
A **Stripe Payment Method Configuration** is a collection of payment methods. It is customizable and can be chosen for a specific Customer or Payment Request.

Configurations readily available in one’s Stripe account (in stripe.com) can still be added by importing and Configurations created in ERPNext are automatically synced and added to stripe.com.

Note: Configurations modified in the stripe.com dashboard isn't automatically synced with Stripe Plus' Stripe Payment Method Configuration.

#### Importing Stripe Payment Method Configuration
  1. Go to the Stripe Payment Method Configuration List.  
  2. Click the *Import from Stripe Account* button. This will ask for a Stripe account to use.  
  3. Select the Stripe account you want to import configurations from and proceed. A pop-up will appear with a list of Configurations not yet added to your site.  
  4. Select the Configurations to import by clicking the checkbox.  
  5. Click **Import Configurations**.
  6. Optional: Go to a Configuration and bind a customer to it by adding a customer in the Affected Customers table.

#### Creating a new Stripe Payment Method Configuration
  1. Create a new Stripe Payment Method Configuration.
  2. In the form, select a Stripe Settings and name the configuration. Then, add at least one Payment Method.  
  3. Optional: Bind a customer by adding a customer in the Affected Customers table.
  4. Click **Save**.

#### Syncing a Stripe Payment Method Configuration
  1. Go to the Stripe Payment Method Configuration List.  
  2. Select a Configuration.
  3. In the action bar, click the **Re-sync** button
  4. If the syncing is successful, a message will be displayed; otherwise, an error will be shown.

***

### Auto Repeat with Stripe Plus
In **Auto Repeat with Stripe Plus**, Stripe Plus automates the workflow by sending a Payment Request email instead of the default templated email. The Payment Request can be customized further to use a payment gateway account, similar to manually made requests. The advantage of using Auto Repeat with Stripe Plus is the hands-free accomplishment of (1) generating a recurring Sales Invoice, (2) making a Payment Request, and (3) creating a Payment Entry.

To set up an Auto Repeat with Stripe, read [Setting Up Auto Repeat with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-auto-repeat-with-stripe-plus).

### Setting Up Auto Repeat with Stripe Plus
Once the Auto Repeat is initially set up, do the following.
  1. Click the Notification tab.
  2. Navigate to the Stripe Plus section.
  3. Check *Send payment request instead*. Doing so will automatically check *Notify by Email*.
  4. Enter the recipients, subject and message of the email. Remember to include the ```{{ payment_url }}``` string.
  5. Go back to the Stripe Plus section and set a Payment Gateway Account if needed,
  6. If it’s for Stripe, choose a Payment Method Configuration.
  7. Click **Save**.

***

### Custom Payment Gateway
There are a lot of advantages in using a Payment Gateway Account. Apart from allowing customers to pay online, Payment Gateway allows (1) associating a Ledger Account, (2) setting a default communication channel, and (3) configuring an email template to a Payment Gateway Account doc. These added features come in handy in simplifying and standardizing Payment Requests. 

These features can still be used without using the built-in Payment Gateway Platforms through a **Custom Payment Gateway**. Custom Payment Gateway is a Stripe Plus setup that emulates a standard Payment Gateway Account. It can be used in Payment Requests like a standard Payment Gateway Account without the complications of payment_url and checkout page—only the added features. Below are the chronological instructions to setup a Custom Payment Gateway.

#### I. Setting Up Custom Gateway Settings
A user-made Gateway Settings is the foundation and the most crucial. This imitates the DocTypes Stripe Settings, Razorpay Settings, etc:
  1. Create a new DocType.
  2. Name it with a ‘Settings’ suffix. (For example, ‘Check Settings’)
  3. Add a Data-type field named ‘settings_name’ and make it mandatory.
  4. In the settings of the DocType, 
     - Check the Custom? field. This is crucial as this will recognize the doctype as a Custom Gateway Settings.
     - Set the naming convention to fieldname and write ‘settings_name’.
  5. Click **Save**.

#### II. Setting Up Doc for the Custom Gateway Settings
  1. Similar to configuring a Stripe Settings, a doc must be created to set up a Payment Gateway:
  2. Create a doc for the Custom Gateway Settings.
  3. Name the custom Settings.
  4. Click **Save**.

#### III. Setting Up Custom Payment Gateway:
  1. Create a new Payment Gateway doc.
  2. In the pop-up, click the *Edit Full Form* button to reveal all the necessary fields.
  3. In the form, 
     - Name the gateway. 
     - Select the Custom Gateway Settings for gateway_settings field
     - Select the doc you created in the gateway_controller field.
  4. Click **Save**.

#### IV. Setting Up Custom Payment Gateway Account
  1. Create a new Payment Gateway Account doc.
  2. In the form, select the Custom Payment Gateway doc in the payment_gateway field and select the associated Account in payment_account.

When the setup is done, it can now be used for Payment Request.
 