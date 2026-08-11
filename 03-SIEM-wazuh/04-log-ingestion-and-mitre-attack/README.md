# 04 - Log Ingestion and MITRE ATT&CK

This project focuses on configuring and validating log ingestion in Wazuh and using the MITRE ATT&CK framework to understand and classify detected security activity.

The objective is to confirm that security logs from monitored endpoints are successfully ingested by Wazuh, analyzed by detection rules, displayed as alerts, and mapped to relevant MITRE ATT&CK tactics and techniques.

# Project Objective

## Aim

To configure and validate centralized security-log ingestion in Wazuh and interpret detected activity using the MITRE ATT&CK framework.

## Objectives

- Understand the Wazuh log-ingestion process.
- Verify that endpoint agents are sending logs to the Wazuh Manager.
- Identify relevant Windows and Linux log sources.
- Confirm that Wazuh is processing collected events.
- Generate controlled security events in the lab.
- Review generated alerts in the Wazuh Dashboard.
- Identify MITRE ATT&CK tactics associated with detected events.
- Identify MITRE ATT&CK techniques associated with detected events.
- Understand how Wazuh supports threat detection and investigation.

# Lab Architecture

The lab uses Wazuh as a centralized platform for collecting and analyzing endpoint security events.

```text
                         +----------------------+
                         |    Wazuh Dashboard   |
                         |                      |
                         | Alerts               |
                         | MITRE ATT&CK        |
                         | Event Analysis       |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |    Wazuh Manager     |
                         |                      |
                         | Log Ingestion        |
                         | Decoders             |
                         | Detection Rules      |
                         | Alert Generation     |
                         +----------+-----------+
                                    |
                  +-----------------+-----------------+
                  |                                   |
                  v                                   v
         +------------------+               +------------------+
         |   Kali Linux     |               | Windows Endpoint |
         |                  |               |                  |
         | Wazuh Agent      |               | Wazuh Agent      |
         | Linux Logs       |               | Windows Logs     |
         +------------------+               +------------------+