
# SEIR Foundations — Module 1, Lesson 4

## Network Architecture Design

### VPC Configuration

| Component | Configuration |
|---|---|
| AWS Region | us-east-1 (N. Virginia) |
| VPC Name | `seir-jmk-vpc` |
| VPC CIDR | `10.103.0.0/16` |
| Availability Zones | 3 |
| Instance Tenancy | Default |
| DNS Hostnames | Enabled |

## Availability Zones

- **AZ A:** `us-east-1a`
- **AZ B:** `us-east-1b`
- **AZ C:** `us-east-1c`

## Public Subnets

| Subnet | Availability Zone | CIDR Block |
|---|---|---|
| Public A | us-east-1a | `10.103.1.0/24` |
| Public B | us-east-1b | `10.103.2.0/24` |
| Public C | us-east-1c | `10.103.3.0/24` |

## Private Tier 1 — Application Subnets

| Subnet | Availability Zone | CIDR Block |
|---|---|---|
| Private 1A | us-east-1a | `10.103.11.0/24` |
| Private 1B | us-east-1b | `10.103.12.0/24` |
| Private 1C | us-east-1c | `10.103.13.0/24` |

## Private Tier 2 — Database Subnets

| Subnet | Availability Zone | CIDR Block |
|---|---|---|
| Private 2A | us-east-1a | `10.103.21.0/24` |
| Private 2B | us-east-1b | `10.103.22.0/24` |
| Private 2C | us-east-1c | `10.103.23.0/24` |

## Why I Designed It This Way

I designed my VPC using the `10.103.0.0/16` CIDR block, which belongs to the RFC 1918 private IPv4 address space. A `/16` prefix provides 65,536 total IPv4 addresses, allowing me to divide the network into multiple smaller subnets while leaving room for future expansion.

Each subnet uses a `/24` prefix, providing 256 total IPv4 addresses, of which 251 are usable for AWS resources.

I followed a consistent addressing convention so that I could identify the intended subnet tier and Availability Zone by examining the third octet of an IP address.

- **1, 2, 3:** Public subnets across AZ A, B, and C.
- **11, 12, 13:** Private application subnets across AZ A, B, and C.
- **21, 22, 23:** Private database subnets across AZ A, B, and C.

This convention helped me troubleshoot an actual deployment mistake. When launching my third EC2 instance, the webpage displayed `10.103.2.170` instead of an address in `10.103.3.0/24`. Because the third octet was **2 instead of 3**, I knew the instance was running in public subnet B rather than public subnet C.

The public subnets use a default route to an Internet Gateway, while the private subnets do not have a direct Internet Gateway route. This routing configuration, rather than the CIDR address itself, determines whether a subnet is public or private.

Finally, distributing the subnets across three Availability Zones supports future high-availability designs and makes the architecture easier to expand and maintain.
