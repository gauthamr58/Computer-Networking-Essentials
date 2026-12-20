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