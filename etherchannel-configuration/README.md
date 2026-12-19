# Lab 09: EtherChannel Configuration & Load Balancing

##  Overview
This lab focuses on link aggregation using EtherChannel to combine multiple physical links into a single logical link for increased bandwidth and redundancy. The goal is to practice configuring Layer 2 EtherChannels using different negotiation protocols (LACP and PAgP), configuring a Layer 3 EtherChannel using static mode between multilayer switches, configuring routing between the switches, and tuning load-balancing algorithms for optimal traffic distribution.

## Lab Tasks

1. **Configure LACP EtherChannel:** Configure a Layer 2 EtherChannel between **ASW1** and **DSW1** using **LACP** and configure the logical interface as a trunk.
2. **Configure PAgP EtherChannel:** Configure a Layer 2 EtherChannel between **ASW2** and **DSW2** using **PAgP** and configure the logical interface as a trunk.
3. **Configure Layer 3 EtherChannel:** Configure a Layer 3 EtherChannel between **DSW1** and **DSW2** using **static EtherChannel** (no negotiation protocol). Assign the IP addresses from the `10.0.0.0/30` subnet to the Port-Channel interfaces (`no switchport`).
4. **Configure Routing:** Configure routes on the switches to allow the PCs to reach SRV1 across the network.
5. **Analyze Load Balancing:** Identify the default EtherChannel load-balancing method used on each switch.
   * *Observation:* The default method is based on the **source MAC address**.
6. **Modify Load Balancing:** Configure the switches to load-balance based on **source and destination IP addresses** (e.g., `port-channel load-balance src-dst-ip`).
7. **Test Connectivity:** Ping the server (SRV1) from the PCs to verify end-to-end connectivity.
