# Network Scanning and Information Gathering using Nmap

## Project Overview

This project demonstrates network scanning and information gathering techniques using Nmap (Network Mapper). The objective of the project is to identify active hosts on a network, discover open ports, detect running services, and determine operating system information of a target machine.

Network reconnaissance is an important phase of cybersecurity assessment that helps security professionals understand network architecture and identify accessible services.

---

## Objectives

- Discover active devices on a network
- Identify open TCP ports
- Detect running services and versions
- Determine operating system information
- Understand basic network reconnaissance techniques

---

## Tools Used

- Nmap 7.99
- Windows Command Prompt
- Microsoft Windows 11

---

## Network Information

| Parameter | Value |
|------------|------------|
| Target IP Address | 192.168.1.102 |
| Gateway Address | 192.168.1.1 |
| Network Range | 192.168.1.0/24 |
| Operating System | Windows 11 |
| Scan Tool | Nmap |

---

## Commands Executed

### 1. Host Discovery Scan

```bash
nmap -sn 192.168.1.0/24
```

Purpose:

- Discover active hosts within the network range
- Identify devices currently connected to the network

---

### 2. Service Version Detection

```bash
nmap -sV 192.168.1.102
```

Purpose:

- Detect open ports
- Identify running services and versions

---

### 3. Operating System Detection

```bash
nmap -O 192.168.1.102
```

Purpose:

- Identify operating system details
- Determine device characteristics

---

## Scan Results

### Host Discovery Results

The scan identified four active hosts on the network.

Detected Hosts:

```text
192.168.1.1
192.168.1.100
192.168.1.101
192.168.1.102
```

Summary:

```text
256 IP addresses scanned
4 hosts up
```

---

### Open Ports Identified

| Port | Protocol | Service |
|--------|--------|--------|
| 135 | TCP | MSRPC |
| 139 | TCP | NetBIOS Session Service |
| 445 | TCP | Microsoft Directory Services |

---

### Service Detection Results

#### Port 135 – MSRPC

Microsoft Remote Procedure Call service used for communication between Windows applications and services.

#### Port 139 – NetBIOS Session Service

Provides file and printer sharing functionality within Windows networks.

#### Port 445 – Microsoft Directory Services

Associated with SMB protocol for file sharing and network resource access.

---

### Operating System Detection

Nmap successfully identified the operating system as:

```text
Microsoft Windows 11
Version 24H2 – 25H2
```

Additional Information:

```text
Device Type: General Purpose Computer
Network Distance: 0 Hops
```

---

## Observations

- Four active hosts were detected on the local network.
- Three TCP ports were identified as open on the target system.
- Windows networking services were successfully enumerated.
- Nmap accurately identified the operating system as Microsoft Windows 11.
- Network reconnaissance techniques provided detailed information about the target host.

---

## Learning Outcomes

- Network Reconnaissance
- Host Discovery Techniques
- TCP Port Scanning
- Service Enumeration
- Operating System Fingerprinting
- Information Gathering Methodologies
- Basic Cybersecurity Assessment Skills

---

## Conclusion

This project successfully demonstrated the use of Nmap for network scanning and information gathering. Active hosts were discovered, open ports were identified, services were enumerated, and operating system information was obtained. The exercise enhanced practical knowledge of network reconnaissance techniques and cybersecurity fundamentals.

---

## Screenshot References

1. 01_ipconfig.png
2. 02_host_discovery_scan.png
3. 03_service_detection_scan.png
4. 04_os_detection_scan.png
