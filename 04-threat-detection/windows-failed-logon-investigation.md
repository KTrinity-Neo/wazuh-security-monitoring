# Windows Failed Logon Detection and Investigation

## 1. Project Overview

This exercise demonstrates the detection and investigation of failed Windows authentication activity using Wazuh SIEM.

A controlled authentication failure was generated on a Windows 11 endpoint and investigated through Windows Security logs and the Wazuh dashboard.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh Cloud |
| Endpoint | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro |
| Agent Name | HP-EliteBook-Windows11 |
| Event Source | Windows Security |
| Investigation Tool | Wazuh Threat Hunting |

## 3. Detection Evidence

The controlled authentication test generated the following Windows Security events:

- Event ID 4625 — Failed Logon
- Event ID 4776 — Credential Validation

Wazuh successfully collected and displayed the failed logon event.

## 4. Event Investigation

| Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Target Username | user |
| Logon Type | 3 (Network) |
| Status | 0xC000006D |
| SubStatus | 0xC000006A |
| Endpoint | HP-EliteBook-Windows11 |

### Event Interpretation

- **4625:** Indicates that a logon attempt failed.
- **Logon Type 3:** Indicates a network logon.
- **0xC000006D:** Indicates an unsuccessful logon due to invalid credentials.
- **0xC000006A:** Indicates an incorrect password.

The status and substatus combination identifies the authentication failure as an incorrect password.

## 5. Investigation Findings

The Windows endpoint recorded the failed authentication attempt, and Wazuh successfully collected the corresponding security event.

The investigation demonstrated the ability to:

1. Generate controlled authentication test activity.
2. Identify Windows Security Event IDs.
3. Search and filter security events in Wazuh.
4. Interpret authentication failure status codes.
5. Investigate network logon activity.

## 6. Defensive Recommendations

- Monitor repeated failed authentication attempts.
- Investigate unusual network logon activity.
- Correlate failed and successful authentication events.
- Review suspicious account activity.
- Establish alert thresholds for repeated authentication failures.

## 7. Conclusion

The controlled failed authentication test was successfully detected and investigated using Wazuh SIEM.

This exercise demonstrates practical knowledge of Windows authentication monitoring, security event analysis, and SIEM-based investigation.

## 8. Evidence

Screenshots are stored in this directory:

- `10-windows-failed-logon-detection.png`
- `11-failed-logon-event-investigation.png`
