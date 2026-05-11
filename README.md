# Network-Attacks-and-Defenses-Cybersecurity-Assignment
Simulate a DDoS attack in a controlled lab environment and secure a wireless network while analyzing traffic using Wireshark.
# Network Attacks and Defenses Lab

## Overview

This project demonstrates a controlled network attack simulation and traffic analysis in a safe lab environment. The assignment focuses on understanding how excessive traffic affects network services and how network defenders can monitor and analyze suspicious activity using Wireshark.

The project also includes wireless network security practices such as enabling WPA2/WPA3 encryption and disabling WPS.

---

# Objectives

- Simulate controlled DoS/SYN flood traffic in a private lab
- Analyze network packets using Wireshark
- Monitor TCP and HTTP traffic
- Understand SYN packet behavior
- Secure a wireless network
- Document attack and defense techniques

---

# Lab Environment

## Devices Used

- Windows 10 Host Machine
- Kali Linux Virtual Machine

## Virtualization Software

- VMware Workstation

## Network Configuration

- VMware Host-only Network (VMnet1)

## IP Addresses

| Device | IP Address |
|---|---|
| Windows Host | 192.168.188.1 |
| Kali Linux VM | 192.168.188.128 |

---

# Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Packet capture and analysis |
| Python HTTP Server | Local web server |
| hping3 | Controlled SYN flood simulation |
| VMware Workstation | Virtualization environment |
| CMD / Terminal | Network commands |

---

# Practical Steps

## 1. Network Connectivity Test

### Windows CMD

```cmd
ipconfig

Kali Linux
ip a
Ping Test
ping 192.168.188.1

Result:
Successful communication between Kali VM and Windows host.

2. Local Web Server Setup

A simple Python HTTP server was started on Windows.

Command Used
python -m http.server 8080

The server was successfully accessed from Kali Linux using:

http://192.168.188.1:8080

3. Packet Capture with Wireshark

Wireshark was used to capture and analyze network traffic on VMware Network Adapter VMnet1.

Filters Used
HTTP Traffic
http
TCP Traffic
tcp
SYN Traffic
tcp.flags.syn == 1

4. Controlled SYN Flood Simulation

A controlled SYN flood simulation was performed inside the isolated lab environment using hping3.

Command Used
sudo hping3 --flood --syn -p 8080 192.168.188.1

Observations
Increased packet rate
Large amount of TCP SYN packets
Increased traffic activity in Wireshark
Visible traffic spikes in IO Graph

5. Wireshark Analysis

The following Wireshark analysis tools were used:

Protocol Hierarchy
Conversations
IO Graph
TCP Packet Analysis

These tools helped identify traffic behavior and communication between systems.

6. Wireless Network Security

The wireless network was reviewed and secured by:

Using WPA2/WPA3 encryption
Disabling WPS
Changing default credentials
Using a strong Wi-Fi password

Screenshots Included

The repository contains screenshots of:

Successful ping test
Python web server running
Browser access to web server
Wireshark packet capture
SYN/TCP traffic
hping3 running
Protocol Hierarchy
Conversations
IO Graph
Wireless security settings

Key Learning Outcomes

This project improved understanding of:

Network traffic analysis
Packet capture techniques
SYN flood behavior
Defensive monitoring
Wireless network security
Safe cybersecurity lab practices

Ethical Considerations

All activities in this project were performed ONLY in a private lab environment for educational purposes.

No public systems or unauthorized targets were attacked.

Author

Abdurrahmon Idris
