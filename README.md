# server-threat-detection-lab

Virtual lab for evaluating network IDS, system logs and correlated threat detection.

This repository documents a virtual cybersecurity lab built for evaluating different approaches to detecting security threats in server network traffic.

## Project Goal

The goal of this project is to compare three detection approaches:

1. Network-based intrusion detection using Suricata
2. System and application log analysis
3. Correlation of IDS alerts with host and application logs

## Lab Environment

The lab is built using virtual machines in an isolated network environment.

Current components:

- Ubuntu Server as the target server
- Kali Linux as the attacker machine
- Ubuntu client as the legitimate user
- Suricata as the network IDS
- OpenSSH for authentication-based scenarios
- Apache HTTP Server for web-based scenarios
- tcpdump for packet capture
- Python scripts planned for log parsing, event correlation and metric calculation

## Detection Scenarios

Current scenario status:

- Legitimate SSH and HTTP traffic - completed (baseline)
- SSH brute-force attempts - completed
- Port scanning - planned
- HTTP request abuse - planned
- Access to suspicious or non-existent endpoints - planned

## Data Sources

The analysis is based on:

- Suricata EVE JSON logs
- System authentication logs
- Apache access logs
- PCAP captures
- Processed CSV/JSON datasets planned for later analysis

## Evaluation Metrics

The project will use quantitative metrics such as:

- True Positive Rate
- False Positive Rate
- Precision
- False Negatives
- Detection coverage by data source

## Completed Lab Scenarios

### Legitimate Traffic Baseline

I generated five legitimate SSH sessions and eight HTTP requests from the Ubuntu client.

Suricata recorded the network activity without generating matching alerts.

[Legitimate Traffic Baseline](docs/legitimate-traffic.md)

### SSH Brute-Force Detection

I compared OpenSSH authentication logs with Suricata events
during a controlled SSH experiment.

| Metric | Result |
|---|---:|
| Planned password attempts | 30 |
| Failed authentication records | 34 |
| SSH events | 9 |
| Matching network flows | 9 |
| Packets in the analysis window | 301 |
| Matching Suricata alerts | 0 |

I matched SSH and flow events using the Suricata flow_id field.
The packet count matched the filtered PCAP capture.

The server recorded repeated authentication failures, while
Suricata identified the SSH traffic without generating a matching
security alert.

[Full documentation](docs/ssh-bruteforce.md) |
[Evidence](evidence/ssh-bruteforce/run-20261215/) |
[Pilot experiment](docs/ssh-bruteforce-pilot.md)

## Repository Status

This project is currently in progress as part of a master's thesis laboratory implementation.

The legitimate traffic baseline and SSH brute-force scenario have been completed and documented. Additional scenarios and correlation analysis will be added as the laboratory work continues.
