# INC-002 — DNS Resolution Failure

## Incident Details

- Ticket ID: INC-002
- Date: 11 December 2026
- Assigned Engineer: Mohammad Ali Safdar
- Department: HR (Simulated)
- Priority: P3 - Medium
- Environment: macOS
- Status: Practical exercise completed

## Reported Issue

A simulated employee reports that their laptop is
connected to Wi-Fi but cannot access websites.

## Troubleshooting Performed

### 1. Network Configuration

Command: `ifconfig en0`

Findings:
- IPv4 address: 192.168.1.160
- Subnet mask: 255.255.255.0
- Network interface: Active

### 2. Default Gateway

Command: `route -n get default`

Result:
- Default gateway: 192.168.1.1

### 3. DNS Resolution

Command: `nslookup google.com`

Result:
- DNS resolution successful
- Six IPv4 addresses returned

### 4. Simulated DNS Failure

Command:
`dig @192.0.2.1 google.com +time=2 +tries=1`

Result:
- Connection timed out
- No servers could be reached

A reserved documentation address was deliberately
used to simulate an unavailable DNS resolver.

### 5. Alternative DNS Server Test

Command:
`dig @8.8.8.8 google.com +time=3 +tries=1`

Result:
- Status: NOERROR
- DNS records returned: 6
- Query time: 6 milliseconds
- DNS port: 53

## Root Cause Analysis

The deliberately selected DNS endpoint did not
respond, while the alternative DNS resolver
successfully returned DNS records.

## Resolution

Successfully demonstrated DNS failure isolation
by querying an alternative DNS resolver.

No system-wide DNS settings were modified.
This was a controlled practical simulation,
not a production network outage.

## Corporate Considerations

Corporate DNS settings should not be changed
without authorisation, as internal DNS may be
required for Active Directory, internal services
and security policies.

## Skills Demonstrated

- DNS troubleshooting
- IPv4 configuration analysis
- Command-line diagnostics
- DNS server testing
- Fault isolation
- Technical incident documentation

## Lessons Learned

- Network connectivity and DNS resolution
  are separate concepts.
- A DNS timeout does not necessarily indicate
  a complete internet outage.
- Alternative DNS queries can help isolate
  DNS-related problems.
- Working configurations should not be changed
  unnecessarily.
