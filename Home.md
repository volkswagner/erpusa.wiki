## erpUSA
An extension of ERPNext with goodies for users in the USA.

## Table of Contents
* [Overview](https://github.com/volkswagner/erpusa/wiki/I.-Overview)
* [Installation](https://github.com/volkswagner/erpusa/wiki/II.-Installation)
* [Setup & Usage](https://github.com/volkswagner/erpusa/wiki/III.-Setup-&-Usage)
* [Other Setups](https://github.com/volkswagner/erpusa/wiki/IV.-Other-Setups)
* [Additional Information](https://github.com/volkswagner/erpusa/wiki/V.-Additional-Information)

## News & Updates
10/08/2025   **[In Development] New Feature: Advanced Add in Sales Invoice**

A new enhancement is coming to erpUSA—Advanced Add is a feature to be added to the Sales Invoice doc and it extends the functionality of the Add Multiple button. Here's what to expect:
1. The items are displayed in a large modal and are presented in a table. More information are available such as the item's group, name, code and description.
2. The items displayed can also be filtered out according to group, name, code and description.
3. Adding items is easier and is done in less than five clicks.

09/28/2025   **[In Development] New Module: gMaps**

A Google Maps integration is in development for erpUSA. Maps that are in location-reliant DocTypes can be presented with Google Maps instead of OpenStreetMaps. Aside from that a new feature that uses Google Maps is in the works to enhance the Employee Check-in Management experience. Here's what to expect:
1. DocTypes that use location-services such Employee Check-in, Location, Shift Location can be integrated with Google Maps
2. A new webpage where managers can monitor employee time-ins.

09/18/2025   **New Feature: Stripe Plus Subscription**

One of the latest enhancements in Stripe Plus is the automatic subscription. With Stripe Plus, setting up and managing Stripe subscriptions are made easy. Here are the features of Stripe Plus Subscription:
1. Direct setup from Subscription doc (as opposed to Payment Request)
2. Configurable payment methods
3. Realtime status from Stripe
4. Automated accounting (from Sales Invoice to Payment Entry)
5. Portal for subscribers
6. Subscription update (change of payment method or plan) process
7. Customizable request email
8. Tools to allocate payments or convert a customer to a user

## FAQs
### What is the difference between erpUSA and Stripe Plus?

erpUSA is the app itself and Stripe Plus is a module in it. erpUSA offers more improvements and extra features to ERPNext. Stripe Plus, on the other hand, is an improvement to the Payments app, specifically their Stripe payment gateway.  
Read: [erpUSA vs Stripe Plus](https://github.com/volkswagner/erpusa/wiki/I.-Overview#erpusa-vs-stripe-plus)

### Can I still install Stripe Plus without erpUSA?

Yes, Stripe Plus can be treated as a separate app and can be independently installed via the stripe-plus branch.  
Read: [Installing Stripe Plus Only](https://github.com/volkswagner/erpusa/wiki/II.-Installation#installing-stripe-plus-only)

### What’s improved in Stripe Plus?

The main improvement in Stripe Plus is the support for various and multiple payment methods. There is also accounting automation for more advanced users.  
Read: [erpUSA Features](https://github.com/volkswagner/erpusa/wiki/I.-Overview#features)

### What’s the Advanced Features for?
The Advanced Features is for the automation feature of Stripe Plus. Once set up, Sales Invoices, Payment and Journal Entries are automatically created.
Read: [Setting Up Advanced Stripe Plus Settings (Optional)](https://github.com/volkswagner/erpusa/wiki/III.-Setup-&-Usage#setting-up-advanced-stripe-plus-settings-optional)

### I need help setting up Stripe Plus.
Setting up Stripe Plus is an easy single-click task. If you have the Payments app configured, all you have to do is navigate to the Stripe Plus Settings doctype and click 'Enable Stripe Plus'.
Read: [Setting Up Basic Stripe Plus Settings](https://github.com/volkswagner/erpusa/wiki/III.-Setup-&-Usage#setting-up-basic-stripe-plus-settings)

### I need help setting up the Advanced Features.
Setting up Advanced Features requires an understanding of the Stripe webhook and the step-by-step tutorial which can be found [here](https://github.com/volkswagner/erpusa/wiki/III.-Setup-&-Usage#setting-up-advanced-stripe-plus-settings-optional).
