# North star: Orders

**Owner:** the engineer. **Last changed:** 2026-12-14.

## Who it serves
- **Apps that sell to their own customers.** They call the API to place, pay for and cancel orders, and want a checkout that works the first time.
- **Buyers,** who order through those apps. They never see us. They want to be charged once, for what they chose.
- **Operators,** who answer an app's questions about an order.

## The one outcome
Every order a buyer means to place is placed exactly once, and paid exactly once.
**Measured by:** orders placed or paid twice, and orders a buyer placed that were lost, per million. Both 0.

## Goals, in the order they win
1. **A buyer is never charged twice, and never loses an order they meant to place.** Measured by the outcome.
2. **An app builds a working checkout in a day, from the docs alone.** Measured by the time from an app's first key to its first paid order.
3. **An operator can explain every order:** who placed it, when, and each change since. Measured by the questions operators couldn't answer, per month.

## What great looks like
- Goal 1: the payment providers apps already trust, and the IETF's work on retrying requests safely.
- Goal 2: the APIs apps already build on in a day.

## Never
- We never hold a buyer's card details. A payment provider does.
- We never change an order's price after it's placed.

## Fixed by the world
- Our first app's contract says a retry never places a second order. (from the engineer)
- Each order is kept for 6 years after it's paid. (from the engineer: the finance team's rule)
