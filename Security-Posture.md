# Security Posture

Security Posture monitors key Windows security controls and presents a compact summary of the machine's protective state. It checks Windows Defender real-time protection, firewall profile status, Secure Boot, and automatic update settings, surfacing actionable warnings when a protection layer is disabled or misconfigured.

## At A Glance

| Detail | Value |
|---|---|
| Category | Privacy & Security |
| Panel size | Compact |
| Flyout | Detailed status for each security control |
| Works well with | [Privacy Indicators](Privacy-Indicators), [Host Info](Host-Info), [Battery and Power](Battery-and-Power) |

## What It Shows

The panel displays an overall security health indicator — a quick visual signal of whether all monitored protections are active. The flyout breaks this down into individual controls:

- **Defender real-time protection** — Whether Windows Defender real-time scanning is enabled and running.
- **Firewall profiles** — Status of the Domain, Private, and Public firewall profiles.
- **Secure Boot** — Whether the system booted with Secure Boot enabled (a firmware-level protection).
- **Automatic updates** — Whether Windows automatic updates are enabled.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 30 | How often the security status checks are performed. |
| **Show summary text** | Boolean | On | Display a text label (e.g. "All Good" or "Issues Found") alongside the status icon on the panel. |

## Common Uses

- **Daily health check** — Keep Security Posture visible in a primary bar for constant assurance that your machine's key protections are active. If something changes (e.g. an update disables real-time protection), you see it immediately.
- **Managed workstations** — On corporate or IT-managed machines, Security Posture provides quick verification that security policy is being applied without running a full audit tool.
- **Lab and shared machines** — On machines used by multiple people or for testing, keep a visible security summary to catch situations where someone has disabled protections.
- **Post-update verification** — After a major Windows update, check Security Posture to confirm that Defender, the firewall, and Secure Boot are all still in the expected state.

## Tips

- The plugin reads security state from Windows. It does not modify any security settings itself — it is purely informational.
- Secure Boot status is determined at boot time and does not change during a session. The other checks (Defender, firewall, updates) can change at any time, which is why periodic refresh is useful.
- If Security Posture shows a warning, check the flyout for details on which specific control is not in the expected state, then investigate in Windows Security or Group Policy.
- Pair with [Privacy Indicators](Privacy-Indicators) for a combined security-and-privacy dashboard: Security Posture covers system-level protections, while Privacy Indicators covers real-time app access to camera, microphone, and location.
- The refresh interval of 30 seconds is a good balance. Security state rarely changes, so more frequent polling adds no practical benefit.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Privacy Indicators](Privacy-Indicators)
- [Host Info](Host-Info)