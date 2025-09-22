# INTERNSHIP-TASK-1-ELEVATORY-LABS
Learn to discover open ports on devices in your local network to understand network exposure.
# Scanning Local Network for Open Ports

## Overview
This project involves performing a local network port scanning task to identify open, closed, and filtered TCP ports on devices within the network subnet. The goal is to assess network exposure and potential security risks related to active network services.

## Tools Used
- *Nmap (Network Mapper)*: Main tool used to scan the network for open/closed/filtered ports.
- *Wireshark (optional)*: A packet analyzer for deep packet capture and analysis (not used in this task).

## Methodology
1. Identified the local subnet IP range: 192.168.12.0/24.
2. Executed a TCP SYN scan using the command:  
   nmap -sS 192.168.12.0/24
3. Recorded the status of scanned ports on each active host.
4. Saved raw Nmap scan outputs as documentation screenshots.
5. Analyzed scan results to identify network services and assess security exposure.

## Results and Analysis
- Scanned 256 IP addresses in total.
- Several hosts were detected as active with the following findings:

  | Host              | Vendor                | Ports Status                          | Notes                                                                                     |
  |-------------------|-----------------------|-------------------------------------|-------------------------------------------------------------------------------------------|
  | 192.168.12.139    | Apple                 | All ports filtered                   | Strong firewall or filtering controlling network access.                                  |
  | 192.168.12.1      | Hewlett Packard Enterprise | SSH (22), Telnet (23), HTTP (80) open | SSH is secure; Telnet is a security risk if active; HTTP usually for device management.   |
  | 192.168.12.52     | Unknown Vendor        | Major ports closed                  | Indicates secure or inactive system.                                                     |

- Most hosts had either filtered or closed ports, indicating robust security controls.

## Security Insights
- Devices with only filtered or closed ports are actively secured against unauthorized network access.
- Open ports like SSH and HTTP require monitoring, strong authentication, and up-to-date software.
- Devices filtering ports exemplify best practices to minimize attack surfaces.

## Recommendations
- Conduct regular port scans to detect unexpected open services.
- Replace insecure legacy protocols such as Telnet with secure alternatives like SSH.
- Ensure firewalls are configured to block unwanted traffic effectively.

## Background: Ports and Network Scanning
- A port is a virtual doorway for network data into or out of a computer.
- TCP/UDP ports range from 0 to 65535.
- Ports fall into categories:
  - Well-known ports (0–1023) for standard services like FTP (21), SSH (22), HTTP (80).
  - Registered ports (1024–49151) for specific applications.
  - Dynamic/private ports (49152–65535) for temporary connections.
- Open ports indicate active services listening for connections.
- Closed ports reject or ignore connection attempts.
- Nmap was used to perform TCP SYN scanning to map port status on hosts.

## About Wireshark (Optional)
Wireshark is a network protocol analyzer that captures data packets moving through a network in real time. It decodes protocols such as HTTP, TCP, and DNS and helps analyze traffic for problems or suspicious activity.

## Conclusion
This task demonstrated effective network reconnaissance and port scanning to identify and analyze active network services within a local subnet. The findings emphasize the importance of minimizing exposed ports and securing active services to reduce network attack surfaces.

---

This repository contains the network scan results and analysis documentation for educational and security auditing purposes.
