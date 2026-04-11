# Data Storage, Privacy, and Security

FluidBars stores local application data under the user profile so profiles, backups, plugin data, and feature-specific local stores remain machine-local unless a feature explicitly connects to an external service.

## Examples Of Local Data

- Main application configuration and backups
- Plugin and profile state
- Google OAuth registration file
- LLM conversation, attachment, and export data

## Security Principles

- Sensitive credentials should not be committed to source control.
- Secrets should not live in general profile export files unless a feature explicitly documents that behaviour.
- External-service plugins should document any local files, tokens, or caches they use.

## Related Pages

- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)