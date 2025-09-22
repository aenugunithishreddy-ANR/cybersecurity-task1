Cybersecurity Task 1 — Local Network Port Scan

Student / Intern:Aenugu.Nithish Reddy  
Date: 22-09-2025  

---

Objective
Scan the local network to discover active hosts, open ports, and assess possible risks.

Tools Used
- Nmap 7.98 (Windows)
- Command Prompt (Administrator mode)
- Screenshots saved as evidence

Network Scanned
192.168.0.0/24

Command Used
nmap -sS 192.168.0.0/24 -oN nmap_results.txt

Findings
The Nmap SYN scan of 192.168.0.0/24 detected 5 active hosts.  
- The TP-Link router (192.168.0.1) exposed SSH (22), DNS (53), HTTP (80), and UPnP (1900).  
- One host (192.168.0.101) showed a filtered SIP service on port 5060, suggesting VoIP usage.  
- Two devices (192.168.0.100 and 192.168.0.107) had no open ports or were fully filtered.  
- The scanning host itself (192.168.0.103) revealed open Windows services (135, 139, 445) and a BitTorrent tracker port (6881).  

Risks & Recommendations
- Router’s SSH and UPnP ports may allow remote access or discovery — restrict access.  
- Windows SMB/NetBIOS ports (135, 139, 445) are often exploited — block from external networks.  
- BitTorrent port (6881) increases attack surface — disable if not required.  
- General: close unused ports, enable firewalls, and apply security updates.  

Files Included
- nmap_results.txt
- Screenshots (ipconfig, nmap running, nmap results)

Conclusion
This task demonstrated how to use Nmap to scan a local network, identify active devices, and analyze open ports.  
It highlighted potential risks in exposed router services and Windows SMB ports, reinforcing the need for firewall rules and secure configurations.