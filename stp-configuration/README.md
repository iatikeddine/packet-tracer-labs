# Lab 08: Spanning Tree Protocol (STP) Configuration & Optimization

## Overview
This lab focuses on managing and optimizing Spanning Tree Protocol (STP) in a redundant Layer 2 topology. The goal is to practice controlling the root bridge election through priority manipulation, influencing path selection by modifying port costs and port priorities, understanding how STP roles are determined, and securing edge ports connected to end hosts using PortFast and BPDU Guard.

## Lab Tasks

1. **Configure Root Bridge Roles:** 
   * Configure **SW1** as the primary root for **VLAN1** and the secondary root for **VLAN2**.
   * Configure **SW2** as the primary root for **VLAN2** and the secondary root for **VLAN1**.
   * Analyze and note the STP role/state of each port on each switch after this change.

2. **Modify Port Cost:** 
   * Increase the VLAN1 cost of **SW4's F0/2** interface to `100`.
   * Observe whether SW4 selects a different root port and explain why or why not.
   * *Observation:* SW4 selects its F0/1 port as the new root port since the total cost to the root bridge (SW1) is 38.

3. **Modify Port Priority:** 
   * Increase the VLAN1 port priority of **SW1's F0/1** interface to `240`.
   * Observe whether SW3 selects a different root port and explain why or why not.
   * *Observation:* Because SW1 is the VLAN1 root bridge, all of its ports remain designated ports. Therefore, changing the port priority does not change the root port selection on other switches.

4. **Configure Edge Port Security:** 
   * Configure **PortFast** and **BPDU Guard** on the `F0/3` interfaces of **SW3** and **SW4** (the ports connected to end hosts PC1 and PC2).
