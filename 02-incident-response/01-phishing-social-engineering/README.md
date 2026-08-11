# 01 - Phishing and Social Engineering

This project documents the incident response process for phishing and social engineering attacks at TechCrush Technologies Ltd.

The playbook focuses on attacks involving fake emails, malicious links, helpdesk impersonation, MFA push attacks, and other techniques designed to steal employee credentials or gain unauthorized access to internal systems.

The response process follows the organization's standardized incident-response lifecycle:

```text
Preparation
     |
     v
Detection & Analysis
     |
     v
Containment
     |
     v
Eradication
     |
     v
Recovery
     |
     v
Post-Incident Review
```

# Project Objective

## Aim

To establish a structured response process for phishing and social engineering incidents that minimizes credential compromise, unauthorized access, and further attacker activity.

## Objectives

* Detect suspicious phishing and social engineering activity.
* Identify compromised users and accounts.
* Investigate authentication and access logs.
* Terminate active attacker sessions.
* Restrict compromised accounts and administrative access.
* Revoke compromised credentials and API tokens.
* Remove malicious emails and links.
* Restore affected user accounts securely.
* Monitor affected accounts after recovery.
* Document lessons learned through a Post-Incident Review.

# Incident Scenario

The phishing and social engineering scenario involves an attacker targeting TechCrush employees through social engineering techniques.

The documented indicators include:

* Suspicious helpdesk calls.
* Helpdesk voice spoofing.
* MFA push-notification floods.
* Unauthorized account access.
* Access to internal administrative tools.
* Compromised user credentials.

The incident is initially identified when employees report suspicious helpdesk calls and repeated MFA prompts to the security portal.

# Attack Scenario

```text
Attacker
   |
   +-- Fake Helpdesk Calls
   |
   +-- Voice Spoofing
   |
   +-- MFA Push Flood
           |
           v
      Target Employee
           |
           v
    Credential / Session
       Compromise
           |
           v
   Unauthorized Access
           |
           v
 Internal Administrative
        Tools
```

# Incident Indicators

| Indicator                 | Description                                          |
| ------------------------- | ---------------------------------------------------- |
| Suspicious helpdesk calls | Employees report unusual support calls               |
| Voice spoofing            | Attacker impersonates legitimate helpdesk personnel  |
| MFA push floods           | Multiple unexpected MFA authentication requests      |
| Rogue IP address          | Suspicious source address identified in access logs  |
| Account misuse            | Compromised accounts used for unauthorized access    |
| Administrative access     | Unauthorized access to internal administrative tools |

# Incident Response Lifecycle

The response follows the incident-management lifecycle defined in the organization's Incident Response Playbook.

```text
Detection
    |
    v
Analysis
    |
    v
Containment
    |
    v
Eradication
    |
    v
Recovery
    |
    v
Post-Incident Review
```

# 01 - Detection and Analysis

## Incident Detection

The incident begins when employees report:

* Suspicious helpdesk calls.
* Unexpected MFA requests.
* Possible account compromise.

These reports are submitted through the security portal.

## Initial SOC Response

The SOC Analyst:

1. Acknowledges the security alerts.
2. Changes the incident status to `Active Critical Investigation`.
3. Audits Identity Access Logs.
4. Investigates the affected accounts.
5. Identifies the rogue IP address.
6. Reviews the access footprint.
7. Determines which accounts accessed internal administrative tools.

# Detection Workflow

```text
Employee Reports Suspicious Activity
              |
              v
       Security Portal
              |
              v
          SOC Alert
              |
              v
     Active Critical
       Investigation
              |
              v
     Identity Log Review
              |
              v
     Rogue IP Identified
              |
              v
      Account Footprint
         Identified
```

# Triage Verdict

The documented triage conclusion is that an active identity-theft session was bypassing standard security layers.

This establishes the incident as a confirmed security event requiring immediate containment.

# 02 - Containment

The containment objective is to stop the attacker's active access and prevent further movement within the TechCrush environment.

## Containment Actions

The response includes:

* Terminating active web sessions for compromised accounts.
* Temporarily restricting access to administrative management consoles.
* Applying conditional-access rules.
* Blocking the attacker's source IP range.

# Containment Workflow

```text
Compromised Accounts
        |
        v
Terminate Active Sessions
        |
        v
Restrict Administrative
Management Consoles
        |
        v
Apply Conditional Access
        |
        v
Block Attacker IP Range
        |
        v
Attacker Session Terminated
```

# Containment Verdict

The containment stage is considered successful when:

* The attacker session has been terminated.
* Compromised access has been restricted.
* Administrative access is protected.
* The attacker can no longer continue lateral movement within the TechCrush environment.

# 03 - Eradication

Eradication removes the attacker's remaining access mechanisms and malicious artifacts.

## Eradication Actions

The playbook identifies the following actions:

* Revoke compromised master API tokens.
* Revoke compromised credentials.
* Purge malicious links and emails from the central corporate mail server.
* Scan affected user profiles for attacker-created backdoors.

# Eradication Workflow

```text
Compromised Credentials
          |
          v
   Revoke Credentials
          |
          v
 Revoke Master API Tokens
          |
          v
 Remove Malicious Emails
     and Links
          |
          v
 Scan Affected Profiles
          |
          v
 Remove Backdoors
```

# Eradication Verdict

The eradication stage is complete when malicious access paths have been removed and the affected environment has been sanitized.

# 04 - Recovery

Recovery restores affected users and systems to a secure operating state.

## Recovery Actions

The playbook identifies:

* Global password resets.
* MFA resets for affected profiles.
* High-alert monitoring.
* Post-Incident Review initiation.

# Recovery Workflow

```text
Eradication Complete
        |
        v
Global Password Reset
        |
        v
MFA Reset for Affected
Profiles
        |
        v
High-Alert Monitoring
        |
        v
Post-Incident Review
```

# Monitoring Period

Affected accounts are placed under high-alert monitoring for **48 hours** following recovery.

The purpose is to identify any continued suspicious activity after credentials and MFA settings have been reset.

# Recovery Verdict

The recovery stage is considered complete when affected accounts have been reset, MFA has been restored, and monitoring confirms that the environment has returned to its standard operating baseline.

# Incident Response Roles

## SOC Analyst

The SOC Analyst is responsible for:

* Receiving and acknowledging alerts.
* Auditing Identity Access Logs.
* Investigating suspicious authentication activity.
* Identifying rogue IP addresses.
* Mapping attacker access footprints.
* Identifying compromised accounts.

## IT / System Administration

IT and system-administration personnel support:

* Credential revocation.
* Account restrictions.
* API-token revocation.
* Administrative access restrictions.
* Account recovery.

## Incident Commander

The Incident Commander coordinates the overall response and authorizes high-impact containment and recovery decisions.

# Communication Strategy

## Internal Communication

Internal communications should provide urgent warnings to affected employees and relevant teams.

The objective is to:

* Alert employees to the phishing and social-engineering campaign.
* Prevent additional users from responding to malicious requests.
* Communicate required security actions.
* Coordinate the response between security and IT teams.

## External Communication

Where required:

* Legal reviews privacy requirements.
* Regulatory agencies may be notified.

External communication should be coordinated through the appropriate organizational channels.

# Response Metrics

The incident-response playbook defines specific metrics for phishing incidents.

## Time to Detect

**Target:** Immediate reporting at first contact.

The goal is to minimize the time between the initial phishing or social-engineering attempt and security-team awareness.

## Time to Contain

**Target:** Platform restrictions under 2 hours.

The objective is to restrict compromised access and prevent continued attacker activity as quickly as possible.

## Hijacked Endpoints

The total number of hijacked endpoints is recorded as an additional incident metric.

# Metrics Summary

| Metric                | Target / Measurement                 |
| --------------------- | ------------------------------------ |
| Time to Detect (TTD)  | Immediate reporting at first contact |
| Time to Contain (TTC) | Platform restrictions under 2 hours  |
| Hijacked Endpoints    | Total number                         |

# Incident Response Checklist

## Detection

* [ ] Employee reports suspicious activity.
* [ ] Security alert acknowledged.
* [ ] Incident status changed to active investigation.
* [ ] Identity Access Logs reviewed.
* [ ] Rogue IP address identified.
* [ ] Compromised accounts identified.
* [ ] Unauthorized administrative access investigated.

## Containment

* [ ] Active sessions terminated.
* [ ] Compromised accounts restricted.
* [ ] Administrative consoles restricted.
* [ ] Conditional-access rules applied.
* [ ] Attacker source IP range blocked.
* [ ] Lateral movement stopped.

## Eradication

* [ ] Compromised credentials revoked.
* [ ] Master API tokens revoked.
* [ ] Malicious emails removed.
* [ ] Malicious links removed.
* [ ] Affected profiles scanned.
* [ ] Attacker-created backdoors removed.

## Recovery

* [ ] Global password reset completed.
* [ ] MFA reset for affected profiles.
* [ ] Affected accounts restored.
* [ ] High-alert monitoring enabled.
* [ ] 48-hour monitoring period completed.
* [ ] Environment returned to standard operating baseline.

## Post-Incident

* [ ] Incident metrics recorded.
* [ ] Root cause reviewed.
* [ ] Response delays documented.
* [ ] Detection gaps identified.
* [ ] Corrective actions defined.
* [ ] Post-Incident Review completed.
* [ ] Incident-response playbook updated.

# Incident Response Flow

```text
+-----------------------------+
|   Suspicious Activity       |
|   Reported by Employees     |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Detection & Triage      |
|                             |
| Identity Access Logs        |
| Rogue IP Identification     |
| Account Access Analysis     |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Containment          |
|                             |
| Kill Sessions               |
| Restrict Access             |
| Block Source IP             |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Eradication          |
|                             |
| Revoke Credentials          |
| Revoke API Tokens           |
| Remove Malicious Content    |
| Scan User Profiles          |
+--------------+--------------+
               |
               v
+-----------------------------+
|          Recovery           |
|                             |
| Password Reset              |
| MFA Reset                   |
| 48-Hour Monitoring          |
+--------------+--------------+
               |
               v
+-----------------------------+
|   Post-Incident Review      |
+-----------------------------+
```

# Security Controls Demonstrated

| Security Control        | Purpose                                              |
| ----------------------- | ---------------------------------------------------- |
| Identity Access Logging | Investigate suspicious authentication activity       |
| MFA                     | Protect accounts against unauthorized authentication |
| Conditional Access      | Restrict suspicious account activity                 |
| Session Termination     | Remove active attacker sessions                      |
| Credential Revocation   | Prevent continued use of compromised credentials     |
| API Token Revocation    | Remove unauthorized programmatic access              |
| Email Purging           | Remove malicious links and messages                  |
| Profile Scanning        | Detect attacker-created persistence                  |
| High-Alert Monitoring   | Detect continued suspicious activity                 |

# Key Security Lessons

## Verify Helpdesk Requests

Employees should be cautious when receiving unexpected requests from individuals claiming to represent the helpdesk or IT team.

## Treat Unexpected MFA Requests as Suspicious

Repeated or unexpected MFA prompts can indicate an attempted account takeover.

## Monitor Identity Access Logs

Authentication and access logs provide important evidence for identifying compromised accounts and attacker access paths.

## Terminate Active Sessions

When an account is confirmed as compromised, active sessions should be terminated to prevent continued unauthorized access.

## Revoke Compromised Credentials

Changing passwords alone may not be sufficient when API tokens or other credentials have also been compromised.

## Monitor After Recovery

Account recovery should be followed by increased monitoring to identify continued attacker activity.

# Evidence Structure

The repository can organize supporting evidence as follows:

```text
01-phishing-social-engineering/
|
+-- README.md
|
+-- evidence/
    |
    +-- suspicious-alerts/
    +-- identity-access-logs/
    +-- containment/
    +-- credential-revocation/
    +-- recovery/
    +-- post-incident-review/
```

# Project Outcome

The phishing and social-engineering playbook establishes a structured process for responding to identity-focused attacks.

The response progresses from:

```text
Detection
    |
    v
Triage
    |
    v
Containment
    |
    v
Eradication
    |
    v
Recovery
    |
    v
Monitoring
    |
    v
Post-Incident Review
```

The intended outcome is to terminate attacker access, remove compromised credentials and malicious artifacts, restore affected accounts, and prevent recurrence through lessons learned and corrective actions.

# Conclusion

The **Phishing and Social Engineering Incident Response** project provides TechCrush with a structured operational procedure for responding to attacks involving impersonation, suspicious helpdesk calls, MFA abuse, and compromised credentials.

The response focuses on rapid identification of affected accounts, investigation of access logs, termination of attacker sessions, restriction of administrative access, credential and token revocation, removal of malicious content, secure account recovery, and enhanced monitoring.

The process concludes with a formal Post-Incident Review to identify root causes, response gaps, and corrective actions.

# References

* TechCrush Incident Response Playbook.
* NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide.

# Related Tasks

* [../README.md](../README.md) — Incident Response module overview
* [../02-ransomware-response/](../02-ransomware-response/) — Ransomware Response
* [../03-ddos-response/](../03-ddos-response/) — DDoS Response
* [../04-incident-response-roles/](../04-incident-response-roles/) — Incident Response Roles
* [../05-incident-response-metrics/](../05-incident-response-metrics/) — Incident Response Metrics
* [../06-post-incident-review/](../06-post-incident-review/) — Post-Incident Review
* [../../01-network-security/](../../01-network-security/) — Network Security

---

**Project:** TechCrush Cybersecurity Capstone Project
**Module:** 02 — Incident Response
**Task:** 01 — Phishing & Social Engineering
**Incident Type:** Identity Theft / Social Engineering
**Primary Response Functions:** Detection, Containment, Eradication, Recovery, Monitoring, Post-Incident Review
