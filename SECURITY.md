# Security policy

## Reporting a vulnerability

Please do not publish credentials, exploitable details, or sensitive personal data in a public issue.

If GitHub's private vulnerability reporting is enabled for this repository, use it. Otherwise, contact the maintainer through the GitHub profile associated with this repository.

## Handling secrets

Never commit:

- API keys, bot tokens, passwords, private keys, or session cookies;
- `.env` files or real environment-variable values;
- database connection strings;
- production or staging hostnames and service identifiers unless explicitly approved for publication;
- browser profiles, authentication state, or personal data.

Use placeholders in examples. Rotate any credential that may have been exposed.
