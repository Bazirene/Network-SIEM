# 01 - VLAN Network Design

This project demonstrates the design and validation of a segmented corporate network using **Virtual Local Area Networks (VLANs)** in Cisco Packet Tracer.

The primary goal is to separate different departments into independent VLANs so that computers within the same department can communicate while unauthorized communication between different departments is restricted.

---

## Project Objective

### Aim

To design and build a secure corporate network layout before employees start using it.

### Objectives

* Design a secured network using VLANs.
* Separate different office departments using Virtual Local Area Networks.
* Prevent unauthorized local communication between departments.
* Allow communication between computers within the same department.
* Validate the network segmentation using ICMP ping tests.

The project uses four VLANs to create separate network domains for four departments.

---

## Lab Environment

The network was designed and simulated using **Cisco Packet Tracer**.

### Devices Used

| Device                        |    Quantity | Purpose                            |
| ----------------------------- | ----------: | ---------------------------------- |
| PT8200 Router                 |           1 | Manage network paths               |
| 2960-24TT Switch              |           2 | Connect and group endpoint devices |
| PC-PT                         |           8 | Departmental endpoint devices      |
| Copper Straight-Through Cable | As required | Connect PCs, switches, and router  |
| ICMP / Ping                   |           — | Test network connectivity          |

Cisco Packet Tracer was used as the logical network simulation environment for designing and wiring the topology.

---

## Network Topology

The network consists of:

```text
                         PT8200 Router
                       /              \
                    Gi0/0            Gi0/1
                     /                  \
                Switch 0              Switch 1
               /       \              /       \
          VLAN 10     VLAN 20     VLAN 30    VLAN 40
          Dept. 1     Dept. 2     Dept. 3    Dept. 4
          /    \       /    \       /    \      /    \
        PC1    PC2   PC3    PC4   PC5    PC6  PC7    PC8
```

The physical design uses two switches, with two departmental VLANs configured on each switch.

---

## VLAN Design

The network is divided into four VLANs.

| Department   | VLAN ID | Subnet            | Hosts    |
| ------------ | ------: | ----------------- | -------- |
| Department 1 |      10 | `192.168.10.0/24` | PC1, PC2 |
| Department 2 |      20 | `192.168.20.0/24` | PC3, PC4 |
| Department 3 |      30 | `192.168.30.0/24` | PC5, PC6 |
| Department 4 |      40 | `192.168.40.0/24` | PC7, PC8 |

This segmentation creates four distinct subnets and broadcast domains intended to separate departmental traffic.

### Switch Allocation

**Switch 0**

```text
VLAN 10 → Department 1
VLAN 20 → Department 2
```

**Switch 1**

```text
VLAN 30 → Department 3
VLAN 40 → Department 4
```

---

## IP Addressing

Each VLAN uses its own `/24` subnet with subnet mask:

```text
255.255.255.0
```

### VLAN 10 — Department 1

| Host | IP Address      | Subnet Mask     |
| ---- | --------------- | --------------- |
| PC1  | `192.168.10.11` | `255.255.255.0` |
| PC2  | `192.168.10.12` | `255.255.255.0` |

### VLAN 20 — Department 2

| Host | IP Address      | Subnet Mask     |
| ---- | --------------- | --------------- |
| PC3  | `192.168.20.11` | `255.255.255.0` |
| PC4  | `192.168.20.12` | `255.255.255.0` |

### VLAN 30 — Department 3

| Host | IP Address      | Subnet Mask     |
| ---- | --------------- | --------------- |
| PC5  | `192.168.30.11` | `255.255.255.0` |
| PC6  | `192.168.30.12` | `255.255.255.0` |

### VLAN 40 — Department 4

| Host | IP Address      | Subnet Mask     |
| ---- | --------------- | --------------- |
| PC7  | `192.168.40.11` | `255.255.255.0` |
| PC8  | `192.168.40.12` | `255.255.255.0` |

The IP addresses and subnet masks were assigned manually through the **Desktop → IP Configuration** interface in Cisco Packet Tracer.

---

## Physical Port Assignments

### Switch 0

| Department             | PC  | Switch Port |
| ---------------------- | --- | ----------- |
| Department 1 / VLAN 10 | PC1 | Fa0/1       |
| Department 1 / VLAN 10 | PC2 | Fa0/2       |
| Department 2 / VLAN 20 | PC3 | Fa0/3       |
| Department 2 / VLAN 20 | PC4 | Fa0/4       |

### Switch 1

| Department             | PC  | Switch Port |
| ---------------------- | --- | ----------- |
| Department 3 / VLAN 30 | PC5 | Fa0/1       |
| Department 3 / VLAN 30 | PC6 | Fa0/2       |
| Department 4 / VLAN 40 | PC7 | Fa0/3       |
| Department 4 / VLAN 40 | PC8 | Fa0/4       |

The PCs were connected to their respective switches using copper straight-through cables.

---

## Router Connections

The two switches were connected to the PT8200 router using copper straight-through cables.

```text
Switch 0 Gi0/1  ───────  Router Gi0/0

Switch 1 Gi0/1  ───────  Router Gi0/1
```

These connections provide the physical links between the switches and the central router.

---

## Network Configuration Process

The network was built in Cisco Packet Tracer through the following process:

### 1. Create the Network Topology

The following devices were placed into the Packet Tracer workspace:

* 1 PT8200 Router
* 2 2960-24TT Switches
* 8 PC-PT endpoint devices

Two PCs were assigned to each department.

### 2. Connect the Devices

Copper straight-through cables were used to connect:

* PCs to switches.
* Switch 0 to the router.
* Switch 1 to the router.

### 3. Assign VLANs

The departmental VLAN structure was established as:

```text
Switch 0
├── VLAN 10 → Department 1
└── VLAN 20 → Department 2

Switch 1
├── VLAN 30 → Department 3
└── VLAN 40 → Department 4
```

### 4. Configure IP Addresses

Each PC was assigned an IP address corresponding to its VLAN subnet.

For example:

```text
PC1 → 192.168.10.11
PC2 → 192.168.10.12

PC3 → 192.168.20.11
PC4 → 192.168.20.12
```

The same pattern was followed for VLANs 30 and 40.

---

# Connectivity Testing

After configuring the network, ICMP ping was used to verify whether VLAN segmentation was working as intended.

The testing strategy was divided into two categories:

1. **Same-department communication**
2. **Cross-department communication**

---

## Same-Department Tests

### Department 1

From PC1:

```bash
ping 192.168.10.12
```

Target:

```text
PC2 — 192.168.10.12
```

**Result:** Successful.

---

### Department 2

From PC3:

```bash
ping 192.168.20.12
```

Target:

```text
PC4 — 192.168.20.12
```

**Result:** Successful.

---

### Department 3

From PC5:

```bash
ping 192.168.30.12
```

Target:

```text
PC6 — 192.168.30.12
```

**Result:** Successful.

---

### Department 4

From PC7:

```bash
ping 192.168.40.12
```

Target:

```text
PC8 — 192.168.40.12
```

**Result:** Successful.

---

## Cross-Department Tests

### Department 2 → Department 1

From PC3:

```bash
ping 192.168.10.12
```

Target:

```text
PC2 — 192.168.10.12
```

**Result:** Unsuccessful — `Request timed out`.

---

### Department 1 → Department 3

From PC2:

```bash
ping 192.168.30.11
```

Target:

```text
PC5 — 192.168.30.11
```

**Result:** Unsuccessful — `Request timed out`.

---

### Department 3 → Department 4

From PC6:

```bash
ping 192.168.40.11
```

Target:

```text
PC7 — 192.168.40.11
```

**Result:** Unsuccessful — `Request timed out`.

---

# Test Results Summary

| Source | Destination | VLAN Relationship | Result              |
| ------ | ----------- | ----------------- | ------------------- |
| PC1    | PC2         | Same VLAN         | ✅ Successful        |
| PC3    | PC4         | Same VLAN         | ✅ Successful        |
| PC5    | PC6         | Same VLAN         | ✅ Successful        |
| PC7    | PC8         | Same VLAN         | ✅ Successful        |
| PC3    | PC2         | Different VLAN    | ❌ Request timed out |
| PC2    | PC5         | Different VLAN    | ❌ Request timed out |
| PC6    | PC7         | Different VLAN    | ❌ Request timed out |

---

# Security Findings

The validation tests demonstrated that:

* Hosts within the same department could communicate.
* Hosts belonging to different departments could not communicate during the tested scenarios.
* The four VLANs created logical separation between the departmental networks.
* The network segmentation provided a security boundary between departments.

The project report concludes that the VLAN validation was successful because same-department pings worked while cross-department pings returned `Request timed out`.

---

# Security Benefits

The VLAN-based design provides the following security benefits within the scope of this lab:

### Network Isolation

Departments are placed into separate VLANs rather than sharing a single broadcast domain.

### Reduced Unwanted Communication

The tested configuration prevented the PCs in different departmental VLANs from communicating directly.

### Segmented Broadcast Domains

Each VLAN is associated with its own IP subnet, creating separate network segments.

### Easier Security Management

Departmental separation provides a foundation for applying different security controls to different network segments.

---

# Project Limitations

This practical demonstrates VLAN-based network segmentation in a **Cisco Packet Tracer simulation**.

The project validates connectivity behavior using ICMP ping but does not document additional controls such as:

* Access Control Lists (ACLs)
* VLAN access-control policies
* Intrusion detection/prevention
* Network monitoring
* Wireless security
* Production firewall deployment

Therefore, the results should be understood within the scope of the simulated lab environment.

---

# Project Outcome

The VLAN network design successfully demonstrated the intended segmentation model:

```text
                    CORPORATE NETWORK
                           │
                    ┌──────┴──────┐
                    │    Router   │
                    └──────┬──────┘
                           │
             ┌─────────────┴─────────────┐
             │                           │
         Switch 0                    Switch 1
             │                           │
       ┌─────┴─────┐               ┌─────┴─────┐
       │           │               │           │
    VLAN 10     VLAN 20         VLAN 30     VLAN 40
    Dept. 1     Dept. 2         Dept. 3     Dept. 4
       │           │               │           │
     PC1-PC2     PC3-PC4         PC5-PC6     PC7-PC8
```

The final connectivity tests confirmed successful communication between hosts within the same department and unsuccessful communication between the tested hosts in different departments.

---

# Evidence

Recommended evidence for this directory includes:

```text
01-vlan-network-design/
│
├── README.md
│
├── screenshots/
│   ├── topology.png
│   ├── vlan-configuration.png
│   ├── ip-addressing.png
│   ├── same-vlan-ping.png
│   └── cross-vlan-ping-failure.png
│
└── packet-tracer/
    └── vlan-network-design.pkt
```

> **Note:** The filenames above are the recommended repository organization for evidence. The original project report confirms the existence of the network topology and configuration/testing activities but does not specify these exact repository filenames.

---

# Tools

* **Cisco Packet Tracer** — Network simulation and topology design
* **PT8200 Router** — Central routing device
* **Cisco 2960-24TT Switches** — Network switching and VLAN grouping
* **PC-PT** — Endpoint devices
* **ICMP Ping** — Connectivity validation
* **Copper Straight-Through Cable** — Physical/logical device connections

---

# References

* TechCrush Tutorial Videos and Manuals (2026)
* Cisco CCNA Routing and Switching Handbook — Local VLAN segmentation policies

The above references are those documented in the original project report.

---

## Related Tasks

This practical forms the first task in the **Network Security** module.

* [`../README.md`](../README.md) — Network Security module overview
* [`../02-virtual-machine-security-lab/`](../02-virtual-machine-security-lab/) — Virtual Machine Security Lab
* [`../03-network-reconnaissance/`](../03-network-reconnaissance/) — Network Reconnaissance
* [`../04-packet-analysis-wireshark/`](../04-packet-analysis-wireshark/) — Packet Analysis
* [`../05-data-encryption-and-hashing/`](../05-data-encryption-and-hashing/) — Data Encryption and Hashing
* [`../06-secure-file-transfer/`](../06-secure-file-transfer/) — Secure File Transfer
* [`../07-secure-traffic-monitoring/`](../07-secure-traffic-monitoring/) — Secure Traffic Monitoring

---

**Project:** TechCrush Cybersecurity Capstone Project
**Module:** 01 — Network Security
**Task:** 01 — VLAN Network Design
**Environment:** Cisco Packet Tracer
