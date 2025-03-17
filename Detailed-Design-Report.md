6.1 (1.1) Summary of Design 

Edge Switches: 10/100 Mbps; Data Center: 100/1000 Mbps. 

Wireless: Separate VLAN/SSIDs for corporate and guest Wi-Fi. 

Lifespan: Designed for 5–7 years with modular growth capabilities. 

6.2 (2.1) Layer One 

All devices are rack-mountable, operate on standard 110/220 AC, and fit in 19-inch racks. 

Edge devices support 10/100 Mbps; data center devices support 1000 Mbps. 

Use modular connectors for gigabit fiber/Ethernet connections. 

6.3 (2.2) Layer Two 

Port Security: Use MAC filters, port isolation, and auto-disable features. 

QoS: Prepare for VoIP and video traffic prioritization. 

VLANs: Implement 802.1Q trunking for departmental separation. 

Spanning Tree: Use Rapid PVST+ or MST with minimal loops. 

IGMP: Support for streaming audio/video if needed. 

Diversity: Ensure redundant uplinks from edge to core. 

Port Mirroring: Set up SPAN sessions for troubleshooting. 

6.4 (2.3) Layer Three 

Routing Protocols: Implement OSPF for dynamic routing between Calgary and Wynyard. 

Traffic Management: Use ACLs and QoS at Layer 3. 

Future IP Applications: Design to support VoIP, video conferencing, webcasting, and centralized software distribution. 

6.5 (2.4) Environment Management 

Configuration Management: Regular backups with version control. 

Monitoring: SNMP v2 for performance metrics (utilization, errors). 

Secure Administration: Use SSH/SSL for management access. 

Audit & Logging: Centralized logging using syslog or SIEM. 

6.6 (2.5) Remote Access 

Remote Offices: Implement IPsec VPN for secure connections between all branch offices, scalable to include 3 future sites. 

Remote Users: Deploy SSL VPN for authorized staff with role-based access controls. 

6.7 (3.0) Salto Canada New Network Requirements 

VPN: Design to support current 2 locations plus 3 future sites. 

Network Layout: Transition from a flat topology to a VLAN-based, dynamic routing design to address congestion. 

Data Center Restructuring: Consider clustering database servers and unifying backup systems. 

Cloud Integration: Propose AWS or Azure for future backups, disaster recovery, and potential migration. 

Monitoring: Implement on-premises and cloud-based monitoring (CloudWatch, PRTG, or SolarWinds). 

Wireless: Deploy enterprise-grade access points with separate SSIDs for corporate and guest networks. 

Major Changes: Introduce VLAN segmentation, dynamic routing, and updated hardware. 

Wiki: Establish a central documentation repository. 

 