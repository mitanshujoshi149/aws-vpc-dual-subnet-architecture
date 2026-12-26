# Step-by-Step Deployment

This guide builds the network in the AWS console: one VPC, a public subnet with internet access, and a private subnet that reaches the internet only through a NAT Gateway.

## Prerequisites

- An AWS account with permission to manage VPC and EC2 resources
- An EC2 key pair, used to decrypt the Windows administrator password
- An RDP client
- Your current public IP address

## Step 1: Create the VPC

1. Open the **VPC** console and choose **Create VPC**, then **VPC only**.
2. Name: `dual-subnet-vpc`
3. IPv4 CIDR: `10.0.0.0/16`
4. Tenancy: Default
5. Choose **Create VPC**.

## Step 2: Create and attach the Internet Gateway

1. Go to **Internet gateways** and choose **Create internet gateway**.
2. Name: `dual-subnet-igw`
3. After it is created, choose **Attach to VPC** and select `dual-subnet-vpc`.

## Step 3: Create the subnets

Create both subnets in `dual-subnet-vpc` and in the same Availability Zone.

| Name | CIDR |
|---|---|
| `public-subnet` | `10.0.1.0/24` |
| `private-subnet` | `10.0.2.0/24` |

## Step 4: Create the route tables

**Public route table**

1. Name: `public-rt`
2. Associate it with `public-subnet`.
3. Add a route with destination `0.0.0.0/0` and target `dual-subnet-igw`.

**Private route table**

1. Name: `private-rt`
2. Associate it with `private-subnet`.
3. Leave the routes as they are for now. The NAT Gateway route is added in Step 7.

## Step 5: Allocate an Elastic IP

1. Go to **Elastic IPs** and choose **Allocate Elastic IP address**.
2. Keep the default settings. This address is for the NAT Gateway.

## Step 6: Create the NAT Gateway

1. Go to **NAT gateways** and choose **Create NAT gateway**.
2. Name: `dual-subnet-nat`
3. Subnet: `public-subnet`. The NAT Gateway must sit in the public subnet, because it needs the route to the Internet Gateway.
4. Connectivity type: Public
5. Elastic IP: the one allocated in Step 5
6. Wait until the state is **Available**.

## Step 7: Route the private subnet through the NAT Gateway

In `private-rt`, add a route with destination `0.0.0.0/0` and target `dual-subnet-nat`.

## Step 8: Create the security group

Create a security group named `dual-subnet-sg` in `dual-subnet-vpc`. Both instances use it.

| Direction | Type | Port | Source or destination | Purpose |
|---|---|---|---|---|
| Inbound | RDP | 3389 | Your public IP (`/32`) | Connect to the public instance |
| Inbound | RDP | 3389 | `dual-subnet-sg` (itself) | Let the public instance connect to the private one |
| Inbound | HTTP, HTTPS | 80, 443 | `0.0.0.0/0` | Optional, only if you host a web page |
| Outbound | All traffic | All | `0.0.0.0/0` | Default rule |

The second rule refers to the security group itself, so create the group first and then edit its inbound rules to add it. Without this rule, RDP from the public instance to the private one is blocked.

The default network ACL of a new VPC allows all inbound and outbound traffic, and both subnets use it automatically. No change is needed there.

## Step 9: Launch the EC2 instances

| Setting | Public instance | Private instance |
|---|---|---|
| Name | `public-ec2` | `private-ec2` |
| AMI | Windows Server 2022 | Windows Server 2022 |
| Instance type | `t2.micro` or `t3.micro` | `t2.micro` or `t3.micro` |
| Subnet | `public-subnet` | `private-subnet` |
| Auto-assign public IP | Enable | Disable |
| Security group | `dual-subnet-sg` | `dual-subnet-sg` |
| Key pair | Your key pair | Your key pair |

Wait until both instances are **Running** and have passed their status checks.

## Step 10: Test the setup

1. Connect to `public-ec2` with RDP using its public IP.
2. From inside it, connect to `private-ec2` with RDP using its private IP.
3. On `private-ec2`, run `ping google.com` or open a website in the browser.

The full list of checks is in [test-cases.md](test-cases.md).

## Final layout

```
dual-subnet-vpc (10.0.0.0/16)
├── Internet Gateway (attached to the VPC)
├── public-subnet (10.0.1.0/24)
│   ├── public-ec2 (public IP)
│   └── NAT Gateway (Elastic IP)
├── private-subnet (10.0.2.0/24)
│   └── private-ec2 (private IP only)
├── Route tables
│   ├── public-rt: 0.0.0.0/0 to the Internet Gateway
│   └── private-rt: 0.0.0.0/0 to the NAT Gateway
└── Shared security group and network ACL
```

## Cleanup

Delete the resources in this order to stop the charges:

1. Terminate both EC2 instances.
2. Delete the NAT Gateway and wait until its state is **Deleted**.
3. Release the Elastic IP.
4. Detach and delete the Internet Gateway.
5. Delete the VPC. The console also removes its subnets, route tables and security group.
