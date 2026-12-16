🛡️ Windows SOC Practical Lab – Day 11

1. Lab Overview

Objective: Understand Windows Security logs, investigate authentication events, inspect Windows services, and review Microsoft Defender protection status.

Environment:

- Operating System: Windows 11
- Tool: Windows Event Viewer
- Security Tool: Microsoft Defender
- Lab Type: Defensive Security / SOC Analyst Practice

2. Windows Event Viewer Investigation

Event ID 4624 – Successful Logon

Observed a successful logon event in Windows Security logs.

Investigation findings:

- Event ID: 4624
- Logon Type: 5
- Source Network Address: Not available in the inspected event

Analysis:

Logon Type 5 represents a Windows service logon.

A SOC Analyst should verify the associated service and account before deciding whether the activity is suspicious.

Event ID 4625 – Failed Logon

Attempted to locate Event ID 4625.

Observation: No matching events were found during the initial filtered search.

This does not necessarily mean that failed logins have never occurred.

3. Windows Services Investigation

Inspected the Windows Update service using "services.msc".

Findings:

- Service: Windows Update
- Status: Stopped
- Startup Type: Manual

Analysis:

A stopped service with Manual startup is not automatically suspicious. Its expected behaviour should be verified before drawing conclusions.

4. Microsoft Defender Investigation

Inspected Windows Security.

Findings:

- Real-time Protection: ON
- Protection History: No recent actions
- Security Intelligence: Up to date
- Last Updated Information: Visible

Analysis:

Real-time protection was enabled and security intelligence was up to date at the time of inspection.

No recent actions were displayed in Protection History.

5. SOC Investigation Methodology

Practised the following investigation approach:

1. Identify relevant Windows Security events.
2. Review event IDs and logon types.
3. Inspect account and authentication information.
4. Check related Windows services.
5. Review endpoint protection status.
6. Record observations and validate suspicious activity.
7. Escalate confirmed concerns according to incident response procedures.

6. Key Learning Outcomes

- Windows Event Viewer fundamentals
- Event ID 4624 and 4625
- Windows Logon Types
- Service Logon (Type 5)
- Windows Services monitoring
- Microsoft Defender fundamentals
- Security Intelligence updates
- Basic SOC investigation methodology

7. Lab Status

Completed: Day 11 practical exercises

Assessment: 4/5

Learning Track: 120-Day SOC Analyst + AI Roadmap

---

Author: Tharun Reddy Muli

Aspiring SOC Analyst | Cybersecurity Learner | Blue Team Enthusiast
