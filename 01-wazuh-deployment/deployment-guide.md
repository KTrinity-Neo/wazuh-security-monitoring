# Wazuh Cloud Deployment Guide

## 1. Introduction

This document describes the deployment of a Wazuh Security Information and Event Management (SIEM) environment using Wazuh Cloud.

The deployment established the central monitoring platform used throughout this project to collect, analyse, and investigate security events from a Windows 11 endpoint.

## 2. Deployment Objectives

- Establish a cloud-hosted Wazuh SIEM environment.
- Access the Wazuh security monitoring dashboard.
- Prepare the platform for Windows endpoint integration.
- Establish a foundation for security event monitoring and threat investigation.

## 3. Deployment Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| Deployment Model | Cloud-hosted |
| Environment | wazuh-soc-lab1 |
| Selected Region | Europe (London) |
| Endpoint Operating System | Windows 11 Pro |
| Deployment Purpose | Security monitoring and SOC lab exercises |

## 4. Deployment Procedure

### Step 1: Access Wazuh Cloud

Access the official Wazuh Cloud platform and initiate the cloud environment setup process.

Official website: https://wazuh.com/cloud/

### Step 2: Create the Cloud Environment

Create a Wazuh Cloud environment for the security monitoring laboratory.

The environment was named:

`wazuh-soc-lab1`

### Step 3: Select Deployment Region

Select the Europe (London) region during the environment configuration process.

### Step 4: Provision the Environment

Complete the environment creation process and allow the Wazuh Cloud platform to provision the required services.

### Step 5: Access the Wazuh Dashboard

After provisioning, access the Wazuh dashboard using the environment's provided access address and authentication credentials.

The dashboard provides the central interface for:

- Security event monitoring.
- Endpoint management.
- Threat hunting.
- File Integrity Monitoring.
- Security investigation.

## 5. Deployment Verification

The deployment was verified by successfully accessing the Wazuh dashboard.

Further validation was performed during the Windows agent integration phase.

The Windows endpoint subsequently appeared in the Wazuh environment, confirming that the monitoring platform was operational during the laboratory exercises.

## 6. Security Considerations

The following security practices were observed:

- Dashboard credentials were kept private.
- Agent enrollment credentials and installation secrets were not included in public documentation.
- Sensitive authentication information was excluded from screenshots intended for GitHub.
- Endpoint monitoring was performed on the project owner's Windows laptop.

## 7. Deployment Outcome

The Wazuh Cloud environment was successfully provisioned and accessed.

The deployment provided the foundation for the subsequent project phases:

1. Windows agent installation and integration.
2. Security event monitoring.
3. Threat detection and investigation.
4. File Integrity Monitoring.

## 8. Environment Availability Note

The original Wazuh Cloud environment later became unavailable following the end of the trial environment's availability.

The deployment and monitoring exercises documented in this repository were performed while the environment was operational.

A future self-hosted deployment using the open-source Wazuh platform is planned to extend the laboratory.

## 9. Evidence

Deployment evidence is maintained in this directory.

Recommended screenshot:

`01-wazuh-dashboard-overview.png`

## 10. Conclusion

The deployment successfully established a cloud-based SIEM platform for practical security monitoring and investigation.

This phase provided the infrastructure foundation for the Windows endpoint monitoring, authentication event investigation, and File Integrity Monitoring exercises documented in this project.
