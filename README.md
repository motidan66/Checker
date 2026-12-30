# Checker

Controlled attack simulation and logging script in Bash built for the SOC Analyst (NX220) final project at Cyberium Simulator[cite: 6, 25, 26].

## What It Does

- Scans a target lab network range and lists discovered live hosts[cite: 6, 7, 26].
- Lets the user select a target host and attack module—or pick randomly—with validation and error handling[cite: 6, 7, 26].
- Supports three attack modules:
  - SYN Flood (DoS) via `hping3`[cite: 7]
  - ARP Poisoning (MITM) via `arpspoof` (restoring/disabling IP forwarding and re-arping on cleanup)[cite: 7, 8]
  - Ping Flood (DoS) via `hping3`[cite: 7, 8]
- Logs each run to `/var/log` (`syn.log`, `ping.log`, etc.) with attack type, timestamp, target IP, and tool output, and offers an option to view the log.

## Tools & Stack

- Bash[cite: 26]
- Nmap[cite: 26]
- hping3[cite: 7, 26]
- arpspoof[cite: 8, 26]

## Usage

```bash
sudo ./checker.sh

Provide the lab subnet, choose or randomize the host and attack type, and optionally inspect the generated log[cite: 7, 8, 26].
Project Report & ScopeFull write-up and sanitized screenshots: Checker.pdf (script access per repo/course rules).
Intended strictly for authorized, isolated lab networks to test SOC detection and logging.   
