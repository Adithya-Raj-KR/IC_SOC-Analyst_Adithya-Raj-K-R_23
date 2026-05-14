# Day 23: Active Directory Security

## Overview

This session explains how Security Operations Center (SOC) teams monitor, detect, and respond to security threats targeting Active Directory (AD) environments.

Active Directory is one of the most critical components in enterprise networks because it manages authentication, user accounts, permissions, and access control. Attackers commonly target AD environments to gain privileged access and move laterally within organizations.

---

# Objectives

By the end of this session, learners will be able to:

- Understand Active Directory (AD)
- Learn why AD security is important
- Identify common AD attacks
- Monitor important AD security indicators
- Analyze privilege escalation scenarios
- Understand SOC monitoring activities
- Learn SOC analyst responsibilities in AD security

---

# What is Active Directory?

Active Directory (AD) is Microsoft's centralized identity and access management system used in enterprise environments.

AD helps organizations manage:

- User accounts
- Authentication
- Authorization
- Group policies
- Access permissions
- Enterprise resources

AD allows administrators to centrally manage users, systems, and security policies across a network.

---

# Why Active Directory is Important

## Centralized Authentication

AD allows users to log in using centralized credentials across the organization.

---

## User and Group Management

Administrators can manage:

- User accounts
- Security groups
- Organizational Units (OUs)
- Access permissions

---

## Access Control

AD controls access to:

- Servers
- Applications
- Shared files
- Enterprise systems

---

## Enterprise Security Management

AD plays a major role in enforcing:

- Password policies
- Authentication controls
- Security policies
- Administrative privileges

Because AD controls enterprise authentication and access, attackers frequently target it during cyber attacks.

---

# Common Active Directory Attacks

## Password Spraying

Attackers attempt common passwords across many accounts to avoid account lockouts.

### Indicators

- Multiple failed login attempts
- Authentication failures across several accounts
- External login attempts

### Risks

- Account compromise
- Unauthorized access
- Credential attacks

---

## Kerberoasting

Attackers request Kerberos service tickets and attempt to crack them offline.

### Indicators

- Unusual Kerberos ticket requests
- High number of service ticket requests
- Suspicious service account activity

### Risks

- Service account compromise
- Privilege escalation
- Lateral movement

---

## Pass-the-Hash Attack

Attackers use stolen NTLM password hashes instead of plaintext passwords.

### Indicators

- Suspicious authentication behavior
- Logins from unusual systems
- Repeated NTLM authentication events

### Risks

- Credential theft
- Unauthorized access
- Persistence within the environment

---

## Privilege Escalation

Attackers attempt to gain higher privileges inside the environment.

### Indicators

- User added to privileged groups
- Unauthorized admin activity
- Sudden permission changes

### Risks

- Domain compromise
- Full administrative control
- Insider threats

---

## Account Compromise

Attackers gain access to legitimate user accounts.

### Indicators

- Impossible travel logins
- Unusual login times
- Abnormal user behavior
- Multiple failed logins followed by success

### Risks

- Data theft
- Insider activity
- Lateral movement

---

# Important AD Security Indicators

SOC teams monitor several important indicators in Active Directory environments.

## Multiple Failed Logins

May indicate:

- Brute force attacks
- Password spraying
- Unauthorized login attempts

---

## Privileged Group Changes

Examples:

- User added to Domain Admins
- Admin privilege assignments
- Unauthorized role changes

These events may indicate privilege escalation attempts.

---

## Suspicious Account Creation

Indicators include:

- New administrator accounts
- Accounts created outside business hours
- Temporary or hidden accounts

---

## Unusual Admin Logins

Examples:

- Admin logins from foreign locations
- Logins during unusual hours
- Logins from non-administrative systems

---

# Example Investigation

## Alert

Multiple failed login attempts detected.

---

## Findings

- User account added to Domain Admins group
- Repeated authentication failures observed
- Suspicious administrative activity identified

---

## Analysis

This activity may indicate:

- Privilege escalation attack
- Account compromise
- Insider threat activity

### Risk Level

`HIGH`

---

# SOC Monitoring Areas

## Domain Controller Logs

SOC teams monitor domain controller logs for:

- Authentication events
- Privilege changes
- Account creation
- Group membership modifications

---

## User Authentication Events

Analysts review:

- Successful logins
- Failed logins
- Remote logins
- VPN authentication activity

---

## Group Membership Changes

Monitoring includes:

- Domain Admins modifications
- Privileged group assignments
- Unauthorized access changes

---

## Privileged Account Activity

SOC analysts monitor:

- Administrator logins
- Sensitive system access
- Privileged commands
- Administrative actions

---

# SOC Team Responsibilities

## L1 Analyst – Monitoring & Triage

### Responsibilities

- Monitor authentication alerts
- Review SIEM dashboards
- Identify suspicious login activity
- Escalate incidents

### Examples

- Failed login alerts
- Suspicious account activity
- Authentication anomalies

---

## L2 Analyst – Investigation

### Responsibilities

- Investigate suspicious events
- Analyze authentication logs
- Confirm compromise
- Perform containment actions

### Examples

- Privilege escalation analysis
- User activity investigation
- Incident validation

---

## L3 Analyst – Detection Engineering

### Responsibilities

- Improve AD detection rules
- Build correlation logic
- Integrate threat intelligence
- Improve monitoring capabilities

### Examples

- Detection engineering
- SIEM rule tuning
- Threat hunting

---

# Real SOC Workflow

```text
Domain Controller Logs
        ↓
SIEM Correlation
        ↓
Privilege Escalation Alert
        ↓
SOC Investigation
```

---

# Incident Scenario

## Observed Activity

- User added to Domain Admins group
- Multiple failed login attempts detected

---

## Why is This Suspicious?

This activity may indicate:

- Credential compromise
- Privilege escalation attempt
- Unauthorized administrative access
- Potential insider threat

Attackers often attempt multiple logins before gaining access and escalating privileges.

---

# Response & Mitigation Strategies

## Immediate Response

- Disable compromised accounts
- Remove unauthorized privileges
- Block suspicious IP addresses
- Terminate suspicious sessions

---

## Investigation

- Review authentication logs
- Analyze group membership changes
- Investigate privileged activity
- Check endpoint behavior

---

## Containment

- Restrict unauthorized access
- Prevent lateral movement
- Monitor privileged accounts
- Isolate affected systems

---

## Recovery

- Reset passwords
- Revoke compromised sessions
- Restore normal permissions
- Validate system integrity

---

## Prevention

- Enable Multi-Factor Authentication (MFA)
- Monitor privileged accounts
- Apply least privilege access
- Improve SIEM correlation rules
- Conduct security awareness training

---

# Key Takeaway

Active Directory security is critical because AD controls authentication, authorization, and administrative access across enterprise environments.

SOC teams use SIEM monitoring, log analysis, correlation rules, and threat detection techniques to identify suspicious authentication activity, privilege escalation attempts, and account compromise attacks before they lead to full domain compromise.

# Author
Adithya Raj K R
