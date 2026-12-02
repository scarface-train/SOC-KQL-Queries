
# SOC KQL Detection Queries

A collection of Kusto Query Language (KQL) queries developed for Security Operations Center (SOC) monitoring, threat detection, and security investigations using Microsoft Sentinel.

## About This Repository

This repository contains practical KQL detection queries focused on identifying suspicious authentication activities, analyzing sign-in patterns, detecting potential brute-force and password-spraying attacks, and correlating authentication logs with threat intelligence indicators.

The queries are designed to demonstrate practical knowledge of SIEM monitoring, security log analysis, threat detection, and incident investigation.

## Technologies & Tools

- Microsoft Sentinel
- Microsoft Defender
- Microsoft Entra ID
- Kusto Query Language (KQL)
- Security Information and Event Management (SIEM)
- Threat Intelligence

## Detection Use Cases

### 1. Multiple Geographic Location Sign-in Detection

**File:** `Multiple-Location-Signin-Detection.kql`

**Description:**

Identifies user accounts generating sign-in activity from three or more distinct geographic locations within a one-hour period over the last 30 days.

**Data Source:** `SigninLogs`

**Detection Objectives:**
- Identify unusual geographic sign-in patterns.
- Detect authentication activity from multiple locations.
- Review associated IP addresses and sign-in outcomes.
- Support suspicious sign-in investigations.

### 2. Potential Brute-Force Detection – Single Account Targeted from Multiple IPs

**File:** `Brute-Force-Single-Account-Multiple-IPs.kql`

**Description:**

Identifies potential distributed brute-force activity by detecting repeated failed sign-in attempts against a single user account from multiple IP addresses within 24-hour periods over the last 7 days.

**Data Source:** `SigninLogs`

**Detection Objectives:**
- Identify accounts targeted from multiple IP addresses.
- Monitor repeated authentication failures.
- Analyze failure reasons and application details.
- Support investigation of potential distributed brute-force attacks.

### 3. Potential Password Spray Detection – Multiple Users Targeted by One IP

**File:** `Potential-Password-Spray-Detection.kql`

**Description:**

Identifies potential password-spraying activity by monitoring failed sign-in attempts from individual IP addresses targeting multiple user accounts within 24-hour periods over the last 7 days.

**Data Source:** `SigninLogs`

**Detection Objectives:**
- Identify IP addresses targeting multiple user accounts.
- Monitor repeated failed authentication attempts.
- Identify targeted users and associated locations.
- Support password-spraying investigations.

### 4. Threat Intelligence-Based Sign-in Detection

**File:** `Threat-Intel-Signin-Detection.kql`

**Description:**

Correlates Microsoft Entra ID sign-in logs with active threat intelligence IP indicators to identify potentially suspicious authentication activity involving known threat indicators.

**Data Sources:**
- `ThreatIntelIndicators`
- `SigninLogs`

**Detection Objectives:**
- Identify sign-ins originating from IPs matching active threat intelligence indicators.
- Correlate authentication logs with threat intelligence data.
- Analyze indicator confidence and associated tags.
- Support threat investigation and incident triage.

### 5. Suspicious File Upload Detection – SharePoint, OneDrive & Teams

**File:** `Suspicious-File-Upload-Detection.kql`

**Description:**

Identifies potentially suspicious file uploads and modifications across SharePoint, OneDrive, and Microsoft Teams by monitoring executable, scripting, and installer file extensions.

**Data Source:** `OfficeActivity`

**Detection Objectives:**
- Identify executable files uploaded to cloud storage.
- Monitor potentially risky script uploads.
- Detect installer and code-related package uploads.
- Monitor file activity across SharePoint, OneDrive, and Teams.
- Support SOC investigation and suspicious file activity analysis.

**File Categories Monitored:**

- **Tier 1 – Executables:** `.exe`, `.dll`, `.sys`, `.scr`
- **Tier 2 – Scripts:** `.ps1`, `.bat`, `.vbs`, `.js`
- **Tier 3 – Installers & Code:** `.msi`, `.jar`, `.py`, `.php`

## Skills Demonstrated

- KQL Query Development
- Microsoft Sentinel Monitoring
- Microsoft Defender
- SIEM Operations
- Authentication Log Analysis
- Brute-Force Detection
- Password Spray Detection
- Threat Intelligence Correlation
- Security Incident Investigation
- Threat Detection and Analysis

## Disclaimer

These queries are intended for educational, portfolio, and authorized security monitoring purposes. Detection results should be investigated and validated before being classified as security incidents. Actual detection effectiveness depends on data availability, workspace configuration, and query tuning.

## Author

**Narendra Kumar**

Aspiring SOC Analyst | Cybersecurity Enthusiast

GitHub: [scarface-train](https://github.com/scarface-train)
