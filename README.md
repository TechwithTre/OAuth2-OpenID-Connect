# OAuth 2.0 and OpenID Connect

A business application needs authenticated user sessions and scoped API access without accepting tokens intended for another audience or exposing credentials.

**Status: solution design and lab plan.** Published artifacts currently consist of this project brief. Deployment configuration, executable code, and observed test results are pending.

[Business solution](#business-solution) · [Architecture](#architecture) · [Implementation](#implementation-plan) · [Validation](#validation-matrix) · [Evidence](#evidence-and-business-outcomes)

## Business solution

Secure interactive sign-in and negative testing.

The intended deliverable is a repeatable lab with documented controls, failure handling, and operational handoff. Benefits described here are objectives, not measured production outcomes.

## Architecture

```mermaid
flowchart LR
    B[Browser] --> C[Application client]
    C --> O[Authorization server]
    O --> C
    C --> R[Resource server]
    R --> V[Access token validation]
```

*Proposed lab architecture.*

## Engineering decisions

- Use Authorization Code with PKCE and maintained libraries for interactive sign-in.
- Separate ID tokens used by the client from access tokens intended for APIs.
- Define redirect, issuer, audience, scope, session, and secret-handling boundaries explicitly.

## Implementation plan

Use a dedicated test environment, synthetic identities, an application you control, and access limited to the work being tested. Record product versions, enabled features, licensing prerequisites, and library versions before execution.

1. Choose a client type, isolated authorization server, and test API; record their trust boundaries.
2. Register exact redirect URIs and define minimal API scopes.
3. Implement the library-managed authorization flow and token validation appropriate to each recipient.
4. Execute positive and negative cases using synthetic users and non-production credentials.
5. Document session expiry, logout behavior, key rollover handling, and cleanup.

## Validation matrix

All cases below are **planned, not executed**. Record actual results and evidence before marking a case passed.

| Test | Expected result |
|---|---|
| Valid code exchange and permitted API scope | Expected sign-in and API operation succeed |
| Incorrect PKCE verifier | Code exchange is rejected |
| Unregistered redirect URI | Authorization request is rejected |
| Wrong audience or expired access token | API rejects the token |
| Valid token without required scope | Protected operation is denied |
| ID token supplied as API credential | API does not accept it as an access token |

## Troubleshooting and rollback

For each failure, capture the timestamp, sanitized correlation identifier, expected behavior, observed behavior, relevant configuration, hypothesis, corrective change, and retest result. Change one variable at a time.

Before changes, record the baseline and a recovery procedure. Stop the pilot if intended users lose access or a denied case succeeds. Restore the previous configuration, repeat baseline checks, and document residual application sessions or access that require separate cleanup.

## Evidence and business outcomes

Track negative-test rejection coverage, scope enforcement, and repeatability of the sign-in and API tests. Establish a baseline and comparable test conditions before reporting improvement.

A completed implementation should include:

- An environment and configuration inventory with secrets and personal data removed.
- Reproducible setup instructions and any code actually used.
- Test records containing expected and actual results, date, environment, and evidence references.
- A failure investigation showing diagnosis, corrective action, and successful retest.
- An operational handoff covering ownership, recovery, rollback, and cleanup.

Screenshots alone do not establish end-to-end behavior. Pair them with the configuration and test steps needed to reproduce the result.

## References

- [IETF OAuth 2.0 security best current practice](https://www.rfc-editor.org/rfc/rfc9700.html)

## Related IAM projects

- [Okta-MFA-SSO](https://github.com/TechwithTre/Okta-MFA-SSO)
- [ID-Federation-SSO](https://github.com/TechwithTre/ID-Federation-SSO)
- [Passwordless-Auth](https://github.com/TechwithTre/Passwordless-Auth)

[Return to Tre Dean's IAM portfolio](https://github.com/TechwithTre)
