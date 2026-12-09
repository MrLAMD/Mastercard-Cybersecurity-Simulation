# Technical Analysis Notes – Mastercard Simulation

This document records the deeper technical and analytical thinking behind the simulation work. It is written for readers who want to see methodology and substance.

---

## Analytical Method Used

I applied a consistent sequence to every scenario:

### 1. Scope Definition
- What asset or process is involved?
- What data classification is likely (public, internal, confidential, restricted)?
- Who are the users or trust boundaries?

### 2. Threat & Weakness Identification
I looked for common failure patterns, including:
- Broken or missing access control
- Excessive privileges
- Insufficient validation of identity or permissions
- Gaps in monitoring or logging that would hide abuse
- Process weaknesses (e.g. no review of access rights)

### 3. Impact Reasoning
Impact was considered across three classic dimensions:
- **Confidentiality** – unauthorised disclosure
- **Integrity** – unauthorised modification
- **Availability** – disruption of service or access

I then translated those into business consequences (customer trust, regulatory exposure, financial loss, operational disruption).

### 4. Likelihood Factors
Likelihood was not treated as a pure guess. Factors considered:
- Ease of discovery and exploitation
- Whether the issue is already exposed
- Existing compensating controls
- Attractiveness of the target data or system

### 5. Recommendation Design
Recommendations had to pass three tests:
- Are they specific enough to act on?
- Are they realistic for the context?
- Do they reduce risk in a measurable way?

---

## Security Concepts Reinforced

- **Least Privilege** – access should be only what is required for the role
- **Defence in Depth** – no single control should be the only line of protection
- **Secure by Design** – permission checks belong in the application logic, not only at the network edge
- **Visibility** – if you cannot detect abuse, prevention failures become much more damaging
- **Risk-based prioritisation** – not every finding can be fixed first; severity and business context decide order

---

## Link to Offensive Learning

The offensive labs I am doing (PortSwigger, TryHackMe) make these concepts concrete. When you have exploited broken access control yourself, you understand why the business impact statements are not theoretical. This simulation forced the reverse skill: taking that technical understanding and turning it into language that supports decisions.

---

## Remaining Growth Areas

- Faster and more confident business-impact estimation
- Cleaner executive summaries that stay short without losing meaning
- Better quantification of risk where data exists to support it

These are active improvement targets.
