# 05. AWS Basics: Interview Q&A

AWS basics are asked for this role. At fresher level, knowing the core services and how to troubleshoot them is enough.

**Q1. What is cloud computing?**
Delivering computing resources (servers, storage, databases, networking) over the internet on a pay-as-you-go basis.

**Q2. What is AWS?**
Amazon Web Services, a cloud platform offering 200+ services.

**Q3. What are IaaS, PaaS, and SaaS?**
- **IaaS:** infrastructure (EC2)
- **PaaS:** platform to deploy apps (Elastic Beanstalk)
- **SaaS:** ready software (Gmail, Salesforce)

**Q4. What is EC2?**
Elastic Compute Cloud: virtual servers in the cloud. You choose the OS, CPU, memory, and storage.

**Q5. What is S3?**
Simple Storage Service: object storage for files, backups, images, and logs. Data is stored in buckets.

**Q6. What is IAM?**
Identity and Access Management: controls users, roles, and permissions. Follow least privilege.

**Q7. What is RDS?**
Relational Database Service: managed databases (MySQL, PostgreSQL, Oracle, SQL Server).

**Q8. What is a VPC?**
Virtual Private Cloud: your own isolated network in AWS with subnets, route tables, and gateways.

**Q9. What is a Security Group?**
A virtual firewall for an EC2 instance that controls inbound and outbound traffic by port and IP.

**Q10. What is CloudWatch?**
A monitoring service for metrics, logs, and alarms (CPU usage, errors, etc.).

**Q11. What is a Region and an Availability Zone?**
A region is a geographic area (e.g., Mumbai). An Availability Zone is one or more data centers inside a region, used for high availability.

**Q12. What is the AWS Free Tier?**
Limited free usage for new accounts, good for practice. Always set a billing alert.

**Q13. A user can't SSH into an EC2 instance. What do you check?**
Instance running state, security group allows port 22 from the user's IP, correct key pair, public IP/network settings, and the user's local firewall or VPN.

**Q14. What is an AMI?**
Amazon Machine Image: a template (OS and software) used to launch EC2 instances.

**Q15. What is the difference between stopping and terminating an EC2 instance?**
Stop: the instance shuts down and can be started again; the EBS data is kept. Terminate: the instance is deleted permanently.

**Q16. What is EBS?**
Elastic Block Store: a virtual disk attached to an EC2 instance for persistent storage.

**Q17. What is a key pair?**
A public/private key used to log in to EC2 securely over SSH. Keep the private key (.pem) safe.

**Q18. What is Auto Scaling and a Load Balancer?**
Auto Scaling adds or removes instances based on load. A load balancer spreads traffic across instances.

**Q19. How do you connect to a Linux EC2 instance?**
`ssh -i key.pem ec2-user@<public-ip>` (use `ubuntu` as the user for Ubuntu AMIs).

**Q20. An EC2 instance is running but the application is not reachable. What do you check?**
Security group inbound rules for the app port, whether the service is running on the instance (`systemctl status`), the app logs, the network ACL and route settings, and the instance status checks in the console.

## Quick Revision

```
EC2 = servers   S3 = storage   IAM = access
RDS = database  VPC = network  CloudWatch = monitoring
Region vs Availability Zone, Security Group
```