# 03. Networking Basics: Interview Q&A

## Basic Questions

**Q1. What is a network?**
Two or more devices connected to share data and resources.

**Q2. What is an IP address?**
A unique address that identifies a device on a network. IPv4 example: `192.168.1.10` (32-bit). IPv6 is longer (128-bit).

**Q3. Public vs private IP?**
Public IPs are reachable on the internet. Private IPs are used inside local networks (`10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`).

**Q4. What is DNS?**
Domain Name System. It converts domain names (google.com) into IP addresses.

**Q5. What is DHCP?**
Automatically assigns IP addresses to devices on a network.

**Q6. What is a subnet mask and default gateway?**
The subnet mask defines the network and host portion of an IP. The default gateway is the router that connects your network to other networks or the internet.

**Q7. What is a port? Name common ports.**
A port identifies a specific service on a machine.

| Port | Service |
|------|---------|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 1521 | Oracle DB |
| 3389 | RDP |

**Q8. What is the client-server model?**
The client sends a request (browser, app) and the server processes it and sends a response (web server, database server).

**Q9. TCP vs UDP?**
- TCP: reliable, connection-oriented, ordered (web, email, file transfer)
- UDP: faster, no guarantee of delivery (video streaming, DNS, VoIP)

**Q10. HTTP vs HTTPS?**
HTTPS is HTTP with SSL/TLS encryption, so data is secure.

**Q11. What does `ping` do?**
Tests connectivity to another host using ICMP and shows response time. `ping google.com`. If it fails, the host may be down, blocked by a firewall, or there is a network issue.

**Q12. What is `traceroute` / `tracert`?**
Shows the path (hops) a packet takes to reach the destination. Helps find where the delay or failure occurs.

**Q13. What is `nslookup`?**
Checks DNS resolution. `nslookup google.com` shows the IP for the domain.

**Q14. What is `netstat`?**
Shows network connections and listening ports. `netstat -tulnp` (Linux).

**Q15. `ipconfig` vs `ifconfig`?**
`ipconfig` (Windows) and `ifconfig` / `ip a` (Linux) show IP configuration.

## Intermediate Questions

**Q16. What is the OSI model?**
Seven layers: Physical, Data Link, Network, Transport, Session, Presentation, Application.
Memory trick: *Please Do Not Throw Sausage Pizza Away.*

**Q17. What is a firewall?**
A security system that allows or blocks traffic based on rules (IP, port, protocol).

**Q18. What is a VPN?**
Creates a secure, encrypted tunnel over the internet to access a private network.

**Q19. What is NAT?**
Network Address Translation. Lets multiple private IPs share one public IP.

**Q20. LAN vs WAN?**
LAN covers a small area (office). WAN covers a large area (cities or countries, e.g., the internet).

**Q21. What is a MAC address?**
A unique hardware address of a network card (physical address).

**Q22. Hub vs switch vs router?**
- Hub: sends data to all devices (outdated)
- Switch: sends data to the specific device within a LAN
- Router: connects different networks

**Q23. What is latency vs bandwidth?**
Latency is delay in response time. Bandwidth is the maximum data capacity of the link.

**Q24. What happens when you type a URL in a browser?**
Browser checks cache, DNS resolves the domain to an IP, a TCP connection is made (and TLS for HTTPS), the browser sends an HTTP request, the server responds, and the browser renders the page.

**Q25. A user cannot access a website. What do you check?**
1. Is it only this user or everyone?
2. Check internet connection and `ping` the gateway
3. `nslookup` for DNS resolution
4. `ping` / `curl` the server
5. Check proxy/firewall and port reachability
6. Escalate to the network team with findings

## Quick Revision

```
IP, Subnet, Gateway, DNS, DHCP
TCP vs UDP, HTTP vs HTTPS
Ports: 21 22 25 53 80 443 3306 1521 3389
ping tracert nslookup netstat ipconfig/ifconfig
Client-Server, OSI (7 layers)
```
