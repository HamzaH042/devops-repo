# Notes

Add your notes here as you progress through this module.

## Template

When creating a new note, you can use this structure:

```markdown
# Topic Name

## Key Concepts

- Point 1
- Point 2

## Commands

`command` - what it does

## Examples

(code examples)

## What I Learned

(your own summary)
```

## Your Notes

- [ ] Add your first note
introduction to networking fundamentals
Overview of computer networks :
- Computer Network: A group of connected devices that communicate and share information or resources.
- LAN (Local Area Network): Connects devices in a small area, such as a home, school or office.
- WAN (Wide Area Network): Connects networks across large geographical areas. Example: The internet.
- Purpose of Networks: Communication, sharing resources and accessing the internet.
- Networking in DevOps: Connects servers, supports application deployment and helps manage infrastructure.
Commands
Not covered in this section.
Examples
- Home Wi-Fi connecting a phone, laptop and TV (LAN).
- The internet connecting devices worldwide (WAN).
- Two servers communicating to exchange data.
What I Learned
Computer networks connect devices so they can communicate and share resources. LAN covers small areas, while WAN covers large areas. In DevOps, networking is important for connecting servers, deploying applications and managing infrastructure.

**5.Switches, Routers and Firewall**

Switch: connects devices with in the same network and manages data flow within a LAN

Routers: Direct traffic between networks and connect different network such as home network to the internet

Firewalls: Acts like a security guard for network. So, it protects network from unauthorised access. Monitors and controls incoming and outgoing network traffic

**6. IP address & MAC address**

IP addresses : unique identifiers for devices on a network 

IPv4: 192.168.0.5, 32 bit address. the format is 4 decimal numbers separated by dots

IPv6: 128 bit address. Format is eight groups of four hexadecimal digits separated by colons 

Importance: They enable devices to communicate and identify each other in a network. Without this devices wouldn't know where to send or receive data 

MAC addresses (media access control): Unique identifier assigned to network interfaces 

Format: 48 bit address

Example: 00:1A:2B:3C:4D:5E 

Function: Operates at data link layer, Facilitates device identification within a local network 

MAC addresses identify each other on a local network, this can be important by ensuring your phone connects to the right Wi-Fi. They also make sure data packets get to the right place 

**7. Ports & Protocols: TCP, UDP**

## **Key Concepts**

**Ports:** Numbered communication endpoints that direct network data to the correct application.

Port 80 = HTTP (web traffic).

Port 443 = HTTPS (secure web traffic).

**Protocols:** Rules that determine how devices send, receive and understand data.

**TCP (Transmission Control Protocol):**

Connection-oriented (establishes a connection first).

Reliable data delivery.

Ensures data arrives in the correct order.

Resends lost data.

Used for web browsing, emails and file transfers.

**UDP (User Datagram Protocol):**

Connectionless (no connection setup required).

Faster but less reliable than TCP.

Does not guarantee data delivery or order.

Used for video streaming, online gaming and DNS.

**TCP vs UDP:**

TCP = Reliability over speed.

UDP = Speed over reliability.

## **Commands**

Not covered in this section.

## **Examples**

**TCP:** Sending an email or downloading a file where all data must arrive correctly.

**UDP:** Watching a live stream or playing an online game where speed is important.

## **What I Learned**

Ports direct data to the correct application, while protocols define how devices communicate. TCP provides reliable data delivery, whereas UDP is faster but does not guarantee delivery. The main difference is that TCP prioritises reliability and UDP prioritises speed.

**9. The 7-layers of the OSI Model**

## **Key Concepts**

- **OSI Model:** A standard framework that explains how devices communicate over a network. It has 7 layers.
- **Why it's important:** Makes network communication easier to understand, manage and troubleshoot.

**The 7 Layers (Top to Bottom):**

1. **Application (Layer 7):** Provides network services to applications. Examples: HTTP, FTP, SMTP.
2. **Presentation (Layer 6):** Translates data into readable formats and handles encryption. Examples: SSL/TLS, JPEG.
3. **Session (Layer 5):** Starts, manages and ends communication sessions.
4. **Transport (Layer 4):** Handles end-to-end data delivery. Uses TCP and UDP.
5. **Network (Layer 3):** Handles IP addresses, packets and routing. Uses routers.
6. **Data Link (Layer 2):** Transfers data between directly connected devices using MAC addresses and frames. Uses switches.
7. **Physical (Layer 1):** Transmits raw bits through cables, fibre and Wi-Fi signals.

## **Commands**

Not covered in this section.

## **Examples**

- **Layer 7:** Opening a website using HTTP.
- **Layer 4:** TCP ensures data arrives reliably.
- **Layer 3:** A router directs data to the correct destination.
- **Layer 2:** A switch forwards data using MAC addresses.
- **Layer 1:** Ethernet cables carry data between devices.

## **What I Learned**

The OSI model has 7 layers that explain how data travels across a network. Each layer has a different responsibility, from physical connections at Layer 1 to applications at Layer 7.

**Remember:** Layer 1 = Physical, Layer 2 = Data Link, Layer 3 = Network, Layer 4 = Transport, Layer 5 = Session, Layer 6 = Presentation, Layer 7 = Application.

**10. TCP/IP Model: A Commonly Used Model**

Only 4 layers

Application layer: HTTP, TLS, DNS

 Transport layer: TCP, UDP

Internet layer: IP

Network access layer: Ethernet, Wireless LAN

**11.OSI layers: POV of Sender & Receiver** 

**Key Concepts**

**Sender:** Data travels down the 7 OSI layers before being sent across the network.

**Receiver:** Data travels up the 7 OSI layers to reach the application.

**Encapsulation:** Each layer adds information to the data as it travels down.

**Decapsulation:** Each layer processes and removes information as data travels up.

**Sender (Layer 7 → Layer 1):**

**Application:** Creates the HTTP POST request.

**Presentation:** Formats and serialises data (e.g. JSON).

**Session:** Manages the communication session.

**Transport:** TCP handles delivery. HTTPS uses port 443.

**Network:** Adds source and destination IP addresses.

**Data Link:** Adds source and destination MAC addresses.

**Physical:** Converts data into signals (Wi-Fi, electrical or light).

**Receiver (Layer 1 → Layer 7):**

Receives physical signals and converts them into bits.

Reassembles frames and IP packets.

Processes TCP segments.

Handles session and presentation functions where needed.

Delivers the data to the application.

**Commands**

Not covered in this section.

**Examples**

Sending an HTTP POST request to an HTTPS server:

**Sender:** Data travels down the OSI layers and is transmitted.

**Receiver:** Data travels up the OSI layers and reaches the server application.

**What I Learned**

Data travels down the OSI layers on the sender's side (Layer 7 to 1) and up the layers on the receiver's side (Layer 1 to 7).

**Remember:**

Sender = Down.

Receiver = Up.

Encapsulation = Adding information.

Decapsulation = Processing and removing information.

# **12. Ports & Protocols Recap**

## **Key Concepts**

- **Ports:** Numbered communication endpoints that direct data to the correct application.
- Port 80 = HTTP.
- Port 443 = HTTPS.
- **Protocols:** Rules that determine how devices communicate and transfer data.
- **TCP (Transmission Control Protocol):**
- Connection-oriented (establishes a connection first).
- Reliable data delivery.
- Ensures data arrives in the correct order.
- Resends lost data.
- Used for web browsing, emails and file transfers.
- **UDP (User Datagram Protocol):**
- Connectionless (no connection setup required).
- Faster but less reliable than TCP.
- Does not guarantee data delivery.
- Used for video streaming, online gaming and DNS.

## **Commands**

Not covered in this section.

## **Examples**

| TCP | UDP |
| --- | --- |
| Web browsing | Video streaming |
| Emails | Online gaming |
| File transfers | DNS queries |
| Reliable delivery | Faster delivery |

## **What I Learned**

Ports direct data to the correct application, while protocols define how devices communicate.

- **TCP = Reliability over speed.**
- **UDP = Speed over reliability.**

The main difference is that TCP establishes a connection and ensures reliable delivery, whereas UDP sends data without establishing a connection or guaranteeing delivery.

**14. What is DNS (Domain Name System)?**

Domain name system

Translates domain names to Ip addresses 

It simplifies navigation on the internet 

Allows us to keep track of websites by name instead of an Ip address

**15. DNS Components: Nameservers & Zone Files.**

**Key Concepts**

- **Nameservers:** Servers that store DNS settings and respond to queries about domain names.
- **Authoritative Nameservers:** Store the actual DNS records and provide the final answer, such as a domain's IP address.
- **Recursive Nameservers:** Find the answer by querying other nameservers. They can cache results to speed up future queries.
- **Zone Files:** Files stored on authoritative nameservers containing DNS records and information about a domain.

## **Commands**

`dig NS google.com` - Finds the nameservers for a domain.

`dig +short NS google.com` - Displays the nameservers in a shorter format.

## **Examples**

Finding Google's nameservers:

```
dig +short NS google.com
```

This returns the nameservers responsible for Google's domain.

## **What I Learned**

DNS uses nameservers to find information about domain names.

- **Authoritative = Stores the actual DNS records.**
- **Recursive = Finds answers by querying other nameservers.**
- **Zone files = Store DNS records for a domain.**

**16. DNS Components: Records**

**Key Concepts**

- **Resource Records:** Entries inside a DNS zone file that contain information about a domain.
- **TTL (Time To Live):** How long a DNS record is cached before it needs refreshing.
- **Record Types:**
    - **A:** Maps a domain to an IPv4 address.
    - **AAAA:** Maps a domain to an IPv6 address.
    - **CNAME:** Creates an alias that points to another domain name.
    - **MX:** Specifies which mail server receives emails for a domain. Lower priority numbers are preferred.
    - **TXT:** Stores text information, commonly used for domain ownership verification.

## **Commands**

Not covered in this section.

## **Examples**

| Record | Purpose |
| --- | --- |
| A | Domain → IPv4 |
| AAAA | Domain → IPv6 |
| CNAME | Domain alias |
| MX | Email server |
| TXT | Domain verification |

## **What I Learned**

DNS records store information about domains and tell devices where to find different services.

- **A = IPv4**
- **AAAA = IPv6**
- **CNAME = Alias**
- **MX = Email**
- **TXT = Verification**
- **TTL = How long a record is cached.**

**17. How Does DNS Work?**

**Key Concepts**

**DNS resolution:** Converts domain names (e.g. `google.com`) into IP addresses.

**DNS hierarchy:** DNS is organised into levels:

- **Root servers:** Direct queries to the correct Top-Level Domain (TLD) servers.
- **TLD servers:** Handle extensions such as `.com`, `.org` and `.net`.
- **Authoritative nameservers:** Store the definitive DNS records for domains.
- **Domains and zones:** Contain DNS records, such as IP addresses and mail servers.

**DNS resolution process:**

1. Client checks its local cache and hosts file.
2. Client queries its configured DNS resolver.
3. Resolver checks its cache.
4. If not found, resolver queries root, TLD and authoritative servers in sequence.
5. Resolver returns the IP address to the client and caches the result.
6. Browser connects to the web server using that IP address.

**Domain registrar:** Company where you register and purchase a domain.

**DNS hosting provider:** Company that hosts and manages the domain's DNS records.

A registrar and DNS hosting provider can be different companies. If they are, the registrar must be configured with the DNS hosting provider's nameservers.

**Commands**

No commands covered in this video.

**Examples**

Resolving `google.com`:

Browser
  ↓
DNS Resolver
  ↓
Root Server
  ↓
.com TLD Server
  ↓
Google Authoritative Nameserver
  ↓
IP address returned
  ↓
Browser connects to Google

**What I Learned**

DNS works through a hierarchy of servers rather than one server holding all domain information. The resolver follows the hierarchy to find the correct IP address. A domain registrar manages domain registration, while a DNS hosting provider manages its DNS records.

**18. Network Debugging Tools: 'nslookup' and 'dig'**

**Key Concepts**

`nslookup`**:** Basic tool for querying DNS records and finding a domain's IP address.

`dig`**:** More flexible and detailed DNS query tool, useful for troubleshooting.

**Non-authoritative answer:** A response provided by a DNS cache or resolver rather than directly by the domain's authoritative nameserver.

**DNS port:** Port `53` is used for DNS queries.

`dig` **output:**

- **Question section:** Shows the DNS query made.
- **Answer section:** Shows the results, such as IP addresses.
- **Query time:** Shows how long the query took.

**Commands**

`nslookup google.com` - Finds DNS information and IP addresses for a domain.

`dig google.com` - Performs a detailed DNS query.

`dig +short google.com` - Displays a shorter result, usually just the IP addresses.

`dig +short NS google.com` - Displays the domain's nameservers.

**Examples**

nslookup youtube.com
dig youtube.com
dig +short youtube.com
dig +short NS youtube.com

**What I Learned**

`nslookup` and `dig` help diagnose DNS issues by checking domain records and resolving domain names into IP addresses. `nslookup` is simpler, while `dig` provides more detailed information for troubleshooting.

**19. /etc/hosts File**

Maps domain names to Ip addresses 

allows you to override certain domains by providing alt Ip addresses

Format: IP_address domain_name

example: 127.0.0.1 example.com

**21. Static vs. Dynamic Routing**

**Key Concepts**

**Static routing:** Routes are manually configured by network administrators and remain fixed until manually changed.

**Dynamic routing:** Routers automatically learn and update routes using routing protocols.

**Static routing:**

- Simple to configure.
- Suitable for small, stable networks.
- Does not automatically adapt to network changes or failures.
- Becomes difficult to manage in large networks.

**Dynamic routing:**

- Automatically adapts to network changes.
- Suitable for large, complex networks.
- Uses protocols such as OSPF and BGP.
- Reduces the need for manual route updates.

**Main difference:** Static routing requires manual updates; dynamic routing adjusts routes automatically.

**Commands**

No commands covered in this video.

**Examples**

**Static routing:** An administrator manually configures a fixed route from a home network to an office server.

**Dynamic routing:** A corporate network uses OSPF to update routes automatically when a connection fails.

**What I Learned**

Static routing uses manually configured, fixed paths, making it useful for small networks. Dynamic routing uses protocols to automatically discover and update routes, making it better suited to larger networks that frequently change.
**22. Common Routing Protocols**

**Key Concepts**

**Routing protocols:** Allow routers to automatically exchange routing information and determine the best paths for data.

They improve network efficiency, reduce congestion and provide alternative routes if connections fail.

**OSPF (Open Shortest Path First):**

- Used mainly within an organisation's network.
- Uses link-state information to calculate the best routes based on network links and their costs.
- Has fast convergence, meaning it quickly recalculates routes when network changes occur.

**BGP (Border Gateway Protocol):**

- Used to route data between different autonomous systems (large networks managed by organisations).
- Uses path-vector information to determine routes.
- Allows administrators to control traffic flow using routing policies.

**Commands**

No commands covered in this video.

**Examples**

**OSPF:** A company network automatically finds an alternative route when a connection fails.

**BGP:** Routes traffic between large networks operated by different organisations across the internet.

**What I Learned**

Routing protocols automate route selection and updates. OSPF is mainly used within organisations to find efficient paths, while BGP handles routing between large independent networks and gives administrators greater control over traffic.

**23. Subnetting & CIDR**

Dividing a large network into smaller networks 

CIDR = classless inter-domain routing 

its format is ip_address/prefix_length

Example : 192.168.1.0/24

**24. Binary: Yep 1s and 0s**

To convert binary to decimals we understand that each 0 or 1 represents something depending on the place its at. 

For example: 101010. We start from the right hand side. So 2^0 is 1. 

Then as on the right hand side its a 0 we do 1x0 which = 0.

 2^1 =2 x 1 =2.

 2^2 = 4x0=0.

 2^3=8x1=8.

 2^4=16x0=0.

 2^5=32x1=32.

 we then add everything up which give us 42

To convert ip addresses to binary we divide by 2 until we reach 0. We need to remember the remainders.

168 = 168/2=84 remainder 0

84/2=42 remainder 0

42/2=21 remainder 0

21/2=10 remainder 1

10/2=5 remainder 0

5/2=2 remainder 1

2/2=1 remainder 0

1/2=0 remainder 1

we then read it in reverse so it = 10101000

**25. Calculating Subnets**

Subnet masks are used to divide an ip into network and host portions

help routers determine which part is network address and which part is host 

# **Calculating Subnets**

## **Key Concepts**

- **Subnetting:** Dividing a large network into smaller subnetworks to manage IP addresses more efficiently.
- **Subnet mask:** Identifies which part of an IP address belongs to the network and which part belongs to the host.
- **Network portion:** Identifies the network.
- **Host portion:** Identifies individual devices within the network.
- **CIDR notation:** Represents the number of network bits using a slash (e.g. `/24`).
- `/24`**:** Means 24 bits are used for the network and 8 bits for hosts.
- When calculating a subnet, determine:
    - Network address.
    - Broadcast address.
    - Usable IP address range.

## **Commands**

No commands covered in this video.

## **Examples**

**Subnet mask:**

```
255.255.255.0 = /24

Network bits: 24
Host bits:     8
```

**Subnet example:**

```
192.168.1.0/26
```

You need to calculate:

- **Network address =**192.168.1.0
- **Broadcast address =** 192.168.1.63 (the last number in the block)
- **Usable host IP range =** 192.168.1.1 to 192.168.1.62 (62 hosts)

## **What I Learned**

Subnetting divides networks into smaller sections. Subnet masks identify the network and host portions of an IP address. CIDR notation, such as `/24` or `/26`, indicates how many bits are used for the network. Calculating subnets helps determine network addresses, broadcast addresses and usable host ranges.