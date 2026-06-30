# Enterprise Attack Detection & Incident Response Lab

## Overview
This project is a simulated enterprise security lab built to practice Windows domain administration, endpoint monitoring, SIEM detection, incident response, and technical documentation.

The lab uses Windows Server, Active Directory, a Windows 11 workstation, Sysmon, Splunk, PowerShell, and MITRE ATT&CK to simulate and investigate suspicious activity in a controlled environment.

## Project Goals
- Build a Windows Server Active Directory domain
- Join a Windows 11 workstation to the domain
- Create users, groups, and organizational units
- Collect Windows and Sysmon logs in Splunk
- Simulate security events in a safe lab
- Investigate failed logins, account lockouts, PowerShell activity, and user discovery
- Create detection notes, incident reports, and response runbooks

## Lab Architecture
DC01 Windows Server Domain Controller  
WIN11-CLIENT01 Windows 11 Workstation  
Sysmon Endpoint Logging  
Splunk SIEM Log Collection  
PowerShell Administration and Attack Simulation  

## Tools Used
- Windows Server Evaluation
- Windows 11
- Active Directory Domain Services
- PowerShell
- Sysmon
- Splunk
- Event Viewer
- VirtualBox
- MITRE ATT&CK
- GitHub

## Planned Scenarios
### Scenario 1: Failed Login Investigation
Simulate failed login attempts and investigate Windows Security Event ID 4625.

### Scenario 2: Account Lockout Investigation
Trigger an account lockout and investigate Windows Security Event ID 4740.

### Scenario 3: Suspicious PowerShell Investigation
Run suspicious PowerShell activity and investigate process creation logs using Sysmon and Splunk.

### Scenario 4: User Discovery Investigation
Simulate user/account discovery commands and map the activity to MITRE ATT&CK.

## Project Status
In Progress
