# Security Posture

Security Posture monitors key Windows security controls and presents a compact summary of the machine's protective state. It checks Microsoft Defender protection state, Defender scan recency, signature freshness, firewall profile status, Secure Boot, and automatic update settings, surfacing actionable warnings when a protection layer is disabled or misconfigured.

## At A Glance

| Detail | Value |
|---|---|
| Category | Privacy & Security |
| Panel size | Compact |
| Flyout | Detailed status for each security control plus Defender quick-scan action |
| Works well with | [Privacy Indicators](Privacy-Indicators), [Host Info](Host-Info), [Battery and Power](Battery-and-Power) |

## What It Shows

The panel displays an overall security health indicator — a quick visual signal of whether all monitored protections are active. The flyout breaks this down into individual controls:

- **Defender real-time protection** — Whether Microsoft Defender real-time scanning is enabled and running. If Defender is in passive mode because another AV stack is active, the row shows that explicitly instead of presenting it as a hard failure.
- **Defender scan state** — Whether a recent quick scan exists, whether quick scan is overdue, and whether a full scan is recommended.
- **Definition freshness** — Whether Defender signatures look current or appear stale.
- **Firewall profiles** — Status of the Domain, Private, and Public firewall profiles.
- **Secure Boot** — Whether the system booted with Secure Boot enabled (a firmware-level protection).
- **Automatic updates** — Whether Windows automatic updates are enabled.
- **Quick Scan** — Starts a Microsoft Defender Quick Scan directly from the flyout and shows inline feedback when the request is accepted or fails.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 30 | How often the security status checks are performed. |
| **Show summary text** | Boolean | On | Display a text label (e.g. "All Good" or "Issues Found") alongside the status icon on the panel. |

## Common Uses

- **Daily health check** — Keep Security Posture visible in a primary bar for constant assurance that your machine's key protections are active. If something changes (e.g. an update disables real-time protection), you see it immediately.
- **Quick verification after remediation** — After re-enabling Defender, updating signatures, or restarting after a security event, use the flyout to confirm the state changed and trigger a quick scan without leaving the bar.
- **Managed workstations** — On corporate or IT-managed machines, Security Posture provides quick verification that security policy is being applied without running a full audit tool.
- **Lab and shared machines** — On machines used by multiple people or for testing, keep a visible security summary to catch situations where someone has disabled protections.
- **Post-update verification** — After a major Windows update, check Security Posture to confirm that Defender, the firewall, and Secure Boot are all still in the expected state.

## Tips

- The plugin reads security state from Windows and can request a Microsoft Defender Quick Scan. It does not change firewall, Secure Boot, or update settings.
- Secure Boot status is determined at boot time and does not change during a session. The other checks (Defender, firewall, updates) can change at any time, which is why periodic refresh is useful.
- If Security Posture shows a warning, check the flyout for details on which specific control is not in the expected state, then investigate in Windows Security, Group Policy, or your endpoint-security tooling.
- Defender passive mode is surfaced as a warning rather than a critical failure, because Defender can legitimately disable its own real-time engine when another antivirus product is active.
- The quick scan button relies on the built-in `Start-MpScan` command being available on the host.
- Pair with [Privacy Indicators](Privacy-Indicators) for a combined security-and-privacy dashboard: Security Posture covers system-level protections, while Privacy Indicators covers real-time app access to camera, microphone, and location.
- The refresh interval of 30 seconds is a good balance. Security state rarely changes, so more frequent polling adds no practical benefit.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Privacy Indicators](Privacy-Indicators)
- [Host Info](Host-Info)