
```
# soc-windows-incident-investigation

soc-windows-incident-investigation/
│
├── README.md
│
├── screenshots/
│
├── spl/
│   ├── authentication.spl
│   ├── privilege.spl
│   ├── process.spl
│   ├── powershell.spl
│   └── timeline.spl
│
├── investigation/
│   ├── timeline.md
│   ├── findings.md
│   └── final-report.md
│
├── evidence/
│   └── evidence-summary.md
│
└── dashboard/
    └── dashboard-description.md
```
```# SOC Incident Investigation Report

## Executive Summary

A Windows security investigation was conducted
using Windows Security Event Logs and Splunk.

## Objective

Identify suspicious authentication,
privilege and process activity.

## Data Sources

Windows Security Logs
Splunk

## Events Investigated

4624 - Successful Login
4625 - Failed Login
4672 - Special Privileges
4688 - Process Creation
4740 - Account Lockout
4104 - PowerShell Script Block

## Timeline

[Insert actual timeline]

## Key Findings

1.
2.
3.

## Investigation

[Explain what you observed]

## Detection Logic

[Explain your SPL searches]

## MITRE ATT&CK Mapping

[Insert relevant technique]

## Final Verdict

[Benign / Suspicious / Requires Further Investigation]

## Recommendations

1. Review the affected account.
2. Verify whether the activity was expected.
3. Monitor related authentication and process events.
4. Investigate additional hosts if similar activity appears.
```
```
<img width="1912" height="516" alt="4" src="https://github.com/user-attachments/assets/61f65c24-f6fb-4919-9c11-ca315201e050" />
<img width="1888" height="693" alt="Untitled 3" src="https://github.com/user-attachments/assets/3cbe6035-f4ae-49e7-8b61-0ae3dae7303a" />
<img width="1917" height="516" alt="Untitled" src="https://github.com/user-attachments/assets/edde1d04-86dc-4024-99c1-51cded49a277" />
<img width="1284" height="516" alt="Untitled2" src="https://github.com/user-attachments/assets/74f33a25-f72a-4998-8b91-ed0ec6568ce6" />
```
```
4625
Failed Login
   ↓
4624
Successful Login
   ↓
4672
Special Privileges
   ↓
4688
Process Creation
   ↓
PowerShell
   ↓
Network Connection
   ↓
Full Timeline
   ↓
SOC Verdict
```
