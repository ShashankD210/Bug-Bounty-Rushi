# 🎯 Bug Bounty Hunting Methodology
> A complete beginner-to-intermediate bug bounty methodology by Rushi Venkatadri K  
> Covers everything from target selection to writing a valid bug report.

---

## 📁 Repository Structure

```
bug-bounty-methodology/
│
├── README.md                        ← Start here
├── 01-target-selection/
│   └── README.md                    ← How to pick the right program
├── 02-recon/
│   └── README.md                    ← Full recon methodology + commands
├── 03-scanning/
│   └── README.md                    ← Nuclei + manual scanning approach
├── 04-manual-testing/
│   ├── README.md                    ← Burp Suite manual testing guide
│   ├── idor.md                      ← IDOR testing checklist
│   ├── authentication.md            ← Auth testing checklist
│   ├── business-logic.md            ← Business logic checklist
│   ├── xss.md                       ← XSS testing checklist
│   └── sqli.md                      ← SQLi testing checklist
├── 05-bug-reporting/
│   └── README.md                    ← How to write a valid bug report
└── 06-tools-setup/
    └── README.md                    ← Tool installation and setup guide
```

---

## 🔁 Complete Hunting Flow

```
1. Select Target (read scope carefully)
        ↓
2. Recon (subfinder → httpx → waybackurls → JS files)
        ↓
3. Automated Scanning (nuclei)
        ↓
4. Manual Testing (Burp Suite — feature by feature)
        ↓
5. Validate Finding (reproduce it cleanly)
        ↓
6. Write Bug Report (clear, professional, with PoC)
        ↓
7. Submit & Follow Up
```

---

## ⚠️ Legal & Ethical Rules — Read First

```
✅ Always read the program's scope before touching anything
✅ Only test domains listed as IN SCOPE
✅ Never test on production data of real users
✅ Always use your own test accounts
✅ Check if automated scanning is allowed before running nuclei
✅ Never access, download, or modify real user data
✅ Report responsibly — give the company time to fix before disclosing
❌ Never test out of scope domains — instant ban
❌ Never run destructive tests (SQLi that deletes data, DoS attacks)
❌ Never share vulnerability details publicly before disclosure
```

---

## 🛠️ Tools Required

| Tool | Purpose | Install |
|------|---------|---------|
| Burp Suite Community | Manual testing proxy | [portswigger.net](https://portswigger.net) |
| subfinder | Subdomain enumeration | `go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` |
| httpx | Live host detection | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` |
| nuclei | Automated scanning | `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` |
| waybackurls | Find old endpoints | `go install github.com/tomnomnom/waybackurls@latest` |
| gau | Get all URLs | `go install github.com/lc/gau/v2/cmd/gau@latest` |
| ffuf | Directory/param fuzzing | `go install github.com/ffuf/ffuf/v2@latest` |
| katana | JS crawling | `go install github.com/projectdiscovery/katana/cmd/katana@latest` |

---

*Built and maintained by [Rushi Venkatadri K](https://linkedin.com/in/rushi-venkatadri)*  
*GitHub: [github.com/RushiVenkatadri](https://github.com/RushiVenkatadri)*
