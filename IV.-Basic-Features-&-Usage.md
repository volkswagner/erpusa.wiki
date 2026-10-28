### Stripe Plus Checkout
**Stripe Plus** extends the features of the Payments app by allowing other payment methods aside from card payment, and customizing the checkout page. 

#### Enabling Stripe Plus

  1. Go to Stripe Plus Settings.  
  2. Click the *Enable Stripe Plus* checkbox.
  3. Click **Save**.

When Stripe Plus is enabled, the following fields will be available in Payment Request:
  1. `do_not_create_invoice` When checked, a Sales Invoice will be created for a Sales Order during Payment Entry creation. (Requires Advanced Features to be set up)
  2. `payment_method_configuration` A set of payment methods that will appear in the customer's checkout page. If the field is empty, the default payment method configuration of the Stripe account will be used. (For more information, see [Payment Method Configuration])(https://docs.stripe.com/payments/payment-method-configurations)

#### Customizing the Checkout/Payment Page (Optional)

The header of the Checkout/Payment page displays the company’s name and logo. But in the Stripe Plus Settings, these can be overridden.. To override them, set a value for the ```payment_page_company_name``` and ```payment_page_company_logo``` fields.


### Stripe Payment Method Configuration
A Stripe Payment Method Configuration is a collection of payment methods. It is customizable and can be chosen for a specific Customer or Payment Request.

Configurations readily available in one’s Stripe account (in stripe.com) can still be added by importing and Configurations created in ERPNext are automatically synced and added to stripe.com.

#### Importing Stripe Payment Method Configuration

1. Go to the Stripe Payment Method Configuration List.  
2. Click the *Import from Stripe Account* button. This will ask for a Stripe account to use.  
3. Select the Stripe account you want to import configurations from and proceed. A pop-up will appear with a list of Configurations not yet added to your site.  
4. Select the Configurations to import by clicking the checkbox.  
5. Click **Import Configurations**.
6. Optional: Go to a Configuration and bind a customer to it by adding a customer in the Affected Customers table.

#### Creating a new Stripe Payment Method Configuration:

1. Create a new Stripe Payment Method Configuration.
3. In the form, select a Stripe Settings and name the configuration. Then, add at least one Payment Method.  
4. Optional: Bind a customer by adding a customer in the Affected Customers table.
5. Click **Save**.

### Auto Repeat with Stripe Plus
In Auto Repeat, Stripe Plus automates the workflow by sending a Payment Request email instead of the default templated email. The Payment Request can be customized further to use a payment gateway account, similar to manually made requests.The advantage of using Auto Repeat with Stripe Plus is the hands-free accomplishment of (1) generating a recurring Sales Invoice, (2) making a Payment Request, and (3) creating a Payment Entry.

To set up an Auto Repeat with Stripe, read [Setting Up Auto Repeat with Stripe Plus](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups#setting-up-auto-repeat-with-stripe-plus).


 