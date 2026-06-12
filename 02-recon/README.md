# 🔍 Step 2 — Reconnaissance (Recon)

> Goal: Find as many entry points as possible before touching anything manually.
> More recon = more attack surface = more chances of finding bugs.

---

## Recon Flow Overview

```
Target Domain (example.com)
        ↓
Subdomain Enumeration (subfinder)
        ↓
Live Host Detection (httpx)
        ↓
URL Collection (waybackurls + gau)
        ↓
JavaScript File Analysis (katana + manual)
        ↓
Directory/Parameter Fuzzing (ffuf)
        ↓
Screenshot + Technology Detection (httpx)
        ↓
Organise Everything → Ready for Scanning & Manual Testing
```

---

## Setup — Create Your Target Workspace

```bash
# Set your target as a variable so you don't retype it
export TARGET="example.com"
export TARGET_DIR=~/bugbounty/targets/$TARGET

# Create folder structure
mkdir -p $TARGET_DIR/{recon,scanning,manual,reports}
cd $TARGET_DIR
```

---

## Phase 1 — Subdomain Enumeration

### Using subfinder (passive — safe, no direct contact with target)
```bash
# Basic subdomain enumeration
subfinder -d $TARGET -o recon/subdomains.txt

# Silent mode with more sources
subfinder -d $TARGET -silent -all -o recon/subdomains.txt

# Check how many subdomains found
wc -l recon/subdomains.txt

# View them
cat recon/subdomains.txt
```

### Add API Keys to subfinder for More Results
```bash
# Config file location
~/.config/subfinder/provider-config.yaml

# Add keys for (free tiers available):
# - VirusTotal
# - SecurityTrails  
# - Shodan
# - Censys
# More subdomains found = better recon
```

### Additional Subdomain Sources
```bash
# Check certificate transparency logs manually
# Visit: https://crt.sh/?q=%.example.com

# Or use curl to get it
curl -s "https://crt.sh/?q=%.${TARGET}&output=json" | \
  jq -r '.[].name_value' | \
  sed 's/\*\.//g' | \
  sort -u >> recon/subdomains.txt

# Remove duplicates
sort -u recon/subdomains.txt -o recon/subdomains.txt

echo "[+] Total unique subdomains: $(wc -l < recon/subdomains.txt)"
```

---

## Phase 2 — Live Host Detection

> Not all subdomains are active. httpx filters only the live ones.

```bash
# Basic live host detection
cat recon/subdomains.txt | httpx -silent -o recon/live_hosts.txt

# With extra information (recommended)
cat recon/subdomains.txt | httpx \
  -silent \
  -title \           # Page title
  -tech-detect \     # Technology stack (Laravel, WordPress, etc)
  -status-code \     # HTTP status (200, 301, 403, 500)
  -content-length \  # Response size
  -o recon/live_hosts_detailed.txt

# Check results
cat recon/live_hosts_detailed.txt

# Count live hosts
wc -l recon/live_hosts.txt
```

### What to Look For in httpx Results
```
200 → Live and accessible — test this
301/302 → Redirect — follow and test destination  
403 → Forbidden — interesting, try bypass techniques
401 → Authentication required — note for later
500 → Server error — something is broken, interesting
```

### Extract Just URLs for Next Steps
```bash
# Get clean URL list
cat recon/live_hosts_detailed.txt | awk '{print $1}' > recon/live_urls.txt
```

---

## Phase 3 — URL Collection (Find Old and Hidden Endpoints)

> Wayback Machine has archived old URLs that may still work on the target.
> These often contain forgotten endpoints, old parameters, and hidden paths.

```bash
# Get URLs from Wayback Machine
cat recon/subdomains.txt | waybackurls | tee recon/wayback_urls.txt

# Get URLs using gau (gets more sources)
cat recon/subdomains.txt | gau | tee recon/gau_urls.txt

# Combine all URLs
cat recon/wayback_urls.txt recon/gau_urls.txt | \
  sort -u > recon/all_urls.txt

echo "[+] Total URLs collected: $(wc -l < recon/all_urls.txt)"
```

### Filter URLs by Interesting Patterns
```bash
# Find URLs with parameters (most interesting for testing)
cat recon/all_urls.txt | grep "?" > recon/urls_with_params.txt

# Find potentially sensitive paths
cat recon/all_urls.txt | grep -E \
  "(admin|api|login|upload|export|download|backup|config|debug|test|dev|staging|internal|account|user|profile|password|token|key|secret)" \
  > recon/interesting_urls.txt

# Find URLs with file extensions
cat recon/all_urls.txt | grep -E "\.(php|asp|aspx|jsp|json|xml|yaml|yml|env|bak|old|sql|log)" \
  > recon/interesting_files.txt

echo "[+] URLs with parameters: $(wc -l < recon/urls_with_params.txt)"
echo "[+] Interesting paths: $(wc -l < recon/interesting_urls.txt)"
```

---

## Phase 4 — JavaScript File Analysis

> JavaScript files often contain:
> - Hidden API endpoints
> - Secret keys hardcoded by developers
> - Internal domain names
> - Authentication logic

```bash
# Use katana to crawl and find JS files
katana -list recon/live_urls.txt -jc -o recon/katana_output.txt

# Extract just JS file URLs
cat recon/katana_output.txt | grep "\.js$" | sort -u > recon/js_files.txt

echo "[+] JS files found: $(wc -l < recon/js_files.txt)"
```

### Manually Analyse JS Files in Browser
```
For each interesting JS file:
1. Open it in browser
2. Press Ctrl+Shift+F (pretty print)
3. Search for these keywords:
   → api
   → endpoint
   → secret
   → key
   → token
   → password
   → internal
   → admin
   → /v1/ /v2/ /api/
   → fetch( or axios(
   → Authorization:
```

### Automated JS Secret Finding
```bash
# Download and search JS files for secrets
mkdir -p recon/js_content

while read url; do
  filename=$(echo $url | md5sum | cut -d' ' -f1)
  curl -sk "$url" -o "recon/js_content/${filename}.js"
done < recon/js_files.txt

# Search for interesting patterns
grep -rE \
  "(api_key|apikey|secret|password|token|auth|bearer|private_key|access_key)" \
  recon/js_content/ > recon/js_secrets.txt

cat recon/js_secrets.txt
```

---

## Phase 5 — Directory and Parameter Fuzzing

> Fuzzing finds hidden paths and parameters that aren't linked anywhere.

```bash
# Directory fuzzing on interesting hosts
ffuf -u https://TARGET_SUBDOMAIN/FUZZ \
  -w ~/wordlists/common.txt \
  -mc 200,201,301,302,403 \
  -o recon/ffuf_dirs.json \
  -of json

# Parameter fuzzing (find hidden GET parameters)
ffuf -u "https://TARGET_SUBDOMAIN/page?FUZZ=test" \
  -w ~/wordlists/params.txt \
  -mc 200 \
  -fs 1234 \   # filter by size — change 1234 to normal response size
  -o recon/ffuf_params.json
```

### Recommended Wordlists
```bash
# Install SecLists (best wordlist collection)
git clone https://github.com/danielmiessler/SecLists.git ~/wordlists/SecLists

# Most useful lists:
# Directories:
~/wordlists/SecLists/Discovery/Web-Content/common.txt
~/wordlists/SecLists/Discovery/Web-Content/raft-medium-directories.txt

# Parameters:
~/wordlists/SecLists/Discovery/Web-Content/burp-parameter-names.txt
```

---

## Phase 6 — Technology Fingerprinting

> Knowing what technology a target uses helps you find relevant vulnerabilities.

```bash
# httpx already does this — check your detailed output
cat recon/live_hosts_detailed.txt | grep -i "tech"

# What to note:
# WordPress → look for plugin vulnerabilities
# Laravel → look for debug mode, .env exposure  
# Django → look for debug page exposure
# Spring Boot → look for actuator endpoints
# Express/Node → look for prototype pollution
# PHP → look for LFI, file upload issues
```

---

## Recon Summary — What You Should Have Now

```
recon/
├── subdomains.txt          ← All subdomains found
├── live_hosts.txt          ← Only live/active ones
├── live_hosts_detailed.txt ← With title, tech, status
├── live_urls.txt           ← Clean URLs for scanning
├── wayback_urls.txt        ← Historical URLs
├── all_urls.txt            ← Everything combined
├── urls_with_params.txt    ← URLs with parameters (priority)
├── interesting_urls.txt    ← Admin/API/upload paths
├── interesting_files.txt   ← Sensitive file extensions
├── js_files.txt            ← JavaScript files
├── js_secrets.txt          ← Potential secrets in JS
└── ffuf_dirs.json          ← Fuzzing results
```

---

## Recon Checklist

```
□ Subdomain enumeration done (subfinder + crt.sh)
□ Live hosts identified (httpx)
□ Technology stack noted for each subdomain
□ Historical URLs collected (waybackurls + gau)
□ URLs with parameters filtered out
□ Interesting paths noted (admin, api, upload etc)
□ JS files downloaded and searched for secrets
□ Directory fuzzing done on main targets
□ Notes written on anything interesting found
```

---

## Quick Recon One-Liner (When You Want Speed)

```bash
export TARGET="example.com"

subfinder -d $TARGET -silent | \
  httpx -silent -title -tech-detect -status-code | \
  tee recon/quick_recon.txt
```

---

*Previous → [01 - Target Selection](../01-target-selection/README.md)*  
*Next Step → [03 - Scanning](../03-scanning/README.md)*
