# 04 - Packet Analysis with Wireshark

This project demonstrates how to capture, filter, and analyze network traffic using **Wireshark**.

The practical was performed on **Kali Linux** and focused on three major network protocols:

- ICMP (Internet Control Message Protocol)
- DNS (Domain Name System)
- HTTP (Hypertext Transfer Protocol)

The exercise demonstrates how packet analysis can be used to understand network communication, identify protocol behavior, and recognize security risks associated with unencrypted network traffic.

# Project Objective

## Aim

To learn how to capture and analyze data traffic moving across a network.

## Objectives

- Capture network packets using Wireshark.
- Analyze ICMP traffic.
- Analyze DNS traffic.
- Analyze HTTP traffic.
- Apply Wireshark display filters.
- Identify source and destination IP addresses.
- Examine packet information and protocol fields.
- Understand the security implications of unencrypted traffic.
- Demonstrate the importance of encrypted communication.

The project specifically focuses on capturing and analyzing packets across ICMP, DNS, and HTTP protocols. :contentReference[oaicite:1]{index=1}

# Lab Environment

The packet analysis exercises were performed on **Kali Linux** using Wireshark.

| Component | Purpose |
|---|---|
| Kali Linux | Security analysis workstation |
| Wireshark | Packet capture and analysis |
| Base Terminal CLI | Execute network diagnostic commands |
| Mozilla Firefox | Generate HTTP traffic |
| DNSUtils | Provide `nslookup` for DNS queries |
| `wlan0` | Active network interface used for packet capture |

The report identifies Kali Linux, Wireshark, the terminal CLI, Mozilla Firefox, and DNSUtils as the primary tools used in the exercise. :contentReference[oaicite:2]{index=2}

# Network Traffic Analysis

The project analyzes three protocol types:

```text
Network Traffic
      │
      ├── ICMP
      │
      ├── DNS
      │
      └── HTTP