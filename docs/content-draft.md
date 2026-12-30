# Content draft

All page copy, for review before it goes into HTML. Rules: [spec.md](spec.md), "Principle" and "Content rules".

---

# index.html

## Header

**Daniel Dutra**
Software developer · Toronto, Canada

I build and evaluate tools for AI-assisted development. Open to backend, full-stack and reliability engineering roles.

Resume · GitHub · LinkedIn · Email

## Projects

### Job Hunting Copilot

AI-assisted job search · In development

I built this to help me find my next job. It collects and deduplicates postings from multiple sources, then uses Jev AI to compare them against my skills and experience. The app groups postings into three tiers and lets me evaluate them independently, with its recommendations hidden, so I can measure how often we agree.

`TypeScript` `NestJS` `React` `PostgreSQL` `Prisma` `Python` `Jev AI` `Docker` `GitHub Actions`

[Source](https://github.com/dandutra/job-hunting-copilot) · [Architecture decisions](https://github.com/dandutra/job-hunting-copilot/tree/main/docs/kb/decisions)

### Casa Escala

Shift-rotation matcher for offshore crews

Casa Escala solves a real problem for 155 users as of December 2026: it finds and ranks the dates that work best for a group to meet, based on everyone’s offshore work rotations. I wished this had existed when I was planning my wedding. It's a Go monolith with server-rendered pages, SQLite with streaming backups, Google or email sign-in, and about 480 tests that run in CI against a real database.

`Go` `SQLite` `htmx` `HTML/CSS/JS` `OAuth 2.0` `AWS SES` `Caddy` `systemd` `Litestream` `GitHub Actions`

Live site · Source (once public)
_UI in Brazilian Portuguese, built for Brazilian offshore crews._

[screenshot: `assets/casa-escala.webp`] Alt: "Casa Escala on a phone: the October 2026 calendar, with offshore days in red and days at home in green."

[screenshot: `assets/casa-escala-groups.webp`] Alt: "Casa Escala on a phone: the best days for a group to meet, led by Friday 30/10 with all six members available."

### Jellyfin Home Server

Self-hosted media server on a repurposed laptop

An old Dell laptop became a hardened Windows 11 media server for the home network, with nothing exposed to the internet. Jellyfin and automated media management run as low-privilege services, with downloads behind a VPN kill switch and admin access over key-only SSH. 11 decision records and 8 incident write-ups document the build, and CI runs shellcheck, PSScriptAnalyzer and secret scanning.

`PowerShell` `Bash` `Windows 11` `NSSM` `OpenSSH` `GitHub Actions` `gitleaks`

Source

More projects on GitHub

## Experience

### Systems Developer (Co-op) · HOOPP (Healthcare of Ontario Pension Plan)

May 2025 – Dec 2025 · Toronto

- Automated weekly quota checks for about 4,000 Exchange mailboxes with PowerShell. Moved the checks from Azure Functions to Azure Automation after repeated timeouts.
- Set up RingCentral API access with scoped roles and a JWT service account, so another team could pull call logs into Azure Data Factory.
- Administered Exchange hybrid, SharePoint, Power Platform, Microsoft Teams Rooms, and RingCentral services, and resolved staff support requests.
- Supported the organization-wide rollout of Copilot Studio and agents with user guides, licensing and support requests.

Before tech: ship pilot for 5 years on offshore subsea and cargo vessels, Rio de Janeiro (2019 – 2024).

## How I Work

I work with Claude Code and Codex. Lately, I've been trying to answer a question about the tools I build around them. Does adding a skill, a hook or another agent actually make them better?

I built harness-evals to find out. In one experiment, I ran the same eight tasks three times each with plain Claude Code and with my [everyday setup](https://github.com/dandutra/agent-workflow). My setup passed 15 out of 24 runs against 14 for plain Claude Code, at four times the estimated cost.

That result sent me deeper into how coding agents work. I'm studying model adapters, agent loops and tool calls as I build my first coding agent with Pi.

I keep project decisions, runbooks and lessons from things that went wrong in Google's [Open Knowledge Format](https://github.com/GoogleCloudPlatform/open-knowledge-format) knowledge bases that both my agents and I can use. Here's [one from my job search project](https://github.com/dandutra/job-hunting-copilot/blob/main/docs/kb/index.md).

## About

I spent five years as a ship pilot in Brazil, working 28 days at sea followed by 28 days at home. On offshore vessels, part of my job was keeping the ship in position alongside offshore installations. Before an operation, I'd test how the vessel drifted to help determine which side was safer to work from.

What got me into programming was the paperwork. I got tired of filling out the same forms before operations, so I taught myself enough PowerShell to automate some of it.

I wanted to find out whether I'd enjoy programming enough to make a career of it. After my 12-hour shifts, I started working through [The Odin Project](https://www.theodinproject.com/). I liked it enough that my wife and I started planning a move to Canada. Nearly five years later, in December 2026, I graduated with Honours from Seneca Polytechnic in Toronto, earning a diploma in Computer Programming with a 3.9 GPA.

Outside of work, I'm usually doing CrossFit or playing video games. My game backlog still grows faster than my project backlog.

## Contact

Email is the fastest way to reach me.

Email · LinkedIn · GitHub

This site is hand-written HTML and CSS. Every change runs through Lighthouse, link and HTML checks in CI. Source

_Below the links, in muted text. "Source" links to github.com/dandutra/dandutra.github.io._

---

# resume.html

**Daniel Dutra**
Software developer · Toronto, Canada
Email · LinkedIn · GitHub
Download PDF · Back to the portfolio _(screen only, not printed)_

_Print preview, not a separate line: the print stylesheet adds each address after its label, as in "Email (danieldutra06@gmail.com) · LinkedIn (linkedin.com/in/daniel-dutra-489718a2) · GitHub (github.com/dandutra)"._

## Experience

### Systems Developer (Co-op), HOOPP (Healthcare of Ontario Pension Plan)

May 2025 – Dec 2025 · Toronto, ON

- Automated weekly quota monitoring for about 4,000 Exchange mailboxes using PowerShell, alerting the team at 80% capacity. Migrated the solution from Azure Functions to Azure Automation after repeated execution timeouts. It was still in production in October 2026, 10 months after my term ended.
- Automated the final step of RingCentral phone provisioning with PowerShell and Selenium, linking phones to Microsoft Teams. Deployed the script to an Azure Automation Hybrid Worker with step-by-step screenshot debugging.
- Established RingCentral API access for a department for the first time, configuring custom roles and a JWT-authenticated service account with call-log access for integration with Azure Data Factory.
- Developed a reusable Microsoft Graph app-registration validation function to verify shared credentials without triggering dependent onboarding, offboarding, or licensing automations. Renewed client secrets one automation at a time, because each stored its secret differently.
- Delivered onboarding, offboarding, licensing, and telephony automation changes through 2-week Agile sprints, contributing to Azure DevOps tickets, pull requests, code reviews, testing, and deployments. Adapted Azure Pipelines YAML for new automations, deployed through dev and production approval steps.
- Built a PnP PowerShell permission report covering about 5,000 SharePoint files and folders after HR raised concerns about pay-stub confidentiality. Combined it with access testing to confirm that users granted Limited Access could not open the files, which closed the question.
- Partnered with a senior engineer to restrict third-party Outlook and Teams add-ins in two phases: blocking new installations and removing existing ones. Researched and tested the approach, then presented the ServiceNow change request for approval before production deployment.
- Administered Exchange hybrid, SharePoint, Power Platform, Microsoft Teams Rooms, and RingCentral services for about 3,000 users, resolving more than 300 support tickets over 8 months.

### Ship Pilot, Oceanpact (subsea operations) and Starnav (cargo operations)

Feb 2019 – Mar 2024 · Rio de Janeiro, Brazil

- Automated parts of pre-operation safety paperwork with PowerShell.
- Operated dynamic positioning systems as a certified Dynamic Positioning Operator and conducted drift tests before offshore operations.
- Managed navigation equipment maintenance and certification, led emergency drills and coordinated operational reporting with shore-based teams.

## Projects

### Job Hunting Copilot, in development · github.com/dandutra/job-hunting-copilot

- Built a TypeScript app with NestJS, React and PostgreSQL to collect and deduplicate job postings across multiple sources.
- Used Jev AI to compare postings with my experience and built a blind review queue to check the three-tier classification against my own judgement.

### Casa Escala, shift-rotation matcher for offshore crews · casaescala.me

- Go web app that ranks the dates that work best for a group to meet, from each member's work rotation. 155 users as of December 2026.
- Server-rendered pages with htmx, SQLite, Google OAuth and email sign-in.
- About 480 tests against a real database, CI on GitHub Actions, deployed to a VPS with Caddy, systemd and Litestream backups for under $10 a month.

### Jellyfin Home Server · github.com/dandutra/jellyfin-home-server

- Hardened Windows 11 media server with low-privilege services, a VPN kill switch and LAN-only key-based SSH.
- 11 decision records, 8 incident write-ups, and CI with shellcheck, PSScriptAnalyzer and gitleaks.

## Skills

- **Languages:** Go, JavaScript, PowerShell, Bash, SQL, C, C++
- **Back-end and data:** HTTP servers in Go, Node.js, Express, REST APIs, SQLite, Oracle, OAuth 2.0, JWT
- **Front-end:** HTML, CSS, JavaScript, htmx
- **Cloud and ops:** Azure Functions, Azure Automation, Azure Key Vault, Application Insights, Microsoft Graph, Exchange Online, SharePoint, Microsoft 365 administration, Linux (systemd, ufw), Caddy, Cloudflare, Windows administration
- **Tools:** Git, GitHub Actions, Azure DevOps, Azure Pipelines, Jenkins, Selenium, PnP PowerShell, ServiceNow, Claude Code, Codex, Copilot Studio

## Education

### Diploma, Computer Programming, Seneca Polytechnic

Dec 2026 · Toronto, ON
Graduated with Honours, 3.9 GPA. President's Honour List, Summer 2024 and Fall 2024.

### B.S. Nautical Sciences, EFOMM (Merchant Marine Officers School)

Feb 2014 – Jan 2019 · Rio de Janeiro, Brazil

## Leadership & Volunteering

### Peer Mentor, Seneca Peer Mentoring

May 2026 – Aug 2026

- Guided 6 new students to college resources such as career fairs, and helped them choose program paths and manage their time, about 3 hours a week.
