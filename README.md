<div align="center">
  <img src="https://raw.githubusercontent.com/alisalive/alisalive/refs/heads/main/robottt.gif" width="100%"/>
</div>

# Shikhali Jamalzade

offensive security, baku.

I break web apps, source codes and WordPress plugins. read the source, find the missing check,
prove it in a throwaway box, report it. 30+ WordPress plugin CVEs so far.

no bootcamp, no degree. started in 2025 with a laptop and too much curiosity: built the tools
first, collected the certs after. if it has a permission check, I want to see if it holds.

off the clock: bug bounty, CTFs, writing, reverse engineering.

## tools

single binary, no runtime. the main ones are Rust now (they were Python, I rewrote them because I
got tired of dragging an interpreter around).

- [GOD-S-EYE](https://github.com/alisalive/GOD-S-EYE) - web exposure triage. recon, fingerprint,
  probes that prove what they report (sqli, xss, lfi, ssti, cmdi, open redirect), scope guard, sarif.
- [RedSEC](https://github.com/alisalive/RedSEC) - red team logs in, one attack chain out. 23 tool
  formats, ATT&CK mapping, Sigma / ECS / OCSF / CEF / Splunk exports, secret redaction on by default.
- [ReadPEAS](https://github.com/alisalive/ReadPEAS) - feed it a LinPEAS dump, get the one privesc
  command most likely to work. offline, rule based.
- [PromptRAID](https://github.com/alisalive/PromptRAID) - prompt injection benchmark for LLM agents.
  the verdict comes from the tool-call trace, not from the final paragraph.
- [xss2shell](https://github.com/alisalive/xss2shell) - working PoC for CVE-2026-64638 (WordPress <
  7.0.3, pre-auth XSS to RCE). every other public PoC was broken.
- [XSSSlayer](https://github.com/alisalive/XSSSlayer) - XSS scanner in a real browser, WAF bypass. python.
- [CJ-Scanner](https://github.com/alisalive/CJ-Scanner) - clickjacking scanner, threaded. python.
- [claude-usage-badge](https://github.com/alisalive/claude-usage-badge) - claude.ai usage in a floating
  chrome badge. javascript.

## cve

30+ WordPress plugin CVEs through WPScan. mostly missing authorization, IDOR and information
exposure. vendor-fixed, except the newest one.

- CVE-2026-77693 - Order Tip for WooCommerce: shop manager+ arbitrary file deletion (CVSS 8.7)
- CVE-2026-110042 - Payment Forms for Paystack: live/test secret keys readable by Contributor+
- CVE-2026-79615 - Quiz and Survey Master: read other authors' questions and answer keys (IDOR)
- CVE-2026-85348 - GDPR Data Request Form: CSRF on the DPO email
- CVE-2026-132053 - WooCommerce Multivendor Marketplace REST API: vendor+ product disclosure and takeover
- for more: **https://alisalive.vercel.app/cve**

## certs

    eJPTv2   INE / eLearnSecurity
    CRTA     CyberWarFare Labs
    Web-RTA  CyberWarFare Labs
    AD-RTS   CyberWarFare Labs
    MCRTA    CyberWarFare Labs
    API-RTA  CyberWarFare Labs
    CSEDP    The SecOps Group (merit, 98%)

next up: CWEE, CPTS.

## writing

[alisalive.medium.com](https://alisalive.medium.com) - CVE analyses, cert exam walkthroughs, CTF boxes,
pentest chains.

<!-- BLOG-POST-LIST:START -->
- [NSPIRES &lpar;NASA&rpar; - Account Takeover via client-trusted userId in password recovery](https://infosecwriteups.com/nspires-nasa-account-takeover-via-client-trusted-userid-in-password-recovery-50f9340e42d0?source=rss-20557ba7487d------2)
- [Convert Pro let anyone read every A/B test. One GET was enough.](https://infosecwriteups.com/unauthenticated-disclosure-of-a-b-test-data-in-convert-pro-how-two-forgotten-ajax-endpoints-dbefc9c3e440?source=rss-20557ba7487d------2)
- [ND Booking said the price bug was fixed in 3.8. It still works in 7.0.1.](https://infosecwriteups.com/how-an-unpatched-n-day-let-any-anonymous-visitor-rewrite-woocommerce-prices-in-nd-booking-65c69c9a32ef?source=rss-20557ba7487d------2)
<!-- BLOG-POST-LIST:END -->

## credit

- two letters of recognition from TalTech (Tallinn University of Technology) for 15+ findings reported in their systems
- RedSEC is acknowledged by Risto Vaarandi (the author of SEC) and Clayton Dukes (LogZilla)

## contact

- web: [alisalive.vercel.app](https://alisalive.vercel.app)
- github: [alisalive](https://github.com/alisalive)
- medium: [alisalive.medium.com](https://alisalive.medium.com)
- x: [@0xAlisAlive](https://x.com/0xAlisAlive)
- linkedin: [camalzads](https://www.linkedin.com/in/camalzads)
- mail: camalzadss@gmail.com
