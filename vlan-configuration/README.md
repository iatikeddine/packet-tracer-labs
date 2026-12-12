# Lab 06: VLAN Configuration, Trunking, and Inter-VLAN Routing

##  Overview
This combined lab focuses on network segmentation using Virtual Local Area Networks (VLANs) and explores two different methods for enabling communication between them (Inter-VLAN Routing). 

The first part demonstrates **Legacy Inter-VLAN Routing**, where a router uses multiple physical interfaces, each connected to a switch access port dedicated to a single VLAN. 

The second part introduces **Router-on-a-Stick (ROAS)** and **802.1Q Trunking**, where a single physical router interface handles traffic for multiple VLANs using subinterfaces, and a trunk link carries traffic for multiple VLANs between two switches.

---

## Part 1: Legacy Inter-VLAN Routing

### Lab Tasks
1. **Configure End Devices:** Configure the correct IP address and subnet mask on each PC according to the Part 1 diagram. Set the default gateway address as the **LAST USABLE address** of the subnet for each PC.
2. **Configure Router Interfaces:** Make three physical connections between R1 and SW1. Configure one interface on R1 for each VLAN, assigning the **LAST USABLE IP address** of the respective subnet to act as the default gateway for that VLAN.
3. **Configure Switch VLANs:** 
    * Create the required VLANs on SW1 and name them appropriately (`Engineering`, `HR`, `Sales`).
    * Configure SW1's interfaces connected to the PCs as **access ports** in their proper VLANs.
    * Configure SW1's interfaces connected to the router as **access ports** in the corresponding VLAN (i.e., the port connecting to the Engineering gateway interface should be an access port in VLAN 10).
4. **Test Connectivity:** Ping between the PCs to verify that inter-VLAN routing is working properly.
5. **Broadcast Testing:** Send a broadcast ping from a PC (by pinging its specific subnet broadcast address) and observe which other PC devices receive the broadcast to understand VLAN boundaries and broadcast domains.

---

## Part 2: Trunking and Router-on-a-Stick (ROAS)

### Lab Tasks
1. **Configure Access Ports:** Configure the switch interfaces connected to PCs (on both SW1 and SW2) as **access ports** in their correct VLANs.
2. **Configure Trunking:** Configure the connection between SW1 and SW2 as a **trunk link**. Restrict the trunk to allow only the necessary VLANs (VLAN 10, 20, 30) and configure an unused VLAN (e.g., VLAN 99) as the native VLAN.
3. **Configure Router-on-a-Stick:** Configure the connection between SW2 and R1 using 'router on a stick'.
    * Configure the switch port connecting to R1 as a trunk port.
    * Create subinterfaces on R1's G0/0 interface for each VLAN.
    * Assign the **last usable address** of each subnet to R1's subinterfaces to act as the default gateways.
4. **Test Connectivity:** Test connectivity by pinging between PCs. All PCs across both switches and all VLANs should be able to reach each other.
