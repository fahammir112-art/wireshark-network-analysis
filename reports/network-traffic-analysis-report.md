
# Network Traffic Analysis and Port Scan Detection Using Wireshark and Nmap

## 1. Project Overview

This project focuses on analyzing network traffic and identifying common network activities using Wireshark and Nmap. A controlled virtual lab environment was created using Kali Linux and Ubuntu virtual machines connected through a VirtualBox Host-Only Network.

The project demonstrates practical analysis of ICMP communication, TCP connection establishment, and TCP SYN port scanning. Packet captures were examined in Wireshark to understand network communication patterns and identify responses from the target system.

## 2. Project Objectives

- Capture and analyze network traffic using Wireshark.
- Understand ICMP Echo Request and Echo Reply packets.
- Examine the TCP three-way handshake.
- Perform TCP SYN port scanning using Nmap.
- Identify open and closed TCP ports through packet analysis.
- Understand how network traffic analysis supports network troubleshooting and security monitoring.

## 3. Lab Environment

### 3.1 Virtual Machines

| Component | Configuration |
|---|---|
| Attacker / Analysis Machine | Kali Linux |
| Target Machine | Ubuntu Linux |
| Packet Analysis Tool | Wireshark 4.6.6 |
| Network Scanning Tool | Nmap |
| Virtualization Platform | Oracle VirtualBox |
| Network Configuration | Host-Only Network |

### 3.2 Network Configuration

| Machine | Network Interface | IP Address |
|---|---|---|
| Kali Linux | eth1 | 192.168.56.102 |
| Ubuntu Linux | enp0s8 | 192.168.56.101 |

Both virtual machines communicated through the VirtualBox Host-Only Network (192.168.56.0/24).

### 3.3 Project Directory Structure

```text
wireshark-network-analysis/
├── captures/
│   ├── icmp-ping-analysis.pcapng
│   ├── nmap-port-scan-analysis.pcapng
│   └── tcp-three-way-handshake.pcapng
├── reports/
│   └── network-traffic-analysis-report.md
└── screenshots/
    ├── 01-kali-network-configuration.png
    ├── 02-ubuntu-network-configuration.png
    └── ...
```


## 4. ICMP Traffic Analysis

### 4.1 Objective

The objective of this activity was to capture and analyze ICMP packets exchanged between Kali Linux and Ubuntu Linux. This helped demonstrate how network connectivity is tested using the ping utility.

### 4.2 Procedure

1. Started Wireshark on Kali Linux.
2. Selected the `eth1` network interface.
3. Started packet capture.
4. Used the ping command to send ICMP Echo Requests to Ubuntu.

Command executed:

```bash
ping -4 -c 5 192.168.56.101
```

5. Applied the Wireshark display filter:

```text
icmp
```

6. Examined the ICMP Echo Request and Echo Reply packets.

### 4.3 Packet Analysis

Two important ICMP packet types were observed:

| ICMP Packet | Type | Code | Purpose |
|---|---:|---:|---|
| Echo Request | 8 | 0 | Sent by Kali to check connectivity |
| Echo Reply | 0 | 0 | Sent by Ubuntu in response |

**Source:** 192.168.56.102 (Kali Linux)

**Destination:** 192.168.56.101 (Ubuntu Linux)

The Echo Request packet was sent from Kali Linux to Ubuntu Linux. Ubuntu responded with an Echo Reply, indicating that the target was reachable through the host-only network.

### 4.4 Findings

- ICMP communication between the two virtual machines was successful.
- Echo Request packets (Type 8) were observed.
- Echo Reply packets (Type 0) were observed.
- The communication confirmed IPv4 network connectivity between Kali and Ubuntu.

### 4.5 Security Relevance

ICMP is useful for network troubleshooting and connectivity testing. However, excessive or unusual ICMP traffic can also be relevant during security monitoring because it may indicate network reconnaissance or certain types of network attacks.

## 5. TCP Three-Way Handshake Analysis

### 5.1 Objective

The objective of this activity was to capture and analyze the TCP three-way handshake between Kali Linux and Ubuntu Linux. This process demonstrates how two systems establish a TCP connection before exchanging application data.

### 5.2 Procedure

1. Started Wireshark on Kali Linux.
2. Selected the `eth1` interface and started packet capture.
3. Used Netcat to test connectivity to the Ubuntu SSH service.

Command executed:

```bash
nc -vz 192.168.56.101 22
```

4. Applied the following Wireshark display filter:

```text
tcp.port == 22
```

5. Examined the three packets involved in establishing the TCP connection.

### 5.3 TCP Three-Way Handshake

The TCP connection establishment process consists of three steps:

**Step 1: SYN (Synchronize)**

Kali Linux sent a SYN packet to Ubuntu Linux to request a TCP connection.

**Step 2: SYN-ACK (Synchronize-Acknowledgment)**

Ubuntu Linux responded with a SYN-ACK packet, acknowledging the connection request and indicating readiness to establish the connection.

**Step 3: ACK (Acknowledgment)**

Kali Linux sent an ACK packet to acknowledge Ubuntu's response. The TCP connection was successfully established.

### 5.4 Packet Analysis

| Packet | Source | Destination | TCP Flags |
|---|---|---|---|
| SYN | Kali | Ubuntu | SYN = 1 |
| SYN-ACK | Ubuntu | Kali | SYN = 1, ACK = 1 |
| ACK | Kali | Ubuntu | ACK = 1 |

**Source IP:** 192.168.56.102 (Kali Linux)

**Destination IP:** 192.168.56.101 (Ubuntu Linux)

### 5.5 Findings

- The TCP three-way handshake was successfully observed.
- All three stages of TCP connection establishment were identified.
- The Ubuntu SSH service on port 22 accepted the connection request.
- The successful handshake demonstrated TCP connectivity between the two virtual machines.

### 5.6 Security Relevance

TCP handshake analysis helps security analysts understand normal connection behavior and identify suspicious activity.

Repeated SYN packets without corresponding successful handshakes may indicate a SYN flood attempt or network scanning activity. Monitoring TCP flags and connection patterns can help identify unusual network behavior.


## 6. Nmap SYN Port Scan Analysis

### 6.1 Objective

The objective of this activity was to perform a TCP SYN scan against the Ubuntu machine using Nmap and analyze the generated network traffic in Wireshark.

The scan helped identify how a scanning tool probes TCP ports and how the target system responds to open and closed ports.

### 6.2 Procedure

1. Started Wireshark on Kali Linux.
2. Selected the `eth1` interface and started packet capture.
3. Executed an Nmap SYN scan against the Ubuntu machine.

Command executed:

```bash
sudo nmap -n -sS -p 1-1000 192.168.56.101
```

**Command explanation:**

- `sudo`: Runs Nmap with elevated privileges.
- `-n`: Disables DNS resolution.
- `-sS`: Performs a TCP SYN scan.
- `-p 1-1000`: Scans TCP ports 1 through 1000.
- `192.168.56.101`: Target Ubuntu IP address.

4. Saved the packet capture as `nmap-port-scan-analysis.pcapng`.
5. Applied Wireshark display filters to examine outgoing SYN packets and incoming responses.

### 6.3 SYN Scan Packet Analysis

During a TCP SYN scan, Nmap sends SYN packets to the target ports and analyzes the responses.

Three important traffic patterns were observed:

**1. SYN Probe**

Kali Linux sent TCP SYN packets to different ports on Ubuntu to check their status.

**2. SYN-ACK Response**

Ubuntu responded with SYN-ACK packets for ports that accepted the connection attempt.

**3. RST Response**

Ubuntu responded with RST packets for closed ports, indicating that the connection request was not accepted.

### 6.4 Wireshark Display Filters

| Purpose | Display Filter |
|---|---|
| Outgoing SYN probes | `ip.src == 192.168.56.102 && tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK responses | `ip.src == 192.168.56.101 && tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| RST responses | `ip.src == 192.168.56.101 && tcp.flags.reset == 1` |

### 6.5 Findings

- Nmap successfully performed a TCP SYN scan against the Ubuntu machine.
- SYN probes were observed travelling from Kali to Ubuntu.
- SYN-ACK responses were observed for ports 22 and 443.
- RST responses were observed for closed ports.
- The packet analysis demonstrated how TCP responses help determine port states.

The observed SYN-ACK responses indicated that ports 22 and 443 accepted TCP connection attempts during the scan. Application services were not independently verified as part of this analysis.

### 6.6 Security Relevance

Port scanning is commonly used during network reconnaissance to identify accessible services on a target system.

Security analysts can monitor unusual patterns such as:

- Repeated connection attempts to multiple ports.
- Large numbers of SYN packets from a single source.
- Sequential probing of TCP ports.
- Unexpected connection attempts against sensitive systems.

Detecting these patterns can help identify reconnaissance activity and support network security monitoring.


## 7. Overall Findings

The project successfully demonstrated network traffic capture, analysis, and port scanning in a controlled virtual environment.

The major findings are summarized below:

| Activity | Observation | Result |
|---|---|---|
| ICMP Analysis | Echo Request and Echo Reply packets observed | Successful connectivity |
| TCP Handshake | SYN, SYN-ACK, and ACK packets identified | Connection established |
| Nmap SYN Scan | SYN probes sent to ports 1–1000 | Scan completed |
| Open Port Responses | SYN-ACK responses from ports 22 and 443 | TCP connection attempts accepted |
| Closed Port Responses | RST responses observed | Connection attempts rejected |

## 8. Conclusion

This project provided practical experience in network traffic analysis using Wireshark and network scanning using Nmap.

Through ICMP analysis, TCP handshake inspection, and SYN port scanning, the project demonstrated how network packets can be examined to understand communication between systems and identify accessible TCP ports.

The activities improved understanding of TCP/IP communication, packet-level troubleshooting, port states, and network reconnaissance techniques.

These skills are useful in cybersecurity roles such as Security Operations Center (SOC) analysis, network security monitoring, and vulnerability assessment.

## 9. Limitations

- Testing was performed in an isolated VirtualBox Host-Only Network.
- Only a limited range of TCP ports (1–1000) was scanned.
- The project focused on packet-level analysis rather than automated intrusion detection.
- Application services were not independently verified for every observed open port.
- The findings represent controlled lab activity and should not be treated as a complete security assessment of the target system.

## 10. Tools and Technologies Used

- **Kali Linux:** Source machine for traffic generation and analysis.
- **Ubuntu Linux:** Target machine.
- **Wireshark:** Network packet capture and analysis.
- **Nmap:** TCP SYN port scanning.
- **Netcat:** TCP connectivity testing.
- **Oracle VirtualBox:** Virtual lab environment.
- **ICMP and TCP/IP:** Network protocols analyzed.


## 11. Screenshot Evidence

The following screenshots document the lab configuration, packet captures, and network traffic analysis performed during this project.

| No. | Screenshot | Evidence |
|---|---|---|
| 01 | 01-kali-network-configuration.png | Kali network configuration |
| 02 | 02-ubuntu-network-configuration.png | Ubuntu network configuration |
| 03 | 03-successful-icmp-ping.png | Successful ICMP connectivity test |
| 04 | 04-icmp-echo-request.png | ICMP Echo Request packet |
| 05 | 05-icmp-echo-reply.png | ICMP Echo Reply packet |
| 06 | 06-tcp-syn-packet.png | TCP SYN packet |
| 07 | 07-tcp-syn-ack-packet.png | TCP SYN-ACK packet |
| 08 | 08-tcp-ack-packet.png | TCP ACK packet |
| 09 | 09-nmap-port-scan-results.png | Nmap scan results |
| 10 | 10-nmap-syn-scan-traffic.png | Nmap SYN scan traffic |
| 11 | 11-nmap-open-port-responses.png | Responses from open ports |
| 12 | 12-nmap-closed-port-responses.png | Responses from closed ports |

All screenshots are stored in the `screenshots/` directory of this project.
