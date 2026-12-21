### What is A Network?
Computer networking is the process of connecting two or more computers or electronic devices to communicate, exchange data and share resources through wired or wireless communication media.

| Network | Full Form | Coverage Area | Example |
|---|---|---|---|
| PAN | Personal Area Network | A few metres | Bluetooth connection |
| LAN | Local Area Network | Room, building or office | Office network |
| WLAN | Wireless Local Area Network | Local wireless coverage | Home Wi-Fi |
| CAN | Campus Area Network | Multiple nearby buildings | University network |
| MAN | Metropolitan Area Network | City or metropolitan area | City-wide network |
| WAN | Wide Area Network | Countries and continents | Corporate branch connectivity |
| SAN | Storage Area Network | Dedicated storage infrastructure | Data centre storage |
| VPN | Virtual Private Network | Logical private connection | Work-from-home connectivity |

```
Note: VPN and SAN are classified primarily by their purpose rather than geographical coverage.
```

### Networking Devices

Networking devices are hardware or virtual components used to connect computers, servers and other electronic devices to enable communication, data transmission, resource sharing and network security.

These devices operate at different layers of the OSI model depending on their functionality.

## 1. Hub

A Hub is a networking device used to connect multiple computers within a Local Area Network (LAN). It operates at the Physical Layer (Layer 1) of the OSI model.

When a hub receives data from one device, it repeats the incoming signal to all other connected ports without checking the destination address.

### Working of Hub
              Computer A (Sender)
                      |
                      ▼
                  ┌───────┐
                  │  HUB  │
                  └───────┘
                 /    |    \
                ▼     ▼     ▼
              PC-B   PC-C   PC-D

Features of Hub
- Operates at Layer 1.
- Does not maintain a MAC address table.
- Does not inspect IP addresses.
- Rarely used in modern networks.

## 2. Switch

A network switch is a networking device that connects multiple devices, such as computers, laptops, printers, servers and wireless access points, within a Local Area Network (LAN).

It uses MAC addresses to forward data to the appropriate destination device.

A traditional network switch operates at Layer 2 (Data Link Layer) of the OSI model.

              Computer A (Sender)
                      |
                      ▼
                 ┌────────┐
                 │ SWITCH │
                 └────────┘
                 /    |    \
                |     ▼     |
              PC-B   PC-C   PC-D
                   Receiver


If Computer A sends data to Computer C and the switch already knows Computer C's MAC address, it forwards the frame only to Computer C's port.

Features of Switch
- Operates primarily at Layer 2.
- Uses MAC addresses for forwarding.
- Maintains a MAC address table.
- Supports full-duplex communication.
- Provides dedicated bandwidth per port.
- Separates collision domains.
- Supports VLANs on suitable managed switches.
- Provides better traffic isolation than a hub.
- Commonly used in modern enterprise networks.

## 3. Router

A Router is a networking device that connects two or more different IP networks and forwards data packets based on their destination IP addresses.

It operates at the Network Layer (Layer 3) of the OSI model.

### Working of Router

                INTERNET
                    |
               ┌────────┐
               │ ROUTER │
               └────────┘
                /      \
               /        \
          Network A    Network B
        192.168.1.0    192.168.2.0
             /24           /24
             |              |
          Switch A       Switch B
           /    \         /    \
         PC1    PC2     PC3    PC4


When PC1 wants to communicate with PC3, a router or another Layer 3 device is required because they belong to different IP networks.

Features of Router
- Operates at Layer 3.
- Uses IP addresses for packet forwarding.
- Maintains a routing table.
- Connects different networks.
- Separates broadcast domains.
- Supports static and dynamic routing.
- Selects routes according to routing rules and metrics.
- Can support NAT, DHCP, VPN and firewall functionality.
- Commonly connects LAN and WAN networks.

What is a routing table?
A routing table contains information about destination networks and the paths used to reach them.

### 4. Repeater

A Repeater is a networking device that receives weak or degraded signals, regenerates them and retransmits them to extend the communication distance.

It operates at the Physical Layer (Layer 1)

| Feature | Hub | Switch | Router |
|---|---|---|---|
| OSI Layer | Layer 1 | Layer 2 | Layer 3 |
| Layer Name | Physical Layer | Data Link Layer | Network Layer |
| Main Function | Repeats signals | Connects LAN devices | Connects different networks |
| Address Used | None | MAC Address | IP Address |
| Data Unit | Bits | Frames | Packets |
| Forwarding Method | All other ports | Based on destination MAC | Based on destination IP |
| Address Table | No table | MAC Address Table | Routing Table |
| Intelligence | No address-based decisions | MAC-based decisions | IP-based decisions |
| Communication Mode | Half Duplex | Usually Full Duplex | Usually Full Duplex on Ethernet |