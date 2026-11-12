# ICMP Protocol (Internet Control Message Protocol)

ICMP is a Network Layer protocol used to send error messages, diagnostic information, and operational information about network communication.
It helps network devices identify whether data is successfully reaching its destination or whether any network problem has occurred.


**1. Definition**

ICMP is used by routers, hosts, and other network devices to communicate network errors and troubleshooting information.
- Full Form: Internet Control Message Protocol
- OSI Layer: Layer 3 (Network Layer)
- Protocol Number: 1
- Works With: IP (IPv4)
- Purpose: Error reporting and network diagnostics.

**2. Functions of ICMP**

1. Error Reporting: Reports problems during data transmission.
2. Network Troubleshooting: Helps identify network connectivity issues.
3. Destination Unreachable: Indicates that the destination cannot be reached.
4. Time Exceeded: Indicates that a packet's TTL (Time To Live) has expired.
5. Echo Request and Reply: Checks whether another device is reachable.

Remember: ICMP is very useful in OCI and cloud networking troubleshooting. If you cannot connect to a virtual machine, ping can help check network reachability, provided ICMP traffic is allowed by security rules and the operating system firewall.