# Windows Credential Validation Investigation

## 1. Overview

This investigation examines Windows Security Event ID 4776 using Wazuh SIEM.

The objective was to verify that failed credential validation activity was recorded by Windows and successfully collected by the Wazuh agent.

## 2. Event Details

| Field | Observed Value |
|---|---|
| Event ID | 4776 |
| Target Username | user |
| Workstation | Marverick |
| Status | 0xC000006A |
| Agent | HP-EliteBook-Windows11 |

## 3. Event Analysis

Event ID 4776 records an attempt by Windows to validate account credentials.

The status code `0xC000006A` indicates that the authentication attempt failed because of an incorrect password.

The event was successfully collected and displayed in the Wazuh dashboard.

## 4. Investigation Findings

The investigation confirmed:

1. Windows generated a credential validation event.
2. The event identified the account involved.
3. The failure status indicated an incorrect password.
4. Wazuh successfully collected the event from the Windows endpoint.

## 5. Security Recommendations

- Monitor failed credential validation events.
- Investigate repeated authentication failures.
- Correlate Event IDs 4625 and 4776.
- Review unusual workstation authentication activity.
- Investigate suspicious account access patterns.

## 6. Conclusion

The investigation successfully demonstrated Windows credential validation monitoring using Wazuh SIEM.

This exercise strengthened practical skills in Windows Security event interpretation, authentication monitoring, and SIEM-based investigation.

## 7. Evidence

Screenshot:
- `12-windows-credential-validation-event.png`
