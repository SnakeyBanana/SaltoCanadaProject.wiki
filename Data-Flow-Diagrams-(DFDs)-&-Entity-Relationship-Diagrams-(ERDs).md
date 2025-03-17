5.1 DFD Explanations 

Existing DFD (Level 0):  

Depicts all departments connected to a single switch which directly communicates with centralized servers and the Internet. 

Risk: No segmentation, leading to security vulnerabilities. 

New DFD (Level 1):  

Each department (represented by its VLAN) connects to the core/distribution layer before reaching the server infrastructure. 

VPN Tunnels: Secure inter-site traffic between Calgary and Wynyard. 

Outcome: Reduced congestion, improved security, and clearly defined data paths. 

5.2 ERD Explanations 

Existing ERD:  

Shows one entity for Departments, one for Servers, and one for Workstations with minimal relationships—all devices reside in a single, undifferentiated network. 

New ERD:  

Each department is a separate entity (reflecting VLAN segmentation). 

Server types (Data Center, Web, DB, File, DNS/DHCP, Mail, Backup) are modeled as individual entities. 

Relationships clearly define which department accesses which server resources, enforcing security rules and role-based access. 

 