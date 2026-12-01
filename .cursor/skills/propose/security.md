# Aggregator security rules (SEC)

Every proposal that touches enterprise-web-aggregator makes one decision per rule below. Say how
the ticket meets the rule, or why it does not apply. "N/A" without a reason is not a decision.

Each rule names the matching rule in
`repos/reimagine/enterprise-web-aggregator/docs/standards/api-design.md`. When the API decision
already covers it, write "same as API-25" instead of repeating it.

| Rule | What it means | Matching API rule |
|------|---------------|-------------------|
| **SEC-01 Identity comes from the token** | Customer id and user id come only from the JWT, never from the path, query or body. | API-27 (ownership), API-25 (never trust a body field that becomes an identifier) |
| **SEC-02 Who may call is stated** | Name the permission key, or say why a valid JWT is enough. | API-27 |
| **SEC-03 Inputs are allow-listed** | Every input has a type and bounds. No user input reaches an upstream URL unchecked. | API-25, API-26 |
| **SEC-04 No internal details go out** | Responses and errors match the contract. An upstream failure becomes a Problem Detail with no upstream body, stack trace or class name. | API-28, API-30 |
| **SEC-05 No sensitive data in logs** | Log ids, not names, descriptions or personal data. | API-29 |
| **SEC-06 URLs and secrets come from config** | No hardcoded hosts, paths or credentials. | None yet |

## Adding a rule

Add the next number (`SEC-07`, …) at the bottom of the table and fill in all three columns. Never
renumber or reuse a number: approved proposals and `/pr-review` refer to these ids.
