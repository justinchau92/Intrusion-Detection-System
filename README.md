# Intrusion Detection System

A simple host-based intrusion detection monitor that watches authentication logs for repeated failed SSH logins (password-guessing / brute-force attempts) and blocks the offending IP address using Netfilter. Built as a BCIT security assignment.

## How it works

- Monitors the system authentication log for failed SSH login attempts.
- Counts failures per source IP within a time window.
- When an IP exceeds the threshold, it is blocked with a Netfilter (`iptables`) rule.

## Usage

Requires Linux with `iptables` and root privileges (to read auth logs and modify firewall rules).

```bash
sudo python IDS.py
```

Thresholds and the monitored service are set in the script.

## Project structure

| File | Purpose |
|---|---|
| `IDS.py` | The monitor: log parsing, failure counting, and IP blocking |

## Authors

Paul Cabanez and Justin Chau (BCIT coursework).

## Status

Archived coursework, kept for reference.
