Task 1 - Network Port Scanning

Objective
To scan my local network and identify open ports using Nmap.

IP Range
192.168.1.0/24

Devices Found
8 hosts were detected in the network.

Open Ports Identified

Router (192.168.1.1)
- 21 (FTP)
- 53 (DNS)
- 80 (HTTP)
- 443 (HTTPS)

My System (192.168.1.52)
- 135 (MSRPC)
- 139 (NetBIOS)
- 445 (Microsoft-DS)
- 3306 (MySQL)
- 7070 (RealServer)

Security Risks Observed
- FTP can allow unauthorized access.
- MySQL exposure can risk database security.
- Port 445 can be exploited by SMB attacks.
- HTTP is not encrypted.


