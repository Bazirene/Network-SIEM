# 02 - Ransomware Response

This project documents the incident response process for a **ransomware attack** at TechCrush Technologies Ltd.

The playbook focuses on detecting ransomware activity, identifying the initial infected endpoint, containing the malware before further encryption occurs, removing the threat, restoring systems from verified backups, and completing a Post-Incident Review.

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

To establish a structured response process for ransomware incidents that minimizes system damage, prevents further file encryption, protects backups, and restores affected systems safely.

## Objectives

* Detect ransomware activity as early as possible.
* Identify the initial infected endpoint.
* Determine the scope of the ransomware infection.
* Isolate infected systems.
* Prevent further file encryption.
* Terminate compromised VPN sessions.
* Protect network storage and backup infrastructure.
* Remove ransomware persistence.
* Re-image affected systems.
* Restore clean data from verified offline backups.
* Monitor restored systems.
* Document lessons learned through a Post-Incident Review.

# Incident Scenario

The ransomware scenario begins when malware executes on an endpoint and starts automatically rewriting and encrypting files.

The documented timeline is:

```text
00:00  Malware executes
00:02  EDR detects automated file rewrites
00:05  Systems freeze and ransom notes appear
```

The initial incident trigger is a **high-severity EDR alert**.

# Attack Scenario

```text
Attacker / Malware
       |
       v
Compromised Endpoint
       |
       v
Malware Executes
       |
       v
Automated File Rewrites
       |
       v
File Encryption
       |
       +--------------------+
       |                    |
       v                    v
Ransom Notes         Network Directories
                            |
                            v
                    Potential Encryption
```

# Incident Indicators

| Indicator               | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| EDR alert               | High-severity endpoint detection                             |
| Automated file rewrites | Large-scale file modification activity                       |
| File encryption         | Files become inaccessible due to ransomware                  |
| Ransom notes            | Ransomware notification appears on affected systems          |
| System freezing         | Affected systems become unavailable                          |
| Network activity        | Potential ransomware propagation through connected resources |
| External staging        | Firewall logs may reveal external data-staging activity      |

# Incident Response Lifecycle

The ransomware response follows the incident-management lifecycle defined in the organization's Incident Response Playbook.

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

The incident is detected through endpoint security monitoring.

The primary trigger is a:

```text
High-Severity EDR Alert
```

The alert indicates automated file-rewrite activity consistent with ransomware behavior.

## Initial Investigation

The SOC Analyst:

1. Accesses the EDR panel.
2. Identifies the IP address of the initial infected endpoint.
3. Establishes the likely **Patient Zero** host.

The Technical Lead:

1. Reviews firewall logs.
2. Searches for suspicious external connections.
3. Identifies potential external data-staging areas.

The Network Team:

1. Reviews network segmentation.
2. Verifies separation between corporate IT and operational segments.

# Detection Workflow

```text
High-Severity EDR Alert
          |
          v
      SOC Analyst
          |
          v
     EDR Investigation
          |
          v
Identify Patient Zero
          |
          v
    Firewall Log Review
          |
          v
Identify External
Data-Staging Areas
          |
          v
Review Network Segmentation
```

# Triage

The triage process determines:

* Which endpoint was initially infected.
* Whether ransomware encryption is actively occurring.
* Whether the malware has reached network resources.
* Whether external data staging has occurred.
* Whether other network segments are exposed.

# Triage Verdict

The documented triage conclusion confirms **active ransomware encryption spreading across local network directories**.

This requires immediate containment.

# 02 - Containment

The primary containment objective is to stop ransomware encryption and prevent further propagation.

## Containment Actions

The playbook identifies the following actions:

* Isolate the infected endpoint through EDR.
* Terminate active VPN tunnels.
* Disconnect core shared network storage.
* Disconnect backup directory arrays.

# Containment Workflow

```text
Infected Endpoint
       |
       v
EDR Isolation
       |
       v
Terminate VPN Tunnels
       |
       v
Disconnect Network Storage
       |
       v
Disconnect Backup Arrays
       |
       v
Stop Further Encryption
```

# Endpoint Isolation

The infected endpoint is isolated using EDR.

The purpose is to:

* Prevent further network communication.
* Stop ransomware propagation.
* Prevent the endpoint from accessing additional network resources.
* Contain the initial infection.

# VPN Containment

Active VPN tunnels are terminated to prevent compromised remote access sessions from providing additional connectivity into the environment.

```text
Compromised VPN Session
          |
          v
Terminate VPN Tunnel
          |
          v
Remove Remote Connectivity
```

# Network Storage Protection

Core shared network storage and backup directory arrays are disconnected during containment.

The objective is to prevent ransomware from continuing to encrypt shared files and backup resources.

# Containment Verdict

The containment stage is considered successful when:

* The infected endpoint is isolated.
* Active VPN tunnels are terminated.
* Shared network storage is disconnected.
* Backup directories are protected.
* Further ransomware encryption is stopped.

# 03 - Eradication

Eradication focuses on removing the ransomware and its persistence mechanisms from affected systems.

## Eradication Actions

The playbook identifies:

* Full wiping of infected endpoint hard drives.
* Rotation of domain administrative cryptographic master keys.
* Removal of ransomware-related persistence.

# Eradication Workflow

```text
Contained Systems
       |
       v
Identify Infected Systems
       |
       v
Wipe Infected Endpoint
       |
       v
Remove Ransomware
       |
       v
Rotate Administrative
Cryptographic Master Keys
       |
       v
Verify No Persistence
```

# Endpoint Wiping

Infected endpoint hard drives are fully wiped as part of the eradication process.

This removes the compromised operating-system environment and associated ransomware artifacts.

# Cryptographic Key Rotation

Domain administrative cryptographic master keys are rotated following the incident.

The objective is to prevent compromised administrative cryptographic material from remaining trusted after the attack.

# Eradication Verdict

Eradication is complete when:

* Ransomware has been removed from affected systems.
* Compromised endpoint environments have been wiped.
* Administrative cryptographic master keys have been rotated.
* Ransomware persistence has been removed.

# 04 - Recovery

Recovery restores affected systems and data to a verified clean state.

## Recovery Actions

The playbook identifies the following recovery activities:

* Re-image affected endpoint operating systems.
* Restore clean project files from verified offline backups.
* Verify restored systems.
* Complete required notifications.
* Initiate the formal Post-Incident Review.

# Recovery Workflow

```text
Eradication Complete
        |
        v
Re-image Affected Systems
        |
        v
Verify Clean Systems
        |
        v
Restore From Verified
Offline Backups
        |
        v
Validate Restored Data
        |
        v
Restore Operations
        |
        v
Post-Incident Review
```

# System Re-Imaging

Affected endpoint operating systems are re-imaged after eradication.

The objective is to ensure that systems are rebuilt from a clean state rather than continuing to operate from a compromised environment.

# Backup Recovery

Clean project files are restored from **verified offline backups**.

Offline backups provide a recovery source that is separated from the ransomware-affected production environment.

# Recovery Verification

Before systems return to normal operations:

* Restored systems should be verified as clean.
* Restored project files should be validated.
* Network connectivity should be restored in a controlled manner.
* Monitoring should remain active.

# Notifications

The playbook identifies required notifications to:

* Law enforcement.
* Relevant regulators.

These notifications form part of the recovery and incident-closure process.

# Recovery Verdict

The final recovery status is:

```text
Clean
   |
   v
Verified
   |
   v
Operational
```

# Incident Response Roles

## SOC Analyst

The SOC Analyst is responsible for:

* Monitoring EDR alerts.
* Identifying the initial infected endpoint.
* Investigating endpoint activity.
* Supporting incident triage.
* Monitoring for additional compromised systems.

## Technical Lead

The Technical Lead is responsible for:

* Reviewing firewall logs.
* Investigating external connections.
* Identifying potential data-staging areas.
* Supporting technical containment.
* Coordinating eradication activities.

## Network Team

The Network Team is responsible for:

* Reviewing network segmentation.
* Supporting network isolation.
* Disconnecting affected network resources.
* Terminating relevant VPN connectivity.
* Supporting restoration of network services.

## Incident Commander

The Incident Commander coordinates the overall incident response.

Responsibilities include:

* Coordinating containment decisions.
* Approving major operational actions.
* Coordinating recovery.
* Managing communication.
* Initiating the Post-Incident Review.

# Communication Strategy

## Internal Communication

Internal communication should provide relevant teams with information about:

* Affected systems.
* Network isolation.
* Offline services.
* Recovery progress.
* Required operational changes.

Department leads should be informed about affected or offline systems.

Where normal systems are unavailable, secondary communication methods may be required.

## External Communication

External communication may include coordination with:

* Law-enforcement agencies.
* Relevant regulators.

Communication should follow organizational and legal requirements.

# Ransomware Response Metrics

The incident-response playbook identifies specific metrics for ransomware incidents.

## Time to Contain

**Target:** VPN account closure within 15 minutes.

The objective is to rapidly terminate potentially compromised remote access.

## Time to Recover

The recovery timeline measures how quickly affected systems can be safely restored.

## Data Exfiltration

The response records the volume of data that may have been exfiltrated during the incident.

# Metrics Summary

| Metric                | Target / Measurement                  |
| --------------------- | ------------------------------------- |
| Time to Contain (TTC) | VPN account closure within 15 minutes |
| Time to Recover (TTR) | Safe system-recovery timeline         |
| Data Exfiltration     | Volume of data exfiltrated            |

# Ransomware Response Checklist

## Detection

* [ ] High-severity EDR alert received.
* [ ] Automated file-rewrite activity identified.
* [ ] Patient Zero identified.
* [ ] Firewall logs reviewed.
* [ ] External data-staging areas investigated.
* [ ] Network segmentation reviewed.
* [ ] Incident scope established.

## Containment

* [ ] Infected endpoint isolated.
* [ ] Active VPN tunnels terminated.
* [ ] Shared network storage disconnected.
* [ ] Backup directory arrays disconnected.
* [ ] Further file encryption stopped.
* [ ] Additional network propagation prevented.

## Eradication

* [ ] Infected endpoint identified.
* [ ] Infected endpoint wiped.
* [ ] Ransomware persistence removed.
* [ ] Administrative cryptographic master keys rotated.
* [ ] Eradication verified.

## Recovery

* [ ] Affected systems re-imaged.
* [ ] Offline backups verified.
* [ ] Clean project files restored.
* [ ] Restored systems validated.
* [ ] Required notifications completed.
* [ ] Operations restored.
* [ ] Post-Incident Review initiated.

## Post-Incident

* [ ] TTD/TTC/TTR recorded.
* [ ] Data-exfiltration volume documented.
* [ ] Root cause reviewed.
* [ ] Response gaps documented.
* [ ] Corrective actions identified.
* [ ] Post-Incident Review completed.
* [ ] Incident-response playbook updated.

# Incident Response Flow

```text
+-----------------------------+
|       Ransomware Alert      |
|                             |
|    High-Severity EDR        |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Detection & Triage      |
|                             |
| Identify Patient Zero       |
| Review Firewall Logs        |
| Check Network Segmentation  |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Containment          |
|                             |
| Isolate Endpoint            |
| Terminate VPN Tunnels       |
| Disconnect Storage           |
| Protect Backups              |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Eradication          |
|                             |
| Wipe Infected Systems       |
| Remove Persistence          |
| Rotate Admin Crypto Keys    |
+--------------+--------------+
               |
               v
+-----------------------------+
|          Recovery           |
|                             |
| Re-image Systems            |
| Restore Offline Backups     |
| Validate Systems            |
+--------------+--------------+
               |
               v
+-----------------------------+
|   Post-Incident Review      |
+-----------------------------+
```

# Security Controls Demonstrated

| Security Control           | Purpose                                                   |
| -------------------------- | --------------------------------------------------------- |
| EDR                        | Detect ransomware behavior and isolate infected endpoints |
| Firewall Logs              | Investigate suspicious network activity                   |
| Network Segmentation       | Limit ransomware movement between environments            |
| VPN Controls               | Terminate potentially compromised remote sessions         |
| Network Storage Isolation  | Prevent encryption of shared resources                    |
| Offline Backups            | Provide a clean recovery source                           |
| System Re-Imaging          | Restore affected endpoints to a clean state               |
| Cryptographic Key Rotation | Remove trust from compromised administrative keys         |
| Post-Incident Review       | Identify improvements after the incident                  |

# Key Security Lessons

## Early Detection Is Critical

Rapid detection of automated file rewriting can provide the response team with an opportunity to contain ransomware before it spreads further.

## Isolate Patient Zero

Identifying and isolating the initial infected endpoint is an important containment step.

## Protect Backups

Backup infrastructure should be protected from ransomware so that clean recovery sources remain available.

## Terminate Remote Access

Compromised VPN sessions can provide additional connectivity to internal environments and should be terminated during containment.

## Network Segmentation Limits Impact

Separating network environments can reduce the ability of ransomware to move between different operational areas.

## Offline Backups Support Recovery

Verified offline backups provide a clean recovery source after production systems have been compromised.

## Recovery Must Be Verified

Systems should be re-imaged and restored from trusted sources before returning to normal operation.

# Evidence Structure

The repository can organize supporting evidence as follows:

```text
02-ransomware-response/
|
+-- README.md
|
+-- evidence/
    |
    +-- edr-alerts/
    +-- patient-zero/
    +-- firewall-logs/
    +-- containment/
    +-- eradication/
    +-- recovery/
    +-- offline-backups/
    +-- post-incident-review/
```

# Project Outcome

The ransomware-response playbook establishes a structured process for responding to active ransomware encryption.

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
Post-Incident Review
```

The intended outcome is to:

* Stop further encryption.
* Isolate infected systems.
* Protect network storage and backups.
* Remove ransomware.
* Restore clean systems and data.
* Resume operations safely.
* Capture lessons learned.

# Conclusion

The **Ransomware Response** project provides TechCrush with a structured operational procedure for responding to a ransomware attack.

The response begins with EDR-based detection and identification of the initial infected endpoint. The technical team then investigates firewall activity and network segmentation to determine the scope of the incident.

Containment focuses on isolating the infected endpoint, terminating VPN tunnels, and disconnecting shared storage and backup resources. Eradication involves wiping infected systems, removing ransomware persistence, and rotating administrative cryptographic master keys.

Recovery involves re-imaging affected systems and restoring clean project files from verified offline backups. Required notifications are completed before the incident proceeds to formal Post-Incident Review.

The overall process is designed to minimize ransomware impact, protect recovery resources, restore operations safely, and improve future incident-response capabilities.

# References

* TechCrush Incident Response Playbook.
* NIST SP 800-61 Rev. 2 — Computer Security Incident Handling Guide.
* Federal Bureau of Investigation (FBI) / CISA Joint Technical Advisory — DarkSide Ransomware Tactics.

# Related Tasks

* [../README.md](../README.md) — Incident Response module overview
* [../01-phishing-social-engineering/](../01-phishing-social-engineering/) — Phishing and Social Engineering
* [../03-ddos-response/](../03-ddos-response/) — DDoS Response
* [../04-incident-response-roles/](../04-incident-response-roles/) — Incident Response Roles
* [../05-incident-response-metrics/](../05-incident-response-metrics/) — Incident Response Metrics
* [../06-post-incident-review/](../06-post-incident-review/) — Post-Incident Review
* [../../01-network-security/](../../01-network-security/) — Network Security

---

**Project:** TechCrush Cybersecurity Capstone Project
**Module:** 02 — Incident Response
**Task:** 02 — Ransomware Response
**Incident Type:** Ransomware Attack
**Primary Response Functions:** Detection, Containment, Eradication, Recovery, Post-Incident Review
