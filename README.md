# Cybersecurity Lab — Task 1: Foundation & Environment Setup

**Timeline:** Days 1–12
**Program:** ApexPlanet Cybersecurity Internship

## About This Repo

This repo documents my work building strong fundamentals in cybersecurity, networking, and cryptography, and setting up a personal, isolated penetration-testing lab.

## Objective

Build a working understanding of:
- The CIA Triad (Confidentiality, Integrity, Availability)
- Common threat types (Phishing, Malware, DDoS, SQL Injection, Brute Force, Ransomware)
- Attack vectors (Social Engineering, Wireless Attacks, Insider Threats)

...and set up a hands-on hacking lab to practice safely.

## What's Inside

| File / Folder | Description |
|---|---|
| [`notes.md`](./notes.md) | Full study notes covering Cybersecurity Basics, Lab Setup, Linux Fundamentals, Networking Basics, Cryptography Basics, and Tool Familiarization |
| [`linux-cheatsheet.md`](./linux-cheatsheet.md) | Standalone quick-reference for Linux file navigation, permissions, package management, and networking commands |
| [`screenshots/`](./screenshots) | Evidence of lab setup: Kali desktop, Metasploitable2/DVWA, network config, and a Wireshark test capture |

## Lab Environment

- **Attacker machine:** Kali Linux
- **Target machine:** Metasploitable2 / DVWA (Damn Vulnerable Web App)
- **Hypervisor:** VirtualBox
- **Network:** Isolated Host-Only Adapter (no internet/LAN access from either VM)

## Tools Covered

- Wireshark (packet capture)
- Nmap (network scanning)
- Burp Suite (web proxy)
- Netcat (network debugging)

## Status

- [x] Lab environment planned and documented
- [ ] Kali + Metasploitable2/DVWA installed and networked
- [ ] Screenshots captured
- [ ] 5-minute video walkthrough recorded

## Disclaimer

This lab is fully isolated (host-only network) and used strictly for educational purposes on machines I own and control. No techniques here are applied against systems without authorization.
