---
name: flightfix
description: EU/UK flight delay payouts with FlightFix's tools (check compensation, compensation table, disruption rights, claim timeline, generate claim letter). Use when someone asks for help with any of these.
---

# FlightFix

The plugin connects the `flightfix` MCP server. Pick the tool that matches the question:

- **Check compensation** (`check_compensation`): Assess one disrupted flight under EU261/UK261: works out which scheme applies (or none), route distance and band, whether fixed compensation is due and how much (EUR/GBP), care rights, the stated reason's effect, and next steps.
- **Compensation table** (`compensation_table`): Return the general EU261/UK261 reference: compensation amounts per distance band (EUR and GBP), when care starts, the main eligibility rules and claim time limits.
- **Disruption rights** (`disruption_rights`): List passenger rights for a disruption: first works out whether EU261/UK261 covers the route (as check_compensation does), then gives refund/re-routing, care by band, 5-hour refund, notice-based cancellation compensation rules, denied boarding and escalation.
- **Claim timeline** (`claim_timeline`): Give claim-deadline guidance for a flight under EU261 or UK261: a recommended act-by date (flight date + 12 months), the legal time-limit guidance, and an evidence checklist.
- **Generate claim letter** (`generate_claim_letter`): Draft a formal EU261/UK261 compensation claim letter (subject, legal basis, amount, 14-day payment request, escalation notice) for the passenger to send themselves, plus sending tips.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
