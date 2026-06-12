# 🔐 IDOR Testing Checklist
> Insecure Direct Object Reference — The most beginner-friendly bug class.
> Most common first bug for new hunters.

---

## What is IDOR? (Simple Explanation)

```
Normal behaviour:
You log in as User A → you see User A's data → correct ✅

IDOR vulnerability:
You log in as User A → you change ID in URL to User B's ID
→ you see User B's data → BUG ❌
```

The developer forgot to check "does this user OWN this resource?"

---

## Setup Before Testing

```
□ Create Account A (your attacker account)
  - Note your user_id, account_id after login
  - Complete your profile, make an order, do any action

□ Create Account B (victim account)
  - Note their user_id, account_id
  - Complete their profile, make an order, do any action
  - Log out

□ Now test as Account A only
  - Try to access all of Account B's resources
```

---

## Where to Look for IDOR

### In URLs
```
https://app.com/profile?id=1001
https://app.com/order/5523
https://app.com/invoice/download/8821
https://app.com/message/thread/442
https://app.com/document/view/991

→ Change every number you see to Account B's equivalent
```

### In Request Bodies (Burp)
```
POST /api/update-profile
{"user_id": 1001, "email": "attacker@test.com"}

→ Change user_id to Account B's user_id
→ Does it update Account B's profile?
```

### In Response Bodies
```
Sometimes ID is hidden in the response
Check responses carefully for:
→ user_id, account_id, customer_id
→ Any reference ID that belongs to another user
```

---

## IDOR Test Cases

### Basic IDOR
```
□ Find URL with ID: /profile?user_id=1001
□ Change to Account B's ID: /profile?user_id=1002
□ Can you see Account B's private data?
```

### IDOR via HTTP Method Change
```
□ GET /api/user/1002     → probably returns 403
□ POST /api/user/1002    → might work differently
□ PUT /api/user/1002     → might allow modification
□ DELETE /api/user/1002  → might allow deletion
□ PATCH /api/user/1002   → partial update
```

### IDOR in File Downloads
```
□ Download your own file: /download?file_id=501
□ Change to: /download?file_id=502
□ Do you get someone else's file?
```

### IDOR in API Endpoints
```
□ /api/v1/orders/YOUR_ORDER_ID     → your order ✅
□ /api/v1/orders/OTHER_ORDER_ID    → their order? ❌
□ /api/v1/messages/YOUR_THREAD_ID  → your messages ✅
□ /api/v1/messages/OTHER_THREAD_ID → their messages? ❌
```

### Horizontal vs Vertical IDOR
```
Horizontal IDOR:
→ User A accessing User B's data (same privilege level)
→ Example: viewing another user's private profile
→ Most common type

Vertical IDOR (Privilege Escalation):
→ Regular user accessing admin resources
→ Example: /api/admin/users → accessible without admin role
→ Higher severity
```

### IDOR in Hidden Parameters
```
Sometimes the parameter is not in the URL but in the request body

Intercept any profile update request in Burp:
POST /profile/update
Content-Type: application/json

{"name": "Rushi", "email": "test@test.com", "user_id": 1001}

→ Try changing user_id to Account B's ID
→ Does it update Account B's profile?
```

---

## How to Confirm an IDOR is Real

```
Step 1: As Account B, note their current data
        (email, name, profile picture, order details)

Step 2: As Account A, perform the IDOR attempt

Step 3: Check if you get Account B's actual data
        (not your own, not an error, not generic data)

Step 4: Log in as Account B and verify
        (did Account A's action affect Account B's account?)

Only if you can clearly show data from Account B 
was accessed by Account A = valid IDOR
```

---

## IDOR Severity Guide

```
Critical:
→ Access to financial data (payment methods, bank accounts)
→ PII exposure at scale (SSN, passport, medical records)
→ Account takeover via IDOR

High:
→ Access to private messages
→ Access to private documents/files
→ Modification of another user's account

Medium:
→ Access to semi-private profile data
→ Viewing another user's order history

Low:
→ Access to non-sensitive data
→ Information that's nearly public anyway
```

---

## Common Mistakes to Avoid

```
❌ Only testing the profile page
   → Test EVERY endpoint with IDs

❌ Only testing GET requests  
   → Test POST, PUT, DELETE, PATCH too

❌ Testing with sequential IDs only
   → Also try first user (id=1), admin (id=0)

❌ Reporting without confirmation
   → Always log in as Account B to confirm impact

❌ Testing without a victim account
   → Always create 2 accounts before testing
```

---

*Back to [Manual Testing Overview](./README.md)*
