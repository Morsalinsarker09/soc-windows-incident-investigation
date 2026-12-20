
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
```
# SOC Incident Investigation Report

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
```
<img width="1920" height="1080" alt="Screenshot (56)" src="https://github.com/user-attachments/assets/7f34edf9-2b31-47af-8fe9-36e08fcf3cfd" />
<img width="1920" height="621" alt="Screenshot (55)" src="https://github.com/user-attachments/assets/67bc0304-3a01-4cc2-be92-6d2d1341f16f" />
<img width="1920" height="1080" alt="Screenshot (54)" src="https://github.com/user-attachments/assets/ff9f4318-c0d8-413d-afbe-296ac7e29915" />
<img width="1920" height="1080" alt="Screenshot (53)" src="https://github.com/user-attachments/assets/6aa7d7d6-3a01-46cb-93cb-51e43a029821" />
<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/af441eb0-5340-4842-a817-d49d15496509" />
<img width="1920" height="1080" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/aaf805ea-bb03-4fab-95e8-81df35f73eae" />
```
