
README: Secure and Scalable AWS Architecture
Project Overview
This project demonstrates the design and deployment of a secure and scalable web application on Amazon Web Services (AWS). The architecture leverages various AWS services to create a robust and resilient infrastructure, including a Virtual Private Cloud (VPC), EC2 instances, auto-scaling, load balancing, and a secure certificate manager.

The primary goal was to create a web presence that is not only highly available and scalable but also secure, utilizing an SSL certificate and private subnets for enhanced security.

Project Components & AWS Services Used
The project utilized the following AWS services:


Virtual Private Cloud (VPC): Created a network with public and private subnets.


EC2 (Elastic Compute Cloud): Deployed both a public web server and a private database server.




Auto Scaling Group: Automatically scaled the web server instances based on demand.


Load Balancer (Application Load Balancer): Distributed incoming web traffic across multiple instances.



Route 53: Managed DNS for the custom domain akankshya.online.


AWS Certificate Manager (ACM): Issued a free SSL certificate to secure the web traffic.




CloudWatch: Created alarms to trigger auto-scaling policies based on CPU utilization.


NAT Gateway and Internet Gateway: Enabled internet access for instances in the private and public subnets, respectively.


OpenVPN Access Server: Provided a secure way to access the private database server from an external network.
Key Steps and Achievements

VPC Setup: A custom VPC was created with both public and private subnets. Internet and NAT gateways were configured to manage network traffic.



Web and Database Servers: A web server was deployed in the public subnet, while a MySQL-configured database server was placed in the private subnet for security. The database server was securely accessed from the web server using SSH.





Scalability and High Availability: An auto-scaling group was configured with a launch template based on a web server image. This group automatically scaled instances based on CloudWatch alarms for CPU utilization. An Application Load Balancer was set up to distribute traffic to the instances, ensuring high availability.






Security: A public DNS record was created in Route 53. An SSL certificate was issued via ACM and attached to the load balancer, securing all traffic with HTTPS.





Remote Access: An OpenVPN Access Server was launched in a public subnet, allowing for secure remote access to the database server using a VPN connection.

Conclusion
This project demonstrates a comprehensive understanding of deploying a full-stack, secure, and scalable application on AWS. It showcases skills in cloud networking, compute, and security, creating a professional-grade web architecture from the ground up.