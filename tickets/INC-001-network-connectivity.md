# INC-001 — Network Connectivity Troubleshooting

## Incident Details

- Ticket ID: INC-001
- Date: 10 December 2026
- Assigned Engineer: Mohammad Ali Safdar
- Category: Network Connectivity
- Priority: P3 - Medium
- Environment: macOS
- Incident Type: Simulated
- Status: Diagnostic exercise completed

## Reported Issue

A simulated employee reports that their laptop is
connected to Wi-Fi but cannot access websites.

## Lab Environment

- Apple Mac M3
- macOS
- 8 GB RAM
- iPhone Personal Hotspot
- Terminal (CLI)

## Troubleshooting Performed

### 1. Network Interface Verification

Command: `ifconfig en0`

Findings:
- Network interface active
- Valid private IPv4 address assigned
- Subnet mask: 255.255.255.240 (/28)

### 2. Default Gateway Verification

Command: `route -n get default`

Purpose:
Identify the default gateway used for external
network communication.

### 3. External Connectivity Test

Command: `ping -c 4 8.8.8.8`

Purpose:
Test external IP reachability and packet loss.

### 4. DNS Resolution

Command: `nslookup google.com`

Findings:
- Domain name successfully resolved
- Multiple IPv4 addresses returned

### 5. HTTPS Connectivity

Command: `curl -I https://www.google.com`

Findings:
- HTTP/2 200 OK received
- Successful HTTPS communication

### 6. DHCP Configuration

Command: `ipconfig getpacket en0`

Purpose:
Inspect automatically assigned network settings.

### 7. Local Gateway Connectivity

Command: `ping -c 4 172.20.10.1`

Purpose:
Test connectivity between the Mac and its hotspot.

## Root Cause Analysis

No active connectivity fault was identified in the
verified interface, DNS and HTTPS results.

The exercise established a healthy network baseline.

## Resolution

No corrective configuration changes were required
for the verified tests.

This was a simulated incident with real diagnostic
commands, rather than an actual network outage.

## Skills Demonstrated

- First-line IT troubleshooting
- TCP/IP fundamentals
- DNS diagnostics
- DHCP inspection
- Default gateway identification
- Network connectivity testing
- macOS command-line diagnostics
- Technical incident documentation

## Lessons Learned

- A Wi-Fi connection does not necessarily guarantee
  internet access.
- DNS and IP connectivity should be tested separately.
- A failed ping does not always indicate an outage.
- Diagnostic findings should be recorded before
  making configuration changes.
