

# Subnetting and VLSM

## 1. Introduction to Subnetting

Subnetting is the process of dividing a larger IP network into smaller logical networks called subnets.

It helps improve network organisation, address allocation, network management, and security.

Instead of placing all devices in one large network, an administrator can divide the network into smaller sections based on departments, functions, or network requirements.

### Why Subnetting Is Important

- Reduces unnecessary broadcast traffic.
- Improves network organisation.
- Makes IP address allocation more efficient.
- Supports network segmentation.
- Helps isolate different departments and systems.
- Provides a foundation for network security controls.

## 2. Understanding IPv4 Addressing

An IPv4 address is a 32-bit logical address divided into four octets.

Each octet contains 8 bits and is represented in decimal notation.

Example:

192.168.1.10

Each octet can have a value between 0 and 255.

An IPv4 address consists of two main portions:

- Network portion: Identifies the network.
- Host portion: Identifies a device within that network.

## 3. Subnet Masks and CIDR Notation

A subnet mask identifies which bits of an IPv4 address represent the network portion and which represent the host portion.

CIDR (Classless Inter-Domain Routing) notation represents the number of network bits using a prefix length.

Example:

192.168.1.0/24

The `/24` means that the first 24 bits are used for the network portion, leaving 8 bits for host addresses.

Common subnet masks:

| CIDR | Subnet Mask | Usable Hosts |
|---|---|---:|
| /24 | 255.255.255.0 | 254 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |

The traditional usable-host calculation is:

2^h - 2

Where h represents the number of host bits.

The subtraction accounts for the network address and broadcast address in a conventional IPv4 subnet.

## 4. Important Subnet Addresses

Every conventional IPv4 subnet has four important address values:

1. Network Address – Identifies the subnet itself.
2. First Usable IP – The first address that can be assigned to a host.
3. Last Usable IP – The final address that can be assigned to a host.
4. Broadcast Address – Used to send traffic to all hosts on the subnet.

Example:

192.168.1.70/26

- Subnet mask: 255.255.255.192
- Block size: 64
- Network address: 192.168.1.64
- First usable IP: 192.168.1.65
- Last usable IP: 192.168.1.126
- Broadcast address: 192.168.1.127
- Usable hosts: 62

## 5. Calculating Subnets Using Block Size

The block size helps determine the subnet boundaries.

Formula:

Block size = 256 - subnet mask value in the interesting octet.

For example, a /26 subnet has the mask:

255.255.255.192

Block size:

256 - 192 = 64

The subnet boundaries in the final octet are:

- 0–63
- 64–127
- 128–191
- 192–255

For a /27 subnet:

- Subnet mask: 255.255.255.224
- Block size: 32
- Usable hosts: 30

For a /28 subnet:

- Subnet mask: 255.255.255.240
- Block size: 16
- Usable hosts: 14

For a /30 subnet:

- Subnet mask: 255.255.255.252
- Block size: 4
- Usable hosts: 2

## 6. Practical Subnetting Exercises

### Exercise 1

Given: 192.168.5.91/27

- Subnet mask: 255.255.255.224
- Block size: 32
- Network address: 192.168.5.64
- First usable IP: 192.168.5.65
- Last usable IP: 192.168.5.94
- Broadcast address: 192.168.5.95
- Usable hosts: 30

### Exercise 2

Given: 10.0.0.117/28

- Subnet mask: 255.255.255.240
- Block size: 16
- Network address: 10.0.0.112
- First usable IP: 10.0.0.113
- Last usable IP: 10.0.0.126
- Broadcast address: 10.0.0.127
- Usable hosts: 14

### Exercise 3

Given: 172.16.4.206/30

- Subnet mask: 255.255.255.252
- Block size: 4
- Network address: 172.16.4.204
- First usable IP: 172.16.4.205
- Last usable IP: 172.16.4.206
- Broadcast address: 172.16.4.207
- Usable hosts: 2

## 7. Variable Length Subnet Masking (VLSM)

VLSM stands for Variable Length Subnet Masking.

It allows a network administrator to divide a larger network into subnets of different sizes based on the number of hosts required.

Unlike using one fixed subnet size for every department, VLSM makes it possible to allocate address space more efficiently.

### Benefits of VLSM

- Reduces IP address wastage.
- Supports networks with different host requirements.
- Allows flexible subnet allocation.
- Helps organise large networks into smaller sections.

### VLSM Allocation Process

1. Identify the number of hosts required by each department.
2. Arrange the requirements from largest to smallest.
3. Determine the appropriate subnet prefix for each requirement.
4. Allocate the largest subnet first.
5. Continue allocating the next subnet at the next available valid network boundary.
6. Ensure that subnet ranges do not overlap.

## 8. Practical VLSM Example

Given the network:

192.168.20.0/24

The organisation requires four subnets:

- Administration: 60 hosts
- Sales: 25 hosts
- Technical: 12 hosts
- Point-to-point link: 2 hosts

The subnets are allocated from largest to smallest.

### Final VLSM Allocation

| Department | Hosts Required | CIDR | Network Address | Usable IP Range | Broadcast |
|---|---:|---|---|---|---|
| Administration | 60 | /26 | 192.168.20.0 | .1 – .62 | .63 |
| Sales | 25 | /27 | 192.168.20.64 | .65 – .94 | .95 |
| Technical | 12 | /28 | 192.168.20.96 | .97 – .110 | .111 |
| Point-to-point | 2 | /30 | 192.168.20.112 | .113 – .114 | .115 |

### Understanding the Allocation

Administration receives a /26 subnet, which provides 62 usable addresses.

Sales receives a /27 subnet, which provides 30 usable addresses.

Technical receives a /28 subnet, which provides 14 usable addresses.

The point-to-point link receives a /30 subnet, which provides 2 usable addresses.

Each subnet begins at the next available valid network boundary.

For example, the Technical subnet occupies addresses from 192.168.20.96 to 192.168.20.111.

Therefore, the next available /30 subnet begins at 192.168.20.112, not 192.168.20.96.

This prevents overlapping subnet allocations.

## 9. Cybersecurity Relevance of Subnetting

Subnetting is important in cybersecurity because it supports network segmentation.

Applications include:

- Separating departments into different network segments.
- Isolating sensitive systems from general user networks.
- Limiting unnecessary communication between devices.
- Applying firewall rules between subnets.
- Reducing the potential spread of attacks across a network.
- Supporting network monitoring and access control.

For example, an organisation can place its servers, administration computers, and guest Wi-Fi devices in separate subnets and control communication between them.

## 10. Key Takeaways

- Subnetting divides a larger network into smaller logical networks.
- IPv4 addresses contain 32 bits.
- CIDR notation indicates the number of network bits.
- The block size helps identify subnet boundaries.
- Network, first usable, last usable, and broadcast addresses are important when calculating subnets.
- VLSM allows different subnet sizes within the same network.
- Allocating subnets from largest to smallest helps prevent address wastage and overlap.
- Subnetting supports network segmentation and security.

