# Cleave

**Cloud attack-path & remediation platform for AWS, Azure and GCP.**

Cleave looks at a cloud environment the way an attacker would: it maps the paths that lead from an exposed entry point to sensitive data, then tells you which **single fix closes the most of those paths**. Instead of a list of a thousand findings, you get the one change that matters most, ready to merge.

> 🚧 **In active development** (Sep 2026 – present). The source code is private for now; this page describes what Cleave does and how it works.

---

## How it works

1. **Read-only scan.** Cleave connects to AWS, Azure and GCP with read-only access. It never changes your environment by itself.
2. **Attack-path mapping.** It builds a graph of identities, permissions, network exposure and data stores, and finds the routes an attacker could chain together to reach sensitive data.
3. **Fix ranking.** Every possible fix is scored by how many attack paths it closes, so the highest-impact change comes first.
4. **Fix as code.** The fix is generated as a **Terraform pull request**, so it goes through your normal code review.
5. **Proof, not promises.** A finding only closes once a **rescan proves** the path is gone.

## Features

- **0–100 risk scoring** for every attack path
- **Compliance mapping** to CIS, NIS2, ISO 27001, SOC 2, GDPR, PCI DSS and HIPAA
- **Sealed audit evidence**, so results can be shown to auditors as they were at the time
- **Four-eyes risk acceptance**: when a risk is accepted instead of fixed, a second person has to approve it, and the decision is recorded

## Why I'm building it

At work I spend a lot of time on risk registers and control mappings. In practice, teams don't need more findings; they need to know which fix to do first, and they need that fix in a form they can actually merge. Cleave is my attempt to connect the attacker's view, the engineer's workflow and the auditor's evidence in one place.

## Built with

Python · Terraform · AWS · Azure · GCP

---

Built by [Nichita Bradu](https://nichitabradu.github.io) · [LinkedIn](https://linkedin.com/in/nichitabradu)
