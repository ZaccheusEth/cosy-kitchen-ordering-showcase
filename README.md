# Cosy Kitchen ordering: from phone to kitchen to end-of-day report

**Customers order and pay on their phones. The kitchen sees each order the moment it is paid. At close, the day's report reaches the owner in one message.**

**By Zaccheus Lee.** I co-own Cosy Kitchen in Singapore, and this system runs there every day. I designed it around how the shop takes orders, collects payment and reports. This page shows what it does for the customer, the kitchen and the owner.

![One order from phone to ready: a 45-second walkthrough on demo data](screens/11-demo-order-to-ready.gif)

*A customer orders and pays, the order lands on the kitchen screen, staff cook it and mark it ready, and the customer's phone says so. Demo data.*

---

## What it does for the shop

| | |
|---|---|
| **Frees up the cashier** | Customers order and pay on their own phones. The cashier is only needed for walk-ups. |
| **One kitchen queue** | Phone orders and walk-ups arrive on the same kitchen screen. |
| **Built around the shop's own rules** | Menu options, the stamp card and the wallet follow how this shop sells, rewards and refunds. |
| **End-of-day report in one message** | Staff submit it on the till. The system adds sales by channel and best sellers, then posts it. |

---

## 1. Customers order and pay from a phone

| | | |
|---|---|---|
| ![Menu](screens/01-customer-menu.png) | ![Pay with PayNow](screens/04-customer-paynow.png) | ![Order ready](screens/05-customer-order-ready.png) |
| **Order in Telegram.** There is no app to install. The menu shows what is available now, and each dish can be customised. | **Pay with PayNow.** Each order gets its own QR code for the exact amount, so the amount is already filled in. Tapping I've Paid sends it to the kitchen. | **Follow the order.** The phone shows it moving from confirmed to preparing to ready. |

## 2. Rewards that bring customers back

### Stamp card

<table>
<tr>
<td width="34%"><img src="screens/06-customer-stamp-card.png" alt="Stamp card showing 3 visits"></td>
<td width="66%" valign="top">

**Every qualifying order is a visit and earns a stamp.**

- Free rewards at 3, 5, 8 and 10 stamps: a homemade drink, a dessert, a side or finger food, and a main. The card then starts again.
- Customers claim a reward by adding the item to the cart, in any order.
- Each outlet can turn the card on or off and reset it monthly or quarterly.

</td>
</tr>
</table>

### Prepaid wallet (NSC)

| | | | |
|---|---|---|---|
| ![Home with the bonus card](screens/16-home-wallet-bonus.png) | ![Top-up page](screens/14-wallet-topup.png) | ![Paying from the wallet](screens/15-wallet-checkout.png) | ![Wallet balance and history](screens/13-customer-wallet.png) |
| **The offer.** A card on the home page shows what a top-up is worth. | **Top up.** $20, $50 or $100, once a day, with the bonus shown up front. | **Pay from the wallet.** One tick at checkout, with no PayNow step. | **The balance.** The history lists each payment and refund. |

- Until 31/12/26, every top-up earns 10% bonus credit. Bonus credit pays for orders and is not refundable.
- **Bank check:** top-ups are compared with the bank's statement file. Any top-up without a matching credit is flagged for the owner, who marks it as received or reverses it.

## 3. Customers always know where their order is

Customers get a Telegram message when the order is confirmed, ready and collected, and when something goes wrong. The wording below is the system's real text, with demo order numbers and amounts.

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

Unpaid orders get a reminder, then an expiry notice with a one-tap re-order. Delivery orders get an arrival notice shortly before the slot.

Some updates are left out on purpose, to keep messages worth reading: "Preparing", per-item "ready" and stamps that have not yet unlocked a reward are silent. Wallet and bonus offers appear in the app only.

## 4. The kitchen takes each order through

The moment a customer taps **I've Paid**, the order appears under **To Cook**.

| | | |
|---|---|---|
| ![New order arrives](screens/07a-kds-new-order.png) | ![Preparing](screens/07b-kds-preparing.png) | ![Done](screens/07c-kds-ready-done.png) |
| **It arrives.** The order shows add-ons, notes and a summary of what to make. | **Staff take it through.** Cook, then Mark Ready. Every order shows how long it has waited. | **Done.** The order leaves the board and the day's tally updates. |

Walk-up customers order at the **staff till**. Their orders join the same queue, with the same menu and rules ([screen](screens/08-staff-pos-till.png)).

**Kitchen helpers.** A fryer strip and a "to make" strip group what needs cooking. Every order has a wait timer, and the screen prompts staff to turn sound on.

![Kitchen helpers on the kitchen screen](screens/07d-kds-kitchen-helpers.png)

*The kitchen screen on a busy morning (demo data): 1 fryer strip, 2 to-make strip, 3 wait timers, 4 sound prompt.*

## 5. The owner gets the end-of-day report

At close, staff check the bank tally and submit the daily report. The system then posts it. The figures below are sample numbers from one made-up day, and the posted report is the real template, sent by the same code that runs in the shop.

### Step 1 · The bank tally

<table>
<tr>
<td width="55%"><img src="screens/09-staff-reports-cash-tally.png" alt="End-of-day tally"></td>
<td width="45%" valign="top">

**Staff enter what the bank received.** The till compares it with what the day's orders should have brought in. Any difference is recorded on its own and never changes the sales figures.

Sales are the bank total, less wallet top-ups (deposits, not sales), plus orders paid from wallets. Here: $610 received, $610 expected, a $0 difference, and $600 of sales.

The sales table below it has three channels. **NSC** is this outlet's own counter and app orders. **Delivery** is app orders delivered to fixed stops. **Ninja Van** is the separate delivery-partner stand's own till, read from its system.

</td>
</tr>
</table>

### Step 2 · Staff submit the report

<table>
<tr>
<td width="50%"><img src="screens/12a-daily-report-submit.png" alt="Daily report card, ready to submit"></td>
<td width="50%"><img src="screens/12b-daily-report-submitted.png" alt="Daily report submitted"></td>
</tr>
<tr>
<td valign="top">

**Filled in on the till.** Each person's shift appears next to their clock-in and can be edited. "Things to buy" and "Mise en place" must be answered, even if only with "Nothing". The till reminds staff if the report has not been submitted.

</td>
<td valign="top">

**Submitted.** The page shows who submitted and when, so the owner can see it is in without asking.

</td>
</tr>
</table>

### Step 3 · The report is posted

<table>
<tr>
<td width="50%"><img src="reports-actual/1c-automated-outlet-post.png" alt="Daily report"></td>
<td width="50%" valign="top">

**One message.** It carries sales by channel, the total, who worked which shift, the best sellers per channel with a one-line insight, and the staff's notes for the next shift.

</td>
</tr>
</table>

---

## Business rules the system applies

- **Exact-amount payment codes.** Each order gets its own PayNow QR code.
- **Real-time availability.** A sold-out dish is greyed in the menu, blocked at the cart and refused at checkout.
- **Swaps and automatic refunds.** If a dish runs out after ordering, the customer picks a replacement or is refunded.
- **One refund sequence.** Refunds always follow the same order, so the books stay clean.
- **A tally that never touches sales.** Sales stay exactly as rung up, and any difference is stored on its own.
- **Bank check on wallet top-ups.** Top-ups are compared with the bank statement file, and unmatched ones are flagged for the owner.

The reasoning behind these is in [design choices](design-choices.md).

---

## Under the hood

![How the system fits together](architecture.svg)

- **Customer app:** a Telegram mini-app (React and TypeScript), so customers install nothing.
- **Back end:** a Python API (FastAPI) with a database. The kitchen display and till update live over a WebSocket.
- **Hosting and deployment:** a rented cloud server. A deploy script checks what is live before it ships a change.
- **Payments:** PayNow QR codes for the exact order amount. The end-of-day tally checks takings against the bank, and the bank check covers wallet top-ups.
- **Testing:** I use the screens the way customers and staff do, and an automated check runs every night on my own machine.
- **Built with:** an AI coding assistant writes the code to my specification. I set the requirements and check the behaviour. See [how it was built](how-it-was-built.md).

---

## Why the Forward Deployed Engineer track

I am applying to the Forward Deployed Engineer track at AI Singapore's AIAP.

Running a restaurant has taught me how ordering, payments, kitchen work, staff and reporting fit together in practice. That lets me find the real business problem before choosing a technical fix, which is the ground a deployed engineer has to cover on a client's site.

This project joins the two. I turned the shop's needs into requirements, directed AI-assisted development and tested the result in a live business. AIAP would add the engineering depth to do the same for other businesses.

*All screens come from a private test copy with made-up demo data. No real customer, order or staff data appears.*
