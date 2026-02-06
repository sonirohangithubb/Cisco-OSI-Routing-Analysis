# Cisco-OSI-Routing-Analysis
The "Why" Understanding how data moves between different networks is a core skill for any Network Operations.  I used Network Segmentation to separate the Client and Server into two different broadcast domains. This forced the traffic to move through the Layer 3 Gateway, allowing me to analyze how a router handles inter-network traffic. 
Device,Interface,IP Address,Subnet Mask,Default Gateway,Network Class.


L7-Client (PC),FastEthernet0,172.18.16.10,255.255.0.0,172.18.16.1,Class B

L3-Gateway,Gig0/0 (LAN),172.18.16.1,255.255.0.0,N/A,Class B

L3-Gateway,Gig0/1 (WAN),10.0.0.1,255.0.0.0,N/A,Class A

Web-Server,FastEthernet0,10.0.0.10,255.0.0.0,10.0.0.1,Class A



Verification Steps:

Ping from Client to Server: Successful

Tracert from Client to Server: Shows 1st hop at 172.18.16.1

Show ip route on L3-Gateway: Confirms both 172.18.0.0/16 and 10.0.0.0/8 are "Directly Connected."
