---
name: user-maya-intake-profile
description: Intake profile for Maya — 20yo UofT student, cash flow negative, high-interest credit card debt, low risk tolerance
metadata:
  type: user
---

## Profile collected: 2026-05-18

### Collected Fields

- income_monthly: 900 (part-time job, stated directly as "like $900 I guess")
- savings_total: 300 (chequing account only)
- debt_total: 800 (credit card)
- debt_interest_level: "high" — user said "I'm not sure how high it is"; classified as high per rule (credit cards always = high)
- expenses_monthly: 1050
- discretionary_monthly: -150 (900 - 1050; negative, cash flow warning triggered)
- risk_level: "low" — user said "I'd be pretty stressed if my money went down"
- student_status: "student" — second year at University of Toronto
- province: "ON" — user said "Toronto"; mapped via city→province lookup table
- age: 20
- tfsa_room_estimate: 21000 — user said "I have no idea"; calculated from age-20 table row
- tfsa_room_estimated: true (came from table, not user-provided)

### Flags

- cash_flow_warning: true (expenses $1,050 exceed income $900 by $150/month)
- tfsa_room_estimated: true (estimate only — may be lower if prior contributions exist)

### Notes

- Province resolved from city name "Toronto" — not directly stated as province or code
- Debt interest rate unknown to user; classified as high by rule (credit card default)
- Negative discretionary income means no natural monthly savings buffer exists
- TFSA may not be open yet — not confirmed during intake
- High-interest debt ($800 credit card) should be flagged as priority for Safety Agent
