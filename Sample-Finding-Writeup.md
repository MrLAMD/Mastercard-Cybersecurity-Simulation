# Sample Finding Write-Up

This is an example of how I structure a complete finding. It is written so that both a technical reviewer and a hiring manager can extract value from it.

---

## Finding Title
Broken Object-Level Authorisation on User Profile Functionality

---

## Description

The application allows an authenticated user to access or modify another user’s profile data by changing an identifier in the request. The server does not adequately verify that the requested object belongs to the currently authenticated user.

In practical terms: if User A is logged in, User A can view or alter information that belongs to User B.

---

## Technical Detail

- The endpoint that returns or updates profile data trusts a user-supplied identifier.
- There is no reliable server-side ownership check tying the session identity to the target object.
- This is a classic broken access control issue (horizontal privilege escalation).

This class of weakness is well-documented (OWASP Access Control category) and is frequently exploited when applications rely only on the fact that a user is logged in, without confirming *which* data that user is allowed to touch.

---

## Business Impact

| Impact Area | Explanation |
|-------------|-------------|
| Confidentiality | Personal or account data of other users can be read |
| Integrity | Other users’ data can be changed |
| Trust & Reputation | Customers expect their information to be private |
| Regulatory | Potential exposure of personal data can create compliance issues |
| Operational | Incident response and customer support burden if abused |

Even if the data is not highly sensitive, the ability for one customer to affect another customer’s account is a serious trust failure.

---

## Likelihood Factors

- The issue is reachable by any authenticated user (large attack surface).
- Exploitation is usually straightforward once the pattern is understood.
- Automated tools and manual testers both look for this class of flaw.

Overall likelihood is assessed as **High** in a typical internet-facing application.

---

## Recommendation

1. Enforce object-level authorisation on every request that accesses user-specific data. The server must confirm that the authenticated user owns (or is otherwise permitted to access) the target object.
2. Avoid relying only on client-side controls or hidden fields.
3. Add automated tests that attempt to access another user’s object and expect denial.
4. Review other endpoints that accept object identifiers for the same weakness.
5. Log and monitor repeated authorisation failures where practical.

**Suggested Priority:** High

---

## Why This Format Is Used

- Technical readers can verify the nature of the flaw.
- Non-technical readers can understand why it matters and what should be done.
- The recommendation is specific enough to act on.
- Priority is stated so decision-makers can sequence work.

This is the standard I am practising for all future findings.
