# Lab 05: VLSM Subnetting and Static Routing

## 📌 Overview
This lab focuses on Variable Length Subnet Masking (VLSM) and static routing. The goal is to efficiently allocate IP address space from a single `/24` network based on specific host requirements, correctly assign the first and last usable IP addresses to end devices and router interfaces respectively, and establish full connectivity across the topology using static routes.

## 🧮 VLSM Subnetting Breakdown

Starting network: `192.168.5.0/24`

To avoid overlapping addresses, subnets must be allocated from largest to smallest requirement:
1. **LAN2 (64 hosts):** Requires a /25
2. **LAN1 (45 hosts):** Requires a /26
3. **LAN3 (14 hosts):** Requires a /28
4. **LAN4 (9 hosts):** Requires a /28
5. **R1-R2 Link (2 hosts):** Requires a /30 (/31 is not supported)

**Allocation Table:**
| Network | Subnet Mask | Network ID | Usable Range | Broadcast |
| :--- | :--- | :--- | :--- | :--- |
| **LAN2** (64 hosts) | `/25` | 192.168.5.0 | .1 - .126 | 192.168.5.127 |
| **LAN1** (45 hosts) | `/26` | 192.168.5.128 | .129 - .190 | 192.168.5.191 |
| **LAN3** (14 hosts) | `/28` | 192.168.5.192 | .193 - .206 | 192.168.5.207 |
| **LAN4** (9 hosts) | `/28` | 192.168.5.208 | .209 - .222 | 192.168.5.223 |
| **R1-R2 Link** | `/30` | 192.168.5.224 | .225 - .226 | 192.168.5.227 |


## 🎯 Lab Tasks

1. **Interface Configuration:** Configure hostnames and the calculated IP addresses on all router interfaces (R1 and R2). Assign the **last usable address** of the subnet to the router interface.
2. **End Device Configuration:** Configure the IP addresses on all PCs based on your VLSM scheme. Assign the **first usable address** of the subnet to the PC. Remember to configure the default gateway on each PC (pointing to the router's IP).
3. **Configure Static Routes:** Configure static routes on R1 and R2 so that all PCs can successfully ping each other across the network.
