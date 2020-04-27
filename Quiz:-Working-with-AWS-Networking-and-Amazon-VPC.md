####  A route table can be assigned to ____________ subnet(s). A subnet can be assigned to ____________ route table(s).
- 1-1
- 1-many
- **many-1**
- many-many

#### Network ACLs in VPCs have separate inbound and outbound rules; each rule can ______ traffic.
- **allow and deny**

#### A(n) ______ in a VPC contains a set of rules that are used to determine where network traffic is directed.
- network access control list
- security group
- **route table**
- internet gateway

#### Within a VPC public subnet, what function does public IP address provide?
- To provide a target for route tables to send traffic from the Internet
- To allow or restrict external traffic from entering the subnet based on a series of rules
- To serve as an anchor on the customer side of a VPN connection to a VPC
- **To allow communication with external resources via the Internet**

#### Which CIDR block netmask can you assign to an Amazon VPC to provide the largest number of assignable IP addresses?
- /28

#### Which CIDR block netmask can you assign to an Amazon VPC to provide the smallest number of assignable IP addresses?
- /16

#### Which step in configuring a bastion host is incorrect?
- Harden the EC2 instance
- Allow inbound SSH from a specific IP address in the bastion host security group
- Create a bastion host instance in a public subnet
- **Allow inbound SSH on port 80 in the bastion host security group**

#### If you want an additional layer of security within your VPC to allow or deny traffic at the subnet level, configure rules for your ______ .
- network access control list (NACL)
- web application firewall (WAF)
- security group
- subnet group

#### What does a local route within a route table enable?
- It enables an administrator to SSH directly into any VPC resource.
- It enables communication between a VPC and external public IP addresses.
- It enables communication between VPC subnets.
- It enables communication only within each VPC subnet, not between subnets.

#### What type of resources can AWS Direct Connect communicate with through a private virtual interface?
- Both regional services and resources within an on-premises data center
- Only resources within an on-premises data center
- Only regional services
- **Only resources within a VPC**

#### What type of resources can AWS Direct Connect communicate with through a private virtual interface?
- Both regional services and resources within an on-premises data center
- Only resources within an on-premises data center
- Only regional services
- Only resources within a VPC

#### For each subnet in a VPC, five IP addresses are not assignable. AWS retains these IP addresses for specific reasons, including which of the following choices? (Choose 3 answers)
- **AWS DNS**
- Security monitoring
- **Future use**
- **AWS routing**

#### You have a VPC with a private subnet and a public subnet. How can instances in private subnet access the Internet?
- By using a network address translation (NAT) gateway

#### You want to implement SSH forwarding to access EC2 instances. What descriptions of SSH agent forwarding are correct? (Choose 2 answers)
- You use it to access instances through a bastion host.
- It stores EC2 private keys on the local client.

#### All statements regarding VPC peering connections below are correct except:
- Peering connections are established using virtual private networks (VPN).

#### When specifying a CIDR block address for your VPC, what is the range of netmasks allowed?
- From a /16 netmask to a /28 netmask

#### Which choice is a VPN component that serves as an AWS-managed VPC endpoint within the VPN connection?
- internet gateway

#### Which statement regarding security groups is incorrect?
- They support allow and deny rules for inbound and outbound traffic.

#### You want to configure a VPN connection for an Amazon VPC. Which of the following steps is required?
- Configure a customer gateway within your on-premise network.

#### You have a VPC with a private subnet and a public subnet. How can instances in private subnet access the Internet?
- By using a network address translation (NAT) gateway

#### Within AWS, what is an accurate description of a Virtual Private Cloud (VPC)?
- An AWS user's separate network segment within the AWS cloud
