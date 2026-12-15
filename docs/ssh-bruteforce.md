# SSH Brute-Force Detection

## Goal

I wanted to compare how Suricata and OpenSSH authentication logs
record repeated failed SSH login attempts.

I also wanted to check whether Suricata would generate a security
alert with the existing ruleset.

I performed this experiment on December 15, 2026, in my isolated
VirtualBox lab as part of my master's thesis.

An earlier [pilot experiment](ssh-bruteforce-pilot.md) was completed
in October 2026. I used that experience to improve data collection,
timestamp tracking and resource monitoring.

## Environment

| Component | Details |
|---|---|
| Target | Ubuntu Server 24.04.4 LTS |
| Target IP | 192.168.100.10 |
| Source | Kali Linux 2026.1 |
| Source IP | 192.168.100.20 |
| Network interface | enp0s8 |
| SSH server | OpenSSH 9.6p1 |
| Network IDS | Suricata 7.0.3 |
| Loaded rules | 49,582 |
| Failed rules | 0 |
| Client tool | Hydra 9.6 |
| Packet capture | tcpdump 4.99.4 |
| JSON processing | jq 1.7 |

## Test Procedure

Before the experiment, I checked time synchronization on both
virtual machines and verified the running services on the target.

I recorded the initial log positions, file inode numbers and SHA-256
checksums of the Suricata configuration and ruleset.

I collected a 30-second idle resource measurement and monitored
CPU and memory usage with top at two-second intervals during
the experiment.

I captured SSH traffic on the target and collected data from:

- /var/log/auth.log
- /var/log/suricata/eve.json
- The PCAP capture
- CPU and memory measurements

The client reported 30 planned password attempts against the
lab account. No valid password was found.

### Data Filtering

The main activity took place between 13:22:05 and 13:22:32 CET.

The original capture also included earlier manual SSH activity.
I used timestamps to separate the main experiment from those
previous connections.

The manual connections used OpenSSH_10.2p1, while the main
experiment used libssh_0.11.3. I used this information as an
additional check when reviewing the SSH events.

The original capture contained 428 packets. I identified 301
packets in the main activity window and excluded 127 packets
from earlier activity.

tcpdump reported zero packets dropped by the kernel.

## Observed Results

| Metric | Result |
|---|---:|
| Planned password attempts reported by Hydra | 30 |
| Failed password records | 34 |
| Successful authentications | 0 |
| Authentication limit events | 4 |
| SSH events in Suricata | 9 |
| Matching flow events | 9 |
| Packets in the main activity window | 301 |
| Matching Suricata alerts | 0 |

### OpenSSH Authentication Logs

I found 34 Failed password records across eight source ports.

The server also recorded four authentication limit events.
I checked the PAM messages and found the same total number
of authentication failures.

The four earlier manual authentication failures were outside
the main activity window and were excluded.

I found no identical duplicate log entries. The exact reason for
the difference between the 30 planned attempts and the 34
server-side failure records remains unconfirmed.

### Suricata Events

Suricata recorded nine SSH events with nine unique flow IDs.

I matched the SSH events with their corresponding flow records
using the flow_id field. Some flow records were written after
the SSH communication had ended.

| Traffic direction | Packets |
|---|---:|
| To server | 135 |
| To client | 166 |
| Total | 301 |

The total packet count matched the filtered PCAP capture.

All eight source ports associated with failed authentication
were present in the Suricata SSH events. One additional SSH
connection ended before a failed password was recorded.

Suricata recorded the SSH communication without generating
a matching security alert during this experiment.

## Evidence

I included selected records and summaries from the experiment.

| File | Description |
|---|---|
| [Authentication sample](../evidence/ssh-bruteforce/run-20261215/auth_sample.txt) | First and last four failed password records |
| [SSH events](../evidence/ssh-bruteforce/run-20261215/suricata_ssh_events.json) | Nine filtered SSH events |
| [Flow events](../evidence/ssh-bruteforce/run-20261215/suricata_flow_events.json) | Matching network flow records |
| [Alert count](../evidence/ssh-bruteforce/run-20261215/suricata_alert_count.txt) | Matching alert count |
| [Capture statistics](../evidence/ssh-bruteforce/run-20261215/tcpdump_stats.txt) | Statistics for the complete capture |
| [Experiment summary](../evidence/ssh-bruteforce/run-20261215/experiment_summary.txt) | Environment, timestamps and results |

The JSON files contain one event per line.

I keep the original logs, full PCAP capture and resource
measurements in a separate local backup for further analysis.

## Limitations

I performed this experiment in an isolated virtual environment
using a single server and a fixed Suricata ruleset. The results
may differ in other network environments or with different
detection rules.

I could not confirm the exact cause of the difference between
the 30 planned password attempts and the 34 failed authentication
records.

Resource analysis and automated event correlation are part of
the next evaluation phase.
