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