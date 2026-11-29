
# SEIR Foundations — Module 1, Lesson 4 Notes

## AWS VPC Networking and Subnetting

**Lab date:** November 29, 2026  
**Region:** us-east-1 (N. Virginia)  
**VPC:** `seir-jmk-vpc`  
**VPC CIDR:** `10.103.0.0/16`

## 1. Building My VPC

For this lab, I created my own VPC instead of using the default AWS network. I chose the CIDR block `10.103.0.0/16` and divided the network into nine `/24` subnets across three Availability Zones. Three subnets were designated as public, while the other six were divided into two private tiers for application and database workloads.

I used the AWS Management Console to create the VPC and its networking resources. I also enabled DNS resolution and DNS hostnames. Creating this network helped me understand how a VPC provides the overall IP address space while subnets divide that space into smaller networks.

## 2. Deploying EC2 Instances in Different Public Subnets

The main EC2 task was to deploy three web servers in different public subnets within the same VPC.

I started by launching Instance A in `10.103.1.0/24`, which belongs to `us-east-1a`. During the launch, I selected my custom VPC and its first public subnet under the EC2 network settings. I enabled automatic public IPv4 assignment, selected my web security group, and added the instructor's user-data script. Once the instance was running, I opened its public IP address in my browser and verified that the webpage displayed the correct private IP, Availability Zone, and VPC ID.

I repeated the process for Instance B, selecting `10.103.2.0/24` in `us-east-1b`. This gave the second instance a private address from a different subnet while keeping it inside the same VPC. I confirmed that its webpage was accessible over HTTP and displayed the expected network information.

For Instance C, I initially made a mistake and selected the public subnet in `us-east-1b` again. I caught the mistake when the webpage displayed a `10.103.2.x` private IP address instead of `10.103.3.x`. Since an existing EC2 instance cannot simply be moved to another subnet, I terminated the incorrect instance and launched a replacement. This time, I selected `10.103.3.0/24` in `us-east-1c` and verified that the webpage showed the correct private IP address and Availability Zone.

All three successful deployments displayed the same VPC ID, `vpc-02112f88b2bf76336`. This confirmed that the servers were running in separate public subnets across three Availability Zones but belonged to one VPC.

## 3. Understanding Routing and Connectivity

One of the important parts of the lab was understanding why the EC2 websites were accessible over the internet.

My public subnets were associated with a route table containing `0.0.0.0/0` pointing to the Internet Gateway. The EC2 instances also had public IPv4 addresses, and my security group allowed inbound HTTP traffic on TCP port 80 from my public IP address.

The private subnets were kept separate from the public routing configuration. I did not deploy a NAT Gateway because the assignment did not require EC2 instances in private subnets to access the internet.

This helped me see that creating a subnet alone does not make an instance publicly accessible. Public connectivity also depends on routing, addressing, and security rules.

## 4. Troubleshooting and Lessons Learned

The hardest part of this deployment was making sure each EC2 instance was placed in the correct subnet and Availability Zone.

My mistake with Instance C taught me why it is important to follow a **consistent CIDR addressing convention** when designing a network. In my VPC, I assigned the public subnets the CIDR blocks `10.103.1.0/24`, `10.103.2.0/24`, and `10.103.3.0/24`, corresponding to Availability Zones `us-east-1a`, `us-east-1b`, and `us-east-1c`. I also reserved `10.103.11.0/24` through `10.103.13.0/24` for private application subnets and `10.103.21.0/24` through `10.103.23.0/24` for private database subnets.

This addressing convention allowed me to identify the intended network tier and Availability Zone by examining the third octet of a private IP address. When I initially launched Instance C, the webpage loaded successfully, but it displayed the private IP address `10.103.2.170`. I immediately recognized that the instance was in public subnet B (`us-east-1b`) instead of public subnet C (`us-east-1c`) because **the third octet was 2 instead of 3**. The website working correctly did not mean the instance was deployed into the correct subnet.

This experience demonstrated how a predictable IP addressing scheme can make troubleshooting more efficient. If the subnet addresses had been assigned without a clear convention, identifying the mistake would have required more investigation in the AWS Console. By organizing my CIDR blocks according to their intended network tiers and Availability Zones, I could quickly recognize where an instance belonged and whether it matched my architecture.

I also learned that while a consistent CIDR convention helps identify which subnets are intended to be public or private, the distinction ultimately depends on their routing configuration. A subnet is not public simply because its third octet is 1, 2, or 3; in my architecture, those addresses represent public subnets because I deliberately associated them with a route table containing a default route to the Internet Gateway.

I also learned that NAT Gateways and Internet Gateways serve different purposes. The Internet Gateway allowed public-facing instances to communicate with the internet, while a NAT Gateway would be useful for certain private workloads that need outbound internet access.

Overall, this reinforced the importance of planning a logical IP addressing scheme before deploying infrastructure. A consistent convention improves documentation, reduces configuration errors, and makes networks easier to maintain as they grow.

## 5. EC2 Deployment Summary

| Instance | Instance ID | Private IP | Availability Zone | Result |
|---|---|---|---|---|
| A | `i-0521d58683452a01c` | `10.103.1.164` | `us-east-1a` | HTTP verified |
| B | `i-07cf839ce711032ed` | `10.103.2.230` | `us-east-1b` | HTTP verified |
| C | `i-08fb8efc2c7a70a90` | `10.103.3.4` | `us-east-1c` | HTTP verified |

All three instances were launched on November 29, 2026, and terminated after their deployment evidence was collected.

## 6. Resource Cleanup

After successfully verifying all three EC2 web servers, I saved the required screenshots and terminated the instances.

I also inspected the VPC Resource Map, which showed nine subnets, eight route tables, and the Internet Gateway.

The VPC has been temporarily retained while I finish the remaining documentation and optional BAM tasks. I will complete the final cleanup audit and delete the VPC before submitting the assignment.

## 7. Final Reflection

This lab helped me better understand how AWS networking components work together. Before building the VPC, it was easy to think of EC2 connectivity mainly in terms of launching a server and opening a security group port. After completing the deployments, I have a clearer understanding of how subnet selection, routing, public IPv4 addresses, and security groups all contribute to connectivity.

The most useful part was identifying and correcting the subnet mistake because it forced me to verify the actual network configuration rather than assuming everything was correct just because the website loaded. It also showed me that a consistent CIDR addressing convention is a practical troubleshooting tool, not simply a way to organize IP addresses. By assigning predictable subnet ranges, I was able to recognize a deployment error immediately and understand why the resource was in the wrong Availability Zone.


