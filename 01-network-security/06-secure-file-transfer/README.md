# 06 - Secure File Transfer

This project demonstrates how to securely transfer files between different operating system environments over a network.

The practical uses **Kali Linux** as the administrative source host and a **Windows virtual machine** as the receiving host. The file transfer is performed using **Secure Copy Protocol (SCP)** over **SSH on TCP port 22**.

The exercise transfers both an encrypted file and its original plaintext version to demonstrate secure file transmission across the laboratory network.

# Project Objective

## Aim

To establish secure data transmission channels and manage active traffic boundaries between multiple platform environments.

## Objective

To transfer the encrypted and unencrypted files between systems.

The files used in this task were created during the previous **Data Encryption and Hashing** task. :contentReference[oaicite:1]{index=1}

# Lab Environment

The file transfer was performed between a Kali Linux host and a Windows virtual machine.

| System | Role | IP Address |
|---|---|---|
| Kali Linux | Administrative / Source Host | `10.88.228.101` |
| Windows VM | File-Receiving Host | `10.88.228.186` |

The report identifies Kali Linux as the source host and the Windows virtual machine as the receiving target. :contentReference[oaicite:2]{index=2}

# Network Architecture

```text
┌───────────────────────────────┐
│          Kali Linux           │
│       Source / Admin Host     │
│                               │
│       10.88.228.101           │
└───────────────┬───────────────┘
                │
                │ SSH / SCP
                │ TCP Port 22
                │
┌───────────────▼───────────────┐
│         Windows VM            │
│      File Receiving Host      │
│                               │
│       10.88.228.186           │
└───────────────────────────────┘