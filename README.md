<div align="center">

# EIGRP Hub-and-Spoke Enterprise Network with 18 VLANs

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-EIGRP-2ea44f)

</div>

---

## Overview

One hub router connects six serial links, and every LAN in the network is learned through EIGRP AS 100. A single DHCP server hands out addresses for the remote VLANs, and HTTP and TFTP servers sit in the middle of the topology.

| Item | Detail |
|---|---|
| **Lab date** | 3 February 2026 |
| **Routing** | EIGRP AS 100 |
| **Hub** | 6 serial links, 6 EIGRP neighbors |
| **LANs** | 18 VLANs on both sides, multilayer and access switches |
| **Services** | Central DHCP, 2 HTTP and 2 TFTP servers |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### EIGRP interfaces

Six serial interfaces run EIGRP on the hub, each with one peer.

![EIGRP interfaces](01-eigrp-interfaces.png)

### EIGRP neighbors

All six neighbors are up in process 100.

![EIGRP neighbors](02-eigrp-neighbors.png)

### Route table connected and summary

Connected serial links and the automatic classful summaries that point to Null0.

![Route table connected and summary](03-route-table-connected-and-summary.png)

### Route table EIGRP LANs

The remote LANs are learned with administrative distance 90. Network 100.0.0.0/8 has two equal-cost paths.

![Route table EIGRP LANs](04-route-table-eigrp-lans.png)

### EIGRP topology

The topology table: every route is Passive (P), which means converged.

![EIGRP topology](05-eigrp-topology.png)

### EIGRP topology two successors

100.0.0.0/8 shows two successors with the same feasible distance, 2172416.

![EIGRP topology two successors](06-eigrp-topology-two-successors.png)

### EIGRP traffic

Hello, update and ACK counters, with 0 queries and 0 SIA.

![EIGRP traffic](07-eigrp-traffic.png)

### DHCP server pools

One DHCP pool per VLAN on the central server.

![DHCP server pools](08-dhcp-server-pools.png)

### TFTP server files

The TFTP server file list, including a saved file named Core-1.

![TFTP server files](09-tftp-server-files.png)

### Ping 192.168.0.10

End-to-end ping across the EIGRP domain: 0% loss.

![Ping 192.168.0.10](10-ping-192.168.0.10.png)

### Ping 192.168.2.10

The first packet times out while ARP resolves, then replies arrive.

![Ping 192.168.2.10](11-ping-192.168.2.10.png)

## Key Takeaways

- A route in the **Passive** state is the healthy one. Active means EIGRP is still searching.
- Auto-summary creates the classful **Null0** routes seen here. They stop loops for summarized networks.
- Two successors with the same metric are both installed, so EIGRP load-balances without extra commands.

## Files

| File | Description |
|---|---|
| `EIGRP-Hub-and-Spoke-18-VLAN-Enterprise-Network.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-eigrp-interfaces.png` to `11-ping-192.168.2.10.png` | Verification screenshots |

*Lab completed on 3 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
