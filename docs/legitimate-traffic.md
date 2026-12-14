# Legitimate Traffic Baseline

## Goal

I generated normal SSH and HTTP traffic to create a baseline for later IDS evaluation.

## Environment

- Client: Ubuntu Desktop - 192.168.100.30
- Target: Ubuntu Server - 192.168.100.10
- Services: OpenSSH and Apache HTTP Server
- IDS: Suricata 7.0.3
- Test date: 2026-12-14

## Test Procedure

Before the test, I checked time synchronization and service availability. I recorded the initial log line counts and started packet capture on enp0s8.

### SSH Traffic

I opened five SSH sessions from the client to the target.

The first session was interactive. In the remaining four sessions, I executed the following commands remotely:

    ssh target@192.168.100.10 'hostname; pwd; uptime'

I recorded timestamps before and after each session.

### HTTP Traffic

I opened the Apache default page in Firefox. I then sent five HTTP GET requests using curl, with a 10-second pause after each request.

    curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://192.168.100.10/

All five curl requests returned HTTP 200.

### Data Collection

I captured SSH and HTTP traffic with tcpdump.

The capture contained 1744 packets, with zero kernel drops reported by tcpdump.

I collected SSH authentication logs, Apache access logs and Suricata EVE JSON events.

I also recorded CPU and memory usage with top at two-second intervals. Performance analysis is planned for later.

## Observed Results

| Data source | Result |
|---|---:|
| Successful SSH authentications | 5 |
| Apache HTTP requests | 8 |
| HTTP 200 responses | 7 |
| HTTP 404 responses | 1 |
| Suricata SSH events | 5 |
| Suricata HTTP events | 8 |
| Suricata flow events | 11 |
| Suricata fileinfo events | 8 |
| Matching Suricata alerts | 0 |

Firefox generated a request for favicon.ico, which returned HTTP 404.

I filtered the Suricata logs with jq using the client and target IP addresses, TCP protocol and ports 22 and 80.

I checked the filtered events for alerts using:

    jq -c 'select(.event_type == "alert")' suricata_client.json | wc -l

The result was zero.

## Evidence

The following files are stored in [evidence/legitimate-traffic](../evidence/legitimate-traffic/):

- auth_sample.txt - successful SSH authentications
- apache_access_sample.txt - HTTP access logs
- suricata_events.json - selected SSH and HTTP event fields
- suricata_event_counts.txt - event counts by type
- suricata_alert_count.txt - matching alert count
- capture_start.txt and capture_end.txt - capture timestamps

The original logs, PCAP capture and resource measurements are stored locally.

## What I Learned

Normal SSH and HTTP activity can be recorded by Suricata without generating security alerts.

I also learned that an HTTP 404 response can occur during normal browsing and does not automatically indicate an attack.

## Limitations

This was one controlled test with a single client and target. The results depend on the active IDS rules and configuration.

This baseline will be used in the later evaluation. Detection metrics and automated correlation have not been calculated yet.
