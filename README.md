# AdGuard Home Companion Utilities

Small supplemental tools for people who already run and manage AdGuard Home. The utilities are intended to analyze inputs and produce suggestions that users can review and apply themselves.

## Goals

- Consolidate redundant custom filter rules into concise entries.
- Analyze the domains a webpage calls while it loads.
- Help identify candidate allowlist entries for normal rendering while keeping tracking and ads blocked.
- Produce copyable reports and lists, not make changes to AdGuard Home directly.

## Scope

This is not an AdGuard Home control layer. It should not assume API access, credentials, live configuration updates, or ownership of a user's AdGuard setup.

For example, a filter de-duplication tool should accept a list, generate a cleaner suggested list, and leave it to the user to decide what to paste back into AdGuard Home.

## Privacy

This project is intended to be safe as a public repository. Do not commit real AdGuard Home exports, DNS logs, captured browsing traces, client names, LAN hostnames, or local network details.

## Initial Ideas

- Filter rule deduplication and normalization.
- Webpage dependency discovery for strict DNS blocking setups.
- Reports that explain why a rule or domain is probably required, redundant, or suspicious.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.