---
name: wifi-optimization
description: Optimize home internet/Wi-Fi by measurement: diagnose bottleneck (line/router/Wi-Fi/PC), change one setting at a time, keep only measured improvements, roll back regressions. Use when the user says Wi-Fi/internet is slow or asks to speed it up.
---

# Wi-Fi Optimization

Principle: never decide settings by guesswork. Cycle: measure before/after -> keep only improvements -> roll back regressions immediately.

## 1. Diagnose first
- Benchmarks: `networkQuality -v` (loaded speed + bufferbloat/RPM), `networkQuality -s -v` (peak up/down) on macOS.
- Ping router and external hosts, IPv4 and IPv6: min/avg/spikes/packet loss.
- Connection type: IPoE / v6plus / DS-Lite / PPPoE; IPv4 vs IPv6 speed difference.
- Double NAT check (traceroute first hops), path MTU.
- Wi-Fi scan: band, channel, width, RSSI/noise, Tx rate, neighboring APs.
- PC-side blockers: DNS response (auto vs 1.1.1.1 vs 8.8.8.8), VPN/proxy, iCloud Private Relay, filter extensions, bandwidth-hogging processes.

## 2. Router audit (needs user approval + credentials via secure entry, never chat)
- WAN physical link speed (100M/1G/2.5G/10G) - cable/port ceiling.
- Smart Connect dropping devices to slow 2.4GHz.
- 5GHz width 80 vs 160MHz (DFS impact), 6GHz low PSC channels, transmit power.
- 2.4GHz channel avoiding neighbors, 20MHz width in dense areas.

## 3. Rules
- One change at a time, re-measure, log before/after.
- Router admin changes and credential use require explicit user approval.
- Report numbers, not impressions.
