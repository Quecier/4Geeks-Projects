
# DMZ Configuration Report with Cisco Packet Tracer

### 1. Lab Objective

> Briefly explain what was intended to be achieved with this lab. 

**Example:**  
Configure a secure DMZ using a Cisco ISR router, applying NAT and ACLs to control traffic between LAN, DMZ, and the external network.
Host a web server accessible from the Internet while maintaining the security of its internal network. Applying NAT and ACLs to control traffic between LAN, DMZ, and the external network.

### 2. Implemented Topology

> Describe the network. You can include an image if the software allows it (Packet Tracer screenshot).

- Number of networks: 3
- Devices used: 7
- Brief description of the function of each zone (LAN, DMZ, External).
LAN=The trusted internal network used by employees and company devices.
DMZ=A separate network for public-facing servers that protects the internal network.
Externals=The public Internet, where all outside users and traffic originate.


### 3. IP Addressing Plan

Complete the table with the assigned IPs (you can copy it from the statement if it hasn't changed).

| Device                  | IP              | Mask              | Gateway           |
|-------------------------|-----------------|-------------------|-------------------|
| PC_Internal                  |192.168.1.10                   | 255.255.255.0                  |192.168.1.1
| Server_DMZ              |192.168.2.10                 |255.255.255.0                   |192.168.2.1                   |
| PC_External             |192.168.3.10                 |255.255.255.0                   |192.168.3.1                   |
| Router_FW Gi0/0 (LAN)   192.168.1.1 255.255.255.0|                 | no shutdown                  |exit                   |
| Router_FW Gi0/1 (DMZ)   |192.168.2.1 255.255.255.0                 |no shutdown                   |exit                   |
| Router_FW Gi0/2 (Ext)   |192.168.3.1 255.255.255.0                 | no shutdown                  |exit                   |

### 4. Applied Configuration (Summary)

> Summarize the most relevant commands or steps you executed. Use text + code snippets as needed.

- Interfaces configured with `ip address`=Assigned IP addresses to all router interfaces using the ip address command and enabled them with no shutdown
- NAT:So users on the external network can access the DMZ web server.
```bash ip nat inside source static 192.168.2.10 192.168.3.1
ip nat inside source static 192.168.2.10 192.168.3.1
```
- ACLs:block all traffic from the DMZ to the Internal LAN for security.
```bash=access-list 100 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 100 permit ip any any
access-list 101 permit tcp any host 192.168.3.1 eq 80
access-list 100 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
```

### 5. Verifications Performed

> Describe the tests and their results. Include screenshots or command outputs if possible.

- `ping` from PC_Internal to the router: ✅
- Web access from PC_External: ✅
- Blocking access from DMZ to LAN: ✅
These tests confirmed that the router interfaces, NAT configuration, and ACLs were working correctly and that the DMZ was properly secured.
### 6. Conclusions and Recommendations

> What did you learn from this exercise? What would you improve?

**Example:**  
I learned to apply NAT and ACLs in a simulated environment. I recommend verifying basic connectivity before applying firewall rules, as an IP error can block everything.
I learned how to configure a DMZ, apply NAT, and use ACLs to control network traffic. I recommend testing connectivity before adding security rules to avoid configuration issues.
### 7. Evidence Screenshots

> Attach here (or in an annexed PDF) the requested screenshots: pings, browser, `show` commands, etc.

