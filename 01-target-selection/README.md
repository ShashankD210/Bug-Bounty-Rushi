# 🎯 Step 1 — Target Selection

## Where to Find Programs

| Platform | Link | Best For |
|----------|------|---------|
| HackerOne | hackerone.com | Beginners — large VDP list |
| Bugcrowd | bugcrowd.com | Good scope variety |
| Intigriti | intigriti.com | European programs |
| YesWeHack | yeswehack.com | Good for beginners |
| Open Bug Bounty | openbugbounty.org | XSS focused, no signup needed |

---

## How to Pick the Right Program as a Beginner

### ✅ Look For These (Good Signs)
```
□ VDP (Vulnerability Disclosure Program) — no bounty but good for practice
□ Large scope — more subdomains = more attack surface
□ "All subdomains" in scope — more to test
□ Older programs — more features = more potential bugs
□ Programs that say "we welcome beginners"
□ Programs with disclosed reports you can learn from
```

### ❌ Avoid These as a Beginner
```
□ Private programs — you need invitations
□ Very narrow scope — only 1-2 URLs
□ Programs that say "no automated scanning" (limits your tools)
□ Google, Facebook, Apple — too competitive, very hardened
□ Programs with "no XSS" or "no IDOR" in scope — limits findings
□ Programs that only pay for critical bugs — hard for beginners
```

---

## Reading the Scope — The Most Important Step

**Before touching anything — read the entire program policy.**

### What to Look For in Scope
```
IN SCOPE example:
*.example.com          ← All subdomains allowed
api.example.com        ← Specific subdomain
example.com/app/*      ← Specific path only

OUT OF SCOPE example:
admin.example.com      ← Do NOT touch this
staging.example.com    ← Do NOT touch this
Third party services   ← Do NOT touch these
```

### Questions to Answer Before Starting
```
□ What domains are in scope?
□ What domains are OUT of scope?
□ Is automated scanning allowed?
□ Are denial of service tests allowed? (usually NO)
□ What vulnerability types are they interested in?
□ What is the minimum severity they accept?
□ Do they have a safe harbour policy? (legal protection for you)
```

---

## Beginner Program Recommendations

### Start With VDP Programs on HackerOne
```
Search filters:
→ Program type: VDP
→ Bounty: $0 (VDP)
→ Managed: Yes (better communication)
→ Sort by: Recently updated
```

### Good First Targets (General Advice)
```
→ Programs with 100+ disclosed reports
   (you can learn from what others found)
→ Programs with "web application" as main asset
→ Programs with response time under 30 days
→ Programs active in last 30 days
```

---

## Before You Start — Create Your Testing Setup

```bash
# Create a folder for this target
mkdir -p ~/bugbounty/targets/TARGET_NAME
cd ~/bugbounty/targets/TARGET_NAME

# Create subfolders
mkdir recon scanning manual-notes reports

# Create a notes file
touch notes.txt

# Write down in notes.txt:
# - Program name
# - Scope (in and out)
# - Date started
# - Interesting findings as you go
```

---

## Scope Verification Checklist

```
Before touching any domain:
□ Is this domain listed in scope?
□ Is this a subdomain of an in-scope domain?
□ Does the wildcard *.example.com cover this?
□ Is it explicitly listed as OUT of scope?
□ Am I allowed to run automated tools on this?

If any doubt → DO NOT TEST → ask the program team first
```

---

*Next Step → [02 - Recon](../02-recon/README.md)*
