# Security

Use GitHub private vulnerability reporting for sensitive reports. Include the revision, platform and a minimal synthetic example. Omit secrets and personal data.

Use a fixed allowlist. Treat usage errors as untrusted text and redact sensitive values before logging. The caller handles exit status, help, version, banner and service lifecycle.
