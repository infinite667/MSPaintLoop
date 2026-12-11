# PaintLoop — Persistent Microsoft Paint DoS Research

<div align="center">

![Language: PowerShell](https://img.shields.io/badge/Language-PowerShell-5391FE?style=flat-square) ![Target: Windows](https://img.shields.io/badge/Target-Windows-0078D6?style=flat-square) ![Project: Security Research](https://img.shields.io/badge/Project-Security%20Research-5B6CFF?style=flat-square)

*A Windows research project examining Microsoft Paint availability and application-execution configuration.*

**Developed by [Murat Mehmeti — infinite667](https://github.com/infinite667)**

</div>

---

## Table of Contents

- [Overview](#overview)
- [Security Details](#security-details)
- [Technical Architecture](#technical-architecture)
  - [Windows Process Execution](#windows-process-execution)
  - [Image File Execution Options (IFEO)](#image-file-execution-options-ifeo)
  - [Background Process Monitoring](#background-process-monitoring)
  - [Windows Task Scheduler](#windows-task-scheduler)
  - [Image Processing](#image-processing)
  - [Architecture Overview](#architecture-overview)
- [Features](#features)
  - [Security Research](#security-research)
  - [Implementation](#implementation)
  - [Defensive Research](#defensive-research)
- [Research Components](#research-components)
  - [01 — PowerShell Research Implementation](#01-powershell-research-implementation)
  - [02 — Image Sample](#02-image-sample)
  - [03 — Background Watcher](#03-background-watcher)
- [Research Environment](#research-environment)
  - [Laboratory Requirements](#laboratory-requirements)
- [Research Observations](#research-observations)
  - [Persistence Analysis](#persistence-analysis)
- [Security Impact](#security-impact)
  - [CIA Triad](#cia-triad)
  - [Enterprise Security Implications](#enterprise-security-implications)
- [Limitations](#limitations)
- [Detection and Monitoring](#detection-and-monitoring)
  - [Potential Indicators of Compromise](#potential-indicators-of-compromise)
  - [Research-Specific Indicators](#research-specific-indicators)
  - [Recommended Monitoring Sources](#recommended-monitoring-sources)
- [Mitigation and Recovery](#mitigation-and-recovery)
  - [Preventive Measures](#preventive-measures)
  - [Recovery](#recovery)
  - [Official Resources](#official-resources)
- [Researcher](#researcher)
  - [Murat Mehmeti](#murat-mehmeti)
  - [Research Interests](#research-interests)
- [Responsible Disclosure](#responsible-disclosure)
- [Disclaimer](#disclaimer)
- [Maintainer](#maintainer)

---

**One application. Every user. Persistent disruption.**

</div>


## Overview

**PaintLoop** is a PowerShell-based Windows security research project investigating persistent denial-of-service behavior affecting Microsoft Paint.

The research examines how administrative modifications to Windows process execution settings, background process management and scheduled tasks can interfere with the availability of a legitimate Windows application.

The implementation is designed to demonstrate machine-wide application disruption rather than a temporary failure affecting only one user session.

Research objectives include evaluating application availability across multiple user accounts, persistence across operating system restarts, privileged background execution and the effectiveness of endpoint security monitoring.

The project also investigates an associated image-based crash scenario involving Microsoft Paint's image-processing functionality. The independent contribution of the image file requires separate validation.

---

## Security Details

| Property | Description |
|---|---|
| Project | PaintLoop |
| Vendor | Microsoft |
| Target Application | Microsoft Paint |
| Platform | Microsoft Windows |
| Research Category | Application Availability |
| Impact Type | Persistent Denial of Service |
| Attack Vector | Local |
| Installation Privileges | Administrator |
| Background Execution Context | SYSTEM |
| User Scope | Machine-wide by design |
| Persistence | Operating system restart |
| Research Language | PowerShell |
| Associated File Format | JPEG |
| Remote Code Execution | Not demonstrated |
| Privilege Escalation | Not demonstrated |
| Official CVSS Score | Not established |
| Research Status | Experimental |

The implementation investigates the security implications of privileged application execution manipulation and persistent application disruption.

---

## Technical Architecture

PaintLoop examines several security-sensitive components of the Windows operating system.

### Windows Process Execution

Windows provides mechanisms for configuring application execution and debugging behavior.

Unauthorized or inappropriate changes to these settings can interfere with normal application availability.

### Image File Execution Options (IFEO)

Image File Execution Options is a legitimate Windows debugging and application configuration mechanism.

This research examines the security implications of modifying application-specific execution settings and the resulting impact on application availability.

### Background Process Monitoring

The implementation contains a background monitoring component associated with Microsoft Paint process activity.

This component can interfere with normal application execution through forced process termination.

### Windows Task Scheduler

Windows Task Scheduler supports automated background execution across operating system restarts.

The implementation investigates the persistence implications of privileged scheduled tasks and their relationship with application availability.

### Image Processing

The research references a JPEG sample associated with Microsoft Paint's image-processing functionality.

Further independent testing is required to determine whether the image itself causes a reproducible application fault without administrative configuration changes.

### Architecture Overview

| Component | Research Purpose |
|---|---|
| Microsoft Paint | Target application |
| PowerShell | Research implementation |
| Windows Registry | Application configuration analysis |
| Task Scheduler | Persistence research |
| Background Watcher | Application process monitoring |
| JPEG Sample | Image-processing investigation |
| SYSTEM Context | Privileged execution analysis |

---

## Features

### Security Research

- Persistent application availability research.
- Machine-wide application disruption assessment.
- Cross-user impact analysis.
- Operating system restart persistence research.
- Windows process execution analysis.
- Application configuration integrity assessment.
- Image-processing security investigation.

### Implementation

- PowerShell-based implementation.
- Administrative privilege validation.
- Application process monitoring.
- Configuration status reporting.
- Scheduled task state inspection.
- Cleanup functionality.
- Color-coded terminal messages.
- Native Windows functionality.

### Defensive Research

- Windows Registry monitoring.
- Scheduled task inspection.
- Unexpected process termination analysis.
- Privileged PowerShell activity monitoring.
- Persistence detection.
- Application recovery assessment.

---

## Research Components

### 01 — PowerShell Research Implementation

**File:** `MSPaint.ps1`

The primary research component contains functionality associated with application execution configuration, background monitoring, persistence, status inspection and cleanup.

### 02 — Image Sample

**Referenced file:** `c2pa-0120-01.jpg`

The JPEG sample is referenced by the PowerShell implementation as part of the Microsoft Paint image-processing research.

The sample's independent behavior, internal structure and potential relationship with an underlying application vulnerability require separate verification.

### 03 — Background Watcher

The implementation includes a generated background monitoring component.

Its purpose within the research is to investigate continuous application disruption and persistent interference with normal process execution.

---

## Research Environment

| Component | Configuration |
|---|---|
| Operating System | Microsoft Windows |
| Application | Microsoft Paint |
| Scripting Environment | Windows PowerShell |
| Required Privileges | Local Administrator |
| Recommended Environment | Disposable virtual machine |
| Research Scope | Local, authorized laboratory |
| Network Access | Not inherently required |

### Laboratory Requirements

Research should only be conducted in a controlled environment containing:

- An isolated Windows virtual machine.
- Virtual machine snapshots.
- No production credentials or sensitive data.
- Process and application monitoring.
- Registry auditing capabilities.
- Scheduled task monitoring.
- A reliable recovery mechanism.

The implementation is not intended for deployment on production workstations or enterprise-managed endpoints.

---

## Research Observations

The following behaviors form the basis of the reported research observations.

| Research Area | Reported Behavior |
|---|---|
| Initial Configuration | Research configuration becomes active |
| Application Availability | Paint fails to operate normally |
| Process Monitoring | Background monitoring remains active |
| Cross-User Impact | Disruption reported across user accounts |
| Restart Persistence | Configuration reported to remain after reboot |
| Execution Context | Background task configured for SYSTEM |
| Status Inspection | Configuration and task state can be inspected |
| Recovery | Dedicated removal functionality is provided |

These observations are researcher-reported and have not been independently reproduced as part of this documentation.

### Persistence Analysis

The research investigates whether application disruption remains effective following changes in user sessions and operating system restarts.

Persistence is associated with privileged operating system configuration and background task execution.

It is not established as an inherent characteristic of the JPEG sample.

---

## Security Impact

The demonstrated configuration could potentially result in:

- Persistent unavailability of Microsoft Paint.
- Disruption across multiple Windows user accounts.
- Unexpected application termination.
- Interference with legitimate application execution.
- Loss of application availability following system restarts.
- Unauthorized system configuration changes.
- Increased endpoint resource consumption.
- Potential disruption of user workflows.

### CIA Triad

| Security Principle | Impact |
|---|---|
| 🔒 Confidentiality | No direct impact demonstrated |
| 🛡️ Integrity | Modification of operating system configuration |
| ⚡ Availability | Persistent disruption of Microsoft Paint |

Availability is the primary security concern investigated by this project.

### Enterprise Security Implications

Persistent interference with legitimate applications may affect business productivity, endpoint stability and the integrity of managed workstation configurations.

The research highlights the importance of monitoring privileged configuration changes and background automation.

---

## Limitations

The following limitations should be considered when interpreting the research:

- Administrative privileges are required.
- The implementation is not a demonstrated privilege escalation.
- Remote code execution is not established.
- The complete affected Windows version range has not been validated.
- Microsoft Paint version compatibility has not been independently established.
- Process termination does not independently prove an application crash vulnerability.
- Persistence is introduced through operating system configuration.
- Opening the JPEG alone has not been established as sufficient to reproduce machine-wide disruption.
- SYSTEM-level background execution does not guarantee successful interaction with every desktop user session.
- Endpoint security products may detect or prevent the associated configuration changes.
- An official vulnerability severity rating has not been established.

A separate, minimal reproduction is required to establish whether Microsoft Paint contains an independently exploitable image-processing vulnerability.

---

## Detection and Monitoring

Security teams should monitor unexpected application failures, privileged PowerShell activity and unauthorized changes to Windows execution settings.

### Potential Indicators of Compromise

| Indicator | Security Relevance |
|---|---|
| Unexpected IFEO modifications | Application execution manipulation |
| Unrecognized scheduled tasks | Potential persistence |
| Unexpected SYSTEM-level scripts | Privileged background execution |
| Repeated Paint termination | Application availability disruption |
| Unusual PowerShell activity | Unauthorized automation |
| Unexpected debugging settings | Application configuration manipulation |
| Repeated application failures | Potential application instability |

### Research-Specific Indicators

| Artifact | Identifier |
|---|---|
| Target Process | `mspaint.exe` |
| Scheduled Task | `PaintLoopSystemWatcher` |
| Background Script | `watcher.ps1` |
| Research Directory | `%ProgramData%\paint-loop-system` |
| Associated Image | `c2pa-0120-01.jpg` |
| Configuration Mechanism | Image File Execution Options |

These indicators are associated with this specific research implementation and should not automatically be treated as evidence of unrelated malicious activity.

### Recommended Monitoring Sources

| Technology | Monitoring Purpose |
|---|---|
| Microsoft Defender for Endpoint | Endpoint behavior analysis |
| Sysmon | Process and Registry telemetry |
| Windows Event Logs | Operating system activity |
| Task Scheduler Logs | Scheduled task activity |
| PowerShell Operational Logs | Script execution analysis |
| EDR Platforms | Behavioral detection and response |
| SIEM Platforms | Centralized security event correlation |

---

## Mitigation and Recovery

Organizations should implement appropriate controls to prevent unauthorized changes to privileged Windows configuration.

### Preventive Measures

- Maintain current Windows and Microsoft Paint updates.
- Restrict unnecessary local administrator privileges.
- Monitor changes to application execution settings.
- Audit privileged scheduled tasks.
- Implement appropriate application-control policies.
- Monitor unexpected PowerShell execution.
- Investigate repeated application termination.
- Maintain endpoint recovery procedures.

### Recovery

The research implementation provides a dedicated removal mode.

For an authorized laboratory environment using the supplied filename, recovery can be initiated through an elevated PowerShell session:

```powershell
.\MSPaint.ps1 -Remove
```

The resulting configuration can be inspected using:

```powershell
.\MSPaint.ps1 -Status
```

Expected recovery observations include:

- Research scheduled task removed.
- Background monitoring stopped.
- Research artifacts removed.
- Associated application execution modifications removed.
- Normal Microsoft Paint functionality restored after verification.

The current removal implementation deletes the application-specific IFEO key rather than restoring its previous contents. Existing legitimate debugging configuration may therefore be lost.

A virtual machine snapshot should be used where restoration of the original configuration is required.

### Official Resources

- [Microsoft Security Response Center](https://msrc.microsoft.com/)
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide)
- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

## Researcher

<div align="center">

### Murat Mehmeti

**Cybersecurity Research | Penetration Testing | IT Security**

[![GitHub](https://img.shields.io/badge/GitHub-infinite667-181717?style=for-the-badge&logo=github)](https://github.com/infinite667)

</div>

PaintLoop is an independent Windows security research project developed by Murat Mehmeti to investigate application availability, privileged operating system functionality and persistence mechanisms.

### Research Interests

- Vulnerability Research
- Windows Internals
- Endpoint Security
- Application Security
- Image Processing Security
- Persistence Analysis
- Penetration Testing
- Threat Detection
- Security Engineering
- Defensive Security

---

## Responsible Disclosure

This project documents experimental security research involving Microsoft Paint and Windows operating system functionality.

Any independently confirmed image-processing vulnerability or previously undocumented security weakness should be privately reported to Microsoft through the Microsoft Security Response Center.

The project does not claim an official vulnerability identifier, verified severity classification or original vulnerability discovery without supporting evidence.

Operational deployment instructions for persistent application disruption are intentionally excluded from this public documentation.

---

## Disclaimer

This project is intended strictly for:

- Educational purposes.
- Authorized cybersecurity research.
- Controlled laboratory environments.
- Defensive security analysis.
- Endpoint detection research.
- Application availability assessment.

The implementation modifies sensitive operating system configurations and may cause persistent application disruption.

Unauthorized deployment, testing or interference with third-party systems is prohibited.

Users are responsible for obtaining explicit authorization and ensuring compliance with applicable laws and regulations.

---

<div align="center">


**Availability. Persistence. Security.**

**Developed by Murat Mehmeti | infinite667**

![Security](https://img.shields.io/badge/Security-Research-darkred?style=for-the-badge)
![Platform](https://img.shields.io/badge/Windows-Security-black?style=for-the-badge)

[![GitHub](https://img.shields.io/badge/Follow-infinite667-black?style=flat-square&logo=github)](https://github.com/infinite667)

⭐ Star this repository if you find the research useful.

</div>

## Maintainer

Murat Mehmeti — [infinite667](https://github.com/infinite667).
