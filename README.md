# Cosy Kitchen: An Integrated Ordering, Kitchen and Reporting System

**A complete ordering workflow, from customer payment to kitchen preparation and end-of-day reporting.** Customers order and pay through their phones. Orders flow directly to the kitchen. At closing, the system automatically generates and delivers the daily report to the owner.

**I developed this system around the business's actual operations by defining the requirements, making operational decisions and testing the system against real workflows.** This showcase covers how it supports customers, staff and business management.

![One order from phone to ready: a 45-second walkthrough on demo data](screens/11-demo-order-to-ready.gif)

*A complete order journey: a customer places and pays for an order, the kitchen receives it, staff prepare and mark it ready, and the customer receives a notification. Demo data.*

---

## What it does for the shop

| | |
|---|---|
| **Reduces cashier workload** | Customers can place and pay for orders independently through their phones. The cashier handles walk-in orders. |
| **Unifies the kitchen queue** | Phone orders and walk-in orders appear on the same kitchen screen, giving staff one place to manage incoming orders. |
| **Applies consistent business rules** | Menu options, loyalty rewards, wallet transactions and refunds follow the shop's operating requirements. |
| **Automates end-of-day reporting** | Staff submit the daily report through the till. The system consolidates sales by channel, best sellers and shift information before automatically posting it. |

---

## 1. Customers order and pay from their phones

<table width="100%">
<tr>
<td width="33%" valign="top"><img src="screens/01-customer-menu.png" width="100%" alt="Menu"></td>
<td width="33%" valign="top"><img src="screens/04-customer-paynow.png" width="100%" alt="Pay with PayNow"></td>
<td width="33%" valign="top"><img src="screens/05-customer-order-ready.png" width="100%" alt="Order ready"></td>
</tr>
<tr>
<td valign="top"><b>Browse and order.</b> Customers order through Telegram without installing another app. The menu reflects current availability, and dishes can be customised.</td>
<td valign="top"><b>Pay with PayNow.</b> Each order generates a unique QR code for the exact amount. Customers tap I've Paid to submit their payment confirmation and send the order to the kitchen. Actual payment receipts are subsequently verified against the bank statement.</td>
<td valign="top"><b>Track the order.</b> Customers can follow their order from confirmation to preparation and collection readiness.</td>
</tr>
</table>

## 2. Loyalty and prepaid payments

### Stamp card

<table width="100%">
<tr>
<td width="34%"><img src="screens/06-customer-stamp-card.png" alt="Stamp card showing 3 visits"></td>
<td width="66%" valign="top">

**Reward repeat customers automatically.**

- Every qualifying order counts as a visit and earns a stamp.
- Rewards are unlocked at 3, 5, 8 and 10 visits: a homemade drink, a dessert, a side or finger food, and a main.
- Customers redeem rewards by adding the item to their cart.

</td>
</tr>
</table>

### Prepaid wallet (NSC)

<table width="100%">
<tr>
<td width="25%" valign="top"><img src="screens/16-home-wallet-bonus.png" width="100%" alt="Home with the bonus card"></td>
<td width="25%" valign="top"><img src="screens/14-wallet-topup.png" width="100%" alt="Top-up page"></td>
<td width="25%" valign="top"><img src="screens/15-wallet-checkout.png" width="100%" alt="Paying from the wallet"></td>
<td width="25%" valign="top"><img src="screens/13-customer-wallet.png" width="100%" alt="Wallet balance and history"></td>
</tr>
<tr>
<td valign="top"><b>Promote top-ups.</b> The home page displays the available top-up bonus.</td>
<td valign="top"><b>Add credit.</b> Customers can top up $20, $50 or $100, once a day, with the bonus displayed upfront.</td>
<td valign="top"><b>Pay instantly.</b> Customers select the wallet at checkout without going through PayNow.</td>
<td valign="top"><b>Track transactions.</b> Customers can view their wallet balance, payments and refunds.</td>
</tr>
</table>

- Until 31/12/26, every top-up earns 10% bonus credit. It can be used for orders but is not refundable.
- **Wallet reconciliation:** The system compares wallet top-ups against the bank statement file. Unmatched transactions are flagged for the owner to verify.
- **PayNow verification:** Bank statements are uploaded weekly for automated reconciliation against customer orders. Any discrepancies or unmatched payments are flagged to the owner for verification.

## 3. Automated customer notifications

Customers receive Telegram notifications at key stages of the order, including confirmation, readiness, collection and order exceptions. The examples below use the system's actual message templates, with demo order numbers and amounts.

**Order confirmed**, after I've Paid:
```
Order OUT-002 confirmed!

  • Katsu Chicken Don x1
      + Onsen Egg (+$1.00)
      + Normal
  • Teh x1
      + Normal
      + Hot

Total: $7.10
Collection: ASAP

We'll notify you when your order is ready.
```

**Order ready**:
```
Your order OUT-002 is ready!

Ready for collection:
  • Katsu Chicken Don
  • Teh

Please head to the counter to collect your food.
```

**Order collected**, with a button to rate the dishes (“⭐ Rate this order”):
```
Order OUT-002 collected!

Thanks for ordering from Cosy Kitchen.
Hope you enjoy your meal! How was it? Tap to rate your dishes.
```

**A dish ran out**, with a button to pick a replacement (“Pick a replacement”):
```
Pork Belly Rice is sold out (Order IN-027)

Tap below to pick a replacement, or we'll refund $5.90 in 15 minutes.

If your pick costs more, you'll pay the difference in the app before the swap goes through.
```

**No replacement chosen in time**: when it was the only dish, the order is cancelled and refunded to the wallet.
```
Order IN-027 cancelled

Swap timed out — Pork Belly Rice no longer available.
💳 Wallet credited $5.90 — new balance: $22.00.
Use it on your next order.
```

**A stamp reward unlocked**, with a button to open the card (“🎯 View your stamp card”):
```
🎯 Stamp collected — you now have 3 stamps!

🎁 You've unlocked Any Homemade Drink — it's free on your next order. Just add it to your cart to redeem.
```

Unpaid orders receive a reminder followed by an expiry notification with a one-tap reorder option. Delivery customers receive an arrival notification shortly before their scheduled slot.

Notifications are designed to focus on information that requires customer attention. Preparation updates, individual item readiness and stamps that have not unlocked a reward remain silent. Wallet balances and bonus offers are displayed within the app.

## 4. One workflow for the kitchen

Once a customer taps **I've Paid**, the order appears under **To Cook** on the kitchen display screen.

<table width="100%">
<tr>
<td width="33%" valign="top"><img src="screens/07a-kds-new-order.png" width="100%" alt="New order arrives"></td>
<td width="33%" valign="top"><img src="screens/07b-kds-preparing.png" width="100%" alt="Preparing"></td>
<td width="33%" valign="top"><img src="screens/07c-kds-ready-done.png" width="100%" alt="Done"></td>
</tr>
<tr>
<td valign="top"><b>Order received.</b> Staff see the order, including add-ons, preparation notes and a summary of items.</td>
<td valign="top"><b>Preparation tracked.</b> Staff move each order through the workflow by cooking and selecting Mark Ready. A wait timer tracks how long each order has been pending.</td>
<td valign="top"><b>Order completed.</b> Completed orders leave the active queue, and the daily tally updates.</td>
</tr>
</table>

Walk-in customers can also place their orders at the **staff till**. These orders enter the same kitchen queue and follow the same menu and business rules ([screen](screens/08-staff-pos-till.png)).

**Kitchen tools.** The kitchen display also includes a fryer strip and a "to make" strip to group preparation tasks. Each order has a wait timer, and the screen prompts staff to enable sound for incoming orders.

![Kitchen helpers on the kitchen screen](screens/07d-kds-kitchen-helpers.png)

*The kitchen screen during a busy morning (demo data): 1 fryer strip, 2 to-make strip, 3 wait timers, 4 sound prompt.*

## 5. Automated end-of-day reporting

At closing, staff complete the bank tally and submit the daily report through the till. The system consolidates the information and automatically posts the report.

The figures below are sample numbers from a made-up day. The report layout is the actual template generated by the same code used in the shop.

### Step 1 · Reconcile the bank tally

<table width="100%">
<tr>
<td width="55%" valign="top"><img src="screens/09-staff-reports-cash-tally.png" width="100%" alt="End-of-day tally"></td>
<td width="45%" valign="top">

**Compare bank receipts against expected collections.** Staff enter the amount received by the bank. The till compares it against the expected amount from the day's transactions. Any difference is recorded separately and does not alter the sales figures.

Sales are calculated as bank receipts, less wallet top-ups (which are deposits rather than sales), plus orders paid using wallet credit. In this example: $610 received, $610 expected, a $0 difference and $600 in sales.

The sales breakdown covers three channels:

- **NSC:** This outlet's counter and app orders.
- **Delivery:** App orders delivered to fixed stops.
- **Ninja Van:** Sales from the separate delivery-partner stand's own till, obtained from its system.

</td>
</tr>
</table>

### Step 2 · Staff submit the daily report

<table width="100%">
<tr>
<td width="50%" valign="top"><img src="screens/12a-daily-report-submit.png" width="100%" alt="Daily report card, ready to submit"></td>
<td width="50%" valign="top"><img src="screens/12b-daily-report-submitted.png" width="100%" alt="Daily report submitted"></td>
</tr>
<tr>
<td valign="top">

**Completed through the till.** Each staff member's shift appears alongside their clock-in record and can be edited. Staff must complete the "Things to buy" and "Mise en place" sections, even if the answer is "Nothing". The till reminds staff when the report is still pending.

</td>
<td valign="top">

**Submission recorded.** The system records who submitted the report and when. The owner can check its submission status without having to follow up with staff.

</td>
</tr>
</table>

### Step 3 · The report is automatically delivered

<table width="100%">
<tr>
<td width="50%" valign="top"><img src="reports-actual/1c-automated-outlet-post.png" width="100%" alt="Daily report"></td>
<td width="50%" valign="top">

**One consolidated report.** The system automatically posts the daily report in one message. It includes sales by channel, total sales, staff shifts, best sellers by channel with a one-line insight, and notes for the next shift.

</td>
</tr>
</table>

---

## Business rules and controls

The system applies consistent rules across customer orders, payments and reporting:

- **Exact-amount payment codes:** Each order receives its own PayNow QR code for the exact amount.
- **Real-time item availability:** Sold-out dishes are greyed out in the menu, blocked in the cart and rejected at checkout.
- **Order substitutions and refunds:** When a dish becomes unavailable after ordering, customers can select a replacement or receive a refund.
- **Consistent refund processing:** Refunds follow a defined sequence to maintain accurate transaction records.
- **Separate bank reconciliation:** Differences between expected and actual bank receipts are recorded independently. They do not change the sales figures.
- **Automated payment verification:** PayNow collections and wallet top-ups are checked against bank statements. Discrepancies are flagged for owner review.

The reasoning behind these decisions is documented in [design choices](design-choices.md).

---

## Under the hood

![How the system fits together](architecture.svg)

- **Customer interface:** A Telegram mini-app built with React and TypeScript. Customers can access it without installing a separate app.
- **Back end:** A Python API built with FastAPI and a database. The kitchen display receives live updates through a WebSocket.
- **Hosting and deployment:** Hosted on a rented cloud server. A deployment script checks the existing live version before deploying changes.
- **Payments and reconciliation:** Each order generates a unique PayNow QR code for the exact amount. Bank statements are uploaded weekly for automated verification of PayNow collections and wallet top-ups. Discrepancies are flagged to the owner for review.
- **Testing:** I test the system through the same screens used by customers and staff. An automated check also runs every night on my own machine.
- **Development approach:** An AI coding assistant, mainly Claude Code, writes the code based on my specifications. I direct the requirements, review the behaviour and validate changes against the shop's workflows. See [how it was built](how-it-was-built.md).

---

## Why the Forward Deployed Engineer track

I am applying for the Forward Deployed Engineer track at AI Singapore's AIAP programme.

Running a business has given me first-hand experience with the operational challenges that technology needs to solve. I understand how ordering, payments, kitchen workflows, staff coordination and reporting work in practice. This allows me to identify the underlying business requirements before deciding how a technical solution should work.

This project brings those two areas together. I translated operational needs into system requirements, directed AI-assisted development and tested the resulting workflows in a live business environment.

I want to build on this experience through AIAP and develop the engineering capabilities to solve business problems through practical technology solutions.

*All screens come from a private test copy with made-up demo data. No real customer, order or staff data appears.*
