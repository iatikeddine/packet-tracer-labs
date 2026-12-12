# Lab 07: Multilayer Switching and SVIs

## Overview
This lab focuses on transitioning from Router-on-a-Stick (ROAS) to Multilayer Switching for Inter-VLAN routing. By replacing a standard Layer 2 switch with a Multilayer Switch (Layer 3 switch), routing can be performed directly on the switch hardware using Switch Virtual Interfaces (SVIs). This is a more scalable and efficient design for enterprise networks.

*(Note: All devices are preconfigured from the previous lab. SW2 has been replaced with a Multilayer Switch. Hosts are already in the correct VLANs, SW1-SW2 are connected via trunk, and R1-SW2 are currently connected via ROAS).*

## Lab Tasks

1. **Reconfigure the R1-SW2 Link:** Remove the existing ROAS configuration between R1 and SW2. Replace it with a point-to-point Layer 3 connection using the IP addresses provided in the diagram (`10.0.0.192/30`). Ensure the switch port facing R1 is converted from a switchport to a routed port (`no switchport`). 
2. **Configure a Default Route:** Configure a default route on SW2 pointing to R1's G0/0 interface as the next hop to allow traffic to reach the internet.
3. **Configure SVIs:** Configure Switch Virtual Interfaces (SVIs) on SW2 for each VLAN (VLAN 10, 20, 30). Assign the **last usable IP address** of each subnet to the appropriate SVI to act as the default gateway for the PCs in those VLANs.
4. **Test Inter-VLAN Connectivity:** Test connectivity by pinging between PCs in different VLANs to verify that the multilayer switch is successfully routing the traffic.
5. **Test Internet Connectivity:** Test connectivity to the Internet by pinging `1.1.1.1` from the PCs. *(Note: Routing has already been configured on R1 and the Internet router).*
