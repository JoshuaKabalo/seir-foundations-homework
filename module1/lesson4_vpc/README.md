
# SEIR Foundations — Module 1, Lesson 4

## AWS VPC Networking and Subnetting

### Overview

This lab focuses on designing and deploying a custom AWS Virtual Private Cloud (VPC) using public and private subnets across three Availability Zones.

The objective is to understand IPv4 addressing, subnetting, routing, network isolation, and EC2 connectivity.

As part of this lab, I created a custom VPC, configured nine subnets, and successfully deployed three EC2 web servers in separate public subnets. I verified that each server was accessible over HTTP and displayed the correct private IP address, Availability Zone, and VPC ID.

After collecting the required deployment evidence, I terminated the EC2 instances and completed the VPC teardown.

### Lab Environment

| Component | Configuration |
|---|---|
| Cloud provider | AWS |
| Region | `us-east-1` (N. Virginia) |
| VPC name | `seir-jmk-vpc` |
| VPC ID | `vpc-02112f88b2bf76336` |
| VPC CIDR | `10.103.0.0/16` |
| Availability Zones | `us-east-1a`, `us-east-1b`, `us-east-1c` |
| Public subnets | 3 |
| Private subnets | 6 |
| Route tables | 8 |
| Internet Gateway | `seir-jmk-igw` |
| NAT Gateway | Not deployed |
| EC2 instance type | `t3.micro` |
| EC2 operating system | Amazon Linux 2023 |
| Security group | `seir-jmk-web-sg` |
| Provisioning | AWS Management Console |
| Deployment date | November 29, 2026 |
| Final infrastructure status | Deleted |

### Network Architecture

The VPC was organized into three network tiers:

- **Public Tier:** Three subnets designed to host EC2 instances requiring internet connectivity.
- **Private Tier 1:** Three subnets reserved for internal application workloads.
- **Private Tier 2:** Three subnets reserved for internal database workloads.

Each Availability Zone contained one public subnet and two private subnets.

#### Subnet Layout

| Subnet | CIDR Block | Availability Zone | Tier |
|---|---|---|---|
| Public A | `10.103.1.0/24` | `us-east-1a` | Public |
| Public B | `10.103.2.0/24` | `us-east-1b` | Public |
| Public C | `10.103.3.0/24` | `us-east-1c` | Public |
| Private 1A | `10.103.11.0/24` | `us-east-1a` | Private Tier 1 |
| Private 1B | `10.103.12.0/24` | `us-east-1b` | Private Tier 1 |
| Private 1C | `10.103.13.0/24` | `us-east-1c` | Private Tier 1 |
| Private 2A | `10.103.21.0/24` | `us-east-1a` | Private Tier 2 |
| Private 2B | `10.103.22.0/24` | `us-east-1b` | Private Tier 2 |
| Private 2C | `10.103.23.0/24` | `us-east-1c` | Private Tier 2 |

Each `/24` subnet contained 256 IPv4 addresses, of which 251 were available for AWS resources because AWS reserves five addresses per subnet.

The public subnets used a route table with a default route (`0.0.0.0/0`) pointing to the Internet Gateway.

The private subnets used separate route tables without a direct Internet Gateway route.

No NAT Gateway was deployed because the assignment did not require outbound internet access from private instances.

I followed a consistent CIDR addressing convention so that the intended network tier and Availability Zone could be identified by examining the third octet of a private IP address.

Detailed design decisions are documented in:

- [Network Architecture — Required Text File](network_architecture_JMK.txt)
- [Network Architecture — Markdown Documentation](network_architecture_JMK.md)

### EC2 Deployment Evidence

I deployed three Amazon Linux 2023 EC2 instances using the instructor-provided user-data script.

Each instance was deployed into a different public subnet and Availability Zone within the same VPC.

All three instances successfully served the class webpage over HTTP (TCP port 80).

#### Instance A — Public Subnet A

| Field | Value |
|---|---|
| Instance ID | `i-0521d58683452a01c` |
| Availability Zone | `us-east-1a` |
| Subnet CIDR | `10.103.1.0/24` |
| Private IPv4 | `10.103.1.164` |
| Public IPv4 | `54.204.155.25` |
| Public IPv4 DNS | `ec2-54-204-155-25.compute-1.amazonaws.com` |
| VPC ID | `vpc-02112f88b2bf76336` |
| Launch time | November 29, 2026 — 12:27:10 AM EST |
| HTTP verification | Successful |
| Final instance state | Terminated |

**Screenshot:** [public_subnet_a.jpg](screenshots/public_subnet_a.jpg)

#### Instance B — Public Subnet B

| Field | Value |
|---|---|
| Instance ID | `i-07cf839ce711032ed` |
| Availability Zone | `us-east-1b` |
| Subnet CIDR | `10.103.2.0/24` |
| Private IPv4 | `10.103.2.230` |
| Public IPv4 | `54.167.54.193` |
| Public IPv4 DNS | `ec2-54-167-54-193.compute-1.amazonaws.com` |
| VPC ID | `vpc-02112f88b2bf76336` |
| Launch time | November 29, 2026 — 12:46:10 AM EST |
| HTTP verification | Successful |
| Final instance state | Terminated |

**Screenshot:** [public_subnet_b.jpg](screenshots/public_subnet_b.jpg)

#### Instance C — Public Subnet C

| Field | Value |
|---|---|
| Instance ID | `i-08fb8efc2c7a70a90` |
| Availability Zone | `us-east-1c` |
| Subnet CIDR | `10.103.3.0/24` |
| Private IPv4 | `10.103.3.4` |
| Public IPv4 | `18.234.118.98` |
| Public IPv4 DNS | `ec2-18-234-118-98.compute-1.amazonaws.com` |
| VPC ID | `vpc-02112f88b2bf76336` |
| Launch time | November 29, 2026 — 12:56:52 AM EST |
| HTTP verification | Successful |
| Final instance state | Terminated |

**Screenshot:** [public_subnet_c.jpg](screenshots/public_subnet_c.jpg)

#### Deployment Verification

All three instances displayed the expected information on the class webpage:

- Correct private IPv4 address for the selected subnet.
- Correct Availability Zone.
- Matching VPC ID.
- Successful HTTP connectivity using the public IPv4 address.

The three deployments demonstrated that resources could be deployed across separate Availability Zones while remaining within the same VPC.

#### EC2 Deployment Summary (Required Evidence Table)

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|---|---|---|---|---|---|---|---|---|---|---|
| A | 2026-11-29 | EST | `us-east-1a` | `10.103.1.0/24` | `10.103.1.164` | `vpc-02112f88b2bf76336` | `i-0521d58683452a01c` | `ec2-54-204-155-25.compute-1.amazonaws.com` | [public_subnet_a.jpg](screenshots/public_subnet_a.jpg) | Yes |
| B | 2026-11-29 | EST | `us-east-1b` | `10.103.2.0/24` | `10.103.2.230` | `vpc-02112f88b2bf76336` | `i-07cf839ce711032ed` | `ec2-54-167-54-193.compute-1.amazonaws.com` | [public_subnet_b.jpg](screenshots/public_subnet_b.jpg) | Yes |
| C | 2026-11-29 | EST | `us-east-1c` | `10.103.3.0/24` | `10.103.3.4` | `vpc-02112f88b2bf76336` | `i-08fb8efc2c7a70a90` | `ec2-18-234-118-98.compute-1.amazonaws.com` | [public_subnet_c.jpg](screenshots/public_subnet_c.jpg) | Yes |

#### EC2 Screenshot Verification

All three EC2 deployment screenshots have been saved.

- [x] Instance A screenshot saved as `public_subnet_a.jpg`
- [x] Instance B screenshot saved as `public_subnet_b.jpg`
- [x] Instance C screenshot saved as `public_subnet_c.jpg`
- [x] Public IPv4 DNS displayed in each browser address bar
- [x] Class webpage displayed over HTTP (port 80)
- [x] Private IPv4 address displayed
- [x] Availability Zone displayed
- [x] VPC ID displayed
- [x] Computer clock and date visible
- [x] Private IP matches the corresponding public subnet
- [x] All three instances belong to the same VPC

**Screenshot evidence status:** Complete (confirmed).

### Troubleshooting and Lessons Learned

During the deployment of Instance C, I accidentally selected the public subnet in `us-east-1b` instead of `us-east-1c`.

The webpage loaded successfully, but the instance displayed the private IP address `10.103.2.170` instead of an address within `10.103.3.0/24`.

Because I had followed a consistent CIDR addressing convention, I immediately recognized that the third octet was **2 instead of 3**, indicating that the instance was running in public subnet B rather than public subnet C.

I terminated the incorrectly deployed instance and launched a replacement in the correct subnet.

This demonstrated why a predictable IP addressing scheme is useful for troubleshooting. By assigning specific address ranges to network tiers and Availability Zones, I could identify the incorrect placement without relying solely on the AWS Console.

The distinction between public and private subnets ultimately depends on routing configuration, but consistent CIDR conventions make the intended network architecture easier to understand and maintain.

A more detailed explanation is documented in [lesson4_notes.md](lesson4_notes.md).

### Homework Evidence

| Requirement | Evidence | Status |
|---|---|---|
| Network architecture | [network_architecture_JMK.txt](network_architecture_JMK.txt) | Complete |
| Network architecture documentation | [network_architecture_JMK.md](network_architecture_JMK.md) | Complete |
| Custom VPC deployment | AWS VPC configuration | Complete |
| Three public subnet EC2 deployments | [Instance A](screenshots/public_subnet_a.jpg), [Instance B](screenshots/public_subnet_b.jpg), [Instance C](screenshots/public_subnet_c.jpg) | Complete |
| EC2 screenshot requirements (DNS, webpage, clock) | [Instance A](screenshots/public_subnet_a.jpg), [Instance B](screenshots/public_subnet_b.jpg), [Instance C](screenshots/public_subnet_c.jpg) | Complete |
| Six private subnets | AWS VPC Resource Map | Complete |
| EC2 deployment evidence table | Instance records above | Complete |
| EC2 termination | AWS EC2 Instances | Complete |
| Lab notes | [lesson4_notes.md](lesson4_notes.md) | Complete |
| Final VPC deletion | AWS VPC Console | Complete |
| Subnetting practice | [subnetting_practice_JMK.txt](subnetting_practice_JMK.txt) | Pending |
| Maarek Section 27 quiz | [Maarek_Section27_quiz.jpg](screenshots/Maarek_Section27_quiz.jpg) | Complete |
| Cisco Binary Game | [binary_game_high_score.jpg](screenshots/binary_game_high_score.jpg) | Complete |

### Reading and Study Requirements

| Requirement | Status |
|---|---|
| Bahga — Section 2.6 | Completed |
| Theo — RFC 1918 and Private IPv4 | Completed |
| Stéphane Maarek SAA — Section 27 | Completed |
| PowerCert — Subnet Mask Explained | Completed |
| Professor Messer Network+ — Sections 1.6 and 1.7 | Completed |

### Learning and Assessment Results

#### Subnetting Practice

- **Questions required:** 20
- **First-attempt score:** Pending / 20
- **Question requiring the most time:** Pending
- **Corrections and calculations:** To be documented in `subnetting_practice_JMK.txt`

#### Cisco Binary Game

- **Highest score:** 10,250
- **Level reached:** 4
- **Date:** November 29, 2026
- **Screenshot:** [binary_game_high_score.jpg](screenshots/binary_game_high_score.jpg)
- **Evidence status:** Complete — screenshot saved in the required location


#### AWS Solutions Architect Associate — Section 27

- **Section quiz:** Completed
- **Score:** 21/23 (91.3%)
- **Date:** November 28, 2026
- **Screenshot:** [Maarek_Section27_quiz.jpg](screenshots/Maarek_Section27_quiz.jpg)
- **Evidence status:** Complete


### Resource Cleanup

After successfully verifying the three EC2 deployments and saving the required screenshots, I terminated all three lab instances.

I also terminated the additional EC2 instance that was accidentally launched in the wrong public subnet during troubleshooting.

Before deleting the VPC, I checked for remaining EBS volumes, Elastic IP allocations, and NAT Gateways to ensure no unnecessary lab resources were left behind.

After completing these checks, I deleted my custom VPC, `seir-jmk-vpc` (`vpc-02112f88b2bf76336`), and verified that it no longer appeared in the AWS VPC Console.

#### Cleanup Checklist

- [x] Terminate Instance A
- [x] Terminate Instance B
- [x] Terminate Instance C
- [x] Terminate additional troubleshooting instance
- [x] Inspect remaining EBS volumes
- [x] Check Elastic IP allocations
- [x] Verify no lab NAT Gateways remain
- [x] Delete `seir-jmk-vpc`
- [x] Verify final resource cleanup

### Security

This repository contains lab documentation and screenshots only.

No AWS access keys, API tokens, private keys, passwords, or environment files are intentionally included.

For HTTP testing, the lab used the `seir-jmk-web-sg` security group with inbound TCP port 80 restricted to my public IP address.

SSH access was not required for the EC2 web verification.

Public IPv4 addresses, public DNS hostnames, and instance IDs are included solely as historical lab evidence. The EC2 instances have been terminated, and their previous public addresses are no longer associated with those instances.

### Project Status

**Completed — SEIR Foundations Module 1, Lesson 4**


#### Completed

- Custom VPC architecture and deployment.
- Three public and six private subnets across three Availability Zones.
- Internet Gateway and route table configuration.
- Three successful EC2 HTTP deployments.
- Deployment screenshots and instance metadata.
- EC2 screenshot requirements confirmed complete.
- EC2 instance termination.
- Network architecture documentation.
- Lesson 4 technical notes and troubleshooting documentation.
- EBS volume, Elastic IP, and NAT Gateway cleanup checks.
- Final AWS VPC deletion and cleanup verification.
- Cisco Binary Game completed with a high score of 10,250 and screenshot evidence.
- Stéphane Maarek SAA Section 27 lectures and quiz completed with a score of 21/23 (91.3%) and screenshot evidence.
- Bahga Section 2.6 reading completed.
- RFC_1918_Explanation.md reading completed.
- PowerCert Subnet Mask Explained video completed.
- Professor Messer Network+ Sections 1.6 and 1.7 videos completed.

