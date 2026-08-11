# 05 - Data Encryption and Hashing

This project demonstrates how to secure data by encrypting a file and generating cryptographic hashes to verify its integrity.

The practical was performed on **Kali Linux** using **GnuPG (GPG)** for symmetric encryption and hashing utilities including **SHA-256**, **SHA-1**, and **OpenSSL**.

The encrypted file produced in this task is intended to be securely transferred over a network in the next stage of the project.

# Project Objective

## Aim

To learn how to secure data by encrypting it and check its integrity before sending it over a network.

## Objectives

- Create a text file containing data.
- Encrypt the file using GPG symmetric encryption.
- Protect the encrypted file with a passphrase.
- Generate a SHA-256 hash of the encrypted file.
- Generate a SHA-1 hash of the encrypted file.
- Use OpenSSL to generate a SHA-256 digest.
- Understand the difference between encryption and hashing.
- Demonstrate confidentiality and integrity protection.
- Prepare the encrypted file for secure network transfer.

The report defines the primary objective as encrypting a file and generating a hash for data integrity. :contentReference[oaicite:1]{index=1}

# Lab Environment

The practical was performed using the Kali Linux terminal.

| Component | Purpose |
|---|---|
| Kali Linux | Operating system and security laboratory environment |
| GnuPG (GPG) | Symmetric file encryption |
| SHA256sum | SHA-256 file hashing |
| SHA1sum | SHA-1 file hashing |
| OpenSSL | Additional SHA-256 digest generation |
| Terminal | Execute encryption and hashing commands |

These tools are identified in the project report as the tools used for the encryption and hashing exercise. :contentReference[oaicite:2]{index=2}

# Encryption and Hashing Concepts

## Encryption

Encryption provides **confidentiality**.

It converts readable plaintext into an unreadable ciphertext format using a secret key or password.

```text
Plaintext
    │
    │ Encryption + Passphrase
    ▼
Ciphertext