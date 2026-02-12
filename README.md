Cyber Security Internship – Task 1
Local Network Port Scanning using Nmap
 Objective

The objective of this task was to perform network reconnaissance on a local subnet to identify active hosts and detect open TCP ports in order to understand network exposure and basic security risks.

Tools Used

Nmap (Network Mapper)

macOS Terminal



 Network Details

Environment: Home lab network

IP Range Scanned: 172.20.10.0/28

Subnet Mask: 255.255.255.240

Total Possible Hosts: 16

IP addresses have been masked for security reasons.

Commands Executed
 TCP SYN Scan (Stealth Scan)
sudo nmap -sS 172.20.10.0/28 -oN scan_results.txt

Service & OS Detection Scan
sudo nmap -sS -sV -O 172.20.10.0/28 -oN detailed_scan.txt

Open Ports Identified
Port	Service	Description
22	SSH	Secure remote login
80	HTTP	Web service (unencrypted)
443	HTTPS	Secure web service

(Note: Host IP addresses are masked.)

 Security Risk Analysis
 Port 22 (SSH)

Allows remote access.

Risk of brute-force attacks if weak passwords are used.

Should use key-based authentication and strong credentials.

 Port 80 (HTTP)

Data transmitted in plaintext.

Vulnerable to man-in-the-middle attacks.

Recommended to redirect to HTTPS.

 Port 443 (HTTPS)

Encrypted communication.

Lower risk when properly configured.

Requires valid TLS configuration.

Security Recommendations

Close unused ports.

Use firewall rules to restrict access.

Enable strong authentication mechanisms.

Keep services updated with latest security patches.

Monitor network activity using IDS/IPS tools.

 Key Concepts Learned

TCP SYN (Stealth) scanning

Network reconnaissance

Open port identification

Service version detection

Basic attack surface analysis

Conclusion

This task helped me understand how network scanning works and how exposed services can increase the attack surface of a system. It also reinforced the importance of securing open ports and minimizing unnecessary service exposure.
