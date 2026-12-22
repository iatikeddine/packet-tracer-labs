# Lab 10: Dynamic Routing – OSPF & Floating Static Routes

## Overview
This lab focuses on dynamic routing using Open Shortest Path First (OSPF), cost manipulation, Autonomous System Boundary Router (ASBR) configuration, and path redundancy using floating static routes. 

The lab is divided into three parts:
1. **OSPF Basic & Interface Configuration:** Establishing OSPF Area 0, tuning reference bandwidth, and configuring passive interfaces.
2. **OSPF ASBR & Default Route Propagation:** Advertising a default route into the OSPF domain from an ASBR and analyzing external route selection.
3. **Floating Static Routes:** Reading routing tables, identifying OSPF paths, and configuring backup floating static routes to provide redundancy when the primary WAN link fails.

---

## Part 1: OSPF Area 0 & Cost Configuration

### Lab Tasks
1. **Basic Device Configuration:** Configure the appropriate hostnames and IP addresses on each device (R1, R2, R3, R4). Enable all router interfaces. *(You don't have to configure ISPR1).*
2. **Configure Loopbacks:** Configure a loopback interface on each router (`1.1.1.1/32` for R1, `2.2.2.2/32` for R2, `3.3.3.3/32` for R3, `4.4.4.4/32` for R4).
3. **Configure OSPF:** Enable OSPF directly on each interface of the routers (including loopback interfaces). Configure passive interfaces where appropriate. *(Do not enable OSPF on R1's Internet link).*
4. **Tune Reference Bandwidth:** Configure the reference bandwidth on each router so that a FastEthernet interface has a cost of `100` (i.e., `auto-cost reference-bandwidth 10000`).

---

## Part 2: ASBR & Default Route Advertisement

### Lab Tasks
1. **Configure ASBR:** Configure R1 as an ASBR that advertises a default route into the OSPF domain.
2. **Analyze Routing Tables:** Check the routing tables of R2, R3, and R4 to see what default route(s) were added.
   * *Observation:* For R4, the first default route with a total cost of 110 is via `10.0.24.1` (through R2), and the second default route if the first fails is via `10.0.34.1` (through R3) with a total cost of 200.

---

## Part 3: Floating Static Routes & Redundancy

### Lab Tasks
1. **Analyze Current Routing:**
   * Check the routing tables of R1 and R2. Which dynamic routing protocol is Enterprise A using? *(Answer: OSPF, as shown using `show ip protocols` and in the routing table).*
   * Which route will be used if PC1 tries to access SRV1? *(Answer: via `10.0.0.2`).*
   * Which route will be used if PC1 tries to access remote server `1.1.1.1` over the Internet? *(Answer: via `203.0.113.9`).*
2. **Configure Floating Static Routes:** Configure floating static routes on R1 and R2 that allow PC1 to reach SRV1 via the backup path if the link between R1 and R2 (`G0/2/0`) fails. Ensure the administrative distance is higher than OSPF's default (110).
3. **Failover Test:** Shut down the `G0/2/0` interface on R1 or R2. Ping from PC1 to SRV1 to confirm that traffic successfully reroutes over the backup path.
