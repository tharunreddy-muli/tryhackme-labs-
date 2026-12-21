Day 16 – Windows Failed Logon Investigation

Objective

Investigate failed Windows login attempts using Windows Event Viewer and Security Auditing.

Tools Used

- Windows Command Prompt (Administrator)
- Windows Event Viewer
- Windows Security Logs
- Audit Policy

Practical Steps

1. Enabled Windows Logon Auditing.
2. Enabled Success and Failure auditing.
3. Verified the audit policy using "auditpol".
4. Opened Windows Event Viewer.
5. Navigated to Windows Logs → Security.
6. Filtered Event ID 4625.
7. Investigated the failed logon events.

Event Investigation

Field| Observed Value
Event ID| 4625
Event Description| Failed Logon
Logon Type| 2
Failure Reason| An error occurred during logon
Status| 0xC000006D
Sub Status| 0xC0000380
Source Address| 127.0.0.1
Source Port| 0
Logon Process| User32
Authentication Package| Negotiate
Events Found| 2

SOC Analysis

- Event ID 4625 records failed logon attempts.
- Logon Type 2 indicates an interactive logon attempt.
- 127.0.0.1 represents the localhost/loopback address.
- Multiple failed logins require further investigation.
- A failed login event alone does not confirm a brute-force attack.

Investigation Conclusion

Two failed logon events were identified on the local Windows computer.

The source network address was 127.0.0.1. Further investigation and event correlation would be required to determine the exact cause and whether the activity was suspicious.

Key Learnings

- Windows Security Auditing
- Event Viewer investigation
- Event ID 4624 vs 4625
- Windows Logon Types
- Failure Status and Sub Status
- Basic SOC incident investigation

Practical Status: Completed

Learning Track: 120-Day SOC Analyst + AI Training
