# Enterprise Network Troubleshooting and Redundancy
Simulating a company network where a network administrator must maintain connectivity even when links or devices fail.

## Project Scenerio
The company wants reliable connectivity between departments and a backup path in case a network link fails.

## Objectives
- Build the topology
- Configure VLANs and access ports
- Configure trunk links
- Configure STP
- Configure EtherChannel
- Configure redundant routing
- Simulate network failures
- Troubleshoot and document

## Technologies Involved To Achieve This
- VLANs and trunking
- Inter-VLAN routing
- Spanning Tree Protocol (STP)
- EtherChannel
- Redundant switch links
- OSPF failover

## Topology
![alt text](https://github.com/UmarHassan843/IT-Portfolio/blob/e6f265a8b096776792a15b37ef3a8422cc90aeeb/Networking%20porfolio/Enterprise%20Network%20Troubleshooting%20and%20Redundancy/Topology.png)

### Devices

| Device | Quantity |
| :--- | :--- |
| Cisco 2911 routers | 2 |
| Cisco 2960 switches | 2 |
| PCs | 6 |

### PC Connections

| Device | Switch port |
| :--- | :--- |
| PC1 | SW1 Fa0/1 |
| PC2 | SW1 Fa0/2 |
| PC3 | SW1 Fa0/3 |
| PC4 | SW2 Fa0/1 |
| PC5 | SW2 Fa0/2 |
| PC6 | SW2 Fa0/3 |

### Router Connections
| Router | Switch Interface | 
|---|---|
| R1 G0/0 | SW1 Fa0/24 |
| R2 G0/0 | SW2 Fa0/24 |

### Switch Connections
We'll create two physical links between the switches. These will later become an EtherChannel.

| Switch 1 | Switch 2 |
| :--- | :--- |
| SW1 Fa0/21 | SW2 Fa0/21 |
| SW1 Fa0/22 | SW2 Fa0/22 |
