# Experiment 2: Configuration of Network Devices Using Packet Tracer (Hub, Switch, Ethernet, Broadcast)

## Aim
To study and configure network devices such as Hub and Switch using Cisco Packet Tracer and to understand Ethernet communication and broadcast transmission in a network.

## Software / Apparatus
Cisco Packet Tracer, PCs, Hub, Switch (2960), Ethernet (copper straight-through) cables

## Procedure
1. Opened Cisco Packet Tracer.
2. Added a hub and three PCs (PC0, PC1, PC2).
3. Connected the PCs to the hub using copper straight-through cables.
4. Assigned static IP addresses to the PCs.
5. Tested communication using ping.
6. Built a second network with a switch and three PCs (PC3, PC4, PC5) and tested it.
7. Observed packet forwarding in Simulation mode and tested broadcast.

## IP Addressing
| Device | Connected to | IP Address  | Subnet Mask   |
|--------|--------------|-------------|---------------|
| PC0    | Hub          | 192.168.1.1 | 255.255.255.0 |
| PC1    | Hub          | 192.168.1.2 | 255.255.255.0 |
| PC2    | Hub          | 192.168.1.3 | 255.255.255.0 |
| PC3    | Switch       | 192.168.2.1 | 255.255.255.0 |
| PC4    | Switch       | 192.168.2.2 | 255.255.255.0 |
| PC5    | Switch       | 192.168.2.3 | 255.255.255.0 |

## Output

### Topology and simulation
![Topology](topology.png)

### Simulation event list
![Event list](event-list.png)

### Ping on the hub network
![Hub ping](ping-hub.png)

### Ping on the switch network
![Switch ping](ping-switch.png)

### Broadcast ping
![Broadcast ping](ping-broadcast.png)

## Observation
- A hub forwards incoming signals to all its other ports.
- A switch forwards unicast frames only to the destination port, based on MAC address.
- A broadcast reaches all devices in the same broadcast domain.

## Result
Thus, the configuration of network devices using Cisco Packet Tracer was performed successfully. Ethernet communication and broadcast transmission were studied, and the forwarding behavior of a hub and switch was observed.
