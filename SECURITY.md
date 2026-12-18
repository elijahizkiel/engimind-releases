# Report a security vulnerability

**Keep security details out of public issues, pull requests and discussions.** Treat exposed credentials, access to files outside an approved workspace, unintended transmissions and approval bypasses as potential security incidents.

## Private reporting channel

Open [GitHub security advisories](https://github.com/elijahizkiel/engimind-releases/security/advisories) and choose **Report a vulnerability** if available. Confirm that GitHub identifies the submission as private before entering sensitive details. If the button is absent, private reporting is unavailable. Keep the report offline until a private channel is confirmed. Never post the details to an issue as a fallback.

If you discover a leaked credential, revoke or rotate it immediately. Omit the original credential from your report. Test only with your own isolated fixtures and accounts.

## Report format

Copy this outline into the private form. Use one report per distinct problem.

```text
Title
Affected build tag and exact download filename
Operating system, architecture and installation method
Component and required permissions
Expected security boundary
Observed behavior and impact
Minimal reproduction using synthetic data
Redacted evidence and time observed, including time zone
Known workaround or containment steps
Preferred contact for private follow-up
```

Describe what a user must approve and what happens without that approval. Remove tokens, account identifiers, customer data, personal paths and proprietary project files. Wait for coordinated disclosure before publishing details.

For ordinary defects or suggestions, follow the [issue reporting guide](docs/REPORTING.md).
