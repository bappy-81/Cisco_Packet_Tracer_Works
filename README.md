# Cisco Packet Tracer Works

Hands-on **Cisco Packet Tracer** (`.pkt`) network simulations and lab implementations for **CSE 3206 — Computer Networks Sessional** (Level 3, Term II), Department of Computer Science and Engineering (CSE), **Bangladesh Army University of Science and Technology (BAUST), Saidpur**.

---

## Repository Contents

| Lab | Topic | Key Concepts & Protocols | Simulation Files |
| :--- | :--- | :--- | :--- |
| **Lab 01** | **Star & Ring Topologies** | Switch/Hub connectivity, IP addressing, Simple PDU testing | [`Lab_01_Star_and_Ring_Topologies/`](./Lab_01_Star_and_Ring_Topologies) <br>• `01_initial_topology_practice.pkt` <br>• `02_ring_topology.pkt` <br>• `03_star_topology.pkt` |
| **Lab 02** | **Tree Topology & Inter-Network Routing** | Hierarchical multi-subnet design, central router & switches, default gateway | [`Lab_02_Tree_Topology_Inter_Network_Routing/`](./Lab_02_Tree_Topology_Inter_Network_Routing) <br>• `tree_topology_routing.pkt` |
| **Lab 03** | **Static Routing (Two Routers)** | Serial WAN link (DCE/DTE clock rate), multi-LAN static `ip route` | [`Lab_03_Static_Routing_Two_Routers/`](./Lab_03_Static_Routing_Two_Routers) <br>• `static_routing_two_routers_wan.pkt` |
| **Lab 04** | **Static Routing (Triangular WAN)** | 3-router triangular WAN (`1841` routers, `2960-24` switches), multi-hop forwarding | [`Lab_04_Static_Routing_Triangular_WAN/`](./Lab_04_Static_Routing_Triangular_WAN) <br>• `01_static_routing_practice_1.pkt` <br>• `02_static_routing_practice_2.pkt` <br>• `03_static_routing_triangular_wan.pkt` |
| **Lab 05** | **Standard vs. Default Static Routing** | 4-router mesh static routes vs. hub-based quad-zero default route (`0.0.0.0 0.0.0.0`) | [`Lab_05_Standard_and_Default_Static_Routing/`](./Lab_05_Standard_and_Default_Static_Routing) <br>• `01_standard_static_routing.pkt` <br>• `02_default_static_routing.pkt` <br>• `03_static_and_default_routing_muarif.pkt` |
| **Lab 06** | **Static Backup Routing** | Floating static routes, Administrative Distance (`AD = 1` primary vs. `AD = 10` backup), automatic link failover | [`Lab_06_Static_Backup_Routing/`](./Lab_06_Static_Backup_Routing) <br>• `01_static_backup_routing_work_1.pkt` <br>• `02_static_backup_routing_practice_1.pkt` <br>• `03_static_backup_routing_work_2.pkt` <br>• `04_floating_static_backup_route.pkt` |
| **Lab 07** | **Dynamic Routing: RIPv2 & EIGRP** | RIPv2 (`version 2`, `no auto-summary`), EIGRP (`AS 100`, wildcard masks) | [`Lab_07_Dynamic_Routing_RIPv2_and_EIGRP/`](./Lab_07_Dynamic_Routing_RIPv2_and_EIGRP) <br>• `01_ripv2_dynamic_routing.pkt` <br>• `02_eigrp_as100_routing.pkt` |
| **Lab 08** | **DHCP Server & Relay Agent** | Centralized DHCP address pools, `ip helper-address`, RIPv2 inter-LAN connectivity | [`Lab_08_DHCP_Server_and_Relay/`](./Lab_08_DHCP_Server_and_Relay) <br>• `centralized_dhcp_and_relay.pkt` |
| **Lab 09** | **Multi-Server Network** | Web (HTTP), FTP, DNS, and DHCP servers across 4 LANs (`192.168.1.0/24` – `192.168.4.0/24`) | [`Lab_09_Web_FTP_DNS_DHCP_Servers/`](./Lab_09_Web_FTP_DNS_DHCP_Servers) <br>• `multi_server_web_ftp_dns_dhcp.pkt` |
| **Lab 10** | **VLAN & Inter-VLAN Routing** | Access ports (`VLAN 10` HR, `VLAN 20` Employee), 802.1Q trunking (`Fa0/24`), Router-on-a-Stick sub-interfaces | [`Lab_10_VLAN_and_Inter_VLAN_Routing/`](./Lab_10_VLAN_and_Inter_VLAN_Routing) <br>• `01_vlan_switch_and_trunk.pkt` <br>• `02_inter_vlan_router_on_a_stick.pkt` |

---

## How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/bappy-81/Cisco_Packet_Tracer_Works.git
   ```
2. Open any `.pkt` file using **Cisco Packet Tracer**.
3. Use **Realtime** or **Simulation Mode** (Simple PDU / `ping` / `traceroute`) to test end-to-end connectivity and inspect routing tables (`show ip route`, `show vlan brief`, `show ip dhcp binding`).

---

## Author

- **Md. Lemon Islam Bappy** — Dept. of CSE, BAUST (Level 3, Term II)
