## Introduction

erpUSA is a Frappe app that extends the functionality of the [Payments](https://github.com/frappe/payments) and [ERPNext](https://github.com/frappe/erpnext) apps. It adds features that are useful in sales and accounting.

## Stripe Plus

Stripe Plus is the flagship feature of erpUSA. It upgrades the Stripe checkout offered by the Payments app by giving more payment options other than card. It also automates accounting by automatically generating a sales invoice, payment entry and journal entry for  

## erpUSA vs Stripe Plus

The repository offers two branch types—erpUSA and Stripe Plus Only. erpUSA includes all the features (including stripe\_plus) and can be acquired through branches [develop](https://github.com/volkswagner/erpusa/tree/develop) and [version-15](https://github.com/volkswagner/erpusa/tree/version-15). On the other hand, Stripe Plus Only includes a single feature and can be acquired through the [stripe\_plus](https://github.com/volkswagner/erpusa/tree/stripe-plus) branch.

## Features

erpUSA has the following submodules:

1. Stripe Plus  
   1. Incorporation of payment configuration to the Stripe checkout/payment page  
   2. Support for different payment methods in the Stripe checkout/payment page  
   3. Setting a payment configuration for customers  
   4. Automation of creating payment entry and journal entry based on Stripe events  
   5. Custom use of Payment Gateway Account  
   6. Autofill for bank account field according to account in Payment Entry/Request  
   7. Auto Repeat customization to send payment request instead when auto-repeat is enabled for a Sales Invoice, Sales Order, Purchase Order, Purchase Invoice  
2. erpUSA Accounts  
   1. Single Payment or multiple invoices  
3. Payroll Plus  
   1. Preview for test slip with overrides