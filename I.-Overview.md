## Introduction

erpUSA is a Frappe app that extends the functionality of the [Payments](https://github.com/frappe/payments) and [ERPNext](https://github.com/frappe/erpnext) apps. It adds features that are useful in sales and accounting.

## Stripe Plus

Stripe Plus is the flagship feature of erpUSA. It upgrades the Stripe checkout offered by the Payments app by giving more payment options other than card. It also automates accounting by automatically generating a sales invoice, payment entry and journal entry for Stripe-powered payments.

## erpUSA vs Stripe Plus

The repository offers two branch types—erpUSA and Stripe Plus Only. erpUSA includes all the features (including stripe\_plus) and can be acquired through branches [develop](https://github.com/volkswagner/erpusa/tree/develop) and [version-15](https://github.com/volkswagner/erpusa/tree/version-15). On the other hand, Stripe Plus Only includes a single feature and can be acquired through the [stripe\_plus](https://github.com/volkswagner/erpusa/tree/stripe-plus) branch.

## Features

erpUSA has the following submodules:

1. Stripe Plus  
   - Incorporation of payment configuration to the Stripe checkout/payment page  
   - Support for different payment methods in the Stripe checkout/payment page  
   - Assignment of a payment configuration for customers  
   - Automation of creating payment entry and journal entry based on Stripe events  
   - Support for custom Payment Gateway Account  
   - Autofill for bank account field according to account in Payment Entry/Request  
   - Auto Repeat customization to send payment request instead when auto-repeat is enabled for a Sales Invoice, Sales Order, Purchase Order, Purchase Invoice  
2. erpUSA Accounts  
   - Support for single invoice payments     
3. Payroll Plus  
   - Custom preview for test slip with overrides