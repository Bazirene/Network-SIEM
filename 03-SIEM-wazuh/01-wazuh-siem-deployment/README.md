# 01 - Wazuh SIEM Deployment

This project focuses on deploying and validating a Wazuh Security Information and Event Management (SIEM) environment.

The objective is to establish the Wazuh monitoring infrastructure that will be used throughout the SIEM and Wazuh module for centralized security monitoring, endpoint visibility, log collection, alert generation, and security-event investigation.

# Project Objective

## Aim

To deploy a functional Wazuh SIEM environment and verify that its core components are operational and ready to receive security events from monitored endpoints.

## Objectives

- Deploy the Wazuh SIEM environment.
- Configure the Wazuh Manager.
- Configure the Wazuh Dashboard.
- Verify that the Wazuh services are running.
- Confirm access to the Wazuh Dashboard.
- Establish the foundation for endpoint-agent integration.
- Prepare the environment for centralized security monitoring.

# Wazuh SIEM Architecture

The Wazuh environment provides a centralized location for collecting and analyzing security events.

```text
                    +----------------------+
                    |    Wazuh Dashboard   |
                    |                      |
                    |  Alerts              |
                    |  Security Events     |
                    |  Monitoring          |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |    Wazuh Manager     |
                    |                      |
                    |  Log Analysis        |
                    |  Detection Rules     |
                    |  Alerts              |
                    |  Agent Management    |
                    +----------+-----------+
                               |
                 +-------------+-------------+
                 |                           |
                 v                           v
        +----------------+          +----------------+
        |  Linux Agent   |          | Windows Agent  |
        |                |          |                |
        | Security Logs  |          | Event Logs     |
        +----------------+          +----------------+