# Design choices that came from running a real shop

Small decisions, each answering a problem I saw in the business.

## Sold out means sold out, everywhere
A dish that has run out is greyed out in the menu, blocked at the cart, and rejected by the system even if someone gets past the first two. Customers should never pay for food that is not there.

## Swaps are the customer's choice
If an item runs out after someone has ordered, the customer is offered a replacement in the app. If they do not choose in time, they are refunded automatically.

## Walk-ups and phone orders share one queue
Customers without phones use the staff till, and their orders go into the same queue as everything else. The kitchen never has to work out which list to read.

## Refunds happen in a fixed order
When a refund is needed, it unwinds in the same order every time, so the books stay clean and staff do not have to decide.

## The end-of-day tally never touches the sales record
At the end of the day, the system compares what the bank received with what the till says it should have received. Any difference is stored separately, so the sales figures stay exactly what was rung up.

## Payment codes are made for the exact amount
The payment QR is created for that order and locks the amount, so customers cannot pay the wrong sum by accident.
