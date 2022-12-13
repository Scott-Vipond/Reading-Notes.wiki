## Readings: Network Segmentation

CIDR block notation is used to determine the number of IP address in a network range.  The larger the CIDR block, the smaller the range of IP address.  For example, 127.0.0.1/16 represents a network with half of the available 32 bit range being masked (i.e 16/32 = .5).  In this example the first two octets are “masked” and only the last two octets are available for address.  

Network segmenting is used to create zones for different devices.  Users may be on one segment, VoIP traffic on another, and the data center on the third.  Bridges, switches, and routers are commonly used to create this separations and can increase network security and boost network performance.

Subnetting can be broken down into three classes, A, B, and C, and were last used in 1993.  Since classless subnetting has become popular, the three classes are not normally discussed.  Class A has an octet that starts with 1-127, Class B has an octet that starts with 128-191, while Class C starts with 192-223. 

VLANs are virtual local area networks created to provide security or separation between two or more networks.  Using virtual environments within switches eliminates the need for multiple physical switches.  IEEE 802.1Q enables the use of VLAN trunks to connect different VLAN switches to each other without creating additional physical devices and ethernet connections.  Trunking is used in networks to connect VoIP and LAN devices with one ethernet connection.

### Reading

•	[CIDR Block Notation Explained in 2 Minutes](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

•	[What is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

### Videos

•	[Classful Subnetting](https://www.professormesser.com/network-plus/n10-008/n10-008-video/classful-subnetting-n10-008/)

•	[VLANs and Trunking](https://www.professormesser.com/network-plus/n10-008/n10-008-video/vlans-and-trunking-n10-008/)