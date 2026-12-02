# Changelog

## 0.1.2 — 2026-12-02

- Identify requests from the official n8n nodes so SMSMobileAPI can show aggregate integration usage in the Webmaster console.
- Keep SMS content, phone numbers and API keys out of the usage counters.

## 0.1.1 — 2026-11-26

- Publish the same tested nodes through GitHub Actions with npm provenance.
- Require maintainer approval before each version becomes available on npm.

## 0.1.0 — 2026-11-26

- Initial SMSMobileAPI community nodes for n8n.
- Send SMS with an optional connected mobile and SIM selection.
- Read received SMS, missed calls, incoming calls, outgoing calls, and connected mobile status.
- Trigger workflows when new SMS or call records are synchronized.
- Authenticate with a protected SMSMobileAPI API key.
