# Telnet vs Ping

Both Telnet and Ping are used for network troubleshooting, but they check different things.


## 1. What is Ping?

Ping is a network command used to check whether another device or server is reachable over an IP network.
- Works using ICMP protocol.
- Checks network connectivity.
- Does not check whether a specific application port is ope

Command:
ping 8.8.8.8

Example output:
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=20 ms

This means the destination responded to the ICMP Echo Request.

<img width="456" height="287" alt="image" src="https://github.com/user-attachments/assets/11f6f15d-dd1a-4971-8111-4a4d1b2167ad" />


## 2. What is Telnet?

Telnet is a network protocol and command-line tool used to test connectivity to a specific TCP port on a server.
- Works using TCP.
- Checks whether a TCP port is reachable.
- Useful for troubleshooting services such as SSH, HTTP and databases.
- Does not confirm that the application itself is functioning correctly.

Command:
telnet 192.168.1.10 22

If the connection succeeds, you may see:
Connected to 192.168.1.10


## 3. Difference between Ping and Telnet

<img width="613" height="194" alt="image" src="https://github.com/user-attachments/assets/c93a9da7-fc3f-48bf-8454-14ab46b45ce2" />



