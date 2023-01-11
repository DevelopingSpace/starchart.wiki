### What is DNS?
[Introduction to Domain Name System by Amazon Web Service](https://www.youtube.com/watch?v=e2xLV7pCOLI)

### Route 53 Overview

Below diagram simplifies what Amazon Route 53 does as DNS service. One of the benefits using Route 53 is to monitor AWS instances and send the traffic to an appropriate instance. If Seneca ITS needs global service, it can be very useful. At least, Route 53 can monitor the instance's health and send the traffic to other instances when needed. 

Route 53 can be configured easily with AWS services, but also with other non AWS resources. 

![image](https://user-images.githubusercontent.com/59734889/211712255-96ec99ca-fa90-44d0-a48a-37f396b9dce6.png)

[Route 53 Explained and Tutorial by Simplilearn](https://www.youtube.com/watch?v=BtiS0QyiTK8)

### Key Features of Route 53
- Route 53 Resolver: Conditional forwarding rules and DNS endpoints can be created in Route 53 private hosted zones or in on-premises DNS servers. Also outbound DNS traffic can be filtered by firewall.
- Route 53 Application Recovery Controller: Check that resources are available. Re-routing traffic when failover occurs. Set up safety rules.
- Global traffic control
- Latency based & IP based routing
- Geo DNS
- Private DNS for Amazon VPC (Amazon internal resources)
- Domain registration
- CloudFront & S3 Zone Apex support: website can be accessed at root domain (i.e. access to example.com instead of www.example.com)
- Integration with Elastic Load Balancing 
- Management Console support
- Weighted Round Robin: Specify the frequency with which different DNS responses are returned to end users.


### Accessing Route 53
- AWS SDK
- Route 53 API
- AWS CLI or AWS Tools for PowerShell
- AWS Management Console

![Route 53 Management Console](https://user-images.githubusercontent.com/59734889/211873529-3d1359b4-5902-4a73-95d9-36bc989985e4.png)