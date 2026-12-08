# Wazuh Windows Agent Installation and Configuration

## 1. Overview

This document describes the installation and configuration of the Wazuh agent on a Windows 11 endpoint.

The objective was to establish communication between the Windows endpoint and the Wazuh Cloud environment to enable centralized security monitoring and endpoint event collection.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Endpoint Device | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro |
| Architecture | 64-bit |
| SIEM Platform | Wazuh Cloud |
| Agent Name | HP-EliteBook-Windows11 |
| Agent Group | Default |
| Agent Service | Wazuh |

## 3. Installation Prerequisites

- An operational Wazuh Cloud environment.
- Access to the Wazuh dashboard.
- Administrative access to the Windows endpoint.
- Internet connectivity.
- Windows agent installation package.

## 4. Agent Installation Procedure

### Step 1: Access the Wazuh Dashboard

Log in to the Wazuh Cloud dashboard.

Navigate to the endpoint deployment section and select the option to deploy a new agent.

### Step 2: Select the Endpoint Operating System

Select Windows as the operating system.

The dashboard provides the installation instructions and connection configuration for the selected endpoint.

### Step 3: Configure the Agent

Configure the Windows agent using the deployment details supplied by the Wazuh dashboard.

The agent was assigned the following name:

`HP-EliteBook-Windows11`

The agent was associated with the:

`Default` group.

### Step 4: Install the Windows Agent

Follow the Windows installation instructions provided by the Wazuh dashboard.

Use an elevated PowerShell session where administrator privileges are required.

### Step 5: Start the Wazuh Agent Service

The Wazuh agent service was started using:

```powershell
NET START Wazuh
```

### Step 6: Verify the Agent Service

Run the following PowerShell command:

```powershell
Get-Service Wazuh
```

The service status was confirmed as:

`Running`

## 5. Agent Registration and Connectivity Verification

After installation, the Wazuh dashboard was checked to confirm that the Windows endpoint had successfully connected.

The endpoint appeared with the following identity:

`HP-EliteBook-Windows11`

The dashboard displayed the agent as:

`Active`

This confirmed successful endpoint registration and communication with the Wazuh environment.

## 6. Security Monitoring Verification

Following agent deployment, Windows Security events were observed through the Wazuh Threat Hunting interface.

This confirmed that the endpoint was forwarding security-relevant event data to the SIEM platform.

Further investigations included:

- Windows failed logon events (Event ID 4625).
- Windows credential validation events (Event ID 4776).
- File Integrity Monitoring events.

## 7. Security Considerations

- Agent enrollment secrets and authentication credentials must remain confidential.
- Installation commands containing sensitive registration information should not be published.
- Dashboard credentials must not be included in public screenshots.
- Agent configuration should be performed with appropriate administrative privileges.

## 8. Installation Outcome

The Wazuh Windows agent was successfully installed and configured.

The service was verified as running, and the endpoint appeared as active in the Wazuh Cloud dashboard.

The successful integration established the foundation for centralized Windows endpoint security monitoring.

## 9. Evidence

Relevant screenshots are maintained in this directory:

- `02-windows-agent-configuration.png`
- `03-wazuh-agent-service-running.png`
- `04-wazuh-agent-active.png`

## 10. Conclusion

The Windows endpoint was successfully integrated into the Wazuh SIEM environment.

This exercise provided practical experience with Windows agent installation, PowerShell service management, endpoint registration, and centralized security monitoring.
