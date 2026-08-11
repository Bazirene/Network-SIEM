# 02 - Kali Linux Agent

This project focuses on integrating a Kali Linux system with the Wazuh SIEM environment.

The objective is to install and configure the Wazuh agent on Kali Linux, connect the agent to the Wazuh Manager, verify communication, and confirm that security events generated on the Kali Linux endpoint can be monitored through the Wazuh environment.

# Project Objective

## Aim

To configure Kali Linux as a monitored endpoint in the Wazuh SIEM environment.

## Objectives

- Prepare the Kali Linux endpoint for Wazuh monitoring.
- Install the Wazuh agent.
- Configure the Wazuh agent.
- Register the Kali Linux agent with the Wazuh Manager.
- Start and verify the Wazuh agent service.
- Confirm communication between Kali Linux and the Wazuh Manager.
- Verify that the endpoint appears in the Wazuh Dashboard.
- Prepare the Kali Linux endpoint for security-event monitoring.

# Lab Architecture

The Kali Linux endpoint communicates with the centralized Wazuh Manager.

```text
                  +----------------------+
                  |    Wazuh Dashboard   |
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
                  |     Kali Linux       |
                  |                      |
                  |    Wazuh Agent       |
                  +----------------------+
                             |
                             v
                  Linux Security Events