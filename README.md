# 🎣 Phishing Email Analysis Lab

> **Blue Team SOC Analyst Project** | Email Forensics · Header Analysis · Threat Intelligence · Social Engineering Detection  
> Part of the [raphsec](https://github.com/raphsec) Blue Team Lab Roadmap

![Blue Team](https://img.shields.io/badge/Blue_Team-SOC_Analyst-blue?style=for-the-badge)
![Phishing](https://img.shields.io/badge/Phishing-Analysis-red?style=for-the-badge)
![Threat Intel](https://img.shields.io/badge/Threat-Intelligence-purple?style=for-the-badge)

---

## 📌 Project Overview

This project simulates a **Tier 1 SOC Analyst** phishing email investigation. A realistic phishing email sample was analysed using manual header inspection, link analysis, content analysis, and threat intelligence correlation — following real-world SOC email triage procedures.

The goal was to practise:
- Analysing email headers for authentication failures
- Identifying typosquatting and domain spoofing
- Detecting social engineering tactics
- Correlating threat indicators across multiple investigations
- Documenting findings and making triage decisions

---

## 🛠️ Tools & Techniques

| Tool/Technique | Purpose |
|----------------|---------|
| Manual Header Analysis | Inspect From, Return-Path, Received, Authentication headers |
| SPF/DKIM/DMARC Analysis | Verify email authentication checks |
| Link/URL Analysis | Identify malicious domains and redirect tricks |
| IP Reputation Analysis | Cross-reference sender IP against known threat indicators |
| Social Engineering Analysis | Identify psychological manipulation tactics |
| Threat Intelligence Correlation | Connect IOCs across multiple investigations |

---

## 📧 Sample Phishing Email

```
From: security-alert@paypa1-support.com
To: john.doe@company.com
Subject: URGENT: Your PayPal Account Has Been Suspended
Date: Mon, 16 Jun 2026 03:42:17 +0000
X-Originating-IP: 185.220.101.45
Return-Path: bounce@spamnode-ru.net
Authentication-Results:
    dkim=fail
    spf=fail
    dmarc=fail
```

---

## 🔍 Analysis — Step by Step

### Step 1 — Sender & Header Analysis

| Header Field | Value | Finding |
|-------------|-------|---------|
| From | `security-alert@paypa1-support.com` | Typosquatting — "1" instead of "l" |
| Return-Path | `bounce@spamnode-ru.net` | Russian spam node — does NOT match From domain |
| X-Originating-IP | `185.220.101.45` | Known Tor exit node |
| SPF | FAIL | Sending server not authorized |
| DKIM | FAIL | Email signature invalid/forged |
| DMARC | FAIL | Domain policy violated |
| Spam Score | 8.4/10 | High spam confidence |

**Key Finding:** The From domain `paypa1-support.com` uses the number "1" instead of the letter "l" to impersonate PayPal — a classic **typosquatting** technique. The Return-Path points to a completely different Russian spam infrastructure domain, confirming the email is forged.

---

### Step 2 — Malicious Link Analysis

**Link found in email body:**
```
http://paypa1-account-verify.ru/secure/login?token=a8f3k2p9x&redirect=paypal.com
```

| Element | Analysis |
|---------|---------|
| Protocol | `http://` — No encryption (legitimate PayPal always uses HTTPS) |
| Domain | `paypa1-account-verify.ru` — Typosquatting + Russian TLD |
| TLD | `.ru` — Russian-hosted phishing infrastructure |
| Path | `/secure/login` — Fake security path to appear legitimate |
| Token | `?token=a8f3k2p9x` — Tracking token to identify victims |
| Redirect trick | `&redirect=paypal.com` — Appended to make URL look legitimate at a glance |

**Key Finding:** The `?redirect=paypal.com` parameter is a **deception technique** — PayPal.com appears in the URL to fool victims into thinking it's legitimate, but the actual destination is the malicious `.ru` domain.

---

### Step 3 — Social Engineering & Content Analysis

**Sensitive Data Harvesting:**
The email requests:
- Full Name
- Date of Birth
- Credit Card Number
- CVV Code
- Online Banking Password

⚠️ **No legitimate company ever requests passwords or CVV codes via email.** This combination enables full financial fraud and identity theft.

**Urgency & Fear Tactics Identified:**

| Tactic | Example from Email | Purpose |
|--------|-------------------|---------|
| Artificial deadline | "within 24 HOURS" | Prevent rational thinking |
| Permanent threat | "account will be PERMANENTLY CLOSED" | Induce panic |
| Financial threat | "balance of $2,847.50 will be frozen" | Make threat feel real and specific |
| Authority impersonation | "PayPal Security Team" | Build false trust |
| Urgent subject line | "URGENT: Immediate Action Required" | Bypass spam filters + create panic |

---

### Step 4 — Threat Intelligence Correlation

**Sender IP:** `185.220.101.45`

This IP was cross-referenced against previous lab investigations and found to be a **known malicious actor** already flagged in the Splunk Alert Triage Lab — where the same IP was identified generating **RDP brute force attacks** against internal infrastructure.

This demonstrates **multi-vector threat activity** from the same threat actor:
- 🔴 RDP brute force attacks (detected in Splunk lab)
- 🔴 Phishing email campaign (this investigation)

**This is Threat Intelligence Correlation** — connecting Indicators of Compromise (IOCs) across multiple investigations to build a complete picture of a threat actor's activity.

---

## 🚨 Findings Summary

| Indicator | Finding | Severity |
|-----------|---------|----------|
| Sender domain | `paypa1-support.com` — typosquatting PayPal | 🔴 CRITICAL |
| SPF/DKIM/DMARC | All three checks FAIL | 🔴 CRITICAL |
| Return-Path | `spamnode-ru.net` — Russian spam infrastructure | 🔴 CRITICAL |
| Link domain | `paypa1-account-verify.ru` — Russian hosted | 🔴 CRITICAL |
| Sender IP | `185.220.101.45` — Known Tor exit node, previously flagged | 🔴 CRITICAL |
| Data requested | Password + CVV + banking credentials | 🔴 CRITICAL |
| Urgency tactics | 24hr deadline + account freeze threat | 🟠 HIGH |
| Protocol | HTTP instead of HTTPS | 🟠 HIGH |

---

## ✅ Triage Decision & Response

**Verdict: CONFIRMED PHISHING ATTACK**

**Immediate Actions:**
1. 🚫 **Block sender domain** `paypa1-support.com` at email gateway
2. 🚫 **Block sender IP** `185.220.101.45` at perimeter firewall
3. 🚫 **Block malicious URL** `paypa1-account-verify.ru` in web proxy
4. 📧 **Quarantine email** and remove from all mailboxes
5. 👤 **Alert recipient** `john.doe@company.com` — advise no credentials were entered
6. 🔍 **Search SIEM** for any other emails from this IP or domain
7. 📋 **Escalate to Tier 2** for threat intelligence enrichment
8. 📝 **Document IOCs** — add IP and domains to threat intel feed

---

## 🧠 Key Takeaways

- **Always check SPF/DKIM/DMARC** — three failures = confirmed forged email
- **Typosquatting** is subtle — `paypa1` vs `paypal` — train users to check URLs carefully
- **Urgency is always suspicious** — legitimate companies don't threaten 24hr permanent account closure
- **No legitimate company asks for passwords or CVV via email** — ever
- **Threat Intelligence Correlation** is a powerful skill — the same IP was attacking via RDP AND phishing
- **The redirect trick** (`?redirect=paypal.com`) shows attackers are sophisticated — always check the base domain

---

## 📁 Repository Structure

```
phishing-email-analysis/
│
├── README.md                    # Full analysis documentation
├── phishing_sample.eml          # Sample phishing email file
└── screenshots/                 # Analysis screenshots
```

---

## 🗺️ Part of Blue Team Roadmap

This is **Project 6** in my structured 10-project Blue Team lab roadmap.

| # | Project | Status |
|---|---------|--------|
| 1 | Home Cybersecurity Lab (Ubuntu + VirtualBox) | ✅ Complete |
| 2 | Docker Vulnerability Container (ThousandEyes CVE) | ✅ Complete |
| 3 | Splunk Alert Triage & Investigation Lab | ✅ Complete |
| 4 | Splunk SOC Security Monitoring Dashboard | ✅ Complete |
| 5 | Home SOC Lab — Attack Simulation & IDS | ✅ Complete |
| 6 | Phishing Email Analysis Lab | ✅ Complete |
| 7 | Security Onion SIEM Home Lab | 📅 Upcoming |
| 8-10 | ELK Stack, Python Scripting, Threat Hunting... | 📅 Upcoming |

---

## 👤 Author

**Raphael Akro** — Aspiring Blue Team SOC Analyst  
🔗 [GitHub](https://github.com/raphsec) · [LinkedIn](https://www.linkedin.com/in/raphsec) · [Portfolio](https://raphsec.github.io)
