# How it was built

## My role

I co-own and run the restaurant, so I know what the system has to do. I identify the problems, define the requirements and decide how the system should behave. I then test it against how the shop really works.

An AI coding assistant (mainly Claude Code) writes the code to my specification. I direct the work and check the result through the customer, staff and owner screens.

## What I bring

- **Business operations.** I have first-hand experience of order taking, payments, kitchen coordination and daily reporting, so I can see where manual work builds up and where software helps.
- **Requirements from real workflows.** I decide what "correct" means for the shop. A customer is never charged for a dish that has sold out, and a refund always follows the same sequence.
- **Checks against reality.** I use the screens as customers and staff do. The system also compares wallet top-ups with the bank statement when the file is loaded.

## How changes stay safe

- Changes are tried on a **private copy with made-up data** before they reach the live shop.
- Every night an automated check runs the whole system on an isolated copy and reports problems.
- A deploy script checks what is already live before it ships anything.

## How I handle numbers

Every figure I quote has a stated source, and I label it as measured, calculated or estimated.
