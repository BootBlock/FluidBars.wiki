# Network Status

Network Status shows the current local network connection state with a compact indicator for disconnected, Wi-Fi, or Ethernet connectivity. The flyout provides IP summary, Wi-Fi signal strength, VPN status, public WAN IP (opt-in), and adapter details.

## At A Glance

| Detail | Value |
|---|---|
| Category | Connectivity |
| Panel size | Very compact |
| Flyout | IP summary, signal strength, VPN status, adapter details |
| Works well with | [Network Bandwidth](Network-Bandwidth), [Host Info](Host-Info), [Bluetooth](Bluetooth) |

## What It Shows

The panel displays a connection-type icon (disconnected, Wi-Fi with signal bars, or Ethernet) and an optional text label showing connectivity state or IP address. The flyout expands to show:

- IPv4 and IPv6 addresses
- Wi-Fi signal strength (when connected via Wi-Fi)
- VPN connection indicator
- Public WAN IP address (opt-in, fetched over HTTPS)
- Active adapter information

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show signal strength** | Boolean | On | Use signal-strength-aware icons for Wi-Fi connections (one to four bars). |
| **Show IP summary** | Boolean | On | Display IP address summary in the flyout. |
| **Preferred adapter** | Text | Auto | Select which network adapter to monitor. **Auto** follows the system default route. Set to a specific adapter name to pin the display to that interface. |
| **Show WAN IP** | Boolean | Off | Fetch and display your public IPv4 address using a secure HTTPS lookup. This sends a request to an external service, so it is opt-in. |
| **Show VPN indicator** | Boolean | On | Display a VPN badge when a VPN adapter is active. |
| **Panel text mode** | Choice | Connectivity | What text to show on the panel. **Connectivity** shows the connection state name. **LAN IP (v4)** shows the local IPv4 address. **WAN IP (v4)** shows the public IP (requires WAN IP to be enabled). |

## Common Uses

- **Connectivity check** — A quick glance at the icon tells you whether you are connected, on Wi-Fi, or on Ethernet — without opening any settings.
- **Wi-Fi signal monitoring** — The signal strength icon shows how strong your Wi-Fi connection is. If you notice it dropping, you may need to move closer to the access point or switch to a wired connection.
- **VPN awareness** — The VPN indicator shows whether a VPN tunnel is active. This is useful when you need to be sure you are connected to a corporate VPN before accessing internal resources.
- **IP at a glance** — Use the **LAN IP** panel text mode to keep your local IP visible, which is helpful for developers, system administrators, and anyone who frequently shares their IP address.
- **Public IP check** — Enable the WAN IP feature for scenarios where you need to know your outward-facing IP address (e.g. troubleshooting NAT, firewall rules, or geolocation issues).

## Tips

- The **WAN IP** feature makes an external HTTPS request to determine your public IP. This is off by default for privacy. Enable it only if you need this information.
- Network Status is designed for compact visibility. For throughput data, pair it with [Network Bandwidth](Network-Bandwidth).
- If you have multiple adapters (e.g. both Wi-Fi and Ethernet), the default **Auto** adapter follows the system's preferred route. Pin to a specific adapter if you always want to see a particular interface.
- The VPN indicator detects VPN-style adapters. The exact detection depends on how the VPN software registers its adapter with Windows.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Network Bandwidth](Network-Bandwidth)
- [Host Info](Host-Info)
- [Bluetooth](Bluetooth)