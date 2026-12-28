# Day 20 – SOC Alert Investigation & Triage

## Objective
Learn how to investigate security alerts, prioritize suspicious activities, and perform initial SOC investigations.

## 1. Topics Covered
- Security Alert Triage
- Alert Severity: Low, Medium, High, Critical
- Windows Event ID 4624 – Successful Login
- Windows Event ID 4625 – Failed Login
- False Positive vs True Positive
- SOC Alert Investigation Process
- AI in Security Alert Analysis

## 2. Five Steps of Alert Investigation
1. Identify the security alert.
2. Check the alert severity.
3. Collect evidence such as usernames, IP addresses and timestamps.
4. Investigate suspicious activities.
5. Document findings and escalate when necessary.

## 3. Practical SOC Investigation Scenario

**Alert Details:**
- Username: Administrator
- Event ID: 4625
- Failed Login Attempts: 15
- Source IP: 192.168.1.10
- Device: Windows 11
- Severity: High

**Investigation Findings:**
- Event ID 4625 indicates failed login attempts.
- Administrator account was targeted.
- Source IP address: 192.168.1.10.
- Event ID 4624 should be checked for subsequent successful logins.
- Suspicious activity should be documented and escalated.

## 4. False Positive vs True Positive

**False Positive:** An alert incorrectly identifies legitimate activity as a security threat.

**True Positive:** An alert correctly identifies genuine malicious or suspicious activity.

## 5. Interview Preparation

**Question:** How do you investigate multiple failed login attempts?

**Answer:**

I would investigate multiple failed login attempts by checking Event ID 4625. I would examine the username, source IP address, location and timestamps. Then I would check whether a successful login occurred afterward using Event ID 4624. If I identify suspicious behaviour, I would document the evidence and escalate the alert to the appropriate security team.

## 6. Assessment Results
- Knowledge assessment: 5/5
- Practical investigation questions: 5/5

## 7. Key Learning
Learned how to investigate failed login attempts, identify suspicious login patterns, analyze security alerts, distinguish false positives from true positives, and document findings as an L1 SOC Analyst.

**Status: Day 20 Completed**
