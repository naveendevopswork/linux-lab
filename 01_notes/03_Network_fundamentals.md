# Networking Fundamentals – IP, IPv4, Subnet, Subnet Mask & CIDR

## What is an IP Address?

IP stands for **Internet Protocol**.

An IP address is a logical address assigned to a device's network interface. It helps devices identify each other and communicate over a network.

**Example:**

Application Server: `192.168.20.10`, Database Server: `192.168.20.20`, Monitoring Server: `192.168.20.30`

In our production environment, every server needs an IP address to communicate with other servers.

## What is IPv4?

IPv4 stands for Internet Protocol Version 4.

IPv4 uses 32 bits in total, 4 octets, each octet contains 8 bits (1 byte), each octet is separated by a dot (`.`).

**Remember:**

`1 Byte = 8 Bits`

`4 Octets × 8 Bits = 32 Bits`

## IPv4 Address Structure

Example IP:

`192.168.20.1`

Each number represents one octet.

```text
       IPv4 Address
    192 . 168 . 20 . 1
     |     |     |   |
   8 bits 8 bits 8 bits 8 bits

   Total = 32 bits
```

Each octet contains 8 binary positions.

## Why is the IPv4 Range 0–255?

Each binary bit can hold only two values: 0 and 1.

An octet contains 8 bits.

Therefore:

`2⁸ = 256 combinations`

Since counting starts from zero:

`256 - 1 = 255`

So, the valid decimal range of each IPv4 octet is **0 to 255**.

## Understanding Binary Values (2 Power Calculation)

Each bit has a different decimal value.

| Power | Decimal Value |
|---|---:|
| 2⁷ | 128 |
| 2⁶ | 64 |
| 2⁵ | 32 |
| 2⁴ | 16 |
| 2³ | 8 |
| 2² | 4 |
| 2¹ | 2 |
| 2⁰ | 1 |

When all 8 bits are set to 1:

```text
Binary :  1 1 1 1 1 1 1 1
Value  : 128 64 32 16 8 4 2 1

Total  = 255
```

This is why one IPv4 octet cannot exceed 255.

## Practical Example – Convert IP to Binary

Let's take:

`192.168.20.1`

| Octet | Binary Representation |
|---|---|
| 192 | 11000000 |
| 168 | 10101000 |
| 20 | 00010100 |
| 1 | 00000001 |

Complete representation:

```text
192.168.20.1

11000000.10101000.00010100.00000001

Total = 32 bits
```

## Total Number of IPv4 Addresses

IPv4 uses 32 bits.

Total possible combinations:

`2³² = 4,294,967,296`

Approximately 4.29 billion addresses.

## What is a Subnet?

Subnet stands for **Subnetwork**.

A subnet is a smaller logical network created by dividing a larger network into smaller networks.

For example, in a company environment, we can separate Application Servers, Database Servers and Monitoring Servers into different subnets.

**Practical example:**

Application Servers: `192.168.10.0/24`, Database Servers: `192.168.20.0/24`, Monitoring Servers: `192.168.30.0/24`

Subnetting helps organize networks, allocate IP addresses efficiently, reduce broadcast traffic within network segments and apply network security policies.

## What is a Subnet Mask?

A subnet mask identifies which portion of an IP address belongs to the network and which portion belongs to the host.

Example:

```text
IP Address  : 192.168.10.25
Subnet Mask : 255.255.255.0
CIDR        : /24
```

Here, the first 24 bits represent the network portion and the remaining 8 bits represent the host portion.

**Binary representation:**

```text
Subnet Mask:

11111111.11111111.11111111.00000000

Decimal:

255.255.255.0
```

The binary value `1` represents the network portion, and `0` represents the host portion.

## What is CIDR?

CIDR stands for **Classless Inter-Domain Routing**.

CIDR is a notation used to represent an IP network using a slash (`/`) followed by a number.

Example:

`192.168.10.0/24`

Here, `192.168.10.0` represents the network address and `/24` represents the network prefix length.

The number 24 means the first 24 bits are reserved for the network portion.

**Calculation:**

`IPv4 Total Bits = 32`

`Network Bits = 24`

`Host Bits = 32 - 24 = 8`

## How is CIDR Range Calculated?

The CIDR prefix determines how many bits are reserved for the network and how many remain for hosts.

**Formula:**

`Host Bits = 32 - CIDR Prefix`

`Total IP Addresses = 2 ^ Host Bits`

`Usable Hosts = Total IP Addresses - 2`

The last formula applies to normal IPv4 subnets, excluding the network and broadcast addresses.

**Example – /24:**

`Network Bits = 24`

`Host Bits = 32 - 24 = 8`

`Total IP Addresses = 2⁸ = 256`

`Usable Hosts = 256 - 2 = 254`

## Common CIDR Ranges

| CIDR | Subnet Mask | Total IPs | Usable Hosts |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2* |
| /32 | 255.255.255.255 | 1 | 1* |

*`/31` is commonly used for point-to-point links, and `/32` represents a single IP address. Their usable-address rules differ from normal subnets.*

## Practical Example – Divide a /24 Network into /26 Subnets

Let's take the network:

`192.168.10.0/24`

We want to divide it into four smaller networks.

New CIDR prefix: `/26`

Host bits: `32 - 26 = 6`

Total IP addresses per subnet: `2⁶ = 64`

Subnet mask: `255.255.255.192`

Block size calculation:

`256 - 192 = 64`

Therefore, the subnet ranges increase by 64.

| Subnet | Network Address | Usable IP Range | Broadcast |
|---|---|---|---|
| 1 | 192.168.10.0/26 | 192.168.10.1 – 62 | 192.168.10.63 |
| 2 | 192.168.10.64/26 | 192.168.10.65 – 126 | 192.168.10.127 |
| 3 | 192.168.10.128/26 | 192.168.10.129 – 190 | 192.168.10.191 |
| 4 | 192.168.10.192/26 | 192.168.10.193 – 254 | 192.168.10.255 |

Each subnet contains 64 total addresses and 62 usable host addresses.

## Practical Linux Commands

Check the IP address assigned to a Linux server:

```bash
ip addr
```

Display IP addresses only:

```bash
hostname -I
```

Check a specific network interface:

```bash
ip addr show ens192
```

Display IPv4 addresses:

```bash
ip -4 addr
```

Check routing information:

```bash
ip route
```

Public IP Address

A public IP address is globally routable and can be used to communicate over the internet.
Public IP addresses are generally assigned by an ISP or cloud provider.

Example:

Public IP : 203.0.113.10

Priavte IP Address 

A private Ip address cannot be accesed by the internet 

Example:

Private IP : 192.168.10.1

remeber: most of the private ips starts with 192.168.0.1, 172.10.1.0,  10.1.01.1 like these sequences




