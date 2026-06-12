# 🔬 Step 3 — Automated Scanning with Nuclei

> Goal: Quickly identify known vulnerabilities, misconfigurations, and exposed information
> across all live hosts before starting manual testing.
> 
> ⚠️ Always verify the program ALLOWS automated scanning before running nuclei.

---

## Understanding Nuclei Results

```
Severity Levels:
[critical] → Needs immediate attention — always report
[high]     → Very likely reportable — verify and report  
[medium]   → Investigate manually before reporting
[low]      → Usually informational — check program policy
[info]     → Not a vulnerability — use as recon hints only
```

---

## Phase 1 — Update Nuclei and Templates

```bash
# Always update before scanning
nuclei -update
nuclei -update-templates

# Verify versions
nuclei -version
```

---

## Phase 2 — Start With Safe Templates Only

> As a beginner always start light. Don't run everything at once.

```bash
cd $TARGET_DIR

# Scan 1 — Exposures only (safest — finds leaked info)
nuclei -l recon/live_urls.txt \
  -tags exposure \
  -o scanning/nuclei_exposures.txt \
  -rate-limit 10

# Scan 2 — Misconfigurations
nuclei -l recon/live_urls.txt \
  -tags misconfig \
  -o scanning/nuclei_misconfig.txt \
  -rate-limit 10

# Scan 3 — Technology detection
nuclei -l recon/live_urls.txt \
  -tags tech \
  -o scanning/nuclei_tech.txt \
  -rate-limit 10
```

---

## Phase 3 — Severity Based Scanning

```bash
# Only scan for medium and above (reduces noise)
nuclei -l recon/live_urls.txt \
  -severity medium,high,critical \
  -o scanning/nuclei_medium_plus.txt \
  -rate-limit 10

# High and critical only (fastest, most impactful)
nuclei -l recon/live_urls.txt \
  -severity high,critical \
  -o scanning/nuclei_high_critical.txt \
  -rate-limit 10
```

---

## Phase 4 — Targeted Template Scanning

```bash
# CVE scanning (known vulnerabilities in specific software)
nuclei -l recon/live_urls.txt \
  -tags cve \
  -severity medium,high,critical \
  -o scanning/nuclei_cves.txt \
  -rate-limit 5

# Subdomain takeover check (high value finding)
nuclei -l recon/live_urls.txt \
  -tags takeover \
  -o scanning/nuclei_takeover.txt

# Default credentials check
nuclei -l recon/live_urls.txt \
  -tags default-login \
  -o scanning/nuclei_defaultcreds.txt

# Exposed panels (admin panels, login pages)
nuclei -l recon/live_urls.txt \
  -tags panel \
  -o scanning/nuclei_panels.txt
```

---

## Phase 5 — Full Scan (Only If Program Allows)

```bash
# Full scan — run overnight, takes time
nuclei -l recon/live_urls.txt \
  -o scanning/nuclei_full.txt \
  -rate-limit 5 \
  -bulk-size 10 \
  -c 10
```

---

## How to Read and Triage Nuclei Results

### Step 1 — Filter Out Noise
```bash
# Remove info level (not reportable usually)
grep -v "\[info\]" scanning/nuclei_full.txt > scanning/nuclei_filtered.txt

# Show only high and critical
grep -E "\[high\]|\[critical\]" scanning/nuclei_full.txt > scanning/nuclei_priority.txt

# Count findings by severity
echo "Critical: $(grep -c '\[critical\]' scanning/nuclei_full.txt)"
echo "High: $(grep -c '\[high\]' scanning/nuclei_full.txt)"
echo "Medium: $(grep -c '\[medium\]' scanning/nuclei_full.txt)"
echo "Low: $(grep -c '\[low\]' scanning/nuclei_full.txt)"
echo "Info: $(grep -c '\[info\]' scanning/nuclei_full.txt)"
```

### Step 2 — Triage Each Finding
```
For every medium/high/critical finding ask:

□ What does this template detect? 
  → Read the template: ~/.local/nuclei-templates/...

□ Is this a false positive?
  → Visit the URL manually in browser
  → Try to reproduce it yourself

□ Can I prove this is exploitable?
  → Just because nuclei flagged it doesn't mean it's real
  → You MUST manually verify every finding

□ Is this in scope?
  → Check the program's scope again

□ What is the real impact?
  → Who is affected?
  → What data is exposed?
  → What can an attacker do with this?
```

### Step 3 — Common Findings and What They Mean

```
[exposure] api-key-exposure
→ Hardcoded API key found in response
→ Check if key is valid: try using it
→ If valid = high severity finding

[misconfig] cors-misconfig  
→ Cross-Origin Resource Sharing misconfigured
→ Manually verify using Burp
→ Check if credentials are included

[takeover] subdomain-takeover
→ Subdomain pointing to unclaimed service
→ Verify manually before reporting
→ Very valuable finding if confirmed

[exposure] exposed-git-folder
→ .git directory accessible publicly
→ Visit /.git/config in browser to confirm
→ High severity if confirmed

[exposure] env-file
→ .env file exposed publicly
→ Visit /.env in browser to confirm
→ Critical if contains passwords/keys

[tech] wordpress-detection
→ Target runs WordPress
→ Now look for plugin vulnerabilities
→ Try /wp-admin/ login page

[info] missing-security-headers
→ NOT reportable usually
→ Use as manual testing hint only
→ Missing CSP → test for XSS
→ Missing X-Frame-Options → test for Clickjacking
```

---

## Using Info Findings as Manual Testing Hints

```
Info Finding → What to Test Manually
─────────────────────────────────────────────────────
missing CSP              → Try XSS on forms and inputs
missing X-Frame-Options  → Try Clickjacking
missing HSTS             → Note but low priority
SameSite=None cookie     → Test for CSRF
cors-misconfig (info)    → Manually verify with Burp
tech detected: WordPress → Test /wp-admin/, plugins
tech detected: Laravel   → Test /.env, debug mode
```

---

## Nuclei Scanning Checklist

```
□ Nuclei and templates updated
□ Program allows automated scanning (verified in policy)
□ Rate limit set (don't hammer the server)
□ Exposure scan done
□ Misconfiguration scan done  
□ Severity medium+ scan done
□ Takeover check done
□ All findings triaged manually
□ False positives removed
□ Verified findings noted for manual testing
□ Info findings used as manual testing hints
```

---

## Important Notes

```
⚠️ Nuclei finds known issues — manual testing finds unknown issues
⚠️ Always verify every nuclei finding manually before reporting
⚠️ A finding in nuclei ≠ a valid bug — it's a lead to investigate
⚠️ Rate limit your scans — be a responsible hunter
⚠️ If unsure about a finding — ask in bug bounty communities
```

---

*Previous → [02 - Recon](../02-recon/README.md)*  
*Next Step → [04 - Manual Testing](../04-manual-testing/README.md)*
