- search vpc
- goto your vpc
  - create vpc
    - Name tag: `cloudacademy-labs`. This is the name for your VPC; doing so creates a tag with a key of Name and the value that you specify.
    - CIDR block: `10.0.0.0/16`. You should specify a CIDR block from the private (non-publicly routable) IP address ranges as specified in RFC 1918.
    - IPv6 CIDR block: `No IPv6 CIDR block`. VPCs support IPv6 addresses but this is not a focus for this Lab.
    - Tenancy:` default`. Dedicated tenancy ensures your instances run on single-tenant hardware. 

> Amazon creates the requested VPC and the following linked services:

>     a DHCP options set  (this set enables DNS for instances that need to communicate over the VPC's Internet gateway) 
>     a Route Table  (it contains a set of rules, called routes, that are used to determine where network traffic is directed) 
>     a Network ACL  (it is a list of rules to determine whether traffic is allowed in or out of any subnet associated with the network ACL)

- goto subnets
  - create subnet 
    - Name tag: `Public-A.` This is the name for your subnet; doing so creates a tag with a key of Name and the value that you specify.
    - VPC: `cloudacademy-labs`. 
    - Availability Zone: `us-west2a. `
    - CIDR block: `10.0.0.0/24`. You should specify a CIDR block in the selected VPC.

- goto internet gataway
  - create internet gataway
    - ```labs-gw``` 
  - actions  
   - attach to vpc

- goto route tables
  - Select the Main route table for the VPC
  - select route tab (below)
    - Edit routes button
      - add route ```0.0.0.0/0```, ```igw-0203234524fef234```
      - save routes


### References
- https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking