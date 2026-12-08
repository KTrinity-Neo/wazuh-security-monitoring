# Wazuh SIEM and Security Monitoring Project — Final Report

## 1. Executive Summary

This project involved deploying and configuring Wazuh SIEM in a cloud environment, integrating a Windows 11 endpoint, monitoring security events, testing File Integrity Monitoring (FIM), and investigating Windows authentication failures.

The project provided practical experience with endpoint security monitoring, SIEM event collection, file integrity analysis, and Windows Security event investigation.

## 2. Project Objectives

- Deploy and access a Wazuh SIEM environment.
- Integrate a Windows endpoint using the Wazuh agent.
- Monitor Windows Security events.
- Configure File Integrity Monitoring.
- Detect file creation, modification, and deletion.
- Investigate failed authentication attempts.
- Document technical findings and evidence in GitHub.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh Cloud |
| Endpoint | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro |
| Agent Name | HP-EliteBook-Windows11 |
| Endpoint Architecture | 64-bit |
| Monitoring Method | Wazuh Agent |
| Investigation Interface | Wazuh Dashboard |

## 4. Project Implementation

### Phase 1 — Wazuh Deployment

Deployed and accessed the Wazuh Cloud environment.

**Outcome:** Successfully accessed the Wazuh dashboard.

### Phase 2 — Windows Agent Integration

Installed and configured the Wazuh agent on the Windows 11 endpoint.

Verified that the Wazuh service was running and that the endpoint appeared as active in the dashboard.

**Outcome:** Successful Windows endpoint integration.

### Phase 3 — Security Monitoring

Accessed Windows Security events through Wazuh Threat Hunting.

Verified that security events from the Windows endpoint were being collected and displayed.

**Outcome:** Successful endpoint security-event monitoring.

### Phase 4 — Threat Detection and Investigation

Investigated two Windows authentication-related events.

**Event ID 4625 — Failed Logon**

- Identified a failed network logon.
- Examined the target account and logon type.
- Interpreted the status and substatus codes.
- Confirmed the incorrect-password failure reason.

**Event ID 4776 — Credential Validation**

- Identified a failed credential validation event.
- Examined the target username and workstation.
- Interpreted the authentication failure status.

**Outcome:** Successful detection and investigation of Windows authentication failures.

### Phase 5 — File Integrity Monitoring

Configured Wazuh FIM to monitor:

`C:\Wazuh-FIM-Test`

Performed controlled file operations to test monitoring capabilities.

| Test | Action | Result |
|---|---|---|
| File creation | Created a test document | Detected |
| File modification | Changed document contents | Detected |
| File deletion | Deleted test document | Detected |

**Outcome:** All three FIM test operations were successfully detected.

## 5. Technical Skills Demonstrated

- Wazuh SIEM deployment and configuration
- Windows endpoint integration
- Windows Security event monitoring
- File Integrity Monitoring configuration
- Security event investigation
- Windows authentication failure analysis
- PowerShell administration
- Event ID and status-code interpretation
- Technical documentation using GitHub

## 6. Project Limitations and Future Improvements

The original Wazuh Cloud environment subsequently became unavailable.

The following activities remain planned for a future self-hosted deployment:

- Process creation monitoring using Event ID 4688.
- Additional threat detection and correlation exercises.
- Vulnerability detection and assessment.
- Security alert configuration and testing.
- Further endpoint monitoring experiments.

These activities are not claimed as completed.

## 7. Conclusion

This project established a practical foundation in SIEM operations and endpoint security monitoring.

Through Wazuh, Windows Security logs, PowerShell, and File Integrity Monitoring, the lab demonstrated the collection, detection, and investigation of security-relevant endpoint activity.

The completed exercises contribute practical evidence of foundational SOC Analyst skills and provide a basis for more advanced security monitoring projects.

## 8. Project Repository

GitHub: https://github.com/KTrinity-Neo/wazuh-security-monitoring
