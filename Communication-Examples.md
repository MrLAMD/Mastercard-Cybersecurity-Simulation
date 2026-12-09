# Communication Examples – Technical vs Business Language

One of the core skills practised in this simulation was saying the same true thing in two different ways. Below are illustrative examples of the style I worked on.

---

## Example 1 – Access Control Issue

**Technical phrasing (for security / engineering audience):**  
“The user profile API endpoint fails to enforce object-level authorisation checks. An authenticated user can supply another user’s identifier and read or modify that user’s data (horizontal privilege escalation).”

**Business / hiring-manager phrasing:**  
“A logged-in user can view or change another customer’s personal information because the system does not properly verify that the data belongs to them. This creates a direct privacy and trust risk and could lead to regulatory issues if customer data is exposed.”

**Recommendation style:**  
“Implement strict ownership checks on all requests that access user-specific data. Add automated tests for this control and review similar endpoints for the same weakness. Priority: High.”

---

## Example 2 – Missing Monitoring

**Technical phrasing:**  
“There is insufficient logging around authentication events and privileged actions. Failed and successful logins are not consistently centralised, and there is limited alerting on anomalous patterns.”

**Business phrasing:**  
“We have limited visibility into login activity and administrative actions. If an account is abused, we may not notice quickly or have enough information to investigate. This increases the damage potential of a compromised account.”

**Recommendation style:**  
“Centralise authentication and privileged-action logs. Define a small set of high-value alerts (e.g. repeated failures, logins from unusual locations, privilege changes). Priority: Medium-High.”

---

## Example 3 – Process Weakness

**Technical / process phrasing:**  
“Access reviews are not performed on a fixed schedule. Privileges accumulate over time as people change roles (privilege creep).”

**Business phrasing:**  
“Employees can retain access they no longer need after changing jobs or projects. This quietly increases the impact of any account compromise and makes audits more difficult.”

**Recommendation style:**  
“Introduce quarterly access reviews for systems that hold sensitive data. Start with the highest-risk applications. Assign clear owners for each review. Priority: Medium.”

---

## Principle I Followed

- Never sacrifice accuracy for simplicity.
- Never use complexity to hide unclear thinking.
- Always end with a practical next step and a sense of priority.

This is the communication standard I am training toward.
