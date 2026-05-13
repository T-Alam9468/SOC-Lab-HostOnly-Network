# 🛡️ SOC Lab: Host-Only Network Simulation

## Overview
This project builds an isolated SOC-style virtual lab using VirtualBox to simulate attacker and victim communication in a controlled environment.

## Architecture
Kali Linux (Attacker) ↔ Host-Only Network ↔ Windows 10 (Victim)

## Objectives
- Build isolated security testing environment
- Simulate attacker-victim communication
- Validate network segmentation
- Prepare foundation for SOC detection labs

## Tools
- VirtualBox
- Kali Linux
- Windows 10
- Host-Only Adapter

## Key Findings
- Successful ICMP communication between VMs
- No internet access confirmed
- Network fully isolated from external systems

## Next Steps
- Install Sysmon on Windows
- Forward logs to Splunk
- Simulate attacks (Nmap, brute force)
- Build detection rules