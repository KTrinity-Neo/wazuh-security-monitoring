# Threat Detection and Investigation

## Overview

This section documents practical Windows security event detection and investigation using Wazuh SIEM.

The exercises focused on authentication monitoring, Windows Security event analysis, and investigating failed credential attempts on a Windows 11 endpoint.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Wazuh Cloud |
| Endpoint | HP-EliteBook-Windows11 |
| Operating System | Windows 11 Pro |
| Event Source | Windows Security Logs |
| Investigation Interface | Wazuh Threat Hunting |

## Completed Investigations

### 1. Windows Failed Logon Detection

**Event ID:** 4625

Investigated a failed network logon attempt.

Key findings:
- Logon Type: 3 (Network)
- Status: 0xC000006D
- SubStatus: 0xC000006A
- Failure reason: Incorrect password

Report: `windows-failed-logon-investigation.md`

### 2. Windows Credential Validation

**Event ID:** 4776

Investigated a failed credential validation attempt.

Key findings:
- Target account: user
- Workstation: Marverick
- Status: 0xC000006A
- Failure reason: Incorrect password

Report: `windows-credential-validation-investigation.md`

## Evidence Register

| Evidence | Description |
|---|---|
| 10-windows-failed-logon-detection.png | Failed logon event detected in Wazuh |
| 11-failed-logon-event-investigation.png | Detailed Event ID 4625 investigation |
| 12-windows-credential-validation-event.png | Detailed Event ID 4776 investigation |

## Skills Demonstrated

- Windows Security event monitoring
- SIEM event collection and investigation
- Authentication failure analysis
- Windows Event ID interpretation
- Logon status and substatus interpretation
- Security investigation documentation

## Outstanding Exercise

**Process Creation Monitoring — Event ID 4688**

This exercise was planned but not completed because the Wazuh Cloud environment became unavailable.

It is reserved for a future practical session using a self-hosted Wazuh deployment.

## Conclusion

The completed exercises demonstrate practical experience investigating Windows authentication failures through Wazuh SIEM.

The investigations provide foundational SOC Analyst experience in endpoint security monitoring, event interpretation, and security incident documentation.
