# Network plan

## Region and VPC
- **Region:** `eu-north-1` (Stockholm)
- **VPC CIDR:** `10.1.0.0/16`

## Subnets

AWS reserves 5 addresses in every subnet (the first 4 and the last 1). For a `/24` (256 IPs), this leaves 251 usable IPs.

| Subnet | CIDR | Usable range | Usable IPs | AZ | Purpose | Why this size |
|---|---|---|---:|---|---|---|
| public-subnet | `10.1.1.0/24` | `10.1.1.4` - `10.1.1.254` | 251 | `eu-north-1a` | Hosts the EC2 web server (Nginx + app). | `/24` is small enough to keep the network simple, but large enough for future instances. |
| private-a | `10.1.2.0/24` | `10.1.2.4` - `10.1.2.254` | 251 | `eu-north-1a` | Holds the RDS database tier. | RDS only needs a few IPs, so `/24` is more than enough and keeps the DB isolated. |
| private-b | `10.1.3.0/24` | `10.1.3.4` - `10.1.3.254` | 251 | `eu-north-1a` | Private range (unused in final build). | Kept for symmetry with the original plan. |
| private-b-2 | `10.1.4.0/24` | `10.1.4.4` - `10.1.4.254` | 251 | `eu-north-1b` | Second AZ for the DB subnet group. | RDS requires a DB subnet group spanning at least two AZs for failover. |

## Route tables

| Route table | Routes | Associated subnets |
|---|---|---|
| main | local only | none (left untouched) |
| public-rt | local + `0.0.0.0/0` → IGW | public-subnet |
| private-rt | local only | private-a, private-b, private-b-2 |

## Questions

1. **What is a VPC, and how is it different from a subnet?**
   A VPC (Virtual Private Cloud) is my own isolated virtual network in the AWS cloud. A subnet is a smaller range of IP addresses inside that VPC, tied to a specific Availability Zone.

2. **What does /16 mean?**
   It means the first 16 bits of the IP address are fixed (the network part), leaving the remaining 16 bits free for host addresses. This gives `10.1.0.0/16` a total of 65,536 possible IP addresses.

3. **What makes a subnet public?**
   A subnet is public if its associated route table has a route sending `0.0.0.0/0` traffic to an Internet Gateway (IGW).

4. **Why do we separate public and private subnets?**
   The public subnet holds the web server, which needs to be reachable from the internet. The private subnets hold the database, which should never be reachable from the internet. Separation limits the attack surface.

5. **Why does RDS need a DB subnet group that covers two Availability Zones?**
   AWS requires it so the database can be placed in (or fail over to) a different data center if one AZ goes down. Even for a Single-AZ deployment, the group must cover two AZs.

6. **Why must the database not be publicly accessible?**
   It contains sensitive student data and application credentials. If it were public, attackers could try to brute-force the password. Keeping it private means only the app server can talk to it.
