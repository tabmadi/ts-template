# Security standing

This table shows where the repo stands on each area of security. It has a row for every area, so an area that does not apply says why, and a gap shows here. When the repo adopts more security, it changes the row of that area.

A decision lives in its ADR. This table records the decision and its check, per [ADR-0203](../adr/0203-policy-enforcement.md).

| Column | Holds |
| --- | --- |
| Applies | `yes`, or `no.` and the reason |
| Target | the level that an ADR claims, or `not claimed` |
| Status | `met`, `met with a stated exception`, `gap`, `not checked`, or `does not apply` |
| Evidence | where the area is decided and checked, or `none` |
| Checked | the date of the last check, `continuous` for a check on every change, or `never` |

The first 17 rows are the chapters of [OWASP ASVS 5.0](https://owasp.org/www-project-application-security-verification-standard/). `tabkit check` holds the rows and the values to this shape.

| Area | Applies | Target | Status | Evidence | Checked |
| --- | --- | --- | --- | --- | --- |
| V1 Encoding and Sanitization | yes | not claimed | not checked | none | never |
| V2 Validation and Business Logic | yes | not claimed | not checked | none | never |
| V3 Web Frontend Security | yes | not claimed | not checked | none | never |
| V4 API and Web Service | yes | not claimed | not checked | none | never |
| V5 File Handling | yes | not claimed | not checked | none | never |
| V6 Authentication | yes | not claimed | not checked | none | never |
| V7 Session Management | yes | not claimed | not checked | none | never |
| V8 Authorization | yes | not claimed | not checked | none | never |
| V9 Self-contained Tokens | yes | not claimed | not checked | none | never |
| V10 OAuth and OIDC | yes | not claimed | not checked | none | never |
| V11 Cryptography | yes | not claimed | not checked | none | never |
| V12 Secure Communication | yes | not claimed | not checked | none | never |
| V13 Configuration | yes | not claimed | not checked | none | never |
| V14 Data Protection | yes | not claimed | not checked | none | never |
| V15 Secure Coding and Architecture | yes | not claimed | not checked | none | never |
| V16 Security Logging and Error Handling | yes | not claimed | not checked | none | never |
| V17 WebRTC | no. The repo has no WebRTC | not claimed | does not apply | none | never |
| Supply chain | yes | not claimed | not checked | [ADR-0102](../adr/0102-dependency-updates.md): pinned inputs, and reviewed updates | never |
| Repository secrets | yes | the rules of [ADR-0202](../adr/0202-secrets.md) | met with a stated exception | `lint-secrets` in CI. The scan can miss a secret in an unknown format, per ADR-0202 | continuous |
| Platform and runtime hardening | no. The repo runs no platform. A project that deploys sets this row | not claimed | does not apply | none | never |
| Threat model | yes | not claimed | not checked | none | never |
| Detection and response | yes | not claimed | not checked | none | never |
| Agent actions outside the repo | no. The repo runs no agent of its own | not claimed | does not apply | none | never |
| Outside assessment | yes | not claimed | not checked | none | never |
