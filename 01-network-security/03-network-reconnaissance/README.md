# 03 - Network Reconnaissance

This project demonstrates the network reconnaissance and scanning phase of the cybersecurity lab.

The objective is to use **Kali Linux** as a security workstation to perform authorized reconnaissance against an **Ubuntu Linux** target within the isolated virtual machine environment.

The reconnaissance process uses Nmap to identify whether the target is online, discover open TCP ports, identify running services and versions, and perform operating system detection.

# Project Objective

## Aim

To perform network reconnaissance against a remote server to map out its attack surface.

## Objectives

- Determine whether the target host is online.
- Identify open TCP ports.
- Identify active services.
- Detect service versions.
- Perform operating system detection.
- Analyze the security risks associated with exposed services.
- Establish a security baseline for subsequent system hardening.

The reconnaissance activity was performed against the authorized Ubuntu virtual machine in the cybersecurity laboratory. :contentReference[oaicite:1]{index=1}

# Lab Environment

The reconnaissance was conducted using the virtual machines established in the previous task.

| System | Role | IP Address |
|---|---|---|
| Kali Linux | Security Workstation | `192.168.56.103` |
| Ubuntu Linux | Target Server | `192.168.56.104` |

The project uses the Host-Only network for communication between the two virtual machines.

```text
┌───────────────────────────────┐
│         Kali Linux            │
│      Security Workstation     │
│                               │
│     192.168.56.103            │
└───────────────┬───────────────┘
                │
                │ Host-Only Network
                │
┌───────────────▼───────────────┐
│          Ubuntu Linux         │
│          Target Server        │
│                               │
│     192.168.56.104            │
└───────────────────────────────┘