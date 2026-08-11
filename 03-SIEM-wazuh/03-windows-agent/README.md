# 03 - Windows Agent

This project focuses on integrating a Windows endpoint with the Wazuh SIEM environment.

The objective is to install and configure the Wazuh agent on Windows, register the endpoint with the Wazuh Manager, verify communication, and confirm that Windows security events can be collected and monitored through the Wazuh Dashboard.

# Project Objective

## Aim

To configure a Windows system as a monitored endpoint within the centralized Wazuh SIEM environment.

## Objectives

- Prepare the Windows endpoint for Wazuh monitoring.
- Install the Wazuh agent on Windows.
- Configure the Wazuh agent.
- Register the Windows endpoint with the Wazuh Manager.
- Start and verify the Wazuh agent service.
- Confirm communication between the Windows agent and Wazuh Manager.
- Verify that the Windows endpoint appears in the Wazuh Dashboard.
- Configure Windows event monitoring.
- Verify that Windows security events are being collected.

# Lab Architecture

The Windows endpoint communicates with the centralized Wazuh Manager.

```text
                    +----------------------+
                    |    Wazuh Dashboard   |
                    |                      |
                    | Alerts               |
                    | Security Events      |
                    | Agent Monitoring     |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |    Wazuh Manager     |
                    |                      |
                    | Log Analysis         |
                    | Detection Rules      |
                    | Agent Management      |
                    +----------+-----------+
                               |
                               |
                       Network Connection
                               |
                               v
                    +----------------------+
                    |   Windows Endpoint   |
                    |                      |
                    |    Wazuh Agent       |
                    +----------+-----------+
                               |
                               v
                    Windows Event Logs