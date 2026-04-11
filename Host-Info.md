# Host Info

Host Info displays the machine hostname, system uptime, and local IP addresses on the panel. The flyout provides extended detail including OS version, network adapter names, and per-adapter IP information.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact to medium |
| Flyout | Extended machine and network adapter details |
| Works well with | [Network Status](Network-Status), [Network Bandwidth](Network-Bandwidth), [Security Posture](Security-Posture) |

## What It Shows

The panel can show any combination of the hostname, uptime, and a local IP address depending on settings. The flyout expands to show full details including:

- Machine hostname
- System uptime (days, hours, minutes)
- Windows version / OS build information
- Local IPv4 and IPv6 addresses per adapter
- Network adapter names

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show uptime** | Boolean | On | Display the system uptime on the panel. |
| **Show hostname** | Boolean | On | Display the machine hostname on the panel. |
| **Show IP address** | Boolean | Off | Display a local IP address on the panel. When enabled, one address is shown to keep the panel compact; the flyout shows all addresses and adapters. |
| **Refresh interval (seconds)** | Number | 10 | How often the displayed information is refreshed. Uptime and IP addresses can change, so periodic refresh keeps the display current. |

## Common Uses

- **Lab and test machines** — Display the hostname prominently so you can identify which machine you are looking at. This is invaluable when working with multiple remote desktops, virtual machines, or physical lab PCs.
- **Uptime tracking** — Monitor how long the system has been running since last reboot. Useful for servers, always-on workstations, and machines where unplanned reboots should be noticed.
- **Network diagnostics** — Keep a local IP address visible to speed up troubleshooting. Pair with [Network Status](Network-Status) for connection type and with [Network Bandwidth](Network-Bandwidth) for throughput monitoring.
- **Support and helpdesk** — When assisting others, ask them to read their hostname and IP from the Host Info panel instead of guiding them through multiple Windows settings pages.

## Tips

- On most workstations, showing just the hostname is enough. Turn on the IP address display only when you regularly need it (e.g. development machines or home servers).
- The flyout shows all network adapters, including VPN adapters and virtual switches. This gives a complete picture of your network configuration.
- If uptime matters (e.g. for patch compliance or restart policies), keep **Show uptime** enabled and position the plugin in a bar that stays visible.
- Place Host Info next to [Security Posture](Security-Posture) for a combined identity-and-health display on managed or shared machines.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Network Status](Network-Status)
- [Network Bandwidth](Network-Bandwidth)
- [Security Posture](Security-Posture)