## Allowing ICMP in Security list within same subnet(Self -Rule) and validate via PING utility

**To create a new Security List, navigate to the following location:**

1. In oci click on navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn) > Security.

<img width="866" height="359" alt="image" src="https://github.com/user-attachments/assets/317aee5e-327e-4094-849c-e4221ce43c5f" />


2. open vcn as per created (olx_vcn) i had created.

<img width="929" height="342" alt="image" src="https://github.com/user-attachments/assets/c7222645-1bfd-47f2-8e66-63da3c42cd2d" />


3. After created the security list, we need to associtates with public subnet, click on the default created security list as per system.

<img width="912" height="365" alt="image" src="https://github.com/user-attachments/assets/29b074ab-8cf6-4f06-abee-0f710f51fc77" />


4. In that click on security rules

<img width="901" height="326" alt="image" src="https://github.com/user-attachments/assets/1db93d8a-254a-4366-8768-19fc62f46252" />

Understand the existing security rules

Ingress rules control traffic arriving at a server or instance. The default list shown in the lab contains:

* TCP, destination port 22, source 0.0.0.0/0: Allows incoming SSH connections from any IPv4 address.
* ICMP Type 3, Code 4, source 0.0.0.0/0: Allows Destination Unreachable – Fragmentation Needed messages, which are used for Path MTU Discovery.
* ICMP Type 3, source 10.0.0.0/16: Allows Destination Unreachable error messages originating within the VCN.
* 0.0.0.0/0 means all IPv4 addresses. It does not mean that every protocol is automatically allowed; the protocol and any additional rule conditions still apply. The existing ICMP Type 3 rules do not permit ICMP Echo Requests (ping).

<img width="908" height="268" alt="image" src="https://github.com/user-attachments/assets/5b920e90-8df7-42d8-bcf9-201dfc125252" />


5. Scroll down for Egress Rule

Egress rules control traffic leaving an instance. The default egress rule shown here has destination 0.0.0.0/0 with All Protocols, allowing outbound traffic to any IPv4 destination. By default, this rule is stateful, meaning reply traffic for an allowed outgoing connection is automatically permitted.

<img width="917" height="247" alt="image" src="https://github.com/user-attachments/assets/55fc52b8-47da-48be-b9bd-fd41e3704f82" />

Stateful and stateless rules: A stateful rule tracks permitted traffic and automatically allows its responses. A stateless rule does not automatically permit response traffic; a matching rule is needed in the opposite direction.

6. Go to instance run both public ip ine putty in two window.

<img width="952" height="334" alt="image" src="https://github.com/user-attachments/assets/9fe0331f-24fb-4941-a2c4-1b935480a639" />


7. Connect to both servers using PuTTY

Open Compute → Instances and select the Comput_Storage compartment. Identify the public IP addresses of bastion1 and server.

Sign in as opc to both servers. Keep the two terminal sessions open for the four connectivity tests.

<img width="802" height="297" alt="image" src="https://github.com/user-attachments/assets/de75b045-f57b-4434-92da-b392abbecd65" />


8. sudo su - root After logging in, switch to the root account on each server:

<img width="791" height="295" alt="image" src="https://github.com/user-attachments/assets/195ebc11-45cf-4032-9dd0-590bfdafb5ae" />


9. Hostname -i The lab displays 10.0.0.73 for bastion1 and 10.0.0.50 for appserver. The command contains a space between hostname and -i.

<img width="800" height="293" alt="image" src="https://github.com/user-attachments/assets/e69c2a47-8e99-4690-b00f-3e75565d4c7c" />


10. Now go in oci and in vcn in egress rule click on edit option enable Stateless, leave the destination CIDR 0.0.0.0/0 and IP protocol All Protocols unchanged, then select Save changes.

<img width="775" height="343" alt="image" src="https://github.com/user-attachments/assets/b4e23574-77e1-41c0-94a1-35a2299b25c5" />


11. Test connectivity from each server to the other server's private IP address:** now 10.0.0.73 for bastion1 and 10.0.0.50 for appserver.

<img width="827" height="287" alt="image" src="https://github.com/user-attachments/assets/0a7c8f7a-d261-4953-aa01-094efbad2efa" />


12. In Ingress Rules, remove the two existing ICMP Type 3 rules for this controlled lab test, leaving the SSH rule in place.

<img width="923" height="292" alt="image" src="https://github.com/user-attachments/assets/2c2e6dd3-219e-44b6-8b38-0b178491e4cf" />


13. Configure the new rule as follows:

<img width="1017" height="283" alt="image" src="https://github.com/user-attachments/assets/fa8055aa-c0d7-4d7a-b9db-1ee3bc519ef4" />

<img width="945" height="342" alt="image" src="https://github.com/user-attachments/assets/ba8dfbd1-876a-4014-bee2-e16688454a8a" />


14. Run the same ping commands in both PuTTY sessions:

<img width="851" height="281" alt="image" src="https://github.com/user-attachments/assets/dd358a7c-5836-4202-a51c-5c28575b65ec" />






