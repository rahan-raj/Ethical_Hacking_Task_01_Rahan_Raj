# Ethical_Hacking_Task_01_Rahan_Raj
The goal was to learn how to collect information about a website using only free, publicly available tools.

**Submitted by:** Rahan Raj K R   
**Date:** June 2026   

---

## What is This Task About?

The goal was to learn how to collect information about a website using only **free, publicly available tools** — without hacking or touching the website in any harmful way.

This process is called **Passive Reconnaissance**. It means we are just observing and gathering public information, like reading a public profile. We are NOT breaking into anything.


---

## Tools I Used

| Tool | What I Used It For |
|------|-------------------|
| https://who.is | To find out who owns the domain |
| https://dnschecker.org | To look up DNS records |
| https://mxtoolbox.com | To check MX and TXT records |
| https://wappalyzer.com | To find out what technology the website uses |
| https://securityheaders.com | To check the website's security headers |
| My Web Browser | To check robots.txt and sitemap.xml |

---



## Part A - Target Selection

I chose **example.com** as my target website.
| | |
|---|---|
| **Website Name** | Example Domain |
| **Website URL** | https://example.com |
| **Why I chose it** | It is owned by IANA and is safe and free to use for learning and practice |

---

## Part B - WHOIS Lookup

**What is WHOIS?**
WHOIS is like a public address book for websites. It tells you who registered a domain, when they registered it, and when it expires.

**Tool used:** https://who.is

**What I found:**

| Field | Result | Screenshot |
|-------|--------|---------|
| Domain Name | example.com | ![name](./screenshots/part_B/domain%20name.PNG) |
| Registrar (who manages it) | IANA | ![registrar](./screenshots/part_B/registrar.PNG) |
| Date Registered | 14 August 1995 | ![date](./screenshots/part_B/important%20dates.PNG) |
| Expiry Date | 13 August 2026 | ![date](./screenshots/part_B/important%20dates.PNG) |
| Name Servers |elliott.ns.cloudflare.com,hera.ns.cloudflare.com | ![servers](./screenshots/part_B/name%20servers.PNG) |
| Domain Status | clientDeleteProhibited, clientTransferProhibited | ![status](./screenshots/part_B/domain%20status.PNG)

**What does this mean?**
- This domain is 30 years old — one of the oldest on the internet
- The status flags mean the domain is **locked** so it cannot be deleted or stolen by accident
- IANA manages this domain directly


---

## Part C - DNS Enumeration

**What is DNS?**
DNS (Domain Name System) is like a phone book for the internet. It connects website names (like example.com) to their actual server addresses and other information.

**Tools used:** https://dnschecker.org and https://mxtoolbox.com

**What I found:**

| Record Type | What It Is | Screenshot |
|-------------|-----------|-------------|
| **A Record** | The IP address (location) of the website server | ![A](./screenshots/part_C/A%20record.PNG) |
| **MX Record** | The mail server — where emails go | ![MX](./screenshots/part_C/MX%20record.PNG) |
| **NS Record** | The name servers that manage DNS | ![NS](./screenshots/part_C/NS%20record.PNG) |
| **TXT Record** | Extra text info, often used for email security | ![TXT](./screenshots/part_C/TXT%20record.PNG) |



---

## Part D - Website Technology Identification

**What is this?**
This step is about finding out what software and tools the website is built with — like finding out if a shop uses a particular brand of cash register.

**Tool used:** https://wappalyzer.com

**What I found:**

| Category | Technology Found |
|----------|----------------|
| Web Server | ECS (Equinix) |
| CDN (Content Delivery Network) | Akamai |
| CMS (Content Management System) | None — it's a simple static page |
| Programming Language | HTML5 and CSS |
| JavaScript Framework | None |

**Summary:**
example.com is a very simple website. It has no WordPress, no database, no login system — just basic HTML. It is delivered through Akamai, which is a CDN that helps make websites load faster and protects them from attacks.



---

## Part E - HTTP Security Headers

**What are Security Headers?**
When your browser visits a website, the website sends back invisible instructions called "headers". These headers tell the browser how to behave for safety. Think of them like safety rules a shop puts on the door.

**Tool used:** https://securityheaders.com
**Domain:** google.com

**What I found:**

| Header Name | Is it Present? | What it Does |
|------------|---------------|--------------|
| Content-Security-Policy | ❌ Missing | Stops attackers from injecting harmful scripts into the page |
| X-Frame-Options | ✅ Present | Stops the page from being secretly embedded inside another website |
| X-Content-Type-Options | ❌ Missing | Stops the browser from misreading file types (which can cause attacks) |
| Strict-Transport-Security | ✅ Present | Forces the website to always use a secure HTTPS connection |
| Referrer-Policy | ❌ Missing | Controls what information is shared when you click a link to another site |



> ![evidence](./screenshots/part_E/HTTP%20Security%20Headers.PNG)

---

## Part F - Robots.txt and Sitemap Analysis

**What is robots.txt?**
It is a file that website owners use to tell search engines (like Google) which pages they can or cannot crawl. Sometimes it accidentally reveals hidden or private sections of a website.

**What is sitemap.xml?**
It is a file that lists all the pages on a website, like a table of contents.

**What I did:**
I visited these two URLs directly in my browser:
- https://example.com/robots.txt
- https://example.com/sitemap.xml

**What I found:**

| File | Does it Exist? | What I Found |
|------|--------------|--------------|
| robots.txt | ❌ Not found (404 error) | No rules defined — nothing hidden or blocked |
| sitemap.xml | ❌ Not found (404 error) | No sitemap — makes sense for a single-page site |

**What does this mean?**
For example.com this is fine because it only has one page. But on real websites, a missing robots.txt means nothing is blocked from search engines — which could accidentally expose admin pages or private folders.

![evidence](./screenshots/part_F/Robots%20&%20Sitemap%20Analysis.PNG)

---

## Part G - Overall Observations

Here is a quick summary of everything I found:

| What I Checked | Result | Good or Needs Work? |
|---------------|--------|---------------------|
| Domain locked from theft | clientDeleteProhibited status | ✅ Good |
| No email = less phishing risk | MX record is empty | ✅ Good |
| CDN protection in place | Akamai CDN detected | ✅ Good |
| Simple site = small attack surface | Static HTML only | ✅ Good |
| HTTPS forced | HSTS header present | ✅ Good |
| Content-Security-Policy | Not present | ⚠️ Could be improved |
| Referrer-Policy | Not present | ⚠️ Could be improved |
| robots.txt | Not found | ⚠️ Should exist on real sites |

---

## Conclusion

In this task I learned how to perform **passive reconnaissance** — collecting public information about a website without hacking or breaking any rules.

I used free tools to find out who owns the domain, where the server is located, what technology the site uses, how secure its headers are, and whether it has any crawl policies.

The most important thing I learned is that **a lot of information is publicly available** about any website before you even look at the site itself. This is exactly why reconnaissance is the first step in every real penetration test — the more you know about a target, the better your security assessment will be.

Everything in this task was done **legally and ethically**, using only publicly available information.

---

## What I Learned From This Task

- How to use WHOIS to find domain ownership information
- What DNS records are and what each type means
- How to identify what technology a website is built with
- What HTTP security headers are and why they matter
- What robots.txt and sitemap.xml files are used for
- The difference between passive and active reconnaissance
- Why reconnaissance is the most important phase of ethical hacking


