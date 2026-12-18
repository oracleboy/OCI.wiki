## check connectivity with telnet (port 22)

Step 1 - Find the Private IP Addresses

Firstly, connect to both compute instances using PuTTY.

Execute the following command to identify the private IP address of each instance:

Command - hostname -i

Run above command on both the instances and note down its private IP address.

Private IP address - bastion-server 10.0.0.50

Private IP address - bastion_server2 10.0.0.138

<img width="956" height="296" alt="image" src="https://github.com/user-attachments/assets/cce5c169-5c5c-4238-a51b-27e14ff9575b" />


Step 2 - Configure the OCI Security List

Before testing Telnet connectivity, ensure that the Security List permits TCP communication through port 22.

Navigation Menu > Networking > Virtual Cloud Networks > hub-vcn > Security Lists

<img width="959" height="329" alt="image" src="https://github.com/user-attachments/assets/8b5099e3-cfe2-4142-bf55-8aecc531a111" />

<img width="951" height="292" alt="image" src="https://github.com/user-attachments/assets/6a26f698-08ae-4fd2-90db-751780ff16d0" />


Step 3 - Configure the TCP Ingress Rule

To allow Telnet connectivity to the destination instance, the Security List must contain an appropriate TCP Ingress Rule.

Configure the rule with the following parameters -

Source Type - CIDR

Source CIDR - 10.0.0.0/24

IP Protocol - TCP

Destination Port Range - 22

Description - Allow TCP port 22

This rule permits incoming TCP connections on port 22 from instances within the specified subnet.

<img width="764" height="339" alt="image" src="https://github.com/user-attachments/assets/6b098a75-0229-4916-a53a-e9d36037c063" />


Step 4 - Configure the TCP Egress Rule

An Egress Rule controls outgoing traffic from the subnet.

Configure the rule with the following parameters -

Source Type - CIDR

Source CIDR - 10.0.0.0/24

IP Protocol - TCP

Destination Port Range - 22

Description - Allow TCP port 22 outbound

<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/a5519629-0e84-4e51-9afb-f4d81d82ec22" />


Step 5 - Install the Telnet Application
In Root access use command - yum install telnet

yum install telnet

For user access use

sudo yum install telnet

<img width="945" height="286" alt="image" src="https://github.com/user-attachments/assets/c2a5ce7b-5b89-4c4f-a9e0-9ad816306533" />


Step 6- Test Connectivity Using Telnet

Now that we have identified the private IP addresses, configured the Security List and installed Telnet, we can perform the connectivity test.

<img width="959" height="302" alt="image" src="https://github.com/user-attachments/assets/30dadd4e-775b-428f-8578-f5087067c3b5" />


Test Connectivity: Instance 1 (bastion-server) to Instance 2 (bastion2-server)

**Result - **

Successful Connection

The actual output received during the lab execution was:

The TCP connection from Instance 2 to Instance 1 was successfully established.

Both instances can communicate with each other over TCP port 22.


