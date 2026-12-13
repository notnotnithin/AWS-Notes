# 04 · AWS Networking – Part 1: Networking Fundamentals

> ⬅️ Previous [03 · IAM](03-aws-iam.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 2 (VPC, Subnets, IGW, NAT)](04b-aws-networking-part-2.md)

---

## Table of Contents

1. [Why learn networking before EC2?](#why-learn-networking-before-ec2)
2. [What is a network?](#what-is-a-network)
3. [IP addresses (IPv4 and IPv6)](#ip-address)
4. [Private IP ranges and CIDR](#private-ip-ranges-and-cidr)
5. [NAT – how private hosts reach the internet](#nat--network-address-translation)
6. [Putting it all together – a complete network](#putting-it-all-together)
   1. [Allocate an IP range (CIDR)](#step-1--allocate-ip-addresses-for-the-network)
   2. [Hosts in the network](#step-2--hosts-within-the-network)
   3. [Switch – talking inside the network](#step-3--hosts-are-connected-via-a-switch)
   4. [Routers – talking outside the network](#step-4--routers)
   5. [NAT](#step-5--nat)
   6. [Internet Gateway](#step-6--internet-gateway)
7. [Quick revision](#quick-revision)

---

## Why learn networking before EC2?

When you launch an EC2 instance, you'll notice that most of the **network details are set to defaults**:

![Launch an instance](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/img-001.png)

![Network settings: default VPC, default subnet, create security group, SSH from 0.0.0.0/0](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/img-002.png)

- The **default VPC** is selected.
- The **default subnet** is selected.
- It asks you to create a **security group**.
- It shows IP addresses in a format like `0.0.0.0/0`. Can you read that?

> ⚠️ **Recommendation:** don't go further without understanding **networking concepts** first.
> With the default network and only a security group, you *can* launch EC2 instances, but the result can be a **security risk** and is **not production-ready**.

So let's first cover the networking fundamentals, then map them to AWS in [Part 2](04b-aws-networking-part-2.md).

---

## What is a network?

> A **network** is a group of hosts (computers) that can communicate with each other.

- Inside a network, hosts are connected through a **switch**.
- **Two different networks** talk to each other using **routers**.

![Network 1 and Network 2 connected via routers](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-001.png)

Suppose a packet needs to travel from **Network 1** to **Network 2**:

- **No single router** knows the full path from Network 1 to Network 2.
- Each router only knows the **next hop**, and this information is stored in its **routing table**.

![Each router has a routing table with destination and next hop](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-002.png)

| Router | Destination | Next hop |
|---|---|---|
| Router 1 | 192.168.1.0 | Router 2 |
| Router 2 | 192.168.1.0 | Router 3 |
| Router 3 | 192.168.1.0 | – (directly connected, so it delivers) |

---

## IP address

> An **IP address** is the address of a device on a network, used for communication between devices.

### IPv4

You see IPv4 addresses every day, e.g. `192.168.1.1`.

- IPv4 is a **32-bit number**, written as **4 octets** of 8 bits each.

```
   192    .   168    .    1     .    1
11000000 . 10101000 . 00000001 . 00000001
 8 bits     8 bits     8 bits     8 bits
```

- Each octet is a number between **0 and 255** (2⁸ = 256 possible values).
- Total IPv4 addresses = **2³² = 4,294,967,296 ≈ 4.3 billion**.

There are **tens of billions** of devices connected to the internet, so **we ran out of IPv4 addresses years ago**. That's why **IPv6** exists.

### IPv6

- Uses **128 bits** → 2¹²⁸ ≈ **3.4 × 10³⁸ addresses**, so exhaustion isn't a problem.
- Written in hexadecimal, e.g. `2001:0db8:85a3::8a2e:0370:7334`.
- **AWS supports IPv6** too.

Even so, around **99%** of the addresses you see day to day are **IPv4**. If IPv4 ran out years ago, how does the internet still work on IPv4?

**Answer: private IPs + NAT.**

---

## Private IP ranges and CIDR

### The 3 private ranges (RFC 1918)

| CIDR | Meaning | Lowest address | Highest address | Total IPs |
|---|---|---|---|---|
| **10.0.0.0/8** | Leftmost **8** bits fixed, the rest can vary | 10.0.0.0 | 10.255.255.255 | 2²⁴ ≈ **16.7 million** |
| **172.16.0.0/12** | Leftmost **12** bits fixed | 172.16.0.0 | 172.31.255.255 | 2²⁰ ≈ **1 million** |
| **192.168.0.0/16** | Leftmost **16** bits fixed | 192.168.0.0 | 192.168.255.255 | 2¹⁶ = **65,536** |

![Private IP ranges in binary showing fixed bits](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-005.png)

### CIDR (Classless Inter-Domain Routing) notation

`IP/prefix`: the **prefix** says how many leftmost bits are **fixed** (the network part). The remaining bits are **free** for hosts.

```
Number of IPs in a CIDR block = 2^(32 − prefix)

/8  → 2^24 = 16,777,216      /16 → 2^16 = 65,536      /24 → 2^8 = 256
/23 → 2^9  = 512             /28 → 2^4  = 16           /32 → 1 (a single IP)
0.0.0.0/0  → every IPv4 address ("anywhere")
```

> 💡 Smaller prefix number = **bigger** network. `/16` is bigger than `/24`.

### What makes an IP "private"?

1. **No public router on the internet forwards packets to these addresses.** The internet behaves as if they don't exist.
2. **Anyone can use them at the same time without conflict.** Home A and Home B can both use `192.168.1.0`, because those addresses never appear on the public internet.

![Home A and Home B both use 192.168.1.0](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-004.png)

The next question: **how does a private host reach the internet?** Through **NAT**.

---

## NAT – Network Address Translation

> Think of **NAT** as software running on a router that **modifies IP addresses (and ports) while packets are in transit**.

### Outbound: private host → internet

1. **Host1** (private IP `10.0.1.10`) sends a packet to Google:
   - Source: `10.0.1.10:54321` → Destination: `8.8.8.8:443`
2. The packet reaches the **router with NAT** (public IP `52.10.20.30`). The NAT:
   - **Replaces** the source with its own **public IP and a new port**: `52.10.20.30:40001`
   - Records the mapping in its **translation (mapping) table**: `52.10.20.30:40001 ↔ 10.0.1.10:54321`
3. Using its **routing table** (`8.8.8.8 → Internet Gateway`), it forwards the packet to the **Internet Gateway**, which sends it to the internet.

![Outbound NAT – source IP and port change from private to NAT's public IP](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-007.png)

> Notice that the **source IP and port changed** from the host's private IP/port to the NAT's public IP/port. Google only ever sees `52.10.20.30`.

### Inbound: response back to the private host

1. Google replies to `52.10.20.30:40001`.
2. The packet comes through the **Internet Gateway** to the **NAT router**.
3. The NAT **looks up its translation table**, finds `40001 → 10.0.1.10:54321`, and **rewrites the destination** IP and port.
4. The packet is delivered to **Host1**.

![Inbound NAT – lookup in translation table and rewrite destination](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/stitch-nat-return.png)

> 💡 This is why **thousands of private devices can share one public IP**: the port numbers keep their conversations apart. It's also why NAT allows **outbound-initiated** traffic only. An unknown inbound packet has no mapping-table entry, so it's dropped.

---

## Putting it all together

People often get confused connecting the dots between **network, private IPv4, switch, router, routing table, NAT and internet gateway**. Here's the whole flow end to end.

### Step 1 – Allocate IP addresses for the network

**Requirement:** at most **500 devices (hosts)** in this network.

- Option 1: `192.168.0.0/16` → 2¹⁶ = **65,536** IPs. That's far more than needed.
- Option 2: `192.168.0.0/23` → 2⁹ = **512** IPs ✅ (just enough)

```
192.168.0.0/23
11000000 . 10101000 . 0000000 | 0 . 00000000
◄──────── 23 fixed bits ──────►|◄─ 9 host bits ─►
   (identifies the NETWORK)        (identifies the HOST)

Range: 192.168.0.0 – 192.168.1.255
```

1. The **fixed part** identifies the **network**: every device in it starts with these bits.
2. The **variable part** identifies a **particular host** in the network.

**Reserved addresses:**

- **First** address `192.168.0.0` → **network address**
- **Last** address `192.168.1.255` → **broadcast address**
- Everything in between can be used by hosts.

> In AWS, **5 IPs** are reserved in every subnet (the first 4 and the last 1). See [Part 2](04b-aws-networking-part-2.md).

### Step 2 – Hosts within the network

Each host that needs an IP gets one from the CIDR range: `192.168.0.1`, `192.168.0.2`, `192.168.0.3`, …

### Step 3 – Hosts are connected via a switch

![Hosts 192.168.0.1–3 connected to a switch](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-010.png)

> Remember: a **switch works with MAC addresses**, not IP addresses. A MAC address is the physical hardware address of a network card.

**How does `192.168.0.1` send a packet to `192.168.0.3` (same network)?**

```
1. Sender: "I want to send a packet to 192.168.0.3. Is it inside my network or outside?"

2. Check the host's local ROUTING TABLE (filled dynamically via DHCP):
      Destination        Next hop
      192.168.0.0/23     LOCAL        ← 192.168.0.3 is inside my network

3. Build the packet:  Source IP 192.168.0.1 → Destination IP 192.168.0.3

4. The switch needs a MAC address, so check the ARP (Address Resolution Protocol) table:
      IP address       MAC address
      192.168.0.3      AA:BB:CC:11:11:11

5. Packet: Source MAC 00:11:22:AA:BB:CC → Destination MAC AA:BB:CC:11:11:11
   The switch delivers it directly to the destination host using the MAC address.
```

> 🔍 Try it on your machine: `route -n get default` (macOS) / `ip route` (Linux) shows your routing table, and `arp -a` shows your ARP table.

### Step 4 – Routers

To reach destinations **outside** your network, packets go through **routers**. Often there's a **mesh** of routers, each with its own routing table:

![Network with switch connected to a mesh of routers A, B, C, D](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-012.png)

**How does `192.168.0.1` send a packet to `8.8.8.8` (outside the network)?**

```
1. Sender: "I want to send a packet to 8.8.8.8. Inside or outside my network?"

2. Local routing table:
      Destination        Next hop
      192.168.0.0/23     LOCAL
      0.0.0.0/0          192.168.0.7   ← any other address goes to the DEFAULT ROUTER (Router D)

3. Packet: Source IP 192.168.0.1 → Destination IP 8.8.8.8   (the IP stays the final destination!)

4. ARP table lookup for the NEXT HOP (the router), not for 8.8.8.8:
      192.168.0.3  → AA:BB:CC:11:11:11
      192.168.0.7  → FF:CC:BB:22:77:11

5. Packet: Destination MAC = FF:CC:BB:22:77:11 (the router)
   The switch delivers it to the router, which forwards it onward.
```

> 💡 Key insight: the **IP address** says *where the packet is finally going*; the **MAC address** says *which device should receive it next* (the next hop).

#### Why a mesh of routers?

1. **Fault tolerance:** if one router fails, packets keep flowing along another path.

   ![Router A fails, traffic re-routes via other routers](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-013.png)

2. **Load balancing:** if Router D needs to send a huge amount of data to Router B, it doesn't have to choke a single path. It can send 50% via Router A and 50% via Router C.

3. **Long-distance handling:** every device has a range limit. A far-away destination may need **many routers** forwarding the packet hop by hop.

### Step 5 – NAT

The NAT router:

- **Removes the sender's private IP** (`192.168.0.1`) and **replaces it with its own public IP** (`203.0.113.5`).
- Sends the packet out through the **Internet Gateway** to the web.
- When the response comes back, the NAT **remembers who originally asked** and forwards it back down the chain.

Both of these setups are possible:

**1. With a router mesh in between** (large networks):

![Switch → router mesh → NAT](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-015.png)

**2. Without a router mesh** (small setup, little traffic, short distances): the switch passes the packet directly to the NAT router.

![Switch → NAT directly](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-016.png)

In this case the host's routing table says `0.0.0.0/0 → 192.168.0.8 (NAT router)`:

![Packet flow from host via switch to NAT router using routing table and ARP](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-017.png)

### Step 6 – Internet Gateway

The **Internet Gateway** is the final **specialized router** that connects your network to the **internet**.

**Small network:** Hosts → Switch → NAT → Internet Gateway → Internet

![Switch → NAT → Internet Gateway → Internet](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/diagram-019.png)

**Larger network:** Hosts → Switch → Router mesh → NAT → Internet Gateway → Internet

![Full network: switch, router mesh, NAT, internet gateway, internet](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04a-aws-networking-part-1/stitch-full-network.png)

> 🔗 In the next part you'll see that **AWS VPC** gives you exactly these building blocks as managed services: **VPC** (your network with a CIDR), **subnets**, **route tables**, a **NAT Gateway** and an **Internet Gateway**.

---

## Quick revision

- **Network** = hosts that can talk to each other. **Switch** = connects hosts inside a network (uses **MAC**). **Router** = connects networks (uses **IP** + **routing table**).
- A **routing table** maps a destination CIDR to the **next hop**. `0.0.0.0/0` = everything else (the default route).
- **IPv4** = 32 bits (≈ 4.3 billion addresses, exhausted). **IPv6** = 128 bits.
- **Private ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. They aren't routable on the internet and can be reused by anyone.
- **CIDR `/n`** → the first *n* bits are the network; host count = **2^(32−n)**. First IP = network address, last IP = broadcast.
- **ARP** maps IP → MAC for the **next hop**. **DHCP** hands out IPs and routes.
- **NAT** rewrites private source IP:port → public IP:port and keeps a **translation table** for replies. It allows outbound-initiated traffic only.
- **Internet Gateway** = the router that connects the network to the internet.

---

> ⬅️ Previous [03 · IAM](03-aws-iam.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 2 (VPC, Subnets, IGW, NAT)](04b-aws-networking-part-2.md)
