# Wazuh Security Monitoring & Threat Detection Lab

A hands-on cybersecurity project focused on deploying Wazuh, monitoring Windows endpoint activity, investigating security events, and implementing File Integrity Monitoring (FIM).

This project demonstrates practical exposure to Security Information and Event Management (SIEM), endpoint monitoring, threat detection, and basic security investigations.

## Project Objectives

- Deploy and explore the Wazuh SIEM platform.
- Connect and monitor a Windows endpoint using the Wazuh agent.
- Collect and analyze Windows Security events.
- Investigate failed authentication attempts.
- Configure and test File Integrity Monitoring.
- Document investigation procedures, findings, and lessons learned.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Platform | Wazuh |
| Deployment | Wazuh Cloud |
| Endpoint | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro (64-bit) |
| Agent Name | HP-EliteBook-Windows11 |
| Agent Group | Default |
| FIM Test Directory | `C:\Wazuh-FIM-Test` |

## Project Activities and Results

### 1. Wazuh Deployment
- Accessed and explored the Wazuh Cloud dashboard.
- Established a monitoring environment for the Windows endpoint.

Documentation: [Wazuh Deployment](01-wazuh-deployment/)

### 2. Windows Agent Setup
- Installed the Wazuh agent on a Windows 11 endpoint.
- Started and verified the Wazuh agent service.
- Confirmed that the endpoint appeared as Active in the dashboard.

Documentation: [Windows Agent Setup](02-windows-agent-setup/)

### 3. Security Monitoring
- Explored the Wazuh Threat Hunting interface.
- Reviewed Windows Security events collected from the endpoint.
- Examined authentication-related event records.

Documentation: [Security Monitoring Activities](03-security-monitoring/)

### 4. Threat Detection and Investigation
Performed controlled failed-authentication testing and investigated the resulting Windows Security events.

Events investigated:

| Event ID | Description | Result |
|---|---|---|
| 4625 | Failed logon attempt | Detected |
| 4776 | Credential validation failure | Detected |

Documentation: [Threat Detection](04-threat-detection/)

### 5. File Integrity Monitoring
Configured Wazuh to monitor a dedicated Windows test directory and performed three controlled tests.

| Activity | Detection Result |
|---|---|
| File creation | Detected |
| File modification | Detected |
| File deletion | Detected |

Documentation: [File Integrity Monitoring](05-file-integrity-monitoring/)

## Tools and Technologies

- Wazuh SIEM
- Wazuh Windows Agent
- Windows 11 Pro
- Windows PowerShell
- Windows Event Viewer
- Windows Security Auditing
- XML configuration
- GitHub Markdown documentation

## Skills Demonstrated

- SIEM deployment and dashboard navigation
- Windows endpoint monitoring
- Security event analysis
- Authentication failure investigation
- Windows Event ID interpretation
- File Integrity Monitoring configuration
- PowerShell service management
- Technical documentation and reporting

## Project Structure

```text
wazuh-security-monitoring/
│
├── 01-wazuh-deployment/
├── 02-windows-agent-setup/
├── 03-security-monitoring/
├── 04-threat-detection/
├── 05-file-integrity-monitoring/
└── 06-final-report/
```

Each directory contains documentation and supporting evidence for its respective project phase.

## Limitations and Future Improvements

The Wazuh Cloud environment later became unavailable, so additional exercises could not be completed in that environment.

Planned improvements include:

- Deploying a self-hosted Wazuh environment.
- Monitoring Windows process creation events (Event ID 4688).
- Expanding security event investigations.
- Exploring additional detection and response capabilities.
- Monitoring additional sensitive files and directories.

These activities are planned improvements and are not presented as completed exercises.

## Final Report

The consolidated project report is available here:

[Wazuh Project Final Report](06-final-report/wazuh-project-final-report.md)

## Disclaimer

This project was conducted in a controlled personal lab environment for educational and professional development purposes. Authentication tests were deliberately performed using an incorrect password to generate and investigate security events.
