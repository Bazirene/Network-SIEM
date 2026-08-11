# 02 - Virtual Machine Security Lab

This project establishes a controlled virtual machine security laboratory for performing network security testing and analysis.

The lab uses Oracle VirtualBox to create isolated virtual machines running Ubuntu and Kali Linux. Ubuntu serves as the target/server system, while Kali Linux serves as the security testing workstation.

The environment provides a controlled platform for subsequent network reconnaissance, packet analysis, and secure communication exercises.

# Project Objective
# Aim

To build and configure a controlled virtual security laboratory using VirtualBox, Ubuntu, and Kali Linux.

Objectives
Create Ubuntu and Kali Linux virtual machines.
Configure networking for communication between the virtual machines.
Provide internet connectivity where required.
Establish an isolated Host-Only network for laboratory communication.
Install and configure OpenSSH on the Ubuntu target.
Verify connectivity between Kali Linux and Ubuntu.
Establish secure remote access using SSH.
Confirm that the SSH service is running correctly.

The lab was designed as a controlled environment for cybersecurity testing without interacting with unauthorized external systems.

Lab Architecture

The virtual laboratory consists of two primary machines:

┌───────────────────────────────┐
│       Kali Linux VM           │
│       Security Workstation    │
│                               │
│ Host-Only IP: 192.168.56.103  │
└───────────────┬───────────────┘
                │
                │ Host-Only Network
                │
┌───────────────▼───────────────┐
│        Ubuntu VM              │
│        Target / Server        │
│                               │
│ Host-Only IP: 192.168.56.104  │
│ SSH: TCP/22                   │
└───────────────────────────────┘

Both machines were configured with:

NAT for internet access.
Host-Only Adapter for isolated communication between the laboratory machines.
Virtual Machines
Ubuntu Target

Ubuntu functions as the target/server system in the security laboratory.

Role
Target / Server
Host-Only IP Address
192.168.56.104
Primary Service
OpenSSH
TCP Port 22

The Ubuntu machine was configured to provide SSH access for the Kali Linux workstation.

Kali Linux Workstation

Kali Linux functions as the security workstation used to communicate with and test the Ubuntu target.

Role
Security Workstation
Host-Only IP Address
192.168.56.103

Kali Linux was used for connectivity testing and secure remote access to the Ubuntu system.

Network Configuration

The virtual machines were configured with two network interfaces.

Adapter 1 — NAT

The first adapter was configured as:

Network Mode: NAT

The NAT adapter provides internet connectivity to the virtual machines.

Adapter 2 — Host-Only

The second adapter was configured as:

Network Mode: Host-Only Adapter

The Host-Only network provides isolated communication between the Kali Linux and Ubuntu virtual machines.

The resulting laboratory network was:

Kali Linux
192.168.56.103
      │
      │
      │ Host-Only Network
      │
      ▼
Ubuntu
192.168.56.104

This configuration separates laboratory communication from the machines' external/internet connectivity.

Step 1 — Create the Ubuntu Virtual Machine

The Ubuntu virtual machine was created in Oracle VirtualBox.

The process included:

Opening Oracle VirtualBox.
Selecting New.
Creating the Ubuntu virtual machine.
Allocating the required virtual hardware resources.
Installing Ubuntu.
Configuring the network adapters.

The Ubuntu VM was then prepared to operate as the laboratory target/server.

Step 2 — Create the Kali Linux Virtual Machine

A Kali Linux virtual machine was also configured in VirtualBox.

Kali Linux was designated as the security workstation.

The VM was configured with:

Adapter 1 → NAT
Adapter 2 → Host-Only Adapter

This allowed Kali to access the internet through NAT while maintaining direct communication with the Ubuntu target through the isolated Host-Only network.

Step 3 — Configure Ubuntu Networking

The Ubuntu network configuration was checked using:

ip addr

The command was used to identify the network interfaces and assigned IP addresses.

The Host-Only interface was identified with the following address:

192.168.56.104




Step 4 — Configure Kali Networking

The Kali Linux network configuration was checked using:

ip addr

The Host-Only interface was identified with:

192.168.56.103




Step 5 — Install OpenSSH on Ubuntu

OpenSSH was installed on the Ubuntu target using:

sudo apt update
sudo apt install openssh-server

The SSH service was then enabled and started:

sudo systemctl enable ssh
sudo systemctl start ssh

The service status was checked with:

sudo systemctl status ssh

The project documentation confirms that the SSH service was active and running on the Ubuntu target.

Step 6 — Configure the Ubuntu Firewall

The Ubuntu firewall was checked using:

sudo ufw status

The SSH service was allowed through the firewall:

sudo ufw allow ssh

The firewall status was then verified again:

sudo ufw status

This ensured that SSH connections could reach the Ubuntu target through TCP port 22.

Step 7 — Verify SSH Service

The SSH service status was checked on Ubuntu.

The service was confirmed to be:

Active: active (running)

The service was listening on:

TCP Port 22

The project identified the SSH service as the primary remote-access service used for the subsequent security exercises.

Step 8 — Test Network Connectivity

Connectivity between Kali Linux and Ubuntu was tested using ICMP.

From Kali Linux:

ping 192.168.56.104

The Ubuntu target responded successfully, confirming that the two machines could communicate across the Host-Only network.

The successful ping demonstrated that the virtual laboratory networking was functioning correctly.

Step 9 — Establish SSH Connection

After confirming connectivity, Kali Linux was used to connect to the Ubuntu target through SSH.

The connection was established using:

ssh <ubuntu-username>@192.168.56.104

The SSH connection provided secure remote access from the Kali workstation to the Ubuntu target.

The project documented successful SSH access to the Ubuntu machine.

Network Configuration Summary
System	Role	Network Mode	IP Address
Kali Linux	Security Workstation	Host-Only	192.168.56.103
Ubuntu	Target / Server	Host-Only	192.168.56.104

Both systems also had a NAT adapter configured for internet access.

Services
Service	System	Protocol	Port	Purpose
OpenSSH	Ubuntu	SSH	22/TCP	Secure remote administration

The SSH service was the primary service intentionally exposed within the lab environment.

Validation

The laboratory configuration was validated through several tests.

1. IP Address Verification

The ip addr command was used on both systems to verify the Host-Only IP addresses.

Kali Linux → 192.168.56.103
Ubuntu     → 192.168.56.104
2. ICMP Connectivity

Kali successfully reached Ubuntu using:

ping 192.168.56.104
3. SSH Service

Ubuntu confirmed that the SSH service was active and listening on TCP port 22.

4. Remote Login

Kali successfully established an SSH session with the Ubuntu target.

These tests confirmed that the virtual machines were correctly configured for the subsequent security exercises.

Validation Results
Test	Expected Result	Result
Identify Ubuntu IP	192.168.56.104 available	✅ Passed
Identify Kali IP	192.168.56.103 available	✅ Passed
Ping Kali → Ubuntu	ICMP replies received	✅ Passed
SSH service check	SSH active/running	✅ Passed
SSH connectivity	Remote login successful	✅ Passed
Security Considerations

The laboratory configuration provides a controlled environment for cybersecurity testing.

The project specifically identifies the following security considerations:

Strong Authentication

Use strong passwords and avoid weak/default credentials.

SSH Key Authentication

SSH keys can provide stronger authentication than password-only access.

Firewall Restrictions

SSH access should be restricted to trusted networks or hosts where appropriate.

Regular Updates

The operating system and installed services should be regularly patched.

Controlled Testing

Security testing should remain within authorized laboratory systems.

Scope and Ethical Boundaries

This laboratory is intended for authorized cybersecurity testing and education.

The project explicitly places the following activities outside the scope of the lab:

Testing systems outside the provided laboratory.
Social engineering.
Persistence or backdoor development.
Unauthorized modification of systems or user data.

All reconnaissance and security testing should therefore be performed only against systems for which authorization has been provided.

Troubleshooting
Cannot Ping Ubuntu from Kali

Check the Host-Only adapter configuration on both virtual machines.

Verify:

ip addr

Expected addresses:

Kali    → 192.168.56.103
Ubuntu  → 192.168.56.104

Also confirm that both machines are connected to the same Host-Only network.

SSH Connection Fails

Check the SSH service on Ubuntu:

sudo systemctl status ssh

If necessary:

sudo systemctl start ssh

Confirm that SSH is permitted through UFW:

sudo ufw status

If required:

sudo ufw allow ssh
Confirm SSH Port

The project identifies SSH as operating on:

TCP/22

The service can be checked using:

sudo systemctl status ssh
Recommended Evidence

The directory can be organized as follows:

02-virtual-machine-security-lab/
│
├── README.md
│
├── screenshots/
│   ├── virtualbox-ubuntu.png
│   ├── virtualbox-kali.png
│   ├── ubuntu-ip-address.png
│   ├── kali-ip-address.png
│   ├── ssh-service-status.png
│   ├── ufw-configuration.png
│   ├── ping-test.png
│   └── ssh-login.png
│
└── configuration/
    └── lab-network-notes.md

These filenames are recommended repository organization rather than filenames specified by the original project report.

Lab Workflow
Create Virtual Machines
          │
          ▼
Configure NAT Networking
          │
          ▼
Configure Host-Only Networking
          │
          ▼
Assign / Verify IP Addresses
          │
          ▼
Install OpenSSH on Ubuntu
          │
          ▼
Configure UFW
          │
          ▼
Verify SSH Service
          │
          ▼
Test ICMP Connectivity
          │
          ▼
Connect from Kali via SSH
          │
          ▼
       Lab Ready
Project Outcome

The virtual machine security laboratory was successfully established with:

Kali Linux
192.168.56.103
     │
     │ Host-Only Network
     │
     ▼
Ubuntu
192.168.56.104
     │
     └── OpenSSH : TCP/22

The completed configuration provided:

A Kali Linux security workstation.
An Ubuntu target/server.
An isolated Host-Only communication network.
NAT-based internet access.
An active OpenSSH service.
Firewall configuration allowing SSH.
Successful ICMP connectivity.
Successful SSH remote access.

This laboratory provides the foundation for the next network-security practical, Network Reconnaissance, where the Ubuntu system can be assessed within the authorized lab environment.

Tools and Technologies
Oracle VirtualBox — Virtualization platform
Kali Linux — Security testing workstation
Ubuntu Linux — Target/server system
OpenSSH — Secure remote access
UFW — Ubuntu firewall
ICMP/Ping — Network connectivity testing
NAT — Internet connectivity
Host-Only Networking — Isolated laboratory communication
References

The original project documentation references:

TechCrush Tutorial Videos and Manuals (2026)
TechCrush Lab Installation Guidelines (June/July 2026)
Oracle VirtualBox Network Adapter User Guide
Debian GNU/Linux Administrative Handbooks
OpenSSH Protocol Specifications

These references are documented in the project report for the Virtual Machine Security Lab.

Related Tasks
../README.md — Network Security module overview
../01-vlan-network-design/ — VLAN Network Design
../03-network-reconnaissance/ — Network Reconnaissance
../04-packet-analysis-wireshark/ — Packet Analysis with Wireshark
../05-data-encryption-and-hashing/ — Data Encryption and Hashing
../06-secure-file-transfer/ — Secure File Transfer
../07-secure-traffic-monitoring/ — Secure Traffic Monitoring

Project: TechCrush Cybersecurity Capstone Project
Module: 01 — Network Security
Task: 02 — Virtual Machine Security Lab
Environment: Oracle VirtualBox, Kali Linux, Ubuntu Linux