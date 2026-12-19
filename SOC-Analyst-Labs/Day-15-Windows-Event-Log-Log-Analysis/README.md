Day 15 – Windows Event Log Analysis + AI-Assisted Threat Detection

Objective

Learn how Windows Event Viewer helps SOC Analysts investigate security events and identify suspicious login activities.

Topics Covered

- Windows Event Viewer
- Application, System, Security and Setup Logs
- Windows Event IDs
- Failed and successful login investigations
- AI-assisted security log analysis

Important Event IDs

Event ID| Description
4624| Successful login
4625| Failed login
4634| Account logged off
4648| Explicit credentials used
4688| New process created
4720| User account created

Practical Lab

1. Open Windows Event Viewer using "eventvwr.msc".
2. Navigate to Windows Logs.
3. Open the Security section.
4. Explore available security events.
5. Learn to identify Event IDs 4624 and 4625.
6. Review event details and timestamps.

SOC Investigation Scenario

Observed multiple failed login attempts followed by a successful login.

Investigation steps:

- Identify the affected account.
- Review source IP information.
- Examine login timestamps.
- Verify the successful login.
- Investigate unusual activity after login.
- Document findings and escalate when necessary.

AI in SOC

AI can assist analysts by:

- Analysing security logs.
- Identifying suspicious patterns.
- Summarising security events.
- Supporting alert investigation.

AI-generated findings must be verified by a human analyst.

Learning Outcome

Understood Windows Event Logs, important security Event IDs, practical log investigation and AI-assisted threat detection.

Status: Day 15 Completed
