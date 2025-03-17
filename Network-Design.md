System Analysis Document 

Current Network Architecture Section: Calgary: 

Department & Employee Counts:  

Administration – 65 

Research & Development – 38 

Sales & Marketing – 105 

Information Technology – 15 

 

Wynyard:  

Administration – 10 

Engineering – 85 

Field Staff – 125 

Information Technology – 13 

 

 

Current Network Details: Calgary  

Servers: 

Data Center – 2 

Web Server – 2 

Database – 4 

File Server – 8 

Backup – 2 

DNS 1+1 (redundant) 

DHCP – 2 

Mail Server – 1 

Wynyard: 

Data Center –2 

Web Server – 2 

Database – 2 

File Server – 3 

Backup – 1 

DNS 1+1(redundant) 

DHCP – 1 

Network Equipment: Calgary 

Router – 6 

Switch – 18 

Wynyard: 

Router – 3 

Switch – 10 

Wireless Devices: Calgary 

Laptops – 38 

Tablets – 48 

Cell Phones – 112 

Wynyard: 

Laptops – 22 

Tablets – 65 

Cell Phones - 148 

 

2.1 Business & Technical Goals 

Business Goal: Provide a stable, scalable network for Salto Canada’s current sites (Calgary & Wynyard) and the upcoming three additional mining locations. 

Technical Goal: Migrate from a flat topology to a Layer 2/Layer 3 design, ensuring redundancy, security, performance, and future-proofing. 

2.2 Identified Issues & Risks 

Congestion: High data transfers with no segmentation cause network slowdowns. 

Security Risks: Minimal port security, public-area Ethernet drops, no VLAN separation. 

Lack of Redundancy: Single points of failure in both routing and switching. 

Limited Scalability: Current design cannot easily accommodate new sites or the high number of wireless devices. 

2.3 Scope & Constraints 

Scope: Redesign LAN/WAN for both Calgary and Wynyard; integrate VPN; add VLANs; address security, performance, and management. 

Constraints: Must use standard 19-inch racks, 110/220 AC power, 10/100 Mbps edge speeds, 100/1000 Mbps data center speeds, and maintain existing Windows/Linux server platforms. 