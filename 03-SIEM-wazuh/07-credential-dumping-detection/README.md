# 07 - Credential Dumping Detection

This project focuses on detecting and investigating potential credential dumping activity using Wazuh.

The objective is to understand credential-dumping behavior, generate controlled security telemetry within an authorized lab environment, collect relevant endpoint logs with Wazuh, identify suspicious activity through detection rules, and investigate the resulting alerts using the Wazuh Dashboard and MITRE ATT&CK.

# Project Objective

## Aim

To detect and investigate potential credential-dumping activity using Wazuh in an authorized cybersecurity laboratory.

## Objectives

- Understand the concept of credential dumping.
- Understand why credential-dumping activity is a security concern.
- Monitor endpoint activity associated with credential access.
- Verify that Wazuh agents collect relevant security events.
- Generate safe and controlled credential-access telemetry.
- Identify Wazuh alerts associated with credential-access behavior.
- Analyze the Wazuh detection rule.
- Identify the affected endpoint, user, process, and timestamp.
- Review relevant MITRE ATT&CK mappings.
- Document the investigation and findings.

# What Is Credential Dumping?

Credential dumping is a technique in which an attacker attempts to obtain authentication material from a system.

Credential material may include:

- Password hashes
- Authentication tokens
- Cached credentials
- Password-related information
- Other authentication secrets

A simplified credential-access scenario is:

```text
Attacker Activity
       |
       v
Credential Access Attempt
       |
       v
Credential Material Targeted
       |
       v
Security Telemetry
       |
       v
Wazuh Agent
       |
       v
Wazuh Manager
       |
       v
Security Alert