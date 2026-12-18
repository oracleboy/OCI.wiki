## Allowing TCP in Security list

**Step 1 – Remove the Existing TCP Ingress Rule**

Navigation - Navigation menu > Networking > Virtual cloud networks > hub-vcn > security > Default security list for hub_vcn > security rule

Click on 3 dots on TCP rule then select remove option

<img width="959" height="341" alt="image" src="https://github.com/user-attachments/assets/340705d6-b08c-4ecd-8676-21270e9abeab" />


**Step 2 – Check SSH Connectivity after removing the rule**

Open putty and login instance by using public IP combination with private key Select protocal SSH and port 22

Result - Shows no connectivity found. SSH connectivity should fail because the Security List no longer permits incoming TCP traffic on Port 22 from your IP address.

<img width="498" height="293" alt="image" src="https://github.com/user-attachments/assets/8d3328aa-966d-4643-b9b7-e0887a58d29d" />


**Step 3 – Find out Your Public IP Address**

Fisrly go to [What Is My IP Address](https://whatismyipaddress.com/). Then copy your IPv4 address.

IPv4: [122.167.118.5](https://whatismyipaddress.com/ip/122.167.118.5)

<img width="944" height="371" alt="image" src="https://github.com/user-attachments/assets/9c5a3193-d1f7-4035-8e8a-460fa1d84686" />


**Step 4 - Create a TCP Ingress Rule for Your Public IP**

Going to default security list then go to security rule and click on add ingress rule

<img width="959" height="331" alt="image" src="https://github.com/user-attachments/assets/cec06763-77e6-463d-9b79-2bb38654996e" />


**Step 5 - Create new security ingress rule By using follwing configurations**

Source type - CIDR

Source CIDR - 152.59.173.210/32

IP Protocol - TCP

destination port range - 22

Click add ingress rule

<img width="950" height="338" alt="image" src="https://github.com/user-attachments/assets/ef0b0291-ecf2-480f-a817-3b54325b2f15" />

**Step 6 - Check SSH Connectivity**

After adding new ingress rule for SSH connectivity, again login instance via putty and check connectivity

Result - SSH Connection successful

<img width="490" height="283" alt="image" src="https://github.com/user-attachments/assets/009fa542-20db-48f3-872c-0ca28cb0c720" />













