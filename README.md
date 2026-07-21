# Kali-Metasploitable2-Lab
Network reconnaissance and vulnerability assessment lab using Kali Linux and Metasploitable2 with Nmap, Nikto, and structured security analysis.


# Network Reconnaissance & Vulnerability Assessment Lab — Kali Linux + Metasploitable2

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![Target](https://img.shields.io/badge/Target-Metasploitable2-red)
![Environment](https://img.shields.io/badge/Environment-VirtualBox-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## Overview

This repository documents a cybersecurity lab built using **Kali Linux** and **Metasploitable2** within an isolated VirtualBox environment. The objective was to develop practical skills in network reconnaissance, host discovery, service enumeration, vulnerability assessment, and security analysis using industry-standard tools.

The lab emphasizes structured reconnaissance and documentation as the foundation of penetration testing and security assessments.

---

# Project Objectives

- Build an isolated penetration testing lab
- Configure communication between attacker and target machines
- Perform network reconnaissance
- Discover live hosts
- Enumerate open ports and services
- Identify service versions
- Analyze exposed services and potential security risks
- Document findings using a structured assessment approach

---

# Project Implementation

## Lab Setup

Configured an isolated VirtualBox environment consisting of:

- Kali Linux (Attacker)
- Metasploitable2 (Target)

Verified successful communication between both systems before beginning reconnaissance activities.

---

## Network Discovery

Performed network discovery to identify reachable hosts within the lab network.

Activities included:

- Host discovery
- Connectivity verification
- Network validation

---

## Service Enumeration

Enumerated exposed services running on the target machine.

Information collected included:

- Open TCP ports
- Running services
- Service versions
- Operating system fingerprints (where available)

---

## Security Assessment

Reviewed exposed services to understand their purpose and potential security implications.

Focused on identifying:

- Legacy services
- Misconfigurations
- Publicly exposed services
- Services commonly associated with known vulnerabilities

---

## Reconnaissance Tools Used

The following tools were used during assessment:

- Nmap
- Nikto
- Linux Networking Utilities

---

# Skills Demonstrated

- Network Reconnaissance
- Host Discovery
- Port Enumeration
- Service Enumeration
- Version Detection
- Vulnerability Assessment
- Linux Networking
- Security Documentation
- Technical Reporting

---

# Technologies Used

| Category | Technology |
|----------|------------|
| Attacker | Kali Linux |
| Target | Metasploitable2 |
| Virtualization | VirtualBox |
| Scanner | Nmap |
| Web Scanner | Nikto |

---

# Screenshots

The repository includes screenshots demonstrating:

- Lab Overview
- Network Configuration
- Connectivity Verification
- Host Discovery
- Port Enumeration
- Version Detection
- Web Enumeration
- Security Findings
- Service Analysis

---

# Challenges Encountered

During the assessment, several networking issues were encountered and resolved.

Examples include:

- Virtual machine communication issues caused by adapter configuration
- Troubleshooting VirtualBox networking modes
- Validating connectivity before scanning
- Resolving routing issues between attacker and target systems

---

# Key Learnings

This project strengthened practical knowledge of:

- Virtual lab configuration
- Network reconnaissance methodology
- Service identification
- Version detection
- Security assessment fundamentals
- VirtualBox networking
- Structured documentation

---

# Future Enhancements

Potential improvements include:

- Add additional intentionally vulnerable targets
- Expand service enumeration techniques
- Compare results using multiple scanners
- Document additional network assessment methodologies

---

# Repository Structure

```
Kali-Metasploitable2-Lab/
│
├── README.md
├── INFRASTRUCTURE.md
└── screenshots/
```

---

## Disclaimer

This project was performed exclusively within an isolated laboratory environment using intentionally vulnerable systems owned and controlled by the author. No unauthorized systems were targeted.
