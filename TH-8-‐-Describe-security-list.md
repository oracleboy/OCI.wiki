# Describe security list

A Security List is an important networking security component in Oracle Cloud Infrastructure (OCI). It controls which network traffic is allowed to enter or leave the resources within a subnet.

To understand Security Lists, we first need to understand VCNs, subnets, and Bastion Servers.

**1. Virtual Cloud Network (VCN)**

A Virtual Cloud Network (VCN) is a private virtual network created within Oracle Cloud Infrastructure.

It provides a networking environment where cloud resources, such as compute instances and databases, can communicate with one another.

A VCN is created using a defined IP address range called a CIDR (Classless Inter-Domain Routing) block.

Example:

Suppose an organization creates a VCN with the following configuration:

* VCN Name: hub_vcn
* CIDR Block: 10.0.0.0/16

The organization can divide this VCN into multiple smaller networks called subnets.

These subnets help organize resources and control their network connectivity.


**2. Public Subnet and Private Subnet**

A subnet is a smaller network created within a VCN.

In OCI, subnets are categorized as Public Subnets or Private Subnets.

Public Subnet

A Public Subnet allows resources to have public IP addresses so they can communicate directly with the internet when the required networking configuration permits it.

Example:

A web server or Bastion Server can be placed in a Public Subnet.

* Subnet Name: public_subnet
* CIDR Block: 10.0.1.0/24

A server in this subnet can be accessed through its public IP address when the necessary connectivity and security rules are configured.

Private Subnet

A Private Subnet does not allow resources to have public IP addresses.

Resources in a Private Subnet cannot be accessed directly from the public internet.

Example:

An application server or database server can be placed in a Private Subnet.

* Subnet Name: private_subnet
* CIDR Block: 10.0.2.0/24

These resources communicate using private IP addresses and can be accessed through an authorized network path, such as a Bastion Server.

**3. Bastion Server (Jump Server)**

A Bastion Server, also called a Jump Server, is a server used as an intermediate point to securely access other servers within a private network.

It is commonly placed in a Public Subnet and provides an authorized access path to servers located in a Private Subnet.

Example:

Suppose a VCN contains two servers:

1. Bastion Server in the Public Subnet.

2. Application Server in the Private Subnet.


**4. Understanding Security Lists Through an Apartment Analogy**

Consider two persons living in two separate apartments within the same residential society.

Person A lives in Apartment A.
Person B lives in Apartment B.
Both apartments have their own entrance and exit permissions.

Suppose Person A wants to visit Person B at Apartment B.

For the visit to happen:

1. Apartment A must allow Person A to go out.
2. Apartment B must allow Person A to enter.

If either permission is missing, the visit cannot happen.

Similarly, if Person B wants to visit Person A:

1. Apartment B must allow Person B to go out.
2. Apartment A must allow Person B to enter.


**5. Security List in OCI**

A Security List is a collection of virtual firewall rules used to control incoming and outgoing network traffic for resources within a subnet.

Security Lists are created within a VCN and associated with subnets.

The rules apply to the network interfaces of resources in the associated subnet.

A VCN automatically includes a default Security List, and custom Security Lists can also be created.

Security Lists primarily contain two types of rules: