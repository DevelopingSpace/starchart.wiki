## Table of Contents
<!-- TOC -->
* [What is DNS?](#route53)
* [Route53 Overview](#route53)
  * [Route 53 Features](#)
  * [Infrastructure](#infrastructure)
    * [URL Components](#url-components)
    * [DNS Record Configuration](#dns-record-configuration)
  * [Setup](#setup)
    * [1. Create a Hosting Zone (via Route53)](#1-create-a-hosting-zone--via-route53-)
    * [2. Update the Nameservers (via your domain registrar)](#2-update-the-nameservers--via-your-domain-registrar-)
  * [Operating Route 53 (Creating DNS Records)](#operating-route-53--creating-dns-records-)
    * [1. Create a Record (via Route53)](#1-create-a-record--via-route53-)
    * [2. Confirm the Record](#2-confirm-the-record)
  * [Conclusion](#conclusion)
<!-- TOC -->

### What is DNS?
[Introduction to Domain Name System by Amazon Web Service](https://www.youtube.com/watch?v=e2xLV7pCOLI)

### Route 53 Overview

Route53 is a DNS service provided by Amazon. It is a very powerful tool that can be used to create a highly available and scalable infrastructure. It is also a very complex tool that can be used to create a very complex infrastructure. This document will cover the basics of Route53 and how to use it to create a simple infrastructure.

Below diagram simplifies what Amazon Route 53 does as DNS service. One of the benefits using Route 53 is to monitor AWS instances and send the traffic to an appropriate instance. If Seneca ITS needs global service, it can be very useful. At least, Route 53 can monitor the instance's health and send the traffic to other instances when needed. 

![image](https://user-images.githubusercontent.com/59734889/211712255-96ec99ca-fa90-44d0-a48a-37f396b9dce6.png)

Route 53 can be configured easily with AWS services, but also with other non AWS resources. 

[Route 53 Explained and Tutorial by Simplilearn](https://www.youtube.com/watch?v=BtiS0QyiTK8)

### Route 53 Features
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


## Infrastructure
​
Before we can configure Route53, we need to know the infrastructure we would like to setup.
In Starchart's case that is a simple URL with some components, like `web322.alex.starchart.com` which can point to any external server (A record) or redirect to another URL (CNAME record).

### URL Components
​
All the domains provided through Starchart will have a similar pattern to them. The pattern includes the following components:
​
 - Top-Level Domain (`starchart.com`): The TLD that will be a part of every domain provided by Starchart. This is the domain that will have a hosting zone configured on Route53.
 - Student Name (`alex.`): A sub-domain that will be unique to each student and will be used to identify the student's infrastructure. The user can configure DNS records for this sub-domain.
 - Project Name (`web322.`): This is the name of the project that the student is working on, and can be configured only by that student. The user can configure DNS records for this sub-domain.

### DNS Record Configuration
​
The user can set DNS records for the following:
 - User-level root domain: Just `alex.starchart.com`, common use case could be to redirect to a personal website.
 - Project-level root domain: Just `web322.alex.starchart.com`, common use case could be to redirect to a course project website.
​
And finally, depending on the project specification, a **wildcard project-level** (`*.alex.starchart.com`) domain could be used in different ways:
 - Let the user configure DNS records for the wildcard domain, so if someone visits a non-existent domain such as `404.alex.starchart.com` it will follow the user-configured DNS records.
 - Redirect the wildcard domain to the user-level root domain, so if someone visits a non-existent domain such as `404.alex.starchart.com` it will **automatically* redirect to `alex.starchart.com`.
 - Show a 404 page, so if someone visits a non-existent domain such as `404.alex.starchart.com` it will show a static 404 page.

### Accessing Route 53
- AWS SDK
- Route 53 API
- AWS CLI or AWS Tools for PowerShell
- AWS Management Console

![Route 53 Management Console](https://user-images.githubusercontent.com/59734889/211873529-3d1359b4-5902-4a73-95d9-36bc989985e4.png)