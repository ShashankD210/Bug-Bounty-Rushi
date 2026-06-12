# 🧠 Business Logic Testing Checklist
> These bugs cannot be found by scanners. Only humans find them.
> They exist because developers assume users will behave normally.

---

## What is a Business Logic Flaw? (Simple Explanation)

```
The developer wrote code that works correctly when you follow the rules.
Business logic flaws happen when you BREAK the assumed rules.

Example:
Developer assumes: quantity will always be a positive number
You try: quantity = -1
Result: website REFUNDS you money instead of charging you
= Business Logic Bug ✅
```

---

## The Core Mindset

```
For every feature ask:
"What did the developer ASSUME I would do here?"
Then do the OPPOSITE.

Common assumptions developers make:
→ Price will always be positive
→ Quantity will always be positive
→ User will complete all steps in order
→ Coupon will only be used once
→ User will not modify hidden form fields
→ User will not repeat already completed steps
→ User with role=user won't access admin features
```

---

## Price and Payment Logic Tests

```
□ Add item to cart → intercept request in Burp
  Look for: price=999, amount=999, cost=999
  Try changing to: price=0, price=1, price=-1

□ Change quantity to negative
  quantity=1 → quantity=-1
  Result: sometimes website owes YOU money

□ Change quantity to 0
  quantity=0 → do you still get the item?

□ Change quantity to very large number
  quantity=99999 → does total overflow to negative?
  (Integer overflow / Low-level logic flaw)

□ Remove item after discount is applied
  Add item → apply discount → remove item
  → Is discount still applied to remaining cart?

□ Apply coupon after already using it
  Use coupon → complete order → go back → apply same coupon
  → Some apps don't invalidate used coupons

□ Apply two different coupons simultaneously
  Most apps say "one coupon only" → try anyway
  → Intercept and send two coupon requests rapidly

□ Change currency parameter
  currency=USD → currency=INR
  → Same price number but in cheaper currency?

□ Manipulate shipping cost
  shipping=500 → shipping=0
  → Sometimes shipping is also client-side trusted
```

---

## Multi-Step Process Tests

```
Always map the steps first:
Step 1 URL: /checkout/cart
Step 2 URL: /checkout/shipping
Step 3 URL: /checkout/payment
Step 4 URL: /checkout/confirm
Step 5 URL: /checkout/success

Then try:

□ Skip middle steps
  Go directly from Step 1 to Step 5
  → Do you get the order without paying?

□ Skip payment step specifically
  Go from Step 3 directly to Step 5
  → Does server verify payment happened?

□ Repeat a step
  Complete Step 4 → go back to Step 3 → complete Step 4 again
  → Does it charge twice? Give double reward?

□ Go backwards after completion
  Complete entire flow → go back to Step 2
  → Can you modify something after order is placed?

□ Intercept final confirmation request
  Complete Step 4 → catch Step 5 request in Burp
  → Modify order details in that final request
```

---

## Coupon and Discount Logic Tests

```
□ Use same coupon twice in same session
□ Use same coupon in two different accounts
□ Use coupon → cancel order → use coupon again
□ Apply coupon → modify cart → does discount still apply?
□ Stack coupon with other discounts
□ Use expired coupon (if you know an old one)
□ Modify discount percentage in request
  discount=10 → discount=100
□ Negative discount (make it add value)
  discount=10 → discount=-10
  → does app ADD money to your order?
```

---

## Role and Permission Logic Tests

```
□ Change role parameter in request
  role=user → role=admin
  type=normal → type=premium
  isAdmin=false → isAdmin=true

□ Access admin endpoints without admin role
  /admin/users
  /admin/dashboard
  /admin/delete-user
  → Test each with your regular user token

□ Try accessing another user's role-specific features
  If premium feature exists at /premium/feature
  → Access as free user

□ Register with admin email domain
  If company uses @company.com for admins:
  → Register with attacker@company.com
  → Some apps give admin access based on email domain only

□ Modify account type after registration
  Register as regular user
  → Find where account_type=free is sent
  → Change to account_type=premium
```

---

## Race Condition Tests (Intermediate)

```
Race conditions happen when you send the same request
multiple times simultaneously — faster than the server
can check if it's already been processed.

Common targets:
→ Applying a coupon (use once limit)
→ Using gift card balance
→ Withdrawing money
→ Claiming a bonus

How to test in Burp:
1. Capture the request (e.g. coupon apply)
2. Send to Repeater
3. Duplicate tab 10-20 times
4. Use Burp's "Send group in parallel" feature
5. Check if coupon was applied multiple times
```

---

## Registration and Account Logic Tests

```
□ Register with email that has extra spaces
  "user@test.com " (with trailing space)
  → Some apps treat this as different from "user@test.com"

□ Register with email + sign trick
  user+admin@test.com
  → Some apps give different permissions based on this

□ Register with very long email or username
  → Truncation bugs — first 50 chars match admin email?

□ Register with unicode characters in name
  → Causes unexpected behaviour sometimes

□ Try registering same email twice
  → Race condition on registration

□ Verify email → use same verification link again
  → Does it give double verification?
```

---

## Business Logic Checklist Summary

```
Price Manipulation:
□ Changed price parameter to 0 or 1
□ Changed quantity to negative value
□ Changed quantity to 0
□ Tried integer overflow with huge quantity

Coupon/Discount:
□ Applied same coupon twice
□ Applied coupon after removing items
□ Tried stacking multiple coupons
□ Tried modifying discount value directly

Multi-Step Flow:
□ Mapped all step URLs
□ Tried skipping payment step
□ Tried jumping directly to success URL
□ Tried repeating completed steps
□ Tried going backwards in flow

Role/Permission:
□ Changed role parameter in requests
□ Tested admin endpoints with user token
□ Tested premium features with free account

Account/Registration:
□ Tested email variations and tricks
□ Tested for truncation issues
□ Tested duplicate registration
```

---

*Back to [Manual Testing Overview](./README.md)*
