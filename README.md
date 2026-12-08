# OAuth 2.0 and OpenID Connect

Secure interactive sign-in and negative testing.

**Status: design notes and lab plan.** This repository currently contains documentation only. Executable scripts, deployment configuration, and recorded test results have not been published here.

## Engineering approach

1. Model the client, authorization server, resource server, and redirect boundaries.
2. Use Authorization Code with PKCE through a maintained protocol library.
3. Validate redirect handling and CSRF defenses; validate OIDC tokens against issuer, audience, signature, expiry, and nonce requirements.
4. Test rejected redirect URIs, incorrect PKCE verifiers, expired tokens, and wrong audiences in an isolated lab.
5. Keep client secrets out of browser code and logs; document token handling and session termination.

## Evidence required for a completed lab

- Sanitized configuration and architecture showing trust boundaries.
- Reproducible setup steps with actual dependencies and platform prerequisites.
- Positive and negative test cases with expected and observed results.
- Troubleshooting notes tied to captured evidence.
- Rollback or cleanup steps and known limitations.

No production outcomes or completed test runs are claimed by this plan.

## Technical reference

[Official guidance](https://www.rfc-editor.org/rfc/rfc9700.html) informs this design. It does not certify that the planned lab has been implemented.

[Return to my IAM profile](https://github.com/TechwTre)
