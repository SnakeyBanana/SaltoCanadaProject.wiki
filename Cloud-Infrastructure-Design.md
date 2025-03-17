Proposed AWS Cloud Architecture: 

VPC Design:  

Create a VPC with both public and private subnets. 

Allocate subnets for web servers, application servers, and database servers. 

EC2 Instances:  

Host critical applications (Web, DB, File) on EC2. 

VPN/Direct Connect:  

Establish secure connectivity between on-premises sites (Calgary, Wynyard) and AWS. 

Storage & Backup:  

Use S3 for backups, with Glacier for archival. 

Monitoring:  

Implement CloudWatch and CloudTrail for real-time monitoring and logging. 

Access Control:  

Configure IAM policies to manage user access. 

Migration Strategy: 

Assessment Phase:  

Inventory current hardware and applications. 

Pilot Migration:  

Migrate non-critical systems as a test. 

Full-Scale Migration:  

Gradually migrate servers and services. 

Post-Migration:  

Monitor performance, optimize resource allocation, and plan for future scaling.