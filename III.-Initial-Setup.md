Once all the necessary apps are installed, certain DocTypes must be created to make Stripe Plus Settings work. Instructions on how to create them are shown below.

## Configuring Stripe Settings

The Stripe Settings is required for Frappe to connect with a Stripe account. To set one up, do the following:

1. Create a new Stripe Settings doc.  
2. In the form pop-up, name the Stripe Settings.  
3. For the keys, go to your [stripe.com](http://stripe.com) dashboard.  
4. In the dashboard, navigate to the bottom bar and click the *Developers* button. A menu will appear and from it, select *API Keys*.
5. Click the *Publishable Key Token* value to copy it.  
6. Navigate back to the Stripe Settings pop-up and paste the copied text to the ```publishable_key``` field.  
7. Repeat steps 5 and 6 for the *Secret Key*.  
8. Click **Save**.

## Configuring Payment Gateway

ERPNEXT simulates online payment from customers through the Payments app. There are various payment gateways offered and Stripe is one of them. To create one, do the following:

1. Create a new Payment Gateway doc.  
2. In the pop-up, click the *Edit Full Form* button to reveal all the necessary fields.  
3. In the form, name the gateway. Select *Stripe Settings* in the ```gateway_settings``` field. Select the Stripe Settings doc you created in the ```gateway_controller``` field.
4. Click **Save**.

## Configuring Payment Gateway Account

The Payment Gateway Account is used for accounting in ERPNEXT. In Stripe Plus, it is used to determine the Stripe account used in Payment Requests.

1. Create a new Payment Gateway Account doc.  
2. In the form, select the Payment Gateway doc in the ```payment_gateway``` field and select the Account dedicated for Stripe in the ```payment_account``` 
3. Click **Save**.