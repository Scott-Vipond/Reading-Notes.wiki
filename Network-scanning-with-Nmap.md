## Network scanning with NMAP
A port scanner can be used to determine if a network port is in one of three states: open, filtered or silent, or closed.  This tool enables technicians to diagnosis connectivity and network issues.  In addition to the diagnostic applications, it can be used to determine if other services, such as VPN servers, proxy servers, or firewalls are active on a network.

Port scanners function by sending a connect request to specific TCP or UDP ports on a computer and then record the response if one is received.  Computers will respond in one of three ways.  First, they will acknowledge the request and wait for further interactions from the scanner.  Second, they will send a response back stating the port is unavailable or not in use at this time.  Finally, the computer may not even respond indicating the communication is blocked, the port is being filtered, or the connection was dropped.

Nmap is an open-source port scanner with different tools built into the program.  There are multiple methods of scanning ports to include a ping scan, TCP half open scan, TCP connect scan, UDP scan, and stealth scan.  Each method has benefits for the network administrator as well as the attacker.  

Fortunately, there are ways to detect port scans by using a port scan detector application.  Additionally, using an intrusion detection system can detect port scans.

Network professionals should run port scans periodically on their network to ensure only those ports that are required for business functions are open.  Closing the remaining ports will help ensure perimeter security and decrease the attack surface of the network.

### Reading
•	[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques)

•	[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
