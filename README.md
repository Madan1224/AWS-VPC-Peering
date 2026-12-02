# AWS VPC Peering: Private Connectivity Between Two VPCs

Hands-on networking project (EWB Cloud Labs, Project 01). Two isolated VPCs are connected with a VPC peering connection, and private connectivity is proven with ping and SSH tests, including a controlled failure.

- **Region:** Asia Pacific (Mumbai), `ap-south-1`
- **Services:** VPC, subnets, route tables, internet gateway, security groups, EC2, VPC peering
- **Author:** _your name_ | **Date:** _completion date_

## Architecture

```
Laptop --SSH--> Internet Gateway --> VPC A (10.10.0.0/16)
                                     |  Public subnet  10.10.1.0/24  : Bastion 10.10.1.10 (public IP)
                                     |  Private subnet 10.10.2.0/24  : App-A   10.10.2.10 (no public IP)
                                     |
                                  [ Peering connection: ewb-a-b-peer ]
                                     |
                                   VPC B (10.20.0.0/16, no internet gateway)
                                        Private subnet 10.20.1.0/24  : App-B   10.20.1.10 (no public IP)
```

- Admin access: laptop > bastion > App-A or App-B using SSH ProxyJump.
- Project traffic: App-A <> App-B over private IPs through the peering connection.
- Peering is one-to-one and non-transitive: VPC B cannot use VPC A's internet gateway.

## Resource plan

| Resource | Location | CIDR / IP | Public IP |
|---|---|---|---|
| `ewb-vpc-a` | VPC A | 10.10.0.0/16 | - |
| `ewb-a-public` | VPC A subnet | 10.10.1.0/24 | - |
| `ewb-a-private` | VPC A subnet | 10.10.2.0/24 | - |
| `ewb-vpc-b` | VPC B | 10.20.0.0/16 | - |
| `ewb-b-private` | VPC B subnet | 10.20.1.0/24 | - |
| `ewb-bastion` | `ewb-a-public` | 10.10.1.10 | Yes |
| `ewb-app-a` | `ewb-a-private` | 10.10.2.10 | No |
| `ewb-app-b` | `ewb-b-private` | 10.20.1.10 | No |

Other names: `ewb-igw-a`, route tables `ewb-rt-a-public` / `ewb-rt-a-private` / `ewb-rt-b-private`, security groups `ewb-sg-bastion` / `ewb-sg-app-a` / `ewb-sg-app-b`, peering `ewb-a-b-peer`, key pair `ewb-lab`.

## Key concepts

- **VPC:** a private network in AWS.
- **Peering:** a private link between two VPCs. It does nothing until routes are added on both sides.
- **Route table:** tells each subnet where to send traffic (for example, "to reach 10.20.0.0/16, use the peering connection").
- **Security group:** a stateful firewall on each instance.
- **Bastion:** the only instance with a public IP, used to reach the private servers.

## Implementation steps (AWS Console)

Set the Region to Mumbai first and keep it for all steps. Use the same Availability Zone (for example `ap-south-1a`) for all subnets.

### 1. Build VPC A
1. **VPC > Create VPC > VPC only**: `ewb-vpc-a`, `10.10.0.0/16`.
2. **Subnets**: create `ewb-a-public` (`10.10.1.0/24`) and `ewb-a-private` (`10.10.2.0/24`) in VPC A.
3. **Internet gateways**: create `ewb-igw-a` and attach it to `ewb-vpc-a`.
4. **Route tables**: create `ewb-rt-a-public`, associate `ewb-a-public`, add `0.0.0.0/0` > `ewb-igw-a`.
5. Create `ewb-rt-a-private`, associate `ewb-a-private`. Add no internet route.

### 2. Build VPC B
1. Create `ewb-vpc-b` (`10.20.0.0/16`) and subnet `ewb-b-private` (`10.20.1.0/24`).
2. Create `ewb-rt-b-private` and associate it with `ewb-b-private`. No internet gateway.

### 3. Security groups (inbound rules)

| Security group | VPC | Rule | Source |
|---|---|---|---|
| `ewb-sg-bastion` | A | SSH 22 | your public IP `/32` |
| `ewb-sg-app-a` | A | SSH 22 | `10.10.1.10/32` |
| `ewb-sg-app-a` | A | ICMP Echo request (type 8, code 0) | `10.20.1.10/32` |
| `ewb-sg-app-b` | B | SSH 22 | `10.10.1.10/32` |
| `ewb-sg-app-b` | B | ICMP Echo request (type 8, code 0) | `10.10.2.10/32` |

Leave outbound rules and network ACLs at their defaults. Never open SSH or ICMP to `0.0.0.0/0`.

### 4. Launch instances
1. **EC2 > Key pairs**: create `ewb-lab` (RSA, `.pem`). Keep it on your laptop only.
2. Launch three Amazon Linux 2023 instances (for example `t3.micro`) with these settings:

| Instance | Subnet | Private IP | Public IP | Security group |
|---|---|---|---|---|
| `ewb-bastion` | `ewb-a-public` | 10.10.1.10 | Enable | `ewb-sg-bastion` |
| `ewb-app-a` | `ewb-a-private` | 10.10.2.10 | Disable | `ewb-sg-app-a` |
| `ewb-app-b` | `ewb-b-private` | 10.20.1.10 | Disable | `ewb-sg-app-b` |

### 5. SSH access and baseline test
```bash
chmod 400 ~/.ssh/ewb-lab.pem
```

`~/.ssh/config` (replace `BASTION_PUBLIC_IP`):

```
Host ewb-bastion
    HostName BASTION_PUBLIC_IP
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes

Host ewb-app-a
    HostName 10.10.2.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion

Host ewb-app-b
    HostName 10.20.1.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion
```

Baseline, **before peering**:

```bash
ssh ewb-app-a
ping -c 4 -W 2 10.20.1.10     # expected: 100% packet loss
```

### 6. Create the peering connection and routes
1. **VPC > Peering connections > Create**: `ewb-a-b-peer`, requester `ewb-vpc-a`, accepter `ewb-vpc-b`.
2. **Actions > Accept request** and wait for status **Active**.
3. Add routes:

| Route table | Destination | Target |
|---|---|---|
| `ewb-rt-a-private` | 10.20.0.0/16 | peering connection |
| `ewb-rt-b-private` | 10.10.0.0/16 | peering connection (return path) |
| `ewb-rt-a-public` | 10.20.0.0/16 | peering connection (bastion to App-B) |

## Verification

| Test | Where / command | Expected |
|---|---|---|
| Baseline | App-A: `ping -c 4 10.20.1.10` before peering | No replies |
| Forward path | App-A: `ping -c 4 10.20.1.10` | 0% packet loss |
| Reverse path | App-B: `ping -c 4 10.10.2.10` | 0% packet loss |
| Private SSH | Laptop: `ssh ewb-app-b` | Shell on App-B via bastion |
| Isolation | EC2 instance details | No public IPv4 on App-A and App-B |

**Controlled failure:** remove only the ICMP Echo rule on `ewb-sg-app-b`, start a new ping from App-A (it fails), restore the exact rule, ping again (it recovers). This shows peering and routes are not enough: the destination security group must also allow the traffic.

## Results

Add your screenshots here (label each with host, test and result):

- [ ] VPCs, subnets, route tables with associations
- [ ] Security group inbound rules
- [ ] Instances with private IPs (no public IP on App-A and App-B)
- [ ] Baseline ping failure
- [ ] Peering connection Active
- [ ] Forward and reverse ping success
- [ ] `ssh ewb-app-b` through the bastion
- [ ] Controlled failure and recovery
- [ ] Cleanup verification

## Troubleshooting

| Symptom | Check |
|---|---|
| Bastion SSH times out | Bastion public IP, your current IP in the `/32` rule, public route table has `0.0.0.0/0` > IGW |
| App-B SSH fails | Bastion subnet route to VPC B, return route in VPC B, SSH source is `10.10.1.10/32` |
| Ping fails after peering | Peering is Active, routes in both private route tables, Echo rule on the destination SG |
| `Permission denied (publickey)` | Correct key file, `IdentityFile` path and `ec2-user` |

## What I learned

- Peering is only the link; routes on both sides and security rules decide whether traffic flows.
- Replies need a return route even though security groups are stateful.
- Peering is non-transitive, so VPC B cannot use VPC A's internet gateway.
- Overlapping VPC CIDRs cannot be peered.

## Cleanup

Save your evidence first, then delete in this order to avoid charges:

1. Terminate the three instances.
2. Delete the peering routes and the peering connection.
3. Delete the three security groups.
4. Disassociate and delete the route tables.
5. Delete the subnets.
6. Detach and delete the internet gateway.
7. Delete both VPCs and the `ewb-lab` key pair.

Never commit the `.pem` file, access keys or passwords to this repository.
