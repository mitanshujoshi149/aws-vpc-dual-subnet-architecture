# AWS VPC Dual-Subnet Architecture with NAT Gateway

A two-subnet network on AWS built with Amazon VPC:

- The **public subnet** hosts an EC2 instance that reaches the internet through an Internet Gateway (IGW).
- The **private subnet** hosts an EC2 instance that can make outbound connections through a NAT Gateway but cannot be reached from the internet.

The same pattern is used to keep public-facing servers apart from backend servers and databases.

## Contents

- [Architecture](#architecture)
- [Key features](#key-features)
- [Address plan](#address-plan)
- [Deployment](#deployment)
- [Testing](#testing)
- [Cost and cleanup](#cost-and-cleanup)
- [Project structure](#project-structure)
- [Concepts covered](#concepts-covered)
- [License](#license)

## Architecture

![Architecture diagram](architecture/VPC.png)

The `172.16.x.x` values in the diagram are part of the standard AWS route table icon. The addresses used in this project are in the [address plan](#address-plan).

## Key features

- Custom VPC with one public and one private subnet in the same Availability Zone
- Internet Gateway for the public subnet
- NAT Gateway for outbound-only access from the private subnet
- Separate route table for each subnet
- Shared security group and network ACL
- RDP to the private instance through the public instance, which acts as a bastion host

## Address plan

| Resource | CIDR | Default route |
|---|---|---|
| VPC | `10.0.0.0/16` | |
| `public-subnet` | `10.0.1.0/24` | `0.0.0.0/0` to the Internet Gateway |
| `private-subnet` | `10.0.2.0/24` | `0.0.0.0/0` to the NAT Gateway |

## Deployment

1. Create the VPC.
2. Create an Internet Gateway and attach it to the VPC.
3. Create the public and private subnets in the same Availability Zone.
4. Create a route table for each subnet and route the public one to the Internet Gateway.
5. Allocate an Elastic IP and create the NAT Gateway in the **public** subnet.
6. Route the private route table to the NAT Gateway.
7. Create the security group, including the rule that lets the bastion reach the private instance.
8. Launch one EC2 instance in each subnet.
9. Connect to the private instance through the public one and check its internet access.

Full console steps: [deployments/step-by-step-deployment.md](deployments/step-by-step-deployment.md)

## Testing

| Test | Expected result |
|---|---|
| RDP to the public instance from your IP | Connects |
| Internet access from the public instance | Works through the Internet Gateway |
| RDP from the public instance to the private instance | Connects over the private IP |
| Internet access from the private instance | Works through the NAT Gateway |
| RDP to the private instance from the internet | Fails, as intended |

Full test steps: [deployments/test-cases.md](deployments/test-cases.md)

## Cost and cleanup

The NAT Gateway is billed for every hour it exists, even with no traffic, and public IPv4 addresses are billed too. Delete the resources once you finish testing. The order is in the [cleanup section](deployments/step-by-step-deployment.md#cleanup) of the deployment guide.

## Project structure

```
aws-vpc-dual-subnet-architecture/
├── architecture/
│   └── VPC.png
├── deployments/
│   ├── step-by-step-deployment.md
│   └── test-cases.md
├── LICENSE
└── README.md
```

## Concepts covered

- VPC design with public and private subnets
- Internet Gateway compared with NAT Gateway
- Route tables and subnet associations
- Security groups and network ACLs
- Bastion access to instances with no public IP

## License

See [LICENSE](LICENSE).
