## Create a Custom Security List (TCP, ICMP)

**Step 1 - First, we need to create a new Security List in our VCN.**

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Security > Create Security List

<img width="957" height="329" alt="image" src="https://github.com/user-attachments/assets/5faa1083-dc2e-497b-9fc2-e2fc0aef20b3" />


**Step 2 - Click Create Security List and provide the required information:**

Name: custom_pub_sl
Compartment: Select the network compartment where the Security List should be created.
After entering the details, click Create Security List.

<img width="943" height="346" alt="image" src="https://github.com/user-attachments/assets/d153bf61-16f3-4138-af68-98fe9b16702f" />


**step 3 - Once the Security List has been created, we need to attach it to our public subnet.**

Navigation Menu > Networking > Virtual Cloud Networks > VCN (hub-vcn) > Subnets > Public Subnet > Security > Add Security List

<img width="945" height="316" alt="image" src="https://github.com/user-attachments/assets/d1059fe2-c25b-4ac5-8b8d-1be88c66b191" />


**Step 4 - In the Add Security List section, select the following:**

Compartment: Choose the network compartment.
Security List: Select custom-pub-sl.

<img width="959" height="346" alt="image" src="https://github.com/user-attachments/assets/91006994-7e53-436a-9ec7-ddc887da775e" />


Step 5 - Create an Ingress Rule

First, we will configure an Ingress Rule to permit remote SSH access and incoming ICMP traffic from our specified public IP address.

Configure the rule with the appropriate values:

Source Type: CIDR
Source CIDR: Your Public IP address with /32
IP Protocol: TCP
Destination Port Range: 22
Description: Allow SSH Access from My Public IP

<img width="749" height="345" alt="image" src="https://github.com/user-attachments/assets/b3c355d8-bbcf-4d14-a754-2fcd31fa24c8" />

Add another Ingress Rule for ICMP traffic using the following configuration:

Source Type: CIDR
Source CIDR: Your Instance public subnet with /24
IP Protocol: ICMP
Description: Allow ICMP Ingress from Instance Public IP

<img width="950" height="342" alt="image" src="https://github.com/user-attachments/assets/7d6fb009-3250-4a8c-9140-44738cac8033" />

Add another Ingress Rule for TCP traffic using the following configuration:

Source Type: CIDR
Source CIDR: Your Instance public subnet with /24
IP Protocol: TCP
Description: Allow SSH Access TCP Ingress from My Instance Public IP
Save the rules after entering the required details.

<img width="949" height="346" alt="image" src="https://github.com/user-attachments/assets/d9a68cb9-51fd-480c-b5d5-2d35117808e9" />


**Step 6 - Create an Egress Rule**
Next, we will add an Egress Rule to permit outgoing traffic.

Configure the rule with the following details:

Destination Type: CIDR
Destination CIDR: 0.0.0.0/0`
IP Protocol: All Protocols
Description: Allow all type of outgoing.
Click Add Egress Rules to save the configuration.

<img width="951" height="346" alt="image" src="https://github.com/user-attachments/assets/cb483719-3107-461e-a1df-c7f4d533b693" />


Step 7 - We will remove the "Default Security List for hub_vcn", but we will not delete it.

<img width="948" height="281" alt="image" src="https://github.com/user-attachments/assets/1135bfcb-68c5-48c1-9ed3-51bc9f451832" />

<img width="920" height="344" alt="image" src="https://github.com/user-attachments/assets/4aa12a87-ec5c-401b-b37f-7c7ef0f61e04" />



