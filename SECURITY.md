# Security Policy

IRONNOVA takes the security of its users and project infrastructure seriously.

## Reporting a vulnerability

Please do not publish exploit details, credentials, personal data, or an unpatched vulnerability in a public issue or discussion.

Use GitHub's private vulnerability reporting feature for this repository if it is enabled. Otherwise, contact the repository owner privately through GitHub and include:

- A short description of the affected component
- The impact and conditions required to reproduce the issue
- Safe reproduction steps or a proof of concept that does not access other users' data
- Any suggested mitigation

Please allow reasonable time for investigation and a fix before public disclosure.

## Secrets and credentials

Never commit passwords, access tokens, Supabase service-role keys, Firebase service-account JSON, signing keystores, or private environment files. Store deployment credentials in the relevant platform's secret manager. Public client configuration must still be restricted using provider-side application/API restrictions and secure database/storage rules.
