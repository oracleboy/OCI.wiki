# CIDR and IP Subnetting with MXToolbox

**CIDR**

CIDR stands for Classless Inter-Domain Routing, which is an IP addressing method used to allocate IP addresses efficiently and route internet traffic. 10.0.0.0 is a simple 32-bit number, and by reading this number, a router does not know the name of a network. However, 10.0.0.0/8 expresses a range of IP addresses, which tells a router how large that specific network is. The / symbol we see, along with the number following it, is called CIDR notation. The CIDR notation indicates how many bits are locked in a 32-bit IP address starting from the left. These locked bits represent the Network ID (building), while the remaining unlocked bits represent the Host IDs (specific systems).

**IP Subnetting**

Subnetting is the process of taking large block of IP addresses and mathematically slicing it into smaller networks (subnets) according to the ammount of IP addresses needed from a particular RFC 1918 CLASS.

**Subnet Masking**

Subnet Masking is the specific tool used to define those subnets. Here we actually freeze some parts (eg. /8) of an 32-bit IP from the left and the rest of the parts can still be changed to get unique IPs.

**How to subnetting IP with MX toolbox**

**1. Open this website [MXToolbox](https://mxtoolbox.com/subnetcalculator.aspx)**

<img width="884" height="431" alt="image" src="https://github.com/user-attachments/assets/b5238f75-3a1a-493d-995d-77722ff8fe1d" />


**2. Choose and enter an RFC 1918 any Private IP example- 10.0.0.0** 

<img width="895" height="313" alt="image" src="https://github.com/user-attachments/assets/c0a71481-5c34-44e8-ad52-4afac72e2fbd" />


**3. Click on drowpdown menu to choose the number of IPs that you need for eg. we choose 64 IPs**

<img width="782" height="381" alt="image" src="https://github.com/user-attachments/assets/9b66b802-09b3-4b45-8f0f-db9e8fa62021" />


**4. Now the output will display below**

<img width="872" height="369" alt="image" src="https://github.com/user-attachments/assets/72417c15-ee19-4ec3-8ca5-aeda364f4050" />

