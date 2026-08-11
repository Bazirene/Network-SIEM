# 02 - Incident Response

This project develops an operational **Incident Response Playbook** for TechCrush Technologies Ltd. The playbook provides a standardized framework for identifying, containing, eradicating, and recovering from critical cybersecurity incidents.

The project focuses on three major incident scenarios:

* Phishing and Social Engineering
* Ransomware Attack
* Distributed Denial of Service (DDoS)

It also defines incident-response roles and responsibilities, response metrics, communication strategies, and a post-incident review process.

# Project Objective

## Aim

To provide the TechCrush IT security team with a standardized, structured framework to manage and respond to active security threats.

## Objectives

The project aims to:

* Establish clear incident-response checklists.
* Assign concrete operational roles.
* Define communication rules.
* Minimize incident damage.
* Support swift recovery.
* Establish measurable response targets.
* Document lessons learned after incidents.

These objectives are explicitly defined in the Incident Response Playbook report.

# Project Structure

```text
02-incident-response/
│
├── README.md
│
├── 01-phishing-social-engineering/
├── 02-ransomware-response/
├── 03-ddos-response/
├── 04-incident-response-roles/
├── 05-incident-response-metrics/
└── 06-post-incident-review/
```

# Incident Response Lifecycle

The playbook aligns its incident workflows with the **NIST SP 800-61 Rev. 2** incident-management lifecycle.

```text
Preparation
     │
     ▼
Detection & Analysis
     │
     ▼
Containment
     │
     ▼
Eradication & Recovery
     │
     ▼
Post-Incident Activity
```

# Phase 1 — Preparation

Preparation establishes the controls and infrastructure required before an incident occurs.

The playbook identifies the following preparation activities:

* Security controls.
* Logging baselines.
* SIEM configuration.
* EDR configuration.
* Pre-authorized access frameworks.

```text
Preparation
     │
     ├── Security Controls
     ├── Logging Baseline
     ├── SIEM
     ├── EDR
     └── Pre-authorized Access
```

Preparation ensures that the organization is ready to detect and respond to security incidents.

# Phase 2 — Detection and Analysis

Detection and analysis focuses on identifying suspicious activity and determining whether an actual security incident has occurred.

The playbook identifies:

* Real-time alerting.
* Initial triage.
* Scope identification.
* Incident verification.

```text
Security Alert
      │
      ▼
Initial Triage
      │
      ▼
Scope Identification
      │
      ▼
Incident Verification
```

This phase provides the information required to determine the appropriate containment response.

# Phase 3 — Containment

Containment focuses on stopping the progression of the threat.

The playbook includes:

* Threat isolation.
* Host isolation.
* Network isolation.
* Revocation of compromised credentials.
* Termination of active sessions.
* Restriction of compromised access.

```text
Confirmed Incident
       │
       ▼
Contain Threat
       │
       ├── Host Isolation
       ├── Network Isolation
       ├── Session Termination
       └── Credential Revocation
```

The objective is to prevent further damage while the incident is investigated and eradicated.

# Phase 4 — Eradication and Recovery

Eradication removes the threat and its persistence mechanisms.

Recovery restores systems and services to a safe operational state.

The playbook identifies:

* Elimination of threat persistence.
* Re-imaging compromised systems.
* Restoration of operations.
* Restoration from verified offline backups.
* Credential and key rotation.

```text
Containment
     │
     ▼
Threat Eradication
     │
     ▼
System Recovery
     │
     ▼
Operational Baseline
```

The playbook combines eradication and recovery into a stage focused on removing the threat and safely restoring operations.

# Phase 5 — Post-Incident Activity

Post-incident activity focuses on understanding what happened and improving future response capability.

The playbook identifies:

* Root-cause analysis.
* Lessons-learned review.
* Playbook updates.
* Corrective actions.

```text
Incident Closed
      │
      ▼
Root-Cause Analysis
      │
      ▼
Lessons Learned
      │
      ▼
Corrective Actions
      │
      ▼
Update Playbook
```

The playbook requires a Post-Incident Review to capture lessons learned and improve future responses.

# Incident Response Strategy Matrix

The playbook contains three primary incident-response scenarios:

| Playbook   | Incident Type                        | Primary Threat                |
| ---------- | ------------------------------------ | ----------------------------- |
| Playbook A | Spear-Phishing & Social Engineering  | Credential and identity theft |
| Playbook B | Ransomware Attack                    | File/system encryption        |
| Playbook C | Distributed Denial of Service (DDoS) | Availability disruption       |

The three scenarios are explicitly identified in the project outline.

# 01 - Phishing and Social Engineering

## Scenario

The phishing and social-engineering scenario involves:

* Helpdesk voice spoofing.
* Suspicious helpdesk calls.
* MFA push-notification floods.
* Compromised user accounts.
* Unauthorized access to internal administrative tools.

The incident begins with an attacker targeting TechCrush users through a helpdesk voice-spoofing campaign.

## Detection

The incident trigger occurs when employees report suspicious helpdesk calls and MFA spam to the security portal.

The SOC Analyst:

1. Acknowledges the alerts.
2. Changes the incident status to **Active Critical Investigation**.
3. Audits Identity Access Logs.
4. Identifies the rogue IP address and access footprint.
5. Identifies accounts being used to access internal administrative tools.

The triage verdict confirms an active identity-theft session bypassing standard security layers.

## Containment

The containment process includes:

```text
Compromised Accounts
       │
       ▼
Kill Active Web Sessions
       │
       ▼
Restrict Administrative Consoles
       │
       ▼
Block Attacker Source IP Range
```

The playbook identifies the following containment actions:

* Kill all active web sessions for compromised accounts.
* Temporarily restrict access to administrative management consoles.
* Apply conditional-access rules to block the attacker's source IP range.

The containment verdict is that the attacker session is terminated and lateral movement inside TechCrush is halted.

## Eradication

The eradication stage includes:

* Revoking compromised master API tokens.
* Revoking compromised access credentials.
* Purging dangerous links and emails from the central corporate mail server.
* Scanning affected profiles for attacker-created backdoors.

The verdict is that malicious access paths have been removed and the compromised environment sanitized.

## Recovery

Recovery includes:

* Forced global password resets.
* MFA resets for affected profiles.
* High-alert monitoring for 48 hours.
* Post-Incident Review initiation.

The system is considered restored to its standard operating baseline after these activities.

# 02 - Ransomware Response

## Scenario

The ransomware scenario involves malware executing on an endpoint and beginning automated file encryption.

The incident timeline identifies:

```text
00:00  Malware executes
00:02  EDR detects automated file rewrites
00:05  Systems freeze and ransom notes appear
```

The incident trigger is a high-severity EDR alert.

## Detection and Triage

The SOC Analyst:

* Accesses the EDR panel.
* Identifies the IP address of the "Patient Zero" host.

The Technical Lead:

* Reviews firewall logs.
* Identifies external data-staging areas.

The Network Team:

* Verifies separation between corporate IT and operational segments.

The triage verdict confirms active ransomware encryption spreading across local network directories.

## Containment

The containment pipeline includes:

```text
Infected Endpoint
       │
       ▼
EDR Isolation
       │
       ▼
Terminate VPN Tunnels
       │
       ▼
Disconnect Network Storage
       │
       ▼
Stop Further Encryption
```

Specific containment actions include:

* Isolating the infected device through EDR.
* Terminating active VPN tunnels.
* Disconnecting core shared network storage and backup directory arrays.

The containment verdict is that the ransomware payload is isolated and further file encryption is blocked.

## Eradication

The playbook identifies:

* Full wiping of infected endpoint hard drives.
* Rotation of domain administrative cryptographic master keys.
* Removal of ransomware-related persistence.

The objective is to remove the ransomware from affected environments before recovery begins.

## Recovery

The recovery workflow includes:

* Re-imaging affected endpoint operating systems.
* Restoring clean project files from verified offline backups.
* Submitting required notifications to law enforcement and regulators.
* Launching the formal Post-Incident Review.

The final system status is described as clean, verified, and operational.

# 03 - DDoS Response

## Scenario

The DDoS scenario involves a large-scale traffic flood targeting TechCrush edge infrastructure.

The documented scenario includes:

* Extreme traffic spikes.
* Traffic exceeding normal network capacity.
* Application and load-balancer failures.
* High packet-per-second traffic over UDP port `11211`.
* A volumetric Memcached amplification attack.

The documented attack timeline is:

```text
00:00  Botnet launches amplification attack
00:01  Network capacity exceeds >100 Gbps
00:03  Web servers and load balancers exhaust resources
```

Automated availability monitoring systems generate text and email alerts.

## Detection and Triage

The Network Engineer:

* Opens NetFlow analysis tools.
* Inspects incoming traffic attributes.

The Analyst:

* Identifies malicious UDP port `11211` traffic.

The Incident Commander:

* Declares a Level 1 Network Outage emergency.

The triage verdict identifies a volumetric Memcached amplification attack saturating corporate network lines.

## Containment

The containment workflow uses:

```text
Incoming Traffic
       │
       ▼
BGP Route Change
       │
       ▼
Cloud Scrubbing Partner
       │
       ▼
Rate Limiting
       │
       ▼
Protected TechCrush Infrastructure
```

The documented actions are:

* Change BGP routing paths.
* Redirect inbound traffic to a third-party cloud scrubbing partner.
* Activate rate-limiting rules on local firewalls.

The containment verdict is that malicious traffic is redirected away from TechCrush edge infrastructure.

## Eradication

The eradication stage includes:

* Filtering malicious UDP/11211 packet streams.
* Passing clean, validated web requests back to TechCrush.
* Having the ISP drop malicious traffic at external internet-exchange boundaries.

The objective is to remove the attack traffic before it reaches internal processing layers.

## Recovery

Recovery includes:

* Gradually returning web-application nodes to load-balancer rotation.
* Publishing official updates to clients.
* Continuing monitoring for 24 hours.
* Initiating the mandatory Post-Incident Review.

The final system status is that web services are fully functional and accessible to users.

# Incident Response Roles

The playbook assigns responsibilities to key incident-response personnel.

## SOC Analyst

Responsibilities include:

* Auditing login logs.
* Tracing user-access footprints.
* Tracking attacker entry paths.
* Identifying data-staging areas.
* Monitoring traffic-volume metrics.
* Identifying traffic anomalies.

## IT / SysAdmin

Responsibilities include:

* Revoking tokens.
* Locking compromised accounts.
* Disconnecting storage arrays.
* Coordinating backups.
* Coordinating with Internet Service Providers.

## Incident Commander

Responsibilities include:

* Declaring emergency containment closures.
* Approving high-stakes network-segment shutdowns.
* Triggering third-party DDoS scrubbing services.

These role assignments are defined in the Incident Response Strategy Matrix.

# Communication Strategy

Communication is divided into internal and external channels.

## Phishing and Social Engineering

### Internal

* Publish urgent warnings through internal communication channels.

### External

* Legal reviews privacy requirements.
* Regulatory agencies may be notified where required.

## Ransomware

### Internal

* Inform department leads about offline servers.
* Use secondary communication methods where necessary.

### External

* Coordinate directly with local federal law-enforcement agencies.

## DDoS

### Internal

* Maintain automated operational-status alerts for core network teams.

### External

* Share public postmortem reviews to restore customer trust.

These communication strategies are documented in the project's Incident Response Strategy Matrix.

# Incident Response Metrics

The playbook establishes measurable response targets.

## Phishing Metrics

* **Time to Detect (TTD):** Immediate reporting at first contact.
* **Time to Contain (TTC):** Platform restrictions under 2 hours.
* **Total number of hijacked endpoints.**

## Ransomware Metrics

* **Time to Contain (TTC):** VPN account closure within 15 minutes.
* **Time to Recover (TTR):** Safe system-recovery timeline targets.
* **Volume of data exfiltrated.**

## DDoS Metrics

* **Time to Escalate (TTE):** Under 5 minutes from threshold breach.
* **Time to Contain (TTC):** Automated traffic redirection under 5 minutes.
* **Percentage of web-application availability.**

These metrics are defined in the playbook's response strategy matrix.

# Response Metrics Summary

| Incident   | Metric             | Target / Measurement                          |
| ---------- | ------------------ | --------------------------------------------- |
| Phishing   | TTD                | Immediate reporting at first contact          |
| Phishing   | TTC                | Platform restrictions under 2 hours           |
| Phishing   | Hijacked endpoints | Total number                                  |
| Ransomware | TTC                | VPN account closure within 15 minutes         |
| Ransomware | TTR                | Safe recovery timeline                        |
| Ransomware | Data exfiltration  | Volume of data                                |
| DDoS       | TTE                | Under 5 minutes                               |
| DDoS       | TTC                | Automated traffic redirection under 5 minutes |
| DDoS       | Availability       | Percentage of web application availability    |

# Operational Response Workflow

The playbook uses a consistent five-phase workflow for each incident:

```text
Phase 1
Occurrence & Initial Detection
        │
        ▼
Phase 2
Critical Entry & Log Triage
        │
        ▼
Phase 3
Containment Pipeline
        │
        ▼
Phase 4
Eradication & Sanitization
        │
        ▼
Phase 5
Recovery & Post-Incident Closure
```

This structure is used across the phishing, ransomware, and DDoS response workflows.

# Incident Response Comparison

| Category          | Phishing / Social Engineering                 | Ransomware                       | DDoS                        |
| ----------------- | --------------------------------------------- | -------------------------------- | --------------------------- |
| Primary Threat    | Identity theft                                | File encryption                  | Service disruption          |
| Key Detection     | Helpdesk reports, MFA floods                  | EDR alerts, ransom notes         | Traffic spikes              |
| Key Tool / Source | Identity Access Logs                          | EDR / Firewall Logs              | NetFlow                     |
| Main Containment  | Kill sessions and restrict access             | Isolate hosts and terminate VPNs | BGP diversion and scrubbing |
| Eradication       | Revoke credentials and remove malicious links | Wipe malware and rotate keys     | Filter malicious traffic    |
| Recovery          | Password/MFA reset                            | Re-image and restore backups     | Restore web nodes           |
| Monitoring        | 48 hours                                      | Verified recovery                | 24 hours                    |
| PIR               | Required                                      | Required                         | Required                    |

# Playbook Design

The report deliberately uses **text-based sketches and matrices** for its operational workflows.

The design emphasizes:

* High scannability.
* Direct readability.
* Zero-dependency formatting.
* Cross-platform compatibility.
* Clear step-by-step logic.

The report explains that the format is intended to remain usable during high-stress incidents, network outages, ransomware events, and command-line-only recovery situations.

# Text-Based Incident Workflow

The playbook's visual approach can be represented as:

```text
[ INCIDENT DETECTED ]
          │
          ▼
[ TRIAGE ]
          │
          ▼
[ CONTAINMENT ]
          │
          ▼
[ ERADICATION ]
          │
          ▼
[ RECOVERY ]
          │
          ▼
[ POST-INCIDENT REVIEW ]
          │
          ▼
[ PLAYBOOK UPDATE ]
```

This format allows an analyst to quickly identify the next required stage without relying on specialized visualization software.

# Post-Incident Review

The playbook includes a formal **Post-Incident Review (PIR)** process.

The PIR template is required to be completed by the Incident Commander within **5 business days** of closing an incident.

# Post-Incident Review Information

The review records:

```text
Incident Log ID:
Date & Time of Attack:
Incident Type:
Lead Incident Commander:
```

The incident type may be:

* Phishing.
* Ransomware.
* DDoS.

# Post-Incident Metrics

The PIR records:

```text
Actual Time to Detect (TTD):
Actual Time to Contain (TTC):
Actual Time to Recover (TTR):
Total Scope of Damaged Systems/Accounts:
```

These measurements allow the response team to compare actual performance against the established response targets.

# Lessons Learned

The Post-Incident Review asks:

1. What was the exact root cause of the initial perimeter security failure?
2. Did the response team experience structural or communication delays?
3. Which detection tools, SIEM rules, or logging policies failed to generate an early warning?
4. What additional technical controls or employee training should be implemented to prevent recurrence?

These questions are intended to identify weaknesses and improve future incident-response capability.

# Corrective Actions

The PIR records corrective actions using:

```text
Required Technical Update:
Assigned Team Member:
Mandatory Completion Date:
```

This creates an accountable mechanism for ensuring that identified weaknesses are addressed after an incident.

# Post-Incident Review Workflow

```text
Incident Closed
      │
      ▼
Complete PIR
      │
      ▼
Measure TTD / TTC / TTR
      │
      ▼
Identify Root Cause
      │
      ▼
Identify Detection or Communication Gaps
      │
      ▼
Define Corrective Actions
      │
      ▼
Assign Responsible Team Member
      │
      ▼
Set Completion Date
      │
      ▼
Update Incident Response Playbook
```

# Project Evidence

The repository can organize supporting documentation using:

```text
02-incident-response/
│
├── README.md
│
├── 01-phishing-social-engineering/
│   └── README.md
│
├── 02-ransomware-response/
│   └── README.md
│
├── 03-ddos-response/
│   └── README.md
│
├── 04-incident-response-roles/
│   └── README.md
│
├── 05-incident-response-metrics/
│   └── README.md
│
└── 06-post-incident-review/
    └── README.md
```

# Incident Response Checklist

## Preparation

* [ ] Security controls established.
* [ ] Logging baseline established.
* [ ] SIEM configured.
* [ ] EDR configured.
* [ ] Pre-authorized access frameworks established.

## Detection and Analysis

* [ ] Alert received.
* [ ] Initial triage completed.
* [ ] Incident scope identified.
* [ ] Incident verified.

## Containment

* [ ] Threat progression stopped.
* [ ] Compromised hosts isolated.
* [ ] Network access restricted where required.
* [ ] Compromised credentials revoked.

## Eradication and Recovery

* [ ] Threat persistence removed.
* [ ] Compromised systems re-imaged where required.
* [ ] Clean data restored.
* [ ] Operations safely restored.

## Post-Incident Activity

* [ ] Root cause identified.
* [ ] TTD/TTC/TTR recorded.
* [ ] Lessons learned documented.
* [ ] Corrective actions assigned.
* [ ] Playbook updated.

# Security Principles Demonstrated

The project demonstrates the importance of:

* Preparation before an incident occurs.
* Rapid detection and analysis.
* Controlled containment.
* Removal of attacker persistence.
* Safe recovery.
* Clear incident-response ownership.
* Measurable response targets.
* Structured communication.
* Post-incident learning.
* Continuous playbook improvement.

# Project Outcome

The Incident Response Playbook provides TechCrush with a structured approach for responding to three major cybersecurity threats:

```text
Phishing / Social Engineering
            │
            ├── Identity Protection
            │
Ransomware ──┼── System Protection
            │
DDoS ────────┴── Availability Protection
```

The playbook combines incident lifecycle management, operational workflows, role assignments, communication strategies, measurable response targets, and post-incident review.

The project's conclusion emphasizes that faster incident response depends heavily on security controls established before an attack occurs. It also highlights the importance of MFA, automated monitoring, pre-arranged mitigation capabilities, strong identity controls, clear leadership roles, and rapid containment.

# Conclusion

This project developed a standardized Incident Response Playbook for TechCrush Technologies Ltd.

The framework follows the NIST SP 800-61 Rev. 2 incident-management lifecycle:

```text
Preparation
     ↓
Detection & Analysis
     ↓
Containment
     ↓
Eradication & Recovery
     ↓
Post-Incident Activity
```

Three incident scenarios are addressed:

1. **Phishing & Social Engineering** — focused on identity theft, MFA abuse, compromised accounts, and malicious communication.
2. **Ransomware** — focused on widespread file encryption, endpoint isolation, malware eradication, and backup recovery.
3. **DDoS** — focused on traffic floods, network saturation, traffic diversion, scrubbing, and service recovery.

The playbook further establishes defined responsibilities, communication procedures, measurable response targets, and a formal Post-Incident Review process.

The overall objective is to minimize incident damage, accelerate response, restore operations safely, and use lessons learned to strengthen future security controls.

# References

1. TechCrush Tutorial Videos and Documents — 2026.
2. NIST Computer Security Incident Handling Guide, Special Publication 800-61 Revision 2.
3. New York State Department of Financial Services (NYDFS) Investigation Report — The 2020 Twitter Security Incident.
4. Federal Bureau of Investigation (FBI) / CISA Joint Technical Advisory — DarkSide Ransomware Tactics.
5. Akamai Prolexic / Cloudflare Post-Incident Review — The 2018 Memcached DDoS Amplification Vector.

These references are listed in the Incident Response Playbook report.

# Related Tasks

* [`../README.md`](../README.md) — Cybersecurity Capstone overview
* [`../01-network-security/`](../01-network-security/) — Network Security
* [`01-phishing-social-engineering/`](01-phishing-social-engineering/) — Phishing & Social Engineering
* [`02-ransomware-response/`](02-ransomware-response/) — Ransomware Response
* [`03-ddos-response/`](03-ddos-response/) — DDoS Response
* [`04-incident-response-roles/`](04-incident-response-roles/) — Incident Response Roles
* [`05-incident-response-metrics/`](05-incident-response-metrics/) — Incident Response Metrics
* [`06-post-incident-review/`](06-post-incident-review/) — Post-Incident Review

---

**Project:** TechCrush Cybersecurity Capstone Project
**Module:** 02 — Incident Response
**Organization:** TechCrush Technologies Ltd.
**Framework:** NIST SP 800-61 Rev. 2
**Primary Scenarios:** Phishing & Social Engineering, Ransomware, DDoS
**Core Functions:** Detection, Containment, Eradication, Recovery, Post-Incident Review
