## Readings: Routing
VirtualBox is capable of replicating network interface controllers.  VirtualBox has multiple settings (eight) when it comes to networking virtual computers to include:

1.	Not Attached – NIC is installed but not connected

2.	NAT – using the Network Address Translation device, the VMs are capable of accessing the Internet, but are not accessible from other devices

3.	NAT Network – the VMs are able to access the Internet through the host machine and are able to access any other VM on the NAT Network.

4.	Bridged Adapter – the VMs can access the Internet and are accessible by other devices on the bridged network, such as a personal PC in additional to other bridged VMs.

5.	Internal Network – VMs are capable of accessing the Internet thru the host by using on VM as a router/DHCP server and it creates an internal network for all VMs on the same network

6.	Host-Only Network – VMs can connect to other devices on the Host-Only network, but are unable to connect the internet or to be accessed by devices not on the Host-Only network

7.	Generic Driver – devices share a generic network interface

Network topologies vary depending on the need of the network and the infrastructure:

Star topology – similar to the hub and spoke network
Ring topology – used in Metro Area Networks or Wide Area Networks
Bus network – one cable running between end-points where one single disconnect will disrupt all traffic
Mesh network – multiple connections between sites, large amount of redundancy and fault tolerance
Hybrid network – more than one topologies working together, such as a star network for out building but a ring network to connect the buildings together
Wireless topologies – all devices communicate through an access point such as an infrastructure network, ad hoc network, or mesh network

Routing tables are used by all devices that need to make a decision about where traffic on the network should go.  No routing device needs to know how to get everywhere, but they need to know the next hop, or gateway, and how to get the traffic to the next location.  Incorrectly configured, or not configured, routing tables can cause loops or loss of data.  

Dynamic routing protocols enable a router to “listen” to router close to them on the network.  The routers create tables based on these neighbors and sends out messages to them to create routing tables for local traffic.  These can include a distance vector routing protocol that would send traffic over the “fewest” hops.  The link-state routing protocols will send traffic over the “fastest” route, regardless of shortest number of hops.  The hybrid routing protocol combines a little distance routing and a little link-state, taking advantage of both protocols.

Switches forward traffic on the network based on the MAC address of the devices on the network.  The switch builds a table of address by monitoring the network traffic and forwards traffic based on the table and MAC address.  However, if the switch is newly installed or the devices are new to the network, the switch will send the information to all devices on the network.  When the traffic is received by correct device and responds, the information will be saved in the switch for future traffic.  In addition to the MAC addresses, the switches can send out ARP (address resolution protocol) to find the IP address of devices.  This function works with IPv4, but not IPv6.  The IPv6 sends out a “neighbor solicitation” (NS), rather than an APR request, and received a “neighbor advertisement” (NA) in response to the broadcast request.  Finally, switches can send power, as well as data, across the ethernet connections.  PoE (power over ethernet) can be provided by the switch as an endspan, or by another device as a midspan connection.  On 10 Mbps or 100 Mbps ethernet wires can utilized the spare wires, or mode B, to provide power.  However, if you are using 1 Gbps connections, all the wires are used for data, so the power and data must share the same wire.
### Reading
[VirtualBox Network Settings Guide]( https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
### Videos
•	[Network Topologies]( https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/) 

•	[Routing Technologies]( https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/) 

•	[Dynamic Routing]( https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/) 

•	[Network Switching Overview]( https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)