# Black-Box Web Application Penetration Test — Week 4 Internship Project

**Program:** Networkwalks Cybersecurity Internship (Batch B083)
**Engagement type:** Black-box penetration test, simulated client environment
**Duration:** 5 days
**Status:** Findings under embargo until batch reveal session — full technical writeup to follow.

## Overview

As part of Week 4 of my Networkwalks internship, I conducted a full black-box penetration test against a simulated hospital web application, with the goal of identifying and exploiting real vulnerabilities to demonstrate tangible business impact — not just finding bugs, but proving what an attacker could actually walk away with.

The engagement followed a standard methodology from reconnaissance through to a professional client-style report:

- **Reconnaissance** — passive and active information gathering (WHOIS, DNS enumeration, port/service scanning) to map the target's attack surface before touching the application itself.
- **Application mapping** — manually identifying entry points, authentication mechanisms, and how the application handled user input.
- **Exploitation** — testing authentication logic for weaknesses and chaining a vulnerability into a full compromise of a restricted area of the application.
- **Post-exploitation analysis** — going beyond the obvious, to data and metadata that isn't visible at first glance, which is often where the most damaging findings hide.
- **Reporting** — documenting every finding with proof of exploitation, a risk rating (Critical/High/Medium/Low), and clear, actionable remediation steps a real client could hand straight to their dev team.

## Skills demonstrated

- Web application reconnaissance and attack surface mapping
- Manual testing of authentication mechanisms
- Identifying and exploiting common input-handling vulnerabilities
- Password/hash cracking methodology and tool selection
- Metadata and file-property analysis as a pivot technique
- Professional security reporting: risk rating, remediation, and client communication

## A note on disclosure

In line with responsible disclosure practice and this internship's own engagement rules, specific technical details — the target, exact payloads, and recovered data — are withheld until my batch's official reveal/grading session has taken place. A full technical writeup will replace this overview once that's done.

---
*This engagement was conducted entirely within an authorised, sandboxed training environment as part of a structured cybersecurity internship. No real organisation or real patient/staff data was involved.*
