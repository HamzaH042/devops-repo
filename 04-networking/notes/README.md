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