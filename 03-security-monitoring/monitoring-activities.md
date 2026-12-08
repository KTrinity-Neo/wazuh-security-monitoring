# Wazuh Security Monitoring Activities

## 1. Overview

This document records the security monitoring activities performed using the Wazuh Security Information and Event Management (SIEM) platform.

The objective was to explore endpoint visibility, monitor Windows security events, and understand how Wazuh collects and presents security-related information.

## 2. Lab Environment

| Component | Description |
|---|---|
| SIEM Platform | Wazuh |
| Deployment | Wazuh Cloud |
| Endpoint | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro 64-bit |
| Wazuh Agent | HP-EliteBook-Windows11 |
| Agent Group | Default |

## 3. Monitoring Activities Performed

### 3.1 Wazuh Dashboard Exploration

Accessed the Wazuh dashboard and explored its monitoring interface.

Activities:
- Reviewed the dashboard overview.
- Identified available security monitoring sections.
- Explored Threat Hunting and event monitoring features.
- Confirmed that the connected Windows endpoint was visible.

### 3.2 Windows Endpoint Monitoring

Verified that the Windows endpoint was successfully connected to Wazuh.

Observations:
- Endpoint agent appeared in the Wazuh dashboard.
- Agent status displayed as Active.
- Windows endpoint information was available for monitoring.
- Security events from the endpoint were visible in the dashboard.

### 3.3 Windows Security Event Monitoring

Used the Threat Hunting interface to examine Windows Security events collected from the endpoint.

Activities:
- Reviewed incoming Windows security events.
- Examined event identifiers and associated information.
- Identified failed authentication-related events.
- Inspected event details, including account names, logon information, and status codes.

Events observed included:

| Event ID | Description |
|---|---|
| 4625 | An account failed to log on |
| 4776 | The computer attempted to validate credentials |

These events were subsequently examined in greater detail during the threat detection exercises documented in the `04-threat-detection` directory.

## 4. Monitoring Observations

The monitoring exercise demonstrated that Wazuh could:

- Collect Windows endpoint security events.
- Display endpoint activity through its dashboard.
- Provide searchable security event records.
- Expose event details useful for security investigations.
- Support further analysis of authentication-related activity.

## 5. Skills Demonstrated

- SIEM dashboard navigation.
- Windows endpoint monitoring.
- Security event identification.
- Basic event analysis.
- Understanding Windows Security Event IDs.
- Initial security monitoring and investigation workflow.

## 6. Limitations and Future Improvements

The Wazuh Cloud environment later became unavailable, preventing additional monitoring exercises.

Planned improvements include:

- Deploying a self-hosted Wazuh environment.
- Expanding Windows event monitoring.
- Monitoring process creation events (Event ID 4688).
- Exploring additional security detection capabilities.
- Developing more advanced monitoring and investigation workflows.

## 7. Conclusion

This exercise provided practical exposure to SIEM-based security monitoring using Wazuh.

It demonstrated how Windows endpoint events can be collected, displayed, and reviewed through a centralized security monitoring platform.
