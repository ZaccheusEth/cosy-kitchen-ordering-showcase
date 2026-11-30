# How it was built

## My role

I run the business, so I decide what the system must do. I describe the problem, check how it behaves, and test it against how the shop really works. An AI coding assistant (mainly Claude Code) writes the code.

## What I bring

- **I know the problem.** I know where the effort goes in a shop: a cashier tied to the till, and reports put together by hand.
- **I decide what "correct" means.** A customer is never charged for a dish that has sold out. A refund always follows the same sequence.
- **I check results against reality.** I use the screens as staff and customers do. The system compares wallet top-ups with the bank statement when the file is loaded.

## How changes stay safe

- Changes are tried on a **private copy with made-up data** before they reach the live shop.
- Every night an automated check runs the whole system on an isolated copy and reports problems.
- A deploy script checks what is already live before it ships anything.

## How I handle numbers

Every figure I quote has a source, and I label it measured, calculated or estimated.