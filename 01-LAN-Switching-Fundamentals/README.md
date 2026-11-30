# Project 1: Basic Switch Configuration, ARP Resolution, SVI & MAC Learning

## 1. Topology Design & Objectives
This lab simulates a foundational Layer 2 LAN environment in Cisco Packet Tracer consisting of two interconnected switches (`BUC-SW1` and a secondary switch) and two end-host workstations (`PC-A` and `PC-B`). 

**Core Objectives:**
* Configure basic device identification, console access security, and encrypted privileged EXEC protection on Cisco IOS switches.
* Establish remote Layer 2 management connectivity by configuring a Switch Virtual Interface (`VLAN 1` SVI) alongside static IPv4 addressing on end hosts.
* Analyze real-world Layer 2/Layer 3 behavior during ICMP connectivity testing—specifically observing ARP broadcast resolution, CPU-handled SVI latency, BIA vs. active MAC addressing, and dynamic CAM table population.

---

## 2. Cisco IOS CLI Reference

### Basic Hardening & Management Configuration (`BUC-SW1`)
```ios
! Set device hostname and disable accidental DNS lookups on CLI typos
hostname BUC-SW1
no ip domain-lookup

! Secure Privileged EXEC Mode with an irreversible cryptographic hash (MD5/SHA)
enable secret <password>

! Secure the physical console port (both password and login are required)
line console 0
 password <console_password>
 login
exit

! Encrypt all remaining plaintext passwords in the running-config (Type 7)
service password-encryption

! Configure the Switch Virtual Interface (SVI) for remote management
interface vlan 1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
exit
```
**CCNA Lab Notes: Basic Configuration, ARP, SVI, and MAC Address Table**

During the switch configuration, after assigning a hostname, I used the command **no ip domain-lookup**. When switches receive a mistyped command, they automatically assume it was an attempt to access a computer or a network domain via DNS. This means they enter a "Translating..." state and wait several tens of seconds for a timeout from a non-existent DNS server. By using the no ip domain-lookup command, we instruct the switch not to search for DNS servers, but rather to assume it is a typo.

**Line console 0** is used to configure the first and only physical console line of a device.

The commands **password ...** and **login** are always used together. **Password** sets the text that will be considered the password, and **login** tells the device to prompt for that password whenever someone wants to log in. If the login command is omitted, the device will bypass the password command and allow access without requesting a password.

The **enable secret** command protects access to PRIVILEGED EXEC MODE:

The secret word immediately encrypts the set password, so if someone runs the show running-config command, they will not see the password in plaintext, but its hash.

If both **enable password** and **enable secret** are used in a configuration, enable secret takes absolute priority.

The **service password-encryption** command encrypts other passwords saved as plaintext:

Usually, when a password is set with password, it is saved as plaintext and can be exposed if show running-config is run.

This command applies a Type 7 encryption to those passwords. Using Type 7 does not ensure actual security, but prevents accidental viewing.

Quick comparison: Type 7 vs. enable secret:

enable secret: Uses a strong hashing algorithm (like MD5 or SHA). It is unidirectional (irreversible), meaning the original password cannot be recovered from the hash through simple decoding.

Type 7: It is only a bidirectional (reversible) masking, used merely to hide secondary passwords from prying eyes in the configuration file.

Connectivity Testing, ARP, and SVI
After configuring both switches and assigning them IP addresses on their management virtual interfaces (SVI - Switch Virtual Interface, using interface vlan 1 and the command ip address 192.168.1.11 255.255.255.0), I statically configured the IP addresses on the end devices (PC-A and PC-B).

To verify connectivity, I tested the links using the ping command between PC-A -> PC-B and PC-A -> BUC-SW1. The results showed an interesting difference:

The connection to PC-B was achieved with 0% packet loss (all 4 packets arrived successfully).

The connection to the switch's IP address (192.168.1.11) registered a 25% loss (the first packet timed out, while the next 3 passed instantly).

Technical Explanation (ARP and SVI):
Initially, the loss of the first packet seems counterintuitive, but it is fully explained by how the ARP (Address Resolution Protocol) protocol and switch architecture work:

ARP Broadcast Process: At the beginning of the tests, the computer's ARP table was empty for both IP addresses. Before sending data packets (ICMP ping), PC-A had to send a Broadcast packet across the network ("Who holds this IP?") to find the corresponding MAC address.

Why did we have 0% loss towards PC-B? A PC's network stack has an intelligent buffering mechanism. The PC temporarily held the first ping packet until it received the ARP reply from PC-B, so no packet was actually lost.

Why was a packet lost toward the switch (25% loss)? The switch's IP address is not attached to a physical port, but to a virtual SVI (VLAN 1) interface managed directly by the switch's CPU. Due to the time required for the CPU to process the ARP Broadcast request and generate the response (ARP Reply), the timeout window for the first ICMP packet expired, generating a timeout. Once the switch's MAC address was saved in memory, all subsequent packets circulated instantaneously.

Hardware Identification and MAC Learning
The command **ipconfig /all** is used to view the complete network configuration for all interfaces on a device.

After running the show interface vlan 1 command on SW1, I noticed that the third line says: Hardware is CPU Interface, address is 0001.43c1.2714 (bia 0001.43c1.2714). BIA (Burned-In Address) is the original, permanent MAC address of the device from the factory. The first address (the one not in parentheses) can be modified via software and is called the active MAC address.

How MAC Learning Works:
When a device sends a frame, the switch reads the source MAC address and automatically memorizes which port it entered through (marked as DYNAMIC).

Verification command: **show mac address-table** (displays which device is physically connected to each port).
