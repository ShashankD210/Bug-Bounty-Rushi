# 🔧 Step 4 — Manual Testing with Burp Suite

> This is where real bugs are found.
> Nuclei finds known issues. Manual testing finds everything else.
> Follow this checklist on EVERY target, on EVERY feature.

---

## Burp Suite Setup

```
1. Open Burp Suite Community Edition
2. Go to Proxy → Options → confirm listening on 127.0.0.1:8080
3. Set browser proxy to 127.0.0.1:8080
   (Use FoxyProxy extension for easy switching)
4. Install Burp CA certificate in browser
   → Visit http://burpsuite in browser while proxy is on
   → Download certificate → install in browser settings
5. Turn Intercept OFF by default
   → Only turn ON when you want to catch a specific request
6. Use HTTP History tab to see all traffic passively
```

---

## The Golden Rule Before Testing Any Feature

```
Always ask these 4 questions:

1. What does the developer EXPECT me to do here?
   (normal user behaviour)

2. What data is my browser SENDING to the server?
   (look at Burp HTTP history)

3. Which parameters can I CHANGE or MANIPULATE?
   (price, id, role, step, token, email, quantity...)

4. What happens if I do something UNEXPECTED?
   (change values, skip steps, repeat, go backwards)
```

---

## Phase 1 — Passive Browsing (First 15 Minutes)

> Do NOT attack yet. Just explore and collect information.

```
□ Turn Burp intercept OFF
□ Browse the entire application like a normal user
□ Click every link, button, and menu item
□ Fill every form (use your test account details)
□ Complete one full user journey
  (register → login → use main feature → logout)
□ Watch HTTP History in Burp — see all requests being made
□ Note down:
  - All interesting parameters you see
  - All ID numbers (user_id, order_id, account_id)
  - All multi-step processes (checkout, signup, password reset)
  - All file upload features
  - All admin or privileged features
  - All API endpoints (/api/v1/...)
```

---

## Phase 2 — Map All Features

> Make a list of every feature the application has.
> You will test each one individually.

```
Feature Map Template:
─────────────────────────────────────────────────────────
Feature              | URL/Endpoint           | Priority
─────────────────────────────────────────────────────────
User Registration    | /register              | Medium
User Login           | /login                 | High
Password Reset       | /forgot-password       | High
Profile Update       | /profile/edit          | High
View Other Profile   | /profile?id=123        | High (IDOR)
Place Order          | /checkout              | High (Logic)
Apply Coupon         | /coupon/apply          | High (Logic)
File Upload          | /upload                | High
Admin Panel          | /admin                 | Critical
API - Get User       | /api/v1/user/123       | High (IDOR)
Search Feature       | /search?q=             | Medium (XSS)
─────────────────────────────────────────────────────────
```

---

## Phase 3 — Two Account Setup (Mandatory for IDOR)

```bash
# Create two accounts on the target:

Account A (Attacker):
  Email: attacker@youremail.com
  Password: TestPass123!
  Note your user_id after login

Account B (Victim):
  Email: victim@youremail.com  
  Password: TestPass123!
  Note their user_id after login

# Keep both browser sessions open
# Use normal browser for one account
# Use browser incognito for the other
# Or use Burp's session handling
```

---

## Phase 4 — Test Every Feature Systematically

### For EVERY Input Field
```
□ Enter normal value → note response
□ Enter negative number (-1, -100)
□ Enter zero (0)
□ Enter very large number (99999999)
□ Enter special characters (!@#$%^&*)
□ Enter empty value
□ Enter very long string (500+ characters)
```

### For EVERY ID Parameter
```
□ Note your current ID (e.g. user_id=100)
□ Try user_id=101, user_id=99 (neighbour IDs)
□ Try user_id=1 (first user — often admin)
□ Try user_id=0
□ Try user_id=-1
□ Try other account's ID (from Account B)
→ If you see other user's data = IDOR bug found!
```

### For EVERY Multi-Step Process
```
□ Map all steps and their URLs:
  Step 1: /checkout/cart
  Step 2: /checkout/payment  
  Step 3: /checkout/confirm
  Step 4: /checkout/success

□ Try skipping Step 2 and going directly to Step 3
□ Try going directly to /checkout/success without paying
□ Try repeating Step 1 after completing Step 3
□ Try going backwards (Step 3 → Step 1 → Step 3)
```

### For EVERY Price/Payment Feature
```
□ Intercept add-to-cart request in Burp
□ Find price parameter → change to 1 or 0
□ Find quantity → change to -1 (negative)
□ Apply discount → then modify price in request
□ Try applying same coupon twice
□ Try removing item after applying coupon
□ Try changing currency parameter if present
```

### For EVERY File Upload Feature
```
□ Upload normal image first → confirm it works
□ Try uploading a PHP file (shell.php)
□ Try renaming shell.php to shell.php.jpg
□ Try uploading SVG file with XSS inside
□ Try uploading HTML file
□ Check where uploaded file is stored (URL)
□ Try to access uploaded file directly
```

### For EVERY Authentication Feature
```
□ Try common weak passwords (password123, admin123)
□ Check if account lockout happens after wrong attempts
□ Intercept login → check what parameters are sent
□ Check response on wrong password vs wrong username
  (different responses = username enumeration)
□ Try SQL injection in login: admin'-- 
```

---

## Phase 5 — Using Burp Repeater Effectively

```
Burp Repeater = Your best friend for manual testing

How to use:
1. Find an interesting request in HTTP History
2. Right click → Send to Repeater
3. Go to Repeater tab
4. Modify the request
5. Click Send
6. Compare responses

What to modify:
→ Change ID numbers
→ Change price/amount values
→ Change role parameter
→ Change email to another user's email
→ Remove authentication token
→ Change request method (GET → POST, POST → PUT)
```

---

## Phase 6 — Check for Common Quick Wins

```
These are things beginners often find:

□ Visit /robots.txt → often reveals hidden paths
□ Visit /.env → sometimes exposed (critical if found)
□ Visit /.git/ → source code exposure
□ Visit /admin → see if accessible without auth
□ Visit /api/docs → API documentation exposure
□ Visit /swagger → API documentation
□ Visit /phpinfo.php → server information
□ Try adding .json to any URL (/profile → /profile.json)
□ Try adding .xml to any URL
□ Check response headers for sensitive information
□ Look for comments in page source (Ctrl+U in browser)
```

---

## Phase 7 — API Testing

```
If the app has an API (/api/v1/...):

□ Find all API endpoints (from JS files, recon, Burp history)
□ Test each endpoint with:
  - No authentication token → should get 401
  - Another user's token → should get 403
  - Modified parameters
□ Try changing /api/v1/user/YOUR_ID to /api/v1/user/OTHER_ID
□ Try HTTP method switching:
  GET /api/v1/user/123    → view user
  DELETE /api/v1/user/123 → can you delete?
  PUT /api/v1/user/123    → can you modify?
□ Look for /api/v2/ or /api/v3/ → older versions often less secure
□ Look for /api/admin/ → admin endpoints
```

---

## Manual Testing Checklist (Run on Every Target)

```
Initial Setup:
□ Created two test accounts (attacker + victim)
□ Burp Suite configured and capturing traffic
□ Explored entire application as normal user
□ Mapped all features and endpoints

IDOR Testing:
□ Found all ID parameters
□ Tested each ID with other account's IDs
□ Tested on all endpoints (not just profile)
□ Tested all HTTP methods

Business Logic:
□ Tested all price/quantity parameters
□ Tested coupon/discount functionality
□ Tested multi-step process for skip vulnerabilities
□ Tested for negative values and zero

Authentication:
□ Tested password reset flow
□ Tested for account lockout
□ Tested for username enumeration
□ Tested 2FA bypass if applicable

Quick Wins:
□ Checked /robots.txt
□ Checked /.env
□ Checked /admin
□ Checked API documentation exposure
□ Checked page source for comments
□ Checked response headers

API Testing:
□ Found all API endpoints
□ Tested authentication on each
□ Tested IDOR on API endpoints
□ Tested HTTP method switching
```

---

## Detailed Checklists by Vulnerability Type

- [IDOR Testing →](./idor.md)
- [Authentication Testing →](./authentication.md)
- [Business Logic Testing →](./business-logic.md)
- [XSS Testing →](./xss.md)
- [SQLi Testing →](./sqli.md)

---

*Previous → [03 - Scanning](../03-scanning/README.md)*  
*Next Step → [05 - Bug Reporting](../05-bug-reporting/README.md)*
