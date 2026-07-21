# Lab Infrastructure

This document describes the infrastructure, network configuration, and system components used for the Kali Linux and Metasploitable2 security assessment lab.

---

# Infrastructure Overview

The lab consists of two virtual machines deployed in Oracle VirtualBox.

- Kali Linux serves as the assessment workstation.
- Metasploitable2 serves as the intentionally vulnerable target system.

The environment is completely isolated and intended solely for cybersecurity training.

---

# Network Topology

```text
                 VirtualBox Environment

        ┌─────────────────────────────┐
        │      Kali Linux VM          │
        │                             │
        │  Assessment Workstation     │
        │                             │
        └──────────────┬──────────────┘
                       │
             Host-Only Network
                       │
        ┌──────────────▼──────────────┐
        │      Metasploitable2        │
        │                             │
        │ Intentionally Vulnerable OS │
        └─────────────────────────────┘
```

---

# Components

## Kali Linux

Role:

Assessment workstation

Responsibilities:

- Network reconnaissance
- Host discovery
- Port scanning
- Service enumeration
- Security assessment
- Documentation

---

## Metasploitable2

Role:

Target system

Characteristics:

- Intentionally vulnerable
- Multiple exposed services
- Legacy software
- Designed for penetration testing practice

---

# Assessment Workflow

```text
Connectivity Verification
        │
        ▼
Host Discovery
        │
        ▼
Port Enumeration
        │
        ▼
Service Enumeration
        │
        ▼
Version Detection
        │
        ▼
Security Analysis
        │
        ▼
Documentation
```

---

# Technologies

| Component | Technology |
|-----------|------------|
| Assessment OS | Kali Linux |
| Target OS | Metasploitable2 |
| Virtualization | VirtualBox |
| Network Scanner | Nmap |
| Web Assessment | Nikto |

---

# Lab Objectives

The infrastructure was designed to provide practical experience with:

- Network Reconnaissance
- Service Enumeration
- Version Detection
- Vulnerability Assessment
- Linux Networking
- Virtual Machine Networking
- Security Documentation

---

# Notes

The lab operates in an isolated virtual environment using intentionally vulnerable software. Its purpose is educational and focused on understanding security assessment techniques in a controlled setting.
