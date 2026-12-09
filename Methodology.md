# Analysis Methodology Used in This Simulation

This document records the exact thinking process I applied. It is intended to show that the work is systematic rather than ad-hoc.

---

## Step-by-Step Method

### Step 1 – Clarify the Situation
- What is the asset or process involved?
- What data is likely present?
- Who interacts with it (users, admins, external parties)?

Goal: Remove ambiguity before analysis begins.

### Step 2 – Identify the Weakness
Common patterns I actively look for:
- Missing or weak access control
- Excessive privileges
- Lack of input / identity validation
- Insufficient logging or monitoring
- Process gaps (no review, no ownership, no escalation path)

### Step 3 – Assess Impact
I evaluate impact across:
- Confidentiality
- Integrity
- Availability

Then I translate those into business consequences:
- Customer trust
- Regulatory exposure
- Financial loss
- Operational disruption
- Reputational damage

### Step 4 – Assess Likelihood
Factors considered:
- Is the issue reachable by many users?
- Is exploitation easy or complex?
- Are there existing compensating controls?
- Is the target attractive?

### Step 5 – Design Recommendations
Every recommendation must be:
- Specific (not “improve security”)
- Actionable (someone can start work from the text)
- Proportionate to the risk

### Step 6 – Assign Priority
Priority is stated explicitly so that decision-makers can sequence work. I avoid treating every issue as critical.

### Step 7 – Adjust Language for Audience
- Technical audience: precise mechanisms and controls
- Business / hiring audience: impact, decisions, and next steps

Both versions must remain accurate.

---

## Why This Method Exists

Without a fixed method, analysis becomes inconsistent and communication becomes vague. The structure above forces clarity at every stage and produces work that other people can trust and use.
