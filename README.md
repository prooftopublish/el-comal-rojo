# El Comal Rojo

A mobile-friendly food truck website and pickup-ordering demo built by Proof to Publish.

**[Try the live demo](https://el-comal-rojo.pages.dev/)**

## Try the ordering flow

1. Add a street taco from the menu.
2. Switch between USD and MXN to see the menu and cart totals update together.
3. Choose a sample pickup stop and submit an order to see its saved receipt, or select **Pay online** to preview checkout.

## What we built

- A categorized menu with descriptions, prices, and a cart that stays within reach on mobile.
- Pickup stop selection and server-side order validation. The server calculates prices and saves demo orders so customers can reopen their receipts.
- A sample hosted-payment flow that shows the order summary and where a merchant's payment provider would connect.
- A 15-second *Catch the Chicken* game that works with touch or mouse input.

## How it runs

The front end uses HTML, CSS, and JavaScript. Cloudflare Pages provides the public address, a Cloudflare Worker handles order and receipt requests, and Workers KV stores demo orders.

El Comal Rojo is a fictional food truck. Checkout collects no card details and processes no payments. The currency switch uses a fixed demo rate.
