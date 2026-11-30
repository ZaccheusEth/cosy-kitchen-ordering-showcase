# How It Was Built

## My Role

I co-own and operate the business, so I understand the operational requirements behind the system.

I identify the problems, define what the system needs to do and translate the shop's workflows into clear requirements. I make the functional decisions and test the implementation against actual business operations.

An AI coding assistant, mainly Claude Code, writes the code based on my specifications. I direct the development process and validate the resulting system through its customer, staff and management workflows.

## What I Bring

- **Understanding business operations.** I have first-hand experience with the challenges of running a restaurant, from order taking and payment collection to kitchen coordination and daily reporting. I can identify where manual processes create unnecessary work and where technology can improve the workflow.
- **Translating business needs into system requirements.** I define how the system should behave based on actual operating requirements. For example, sold-out items must be blocked from checkout, and refunds must follow a consistent sequence.
- **Validating solutions against real workflows.** I test the system through the same interfaces used by customers and staff. I also verify that financial processes behave as expected, including reconciling PayNow collections and wallet top-ups against bank statements through weekly automated verification.

## How Changes Stay Safe

- Changes are tested on a **private copy with made-up data** before being introduced to the live shop.
- An automated check runs the entire system every night on an isolated copy and reports any problems.
- A deployment script checks the existing live version before deploying changes.

## How I Handle Numbers

Every figure I quote has a source. I identify whether it is measured, calculated or estimated.
