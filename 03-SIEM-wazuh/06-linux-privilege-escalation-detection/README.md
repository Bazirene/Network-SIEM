# 06 - Linux Privilege Escalation Detection

This project focuses on detecting and investigating potential Linux privilege escalation activity using Wazuh.

The objective is to monitor Linux security events, generate controlled privilege-related activity within an authorized lab environment, collect the resulting logs with the Wazuh agent, detect suspicious behavior through Wazuh rules, and analyze the resulting alerts using the Wazuh Dashboard.

# Project Objective

## Aim

To detect and investigate potential Linux privilege escalation activity using Wazuh.

## Objectives

- Understand the concept of Linux privilege escalation.
- Understand the difference between authorized privilege use and suspicious privilege escalation.
- Monitor Linux authentication and privilege-related logs.
- Verify that the Wazuh agent collects relevant Linux security events.
- Generate controlled privilege-related activity in an authorized lab.
- Identify Wazuh alerts associated with suspicious privilege activity.
- Analyze the Wazuh detection rule.
- Review the source, user, command, and timestamp associated with the event.
- Identify relevant MITRE ATT&CK mappings.
- Document the investigation and findings.

# What Is Privilege Escalation?

Privilege escalation occurs when a user or process obtains privileges beyond those originally assigned to it.

On a Linux system, this may involve obtaining elevated privileges such as root-level access.

A simplified privilege-escalation scenario is:

```text
Low-Privilege User
        |
        v
Privilege Escalation Attempt
        |
        v
Elevated Privileges
        |
        v
Potential Security Impact