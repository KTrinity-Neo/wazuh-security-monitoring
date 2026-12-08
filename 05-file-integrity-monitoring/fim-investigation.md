# File Integrity Monitoring (FIM) Investigation

## 1. Overview

This investigation demonstrates the use of Wazuh File Integrity Monitoring (FIM) to monitor changes within a designated Windows directory.

The objective was to configure real-time file monitoring, perform controlled file operations, and observe how Wazuh detects file creation, modification, and deletion.

## 2. Lab Environment

| Component | Description |
|---|---|
| SIEM Platform | Wazuh |
| Deployment | Wazuh Cloud |
| Endpoint | HP EliteBook 840 G6 |
| Operating System | Windows 11 Pro |
| Wazuh Agent | HP-EliteBook-Windows11 |
| Monitoring Directory | `C:\Wazuh-FIM-Test` |
| Monitoring Mode | Real-time |

## 3. FIM Configuration

The Wazuh agent configuration file was modified:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

The following directory monitoring configuration was added inside the existing `<syscheck>` section:

```xml
<directories check_all="yes" realtime="yes">C:\Wazuh-FIM-Test</directories>
```

The configuration enabled monitoring of the specified directory, including real-time detection of file changes.

After saving the configuration, the Wazuh agent service was restarted:

```powershell
Restart-Service Wazuh
```

## 4. Investigation Procedure

A test directory named `C:\Wazuh-FIM-Test` was created.

Three controlled file operations were performed using a test document named `test-document.txt`.

### 4.1 File Creation

**Action:** Created `test-document.txt` inside the monitored directory.

**Wazuh Observation:** The dashboard generated a file integrity event indicating:

`File added to the system`

**Result:** Successful detection of file creation.

### 4.2 File Modification

**Action:** Modified the contents of `test-document.txt`.

**Wazuh Observation:** The dashboard generated an integrity event indicating:

`Integrity checksum changed`

**Result:** Successful detection of file modification.

This demonstrated Wazuh's ability to identify changes to monitored file integrity information.

### 4.3 File Deletion

**Action:** Deleted `test-document.txt` from the monitored directory.

**Wazuh Observation:** The dashboard generated a file integrity event indicating:

`File Deleted`

**Result:** Successful detection of file deletion.

## 5. Investigation Results

| Test | Expected Detection | Observed Result | Status |
|---|---|---|---|
| File creation | File added | File added to the system | Successful |
| File modification | Checksum change | Integrity checksum changed | Successful |
| File deletion | File deleted | File Deleted | Successful |

All three controlled FIM tests were successfully detected by Wazuh.

## 6. Security Relevance

File Integrity Monitoring is useful for identifying unauthorized or unexpected changes to important files and directories.

In a security monitoring environment, FIM can support:

- Detection of unexpected file creation.
- Identification of unauthorized file modifications.
- Monitoring of file deletion activities.
- Investigation of suspicious changes on endpoints.
- Monitoring of sensitive configuration files and system resources.

## 7. Skills Demonstrated

- Wazuh agent configuration.
- Windows service management using PowerShell.
- File Integrity Monitoring configuration.
- Real-time file change monitoring.
- Security event analysis.
- Validation of file creation, modification, and deletion alerts.

## 8. Limitations and Future Improvements

This exercise focused on a dedicated test directory rather than critical Windows system directories.

Future improvements include:

- Monitoring selected sensitive system directories.
- Reviewing additional FIM event metadata.
- Investigating suspicious file changes.
- Exploring FIM alerting and response capabilities.
- Repeating the exercise in a self-hosted Wazuh environment.

## 9. Conclusion

The investigation successfully demonstrated Wazuh File Integrity Monitoring through three controlled tests.

Wazuh detected file creation, modification, and deletion events in the monitored Windows directory.

This exercise provided practical experience configuring endpoint file monitoring and validating security events through a centralized SIEM platform.
