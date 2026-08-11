# 05 - SSH Brute-Force Detection

This project focuses on detecting and investigating SSH brute-force activity using Wazuh.

The objective is to generate controlled failed SSH authentication events in an authorized lab environment, collect the resulting logs with the Wazuh agent, detect the activity using Wazuh rules, and analyze the resulting alerts through the Wazuh Dashboard.

# Project Objective

## Aim

To configure, simulate, detect, and investigate SSH brute-force activity using Wazuh.

## Objectives

- Understand SSH brute-force attacks.
- Generate controlled failed SSH authentication attempts.
- Capture SSH authentication events on the monitored Linux endpoint.
- Confirm that the Wazuh agent collects the relevant logs.
- Verify that Wazuh detects repeated failed authentication attempts.
- Identify the Wazuh rule responsible for the detection.
- Analyze the resulting security alert.
- Identify relevant MITRE ATT&CK mappings.
- Document the investigation and findings.

# What Is an SSH Brute-Force Attack?

An SSH brute-force attack is an authentication attack in which an attacker repeatedly attempts to log in to an SSH service using different credentials.

A simplified attack pattern is:

```text
Attacker
   |
   | Repeated SSH Login Attempts
   v
SSH Service
   |
   v
Authentication Failures
   |
   v
System Authentication Logs
   |
   v
Wazuh Agent
   |
   v
Wazuh Manager
   |
   v
Security Alert