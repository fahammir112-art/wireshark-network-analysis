
# Network Traffic Analysis and Port Scan Detection

A hands-on network security project using **Wireshark, Nmap, and Kali Linux** to capture, analyze, and investigate network traffic in a controlled virtual lab.

## Project Overview

This project demonstrates packet-level network analysis through three practical activities:

- ICMP traffic analysis to understand network connectivity.
- TCP three-way handshake analysis to examine connection establishment.
- Nmap TCP SYN scanning to identify open and closed port responses.

The lab uses Kali Linux as the analysis machine and Ubuntu Linux as the target machine.

## Objectives

- Capture and inspect network packets using Wireshark.
- Understand ICMP Echo Request and Echo Reply messages.
- Analyze TCP SYN, SYN-ACK, and ACK packets.
- Perform TCP SYN port scanning using Nmap.
- Identify responses associated with open and closed TCP ports.
- Understand the security relevance of network reconnaissance.

## Lab Environment

| Component | Configuration |
|---|---|
| Analysis Machine | Kali Linux |
| Target Machine | Ubuntu Linux |
| Packet Analyzer | Wireshark 4.6.6 |
| Scanning Tool | Nmap |
| Connectivity Tool | Netcat |
| Virtualization | Oracle VirtualBox |
| Network Type | Host-Only Network |

### Network Configuration

| Machine | IP Address |
|---|---|
| Kali Linux | 192.168.56.102 |
| Ubuntu Linux | 192.168.56.101 |

## Tools and Technologies

- Wireshark
- Nmap
- Netcat
- Kali Linux
- Ubuntu Linux
- Oracle VirtualBox
- ICMP
- TCP/IP

## Practical Activities and Findings

### 1. ICMP Traffic Analysis

Captured ICMP traffic between Kali and Ubuntu.

- Identified Echo Request packets (Type 8).
- Identified Echo Reply packets (Type 0).
- Confirmed successful connectivity between both machines.

### 2. TCP Three-Way Handshake

Analyzed TCP connection establishment on port 22.

- SYN: Connection request.
- SYN-ACK: Connection request acknowledged.
- ACK: Connection establishment completed.

### 3. Nmap TCP SYN Port Scan

Executed the following scan:

```bash
sudo nmap -n -sS -p 1-1000 192.168.56.101
```

Findings:

- Observed outgoing TCP SYN probes.
- Observed SYN-ACK responses from ports 22 and 443.
- Observed RST responses from closed ports.
- Examined packet responses using Wireshark display filters.

The SYN-ACK responses indicate that the corresponding TCP connection attempts were accepted.

## Repository Structure

```text
wireshark-network-analysis/
├── captures/
│   ├── icmp-ping-analysis.pcapng
│   ├── nmap-port-scan-analysis.pcapng
│   └── tcp-three-way-handshake.pcapng
├── reports/
│   └── network-traffic-analysis-report.md
├── screenshots/
└── README.md
```

## Project Evidence

All 12 screenshots documenting the lab setup and packet analysis are available in the [`screenshots`](screenshots/) directory.

## Technical Report

For detailed procedures, packet analysis, findings, and limitations, see:

[Network Traffic Analysis Report](reports/network-traffic-analysis-report.md)

## Key Learning Outcomes

- Practical understanding of ICMP and TCP communication.
- Packet capture and filtering using Wireshark.
- TCP connection establishment analysis.
- Network reconnaissance using Nmap.
- Identification of TCP port response patterns.
- Understanding the role of network traffic analysis in security monitoring.

## Disclaimer

This project was conducted in an isolated VirtualBox Host-Only Network for educational purposes. Scanning was limited to the author's own lab environment.
