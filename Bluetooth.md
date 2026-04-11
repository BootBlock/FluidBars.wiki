# Bluetooth

Bluetooth shows the state of the system Bluetooth radio, the number of currently connected devices, and the name of the primary connected audio device. A details flyout provides additional context about the current Bluetooth environment.

## At A Glance

| Detail | Value |
|---|---|
| Category | Connectivity |
| Panel size | Compact |
| Flyout | Connected device details |
| Works well with | [Media Controls](Media-Controls), [Volume](Volume), [Audio Visualiser](Audio-Visualiser) |

## What It Shows

The panel shows a Bluetooth icon that reflects whether the radio is on or off. When connected devices exist, the panel can also display the connected device count and the name of the primary connected audio device directly in the bar. The flyout expands on this with a list of connected devices and additional connection details.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show connected count** | Boolean | On | Display the number of currently paired and connected Bluetooth devices alongside the status icon. |
| **Show primary device** | Boolean | On | Display the name of the primary connected audio device (e.g. headphones or a speaker) on the panel. This is especially useful when you frequently switch between audio devices. |

## Common Uses

- **Headset monitoring** — Keep the name of your active Bluetooth headset visible so you can confirm at a glance which audio device is connected, especially when you own multiple pairs.
- **Connection awareness** — See immediately whether Bluetooth is enabled and how many devices are connected without opening Windows Settings.
- **Audio-route verification** — Pair with [Volume](Volume) and [Media Controls](Media-Controls) so you can see both the connected audio device and control playback from the same bar.
- **Peripheral tracking** — On setups with Bluetooth keyboards, mice, or styluses, the connected count gives you a quick health check that your peripherals are still paired.

## Tips

- If you only care about the radio state (on/off) and want the smallest possible panel, turn off both the connected count and primary device name.
- On systems without a Bluetooth adapter, the plugin displays a clean "not available" state rather than an error.
- The primary audio device shown is the one Windows considers the default Bluetooth audio route. If you have multiple Bluetooth audio devices connected, it reflects the one currently selected as default.
- This plugin works well in a connectivity cluster alongside [Network Status](Network-Status) and [Network Bandwidth](Network-Bandwidth).

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Media Controls](Media-Controls)
- [Volume](Volume)
- [Network Status](Network-Status)