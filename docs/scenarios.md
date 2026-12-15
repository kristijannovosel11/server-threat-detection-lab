# Detection Scenarios

This document describes the legitimate traffic baseline and security scenarios used in the lab.

The legitimate traffic baseline and SSH brute-force scenario have been executed and documented. The remaining scenarios are planned for later testing.

## Legitimate Traffic Baseline

Tools: OpenSSH, Firefox, curl
Goal: Generate normal server activity for later evaluation.

Observed results:

- 5 successful SSH authentications
- 8 HTTP requests
- 32 Suricata events
- 0 matching Suricata alerts

Full documentation: [Legitimate Traffic Baseline](legitimate-traffic.md)

Status: Completed

## Scenario 1: SSH Brute Force

**Status:** Completed

**Goal:** Compare network visibility and server-side
authentication records during repeated failed SSH login attempts.

**Tools:** Hydra, OpenSSH, Suricata, tcpdump, jq, awk, grep and top.

**Observed results:**

- 30 planned password attempts reported by Hydra
- 34 failed authentication records in auth.log
- 0 successful authentications
- 9 SSH events and 9 matching flow records
- 301 packets in the main activity window
- 0 matching Suricata alerts

I verified the packet count using both the PCAP capture and
Suricata flow records.

[Scenario documentation](ssh-bruteforce.md)

[Experiment evidence](../evidence/ssh-bruteforce/run-20261215/)

[Pilot experiment](ssh-bruteforce-pilot.md)

## Scenario 2: Port Scanning

Tool: nmap  
Goal: Detect reconnaissance activity against the target server.

Expected visibility:

- Suricata: high
- System logs: low
- Correlation: useful for confirming target service exposure

Status: Planned

## Scenario 3: HTTP Request Abuse

Tool: curl, bash loop or other HTTP client  
Goal: Generate repeated or automated HTTP requests.

Expected visibility:

- Suricata: depends on active rules
- Web logs: records request paths, methods and response codes
- Correlation: useful for separating normal traffic from automated abuse

Status: Planned

## Scenario 4: Suspicious Endpoint Access

Tool: curl, browser or wordlist-based requests  
Goal: Attempt access to suspicious or non-existent web paths.

Example paths:

- /admin
- /login
- /backup
- /.env
- /config.php

Expected visibility:

- Suricata: depends on active rules
- Web logs: high
- Correlation: useful for confirming suspicious request behavior

Status: Planned
