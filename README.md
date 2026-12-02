
# SOC KQL Queries – Microsoft Sentinel

## About This Repository

This repository contains a collection of Kusto Query Language (KQL) queries focused on Security Operations Center (SOC) monitoring, threat detection, and security investigation using Microsoft Sentinel.

The purpose of this repository is to showcase my cybersecurity knowledge, practical query development skills, and understanding of security monitoring and incident investigation.

## Technologies & Tools

- Microsoft Sentinel
- Microsoft Defender
- Kusto Query Language (KQL)
- Security Information and Event Management (SIEM)

## Detection Use Cases

### 1. Multiple Geographic Location Sign-in Detection

**File:** `Multiple-Location-Signin-Detection.kql`

**Description:**

Identifies potentially suspicious sign-in activity by monitoring user accounts accessing resources from three or more distinct geographic locations within a one-hour time window.

**Data Source:** SigninLogs

**Detection Objectives:**
- Identify unusual geographic sign-in patterns.
- Monitor multiple IP addresses associated with user accounts.
- Detect potentially suspicious authentication activity.
- Support SOC investigation and incident triage.

## Skills Demonstrated

- KQL Query Development
- Security Log Analysis
- SIEM Monitoring
- Threat Detection
- Authentication Monitoring
- Security Incident Investigation

## Disclaimer

These queries are intended for cybersecurity learning, portfolio development, and authorized security monitoring purposes.

Detection results should be investigated and validated before treating an event as a security incident.

## Author

**Narendra Kumar**

Aspiring SOC Analyst | Cybersecurity Enthusiast

GitHub: [scarface-train](https://github.com/scarface-train)
