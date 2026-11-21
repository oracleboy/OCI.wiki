# Stateless vs Statefull Security List

In Oracle Cloud Infrastructure (OCI), Security Lists control incoming and outgoing network traffic for resources inside a subnet.

They work like a firewall, allowing or blocking traffic based on rules such as:

* Source and destination IP addresses
* Protocol (TCP, UDP, ICMP)
* Port numbers
* Ingress (incoming) traffic
* Egress (outgoing) traffic

Security Lists have two types of rules: Stateful and Stateless.

## 1. Stateful Security List

A Stateful rule automatically remembers an established connection.

Example:

Suppose your client connects to your OCI server using SSH (Port 22).

1. Client sends a request to the server on Port 22.
2. Security List allows the incoming request.
3. Server sends a response.
4. OCI automatically allows the response traffic.

**Key point:** If a connection is allowed, its response traffic is automatically allowed.


## 2. Stateless Security List

A Stateless rule does not remember established connections.

You must create separate rules for both incoming and outgoing traffic.

Example:

Suppose your client connects to your OCI server using SSH (Port 22).

1. Create an Ingress rule to allow SSH traffic on Port 22.
2. Create an Egress rule to allow the response traffic back to the client.
3. Without the reverse rule, the response traffic may be blocked.

**Key point:** You must manually configure rules for both directions.


## 3. Difference between Stateful and Stateless

<img width="555" height="197" alt="image" src="https://github.com/user-attachments/assets/6460239e-dca4-4520-a5b9-c58c2d19f2ae" />
