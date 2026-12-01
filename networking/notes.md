# Networking Notes 

## LAN & WAN
LAN (Local Area Network) - Home WiFi.  
WAN (Wide Area Network) - Internet.   

## Ports & Protocols
Ports - Logical endpoints for communication.   
Protocols - Rules governing data transmission. 

These facilitate communication between devices.   

TCP (Transition Control Protocol). 
- Connection orientated.
- Requires two devices that "agree" to communicate.
- Reliable data transfer.
- Ensures data is delivered in order.
- Error checking and flow control.
- Any bidirectional communication.

UDP (User Data Protocol).   
- Simple protocol to send and receive data.
- No prior communication needed.
- Connectionless.
- Fast but less reliable.
- Suitable for real time applications e.g streaming, gaming etc.
- DNS. 
- VPN.

## OSI Model (Open System Interconnection). 
- Application independence: Applications can work independently of the network. Simplified network management. 
- Simplified network equipment management: Upgrading network equipment is difficult without a standard model. 
- Decouples innovations: Innovations can happen in each layer independently, without affecting the entire system. 

## 7 Layers of the OSI Model 
1. Application - End user layer, HTTP, FTP, IRC, SSH, DNS.
2. Presentation - Syntax user layer SSL, SSH, IMAP, FTP, MPEG, JPEG
3. Session - Sync and send to port, API's, sockets, winsock.
4. Transport - End to end connections, TCP, UDP.
5. Network - Packets, IP, ICMP, IPsec, IGMP.
6. Data Links - Frames, Ethernet, PPP, switch, bridge.
7. Physical - Physical structure, Coax, Fibre, Wireless, Hubs, Repeaters.

 
