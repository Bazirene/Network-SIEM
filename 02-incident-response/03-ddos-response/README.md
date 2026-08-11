# 03 - DDoS Response

This project documents the incident response process for a **Distributed Denial of Service (DDoS) attack** at TechCrush Technologies Ltd.

The playbook focuses on detecting extreme traffic spikes, identifying malicious UDP/11211 traffic, redirecting traffic to a dedicated cloud scrubbing partner, filtering malicious traffic, restoring application availability, and monitoring the environment after recovery.

The response process follows the organization's standardized incident-response lifecycle based on the NIST SP 800-61 Rev. 2 incident-management lifecycle.

# Project Objective

## Aim

To provide TechCrush with a structured process for detecting, containing, mitigating, and recovering from a DDoS attack that threatens the availability of internet-facing services.

## Objectives

* Detect abnormal traffic spikes at the external network edge.
* Identify excessive packet-per-second traffic.
* Determine whether the traffic exceeds established network thresholds.
* Identify malicious UDP/11211 traffic.
* Declare the appropriate network emergency level.
* Redirect malicious traffic to a dedicated cloud scrubbing partner.
* Apply local firewall rate-limiting controls.
* Filter malicious traffic before it reaches internal processing layers.
* Restore healthy web application availability.
* Normalize edge packet-routing flows.
* Monitor network throughput after recovery.
* Complete a Post-Incident Review.

# Incident Scenario

The documented DDoS scenario involves a **botnet mass amplification attack** targeting TechCrush edge routers.

The attack causes:

* Extreme traffic spikes at external network edge locations.
* Network capacity to exceed normal operating thresholds.
* Excessive packet-per-second traffic across UDP port `11211`.
* Web servers and load balancers to exhaust resources.
* Applications to become unavailable.

The playbook identifies a single-location traffic threshold exceeding **100 Gbps** as a key detection condition.

# Attack Scenario

```text
Botnet Army
     |
     v
Mass Amplification Attack
     |
     v
TechCrush Edge Routers
     |
     v
Extreme Traffic Volume
     |
     +----------------------+
     |                      |
     v                      v
>100 Gbps Traffic     UDP/11211 Streams
     |                      |
     +----------+-----------+
                |
                v
       Network Resources
          Exhausted
                |
                v
     Web Applications Offline
```

# Incident Indicators

| Indicator             | Description                                                   |
| --------------------- | ------------------------------------------------------------- |
| Extreme traffic spike | Sudden increase in traffic at external network edge locations |
| >100 Gbps traffic     | Incoming traffic exceeds the documented threshold             |
| Excessive packets     | High packet-per-second volume                                 |
| UDP/11211 traffic     | Malicious traffic arriving across UDP port 11211              |
| Server exhaustion     | Web servers and load balancers exhaust available resources    |
| Application failure   | Internet-facing applications become unavailable               |
| Availability alerts   | Automated monitoring generates text and email alerts          |

The playbook specifically identifies extreme traffic spikes, excessive packet-per-second volume across UDP port `11211`, and failing application-layer servers and load balancers as DDoS indicators.

# Incident Response Lifecycle

The DDoS response follows these major phases:

```text
Detection & Analysis
        |
        v
Containment
        |
        v
Eradication & Sanitization
        |
        v
Recovery
        |
        v
Post-Incident Review
```

The broader incident-response methodology uses Preparation, Detection & Analysis, Containment, Eradication & Recovery, and Post-Incident Activity.

# 01 - Detection and Analysis

## Initial Detection

The DDoS attack begins with a botnet launching a mass amplification attack against TechCrush edge routers.

The documented timeline is:

```text
TIME 00:00
Botnet launches mass amplification attack
against TechCrush edge routers.

        |
        v

TIME 00:01
External network capacity exceeds
normal operating baseline (>100 Gbps).

        |
        v

TIME 00:03
Web servers and load balancers exhaust
resources and applications go offline.

        |
        v

INCIDENT TRIGGER
Automated availability monitoring systems
generate text and email alerts.
```

This timeline is defined in the DDoS operational response workflow.

# Detection Workflow

```text
Botnet Attack
      |
      v
External Traffic Spike
      |
      v
Traffic Exceeds 100 Gbps
      |
      v
Web Servers / Load Balancers
Exhaust Resources
      |
      v
Applications Go Offline
      |
      v
Automated Availability Alert
      |
      v
SOC Investigation
```

# Initial Triage

During triage, the SOC Analyst:

1. Reviews incoming traffic volume.
2. Identifies the traffic pattern.
3. Determines whether the traffic exceeds the documented threshold.
4. Identifies the specific attack type.
5. Investigates malicious UDP/11211 packet streams.

The Incident Commander then declares a **Level 1 Network Outage emergency event** when the documented attack condition is confirmed.

# Triage Verdict

The documented triage verdict is:

```text
Confirmed volumetric Memcached amplification attack
saturating corporate lines.
```

The attack is therefore treated as an active network availability emergency requiring immediate containment.

# 02 - Containment

The primary objective of containment is to prevent the malicious traffic from overwhelming TechCrush's edge infrastructure.

## Containment Actions

The playbook identifies the following actions:

* Change BGP routing paths.
* Divert raw inbound traffic streams.
* Redirect traffic to a third-party cloud scrubbing partner.
* Activate rate-limiting rules on local firewalls.
* Protect remaining network resources.

The playbook's strategy matrix identifies traffic redirection to a dedicated scrubbing partner via BGP routing as the primary containment action.

# Containment Workflow

```text
DDoS Traffic
     |
     v
TechCrush Edge Routers
     |
     v
Change BGP Routing Paths
     |
     v
Redirect Traffic
     |
     v
Third-Party Cloud Scrubbing
     |
     +----------------------+
     |                      |
     v                      v
Filter Traffic        Local Firewall
                      Rate Limiting
     |                      |
     +----------+-----------+
                |
                v
       Protect Remaining
        Infrastructure
```

# BGP Traffic Redirection

The Network Lead changes BGP routing paths to divert incoming traffic streams away from the affected TechCrush edge infrastructure.

The redirected traffic is then sent to the infrastructure of a third-party cloud scrubbing partner.

# Firewall Rate Limiting

The SysAdmin activates rate-limiting rules on local firewalls to protect remaining resources while traffic is being handled by the scrubbing infrastructure.

# Containment Verdict

The containment stage is considered successful when:

* Malicious traffic has been redirected away from TechCrush edge infrastructure.
* The cloud scrubbing partner is receiving the attack traffic.
* Local firewall rate limiting is active.
* Remaining resources are protected.

The documented containment verdict states that malicious traffic was successfully redirected away from TechCrush edge infrastructure.

# 03 - Eradication and Sanitization

The eradication stage focuses on removing malicious DDoS traffic before it reaches TechCrush's internal processing layers.

## Eradication Actions

The playbook identifies:

* Filtering malicious UDP/11211 packet streams at the cloud scrubbing tier.
* Passing clean and validated web traffic to TechCrush servers.
* Having the ISP drop malicious traffic at external internet-exchange boundaries.

# Eradication Workflow

```text
Incoming DDoS Traffic
        |
        v
Cloud Scrubbing Tier
        |
        v
Filter Malicious
UDP/11211 Streams
        |
        +----------------------+
        |                      |
        v                      v
Clean Traffic             Malicious Traffic
        |                      |
        v                      v
TechCrush Servers          ISP Drops Traffic
```

# Traffic Filtering

The cloud scrubbing tier filters malicious UDP/11211 packet streams.

Clean and validated web traffic requests are then safely passed back to TechCrush servers.

# ISP Filtering

The ISP drops malicious traffic at the outer internet-exchange boundaries.

This prevents the malicious traffic from reaching local internal processing layers.

# Eradication Verdict

The documented eradication verdict is:

```text
Flood traffic removed before reaching
local internal processing layers.
```

# 04 - Recovery

Recovery focuses on restoring web services and returning edge traffic flows to normal operation.

## Recovery Actions

The playbook identifies the following actions:

* Slowly bring web application nodes back into load-balancer rotation.
* Publish official updates through corporate communication channels.
* Continue monitoring for 24 hours.
* Confirm network throughput has stabilized.
* Initiate the Post-Incident Review.

# Recovery Workflow

```text
DDoS Traffic Controlled
        |
        v
Validate Web Traffic
        |
        v
Bring Web Application Nodes
Back Into Load-Balancer Rotation
        |
        v
Verify Application Availability
        |
        v
Normalize Edge Packet Routing
        |
        v
Monitor Network Throughput
For 24 Hours
        |
        v
Post-Incident Review
```

# Application Restoration

System engineers gradually bring web application nodes back into load-balancer rotation.

This controlled restoration helps ensure that the infrastructure can handle normal application traffic after the DDoS event.

# Network Recovery

The recovery stage includes:

* Verifying healthy application loads.
* Normalizing edge packet-routing flows.
* Confirming that network throughput has stabilized.

The strategy matrix identifies healthy application loads and normalized edge packet-routing flows as recovery outcomes.

# Monitoring Period

Monitoring continues for **24 hours** to confirm that network throughput has stabilized at normal levels.

# Recovery Verdict

The documented system status is:

```text
Web services are fully functional
and accessible to global users.
```

# Incident Response Roles

## SOC Analyst

The SOC Analyst is responsible for:

* Monitoring traffic-volume metrics.
* Detecting traffic anomalies.
* Investigating the nature of the DDoS traffic.
* Tracking attack indicators.
* Supporting incident triage.

The playbook assigns the SOC Analyst responsibility for monitoring volume metrics and traffic anomalies during DDoS incidents.

## IT / SysAdmin

The IT / SysAdmin team is responsible for:

* Coordinating with Internet Service Providers (ISPs).
* Applying local firewall controls.
* Supporting technical containment.
* Supporting traffic-management activities.

## Network Lead

The Network Lead is responsible for:

* Changing BGP routing paths.
* Diverting inbound traffic.
* Coordinating traffic redirection to the cloud scrubbing infrastructure.

The DDoS workflow specifically assigns the BGP traffic-redirection action to the Network Lead.

## Incident Commander

The Incident Commander is responsible for:

* Declaring the appropriate network emergency event.
* Triggering the third-party scrubbing partner service.
* Coordinating high-impact response decisions.
* Initiating the Post-Incident Review.

## PR Lead

The PR Lead is responsible for:

* Publishing official updates through corporate communication channels.
* Updating clients about service availability during recovery.

# Communication Strategy

## Internal Communication

The playbook requires automated operational status alerts for core network teams.

The objective is to keep network teams informed about:

* Network availability.
* DDoS mitigation status.
* Traffic conditions.
* Recovery progress.

## External Communication

The PR Lead publishes official updates through corporate communication channels to update clients.

The playbook also identifies public postmortem reviews as an external communication measure intended to help restore customer trust.

# Response Metrics

The DDoS response uses specific metrics to measure detection, escalation, containment, and service availability.

## Time to Escalate

**Target:** Under 5 minutes from threshold breach.

## Time to Contain

**Target:** Automated traffic redirection under 5 minutes.

## Web Application Availability

The percentage of web application availability is monitored as an additional response metric.

# Metrics Summary

| Metric                       | Target / Measurement                          |
| ---------------------------- | --------------------------------------------- |
| Time to Escalate (TTE)       | Under 5 minutes from threshold breach         |
| Time to Contain (TTC)        | Automated traffic redirection under 5 minutes |
| Web Application Availability | Percentage of web application availability    |

These DDoS-specific metrics are defined in the Incident Response Playbook.

# DDoS Response Checklist

## Detection

* [ ] Monitor external network-edge traffic.
* [ ] Identify extreme traffic spikes.
* [ ] Compare traffic against normal operating baselines.
* [ ] Confirm whether traffic exceeds 100 Gbps.
* [ ] Identify excessive packet-per-second traffic.
* [ ] Investigate UDP/11211 traffic.
* [ ] Confirm application and load-balancer availability.
* [ ] Review automated availability alerts.
* [ ] Identify the attack type.
* [ ] Declare the appropriate network emergency event.

## Containment

* [ ] Change BGP routing paths.
* [ ] Divert inbound traffic streams.
* [ ] Redirect traffic to the cloud scrubbing partner.
* [ ] Activate local firewall rate limiting.
* [ ] Protect remaining network resources.
* [ ] Confirm malicious traffic is no longer overwhelming TechCrush edge infrastructure.

## Eradication

* [ ] Filter malicious UDP/11211 streams.
* [ ] Validate clean web traffic.
* [ ] Pass clean traffic to TechCrush servers.
* [ ] Coordinate ISP filtering.
* [ ] Drop malicious traffic at external exchange boundaries.
* [ ] Confirm malicious traffic cannot reach local processing layers.

## Recovery

* [ ] Verify healthy web application loads.
* [ ] Slowly restore web application nodes.
* [ ] Return nodes to load-balancer rotation.
* [ ] Normalize edge packet-routing flows.
* [ ] Publish official service updates.
* [ ] Monitor network throughput for 24 hours.
* [ ] Confirm services are accessible to users.

## Post-Incident

* [ ] Record Time to Escalate.
* [ ] Record Time to Contain.
* [ ] Record web application availability.
* [ ] Review the root cause.
* [ ] Identify detection or response gaps.
* [ ] Document lessons learned.
* [ ] Complete the Post-Incident Review.
* [ ] Update the incident-response playbook where necessary.

# Incident Response Flow

```text
+-----------------------------+
|       DDoS Attack           |
|                             |
| Botnet Amplification        |
| Extreme Traffic Volume      |
+--------------+--------------+
               |
               v
+-----------------------------+
|     Detection & Triage      |
|                             |
| >100 Gbps Threshold         |
| UDP/11211 Traffic           |
| Application Failure         |
+--------------+--------------+
               |
               v
+-----------------------------+
|        Containment          |
|                             |
| Change BGP Routes           |
| Redirect Traffic            |
| Cloud Scrubbing              |
| Firewall Rate Limiting      |
+--------------+--------------+
               |
               v
+-----------------------------+
|    Eradication/Sanitization |
|                             |
| Filter UDP/11211            |
| Validate Clean Traffic      |
| ISP Traffic Filtering       |
+--------------+--------------+
               |
               v
+-----------------------------+
|          Recovery           |
|                             |
| Restore Web Nodes           |
| Normalize Routing           |
| Monitor for 24 Hours        |
+--------------+--------------+
               |
               v
+-----------------------------+
|   Post-Incident Review      |
+-----------------------------+
```

# Security Controls Demonstrated

| Security Control        | Purpose                                                        |
| ----------------------- | -------------------------------------------------------------- |
| Traffic Monitoring      | Detect abnormal traffic patterns                               |
| Network Baselines       | Identify traffic exceeding normal operating levels             |
| BGP Routing             | Redirect attack traffic away from affected infrastructure      |
| Cloud Scrubbing         | Filter malicious traffic before it reaches internal processing |
| Firewall Rate Limiting  | Protect remaining network resources                            |
| ISP Filtering           | Drop malicious traffic at external boundaries                  |
| Load Balancers          | Control application-node restoration                           |
| Availability Monitoring | Detect application outages                                     |
| Post-Incident Review    | Identify improvements following the attack                     |

# Key Security Lessons

## Monitor Traffic Baselines

Establishing normal network traffic baselines makes it easier to identify abnormal traffic spikes.

## Respond Quickly to Threshold Breaches

The playbook establishes a target of less than five minutes for escalation after a threshold breach.

## Use Traffic Diversion

BGP-based traffic redirection provides a mechanism for moving attack traffic away from the organization's edge infrastructure.

## Use Cloud Scrubbing

A dedicated cloud scrubbing partner can filter malicious traffic before it reaches local processing layers.

## Protect Remaining Resources

Local firewall rate limiting provides an additional control for protecting resources that remain online during the attack.

## Coordinate With ISPs

Internet Service Providers can assist with dropping malicious traffic at external exchange boundaries.

## Restore Services Gradually

Web application nodes should be brought back into load-balancer rotation gradually rather than restoring all nodes simultaneously.

## Monitor After Recovery

The playbook requires 24 hours of monitoring to confirm that network throughput has returned to normal levels.

# Evidence Structure

The repository can organize supporting evidence as follows:

```text
03-ddos-response/
|
+-- README.md
|
+-- evidence/
    |
    +-- traffic-monitoring/
    +-- availability-alerts/
    +-- network-baselines/
    +-- ddos-analysis/
    +-- bgp-routing/
    +-- cloud-scrubbing/
    +-- firewall-rate-limiting/
    +-- isp-filtering/
    +-- recovery/
    +-- post-incident-review/
```

# Project Outcome

The DDoS response process is designed to:

* Detect abnormal traffic quickly.
* Confirm the DDoS attack.
* Redirect malicious traffic away from TechCrush infrastructure.
* Filter malicious UDP/11211 traffic.
* Protect remaining network resources.
* Restore web application services.
* Normalize network routing.
* Monitor network stability after recovery.
* Complete the Post-Incident Review.

The overall response can be summarized as:

```text
Detection
    |
    v
Traffic Analysis
    |
    v
Emergency Declaration
    |
    v
BGP Traffic Redirection
    |
    v
Cloud Scrubbing
    |
    v
Malicious Traffic Filtering
    |
    v
Application Recovery
    |
    v
24-Hour Monitoring
    |
    v
Post-Incident Review
```

# Conclusion

The **DDoS Response** project provides TechCrush with a structured operational procedure for responding to a volumetric DDoS attack.

The response begins by monitoring external network traffic and identifying abnormal traffic volumes. When traffic exceeds the documented threshold and application resources become exhausted, the incident is escalated as a network outage emergency.

Containment uses BGP routing to redirect inbound traffic to a dedicated cloud scrubbing partner while local firewall rate limiting protects remaining resources. The eradication stage filters malicious UDP/11211 traffic and uses ISP filtering to prevent malicious traffic from reaching local processing layers.

Recovery involves gradually returning web application nodes to load-balancer rotation, verifying healthy application loads, normalizing edge routing, and monitoring network throughput for 24 hours.

The incident concludes with a formal Post-Incident Review to evaluate response performance, identify lessons learned, and improve future DDoS preparedness.

# References

* TechCrush Incident Response Playbook.
* TechCrush Tutorial Videos and Documents - 2026.
* NIST Computer Security Incident Handling Guide (Special Publication 800-61 Revision 2).
* Akamai Prolexic / Cloudflare Post-Incident Review: The 2018 Memcached DDoS Amplification Vector.

The Incident Response Playbook lists these references for the incident-response project.

# Related Tasks

* [../README.md](../README.md) — Incident Response module overview
* [../01-phishing-social-engineering/](../01-phishing-social-engineering/) — Phishing and Social Engineering
* [../02-ransomware-response/](../02-ransomware-response/) — Ransomware Response
* [../04-incident-response-roles/](../04-incident-response-roles/) — Incident Response Roles
* [../05-incident-response-metrics/](../05-incident-response-metrics/) — Incident Response Metrics
* [../06-post-incident-review/](../06-post-incident-review/) — Post-Incident Review
* [../../01-network-security/](../../01-network-security/) — Network Security

---

**Project:** TechCrush Cybersecurity Capstone Project
**Module:** 02 — Incident Response
**Task:** 03 — DDoS Response
**Incident Type:** Distributed Denial of Service (DDoS)
**Primary Response Functions:** Detection, Containment, Eradication, Recovery, Monitoring, Post-Incident Review
