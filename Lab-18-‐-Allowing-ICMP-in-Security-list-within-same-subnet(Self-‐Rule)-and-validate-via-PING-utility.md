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




