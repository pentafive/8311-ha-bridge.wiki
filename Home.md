# 8311 HA Bridge Wiki

Welcome to the 8311 HA Bridge wiki - community documentation for monitoring your WAS-110 XGS-PON ONU with Home Assistant.

## Quick Links

- [[UCG-Fiber-Setup]] - UniFi gateway configuration
- [[Troubleshooting]] - Common issues and solutions
- [[Alternative-Deployments]] - systemd, Proxmox, Synology, etc.
- [[Dashboard-Examples]] - Home Assistant dashboard configs

## Overview

8311 HA Bridge connects your BFW Solutions WAS-110 XGS-PON ONU to Home Assistant via MQTT. It monitors:

- **Optical Power** - RX/TX levels in dBm
- **Temperature** - Optic module and CPU temps
- **Voltage & Current** - VCC and laser bias
- **Link Status** - PON state with detailed codes
- **Device Info** - Firmware, serial, hardware revision

## Getting Started

1. Install [8311 community firmware](https://github.com/up-n-atom/8311) on your WAS-110
2. Configure network routing (see [[UCG-Fiber-Setup]] or your router's guide)
3. Deploy via Docker or Python venv (see [README](../blob/main/README.md))
4. Sensors auto-discover in Home Assistant

## Contributing

Found a solution? Add it to the wiki! Common contributions:

- Router/gateway setup guides
- Dashboard configurations
- Troubleshooting tips
- Alternative deployment methods
