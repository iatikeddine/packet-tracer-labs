# Lab 06: VLAN Configuration (Legacy Inter-VLAN Routing)

## Overview
This lab focuses on network segmentation using Virtual Local Area Networks (VLANs). The goal is to practice creating VLANs, assigning switch access ports to specific VLANs, and configuring legacy inter-VLAN routing by connecting a router to a switch using multiple physical links (one dedicated link per VLAN). Finally, the lab explores broadcast domains by observing ARP behavior.

## Lab Tasks

1. **Configure End Devices:** Configure the correct IP address and subnet mask on each PC according to the diagram. Set the default gateway address as the **LAST USABLE address** of the subnet for each PC.
2. **Configure Router Interfaces:** Make three physical connections between R1 and SW1. Configure one interface on R1 for each VLAN, assigning the **LAST USABLE IP address** of the respective subnet to act as the default gateway for that VLAN.
3. **Configure Switch VLANs:** 
    * Create the required VLANs on SW1 and name them appropriately (`Engineering`, `HR`, `Sales`).
    * Configure SW1's interfaces connected to the PCs as **access ports** in their proper VLANs.
    * Configure SW1's interfaces connected to the router as **access ports** in the corresponding VLAN (i.e., the port connecting to the Engineering gateway interface should be an access port in VLAN 10).
4. **Test Connectivity:** Ping between the PCs to verify that inter-VLAN routing is working properly.
5. **Broadcast Testing:** Send a broadcast ping from a PC (by pinging its specific subnet broadcast address) and observe which other PC devices receive the broadcast to understand VLAN boundaries and broadcast domains.
