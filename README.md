# NIP-Network-Design-and-Topology-Creation-case_study

## Ex. No: 1 – Packet Tracer: Campus LAN with VLANs and Inter-VLAN Routing

- **Date:** 11/12/2026
- **Name / Reg. No:** KAAVIYA A - 212224060111

### Objective
- Design a 30-node campus LAN with 3 routers, 6 switches, and 21 end devices.
- Subnet `10.1.0.0/16` into `/24` LAN segments and `/30` WAN links.
- Implement VLAN segmentation (router-on-a-stick) and OSPF routing.
- Verify connectivity using `ping`, `tracert`, and router/switch `show` commands.

### Apparatus / Tools Required
- Cisco Packet Tracer
- 3 Routers (`R1`, `R2`, `R3` – 2911)
- 6 Switches (`SW1`–`SW6` – 2960)
- 15 PCs (`PC1`–`PC15`) and 6 Servers (`SRV1`–`SRV6`)
- Copper straight-through (switch/end device) and cross-over (router-router) cables

### Network Topology Diagram
<img width="1911" height="1130" alt="image" src="https://github.com/user-attachments/assets/d7ccd8b1-c844-47c2-be3e-d90fd5b88238" />


Cabling summary:
- `R1 G0/0` ↔ `SW1 G0/1` (trunk); `SW1 F0/1` ↔ `SW2 G0/1` (trunk); `SW1 F0/2` ↔ `SW3 G0/1` (trunk)
- `SW2`: `PC1`–`PC6` (`F0/1`–`6`, VLAN 10); `SW3`: `PC7`–`PC12` (`F0/1`–`6`, VLAN 20) and `SRV1`–`SRV3` (`F0/7`–`9`, VLAN 30)
- `R2 G0/0` ↔ `SW4 G0/1`; `SW4 F0/1` ↔ `SW5 G0/1`; `PC13`–`PC15` on `SW5 F0/1`–`3`
- `R3 G0/0` ↔ `SW6 G0/1`; `SRV4`–`SRV6` on `SW6 F0/1`–`3`
- `R1 G0/1` ↔ `R2 G0/1` (`172.16.1.0/30`); `R1 G0/2` ↔ `R3 G0/1` (`172.16.1.4/30`)

### Addressing Table

| Device | Interface | IP Address / Gateway |
| :--- | :--- | :--- |
| R1 | G0/0.10 | `10.1.10.1` /24 (GW: N/A) |
| R1 | G0/0.20 | `10.1.20.1` /24 (GW: N/A) |
| R1 | G0/0.30 | `10.1.30.1` /24 (GW: N/A) |
| R1 | G0/0.99 | `10.1.99.1` /24 (GW: N/A) |
| R1 | G0/1 | `172.16.1.1` /30 (GW: N/A) |
| R1 | G0/2 | `172.16.1.5` /30 (GW: N/A) |
| R2 | G0/0 | `10.1.40.1` /24 (GW: N/A) |
| R2 | G0/1 | `172.16.1.2` /30 (GW: N/A) |
| R3 | G0/0 | `10.1.50.1` /24 (GW: N/A) |
| R3 | G0/1 | `172.16.1.6` /30 (GW: N/A) |
| SW1 | VLAN 99 | `10.1.99.2` /24 (GW: `10.1.99.1`) |
| SW2 | VLAN 99 | `10.1.99.3` /24 (GW: `10.1.99.1`) |
| SW3 | VLAN 99 | `10.1.99.4` /24 (GW: `10.1.99.1`) |
| SW4 | VLAN 1 | `10.1.40.2` /24 (GW: `10.1.40.1`) |
| SW5 | VLAN 1 | `10.1.40.3` /24 (GW: `10.1.40.1`) |
| SW6 | VLAN 1 | `10.1.50.2` /24 (GW: `10.1.50.1`) |
| PC1–PC6 (VLAN 10) | NIC | `10.1.10.11` – `.16` /24 (GW: `10.1.10.1`) |
| PC7–PC12 (VLAN 20) | NIC | `10.1.20.11` – `.16` /24 (GW: `10.1.20.1`) |
| SRV1–SRV3 (VLAN 30) | NIC | `10.1.30.11` – `.13` /24 (GW: `10.1.30.1`) |
| PC13–PC15 (Bldg B) | NIC | `10.1.40.11` – `.13` /24 (GW: `10.1.40.1`) |
| SRV4–SRV6 (R3 LAN) | NIC | `10.1.50.11` – `.13` /24 (GW: `10.1.50.1`) |

### Procedure

#### Part 1: Subnet the Assigned Network
Parent block `10.1.0.0/16` is split into `/24` segments (254 hosts each). Router-to-router links use `/30` subnets (2 usable hosts) carved from `172.16.1.0/24`.

| Segment | Subnet & Usable Range | Purpose |
| :--- | :--- | :--- |
| VLAN 10 Staff | `10.1.10.0/24` (`10.1.10.1` – `.254`) | 6 PCs |
| VLAN 20 Students | `10.1.20.0/24` (`10.1.20.1` – `.254`) | 6 PCs |
| VLAN 30 Servers | `10.1.30.0/24` (`10.1.30.1` – `.254`) | 3 servers |
| VLAN 99 Mgmt | `10.1.99.0/24` (`10.1.99.1` – `.254`) | Switch management |
| Building B | `10.1.40.0/24` (`10.1.40.1` – `.254`) | 3 PCs behind R2 |
| R3 LAN | `10.1.50.0/24` (`10.1.50.1` – `.254`) | 3 servers behind R3 |
| R1–R2 WAN | `172.16.1.0/30` (`172.16.1.1` – `.2`) | Point-to-point |
| R1–R3 WAN | `172.16.1.4/30` (`172.16.1.5` – `.6`) | Point-to-point |

#### Part 2: Configure the Devices

**Router R1**
```cisco
enable
configure terminal
hostname R1
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 10.1.30.1 255.255.255.0
interface g0/0.99
 encapsulation dot1Q 99
 ip address 10.1.99.1 255.255.255.0
interface g0/1
 ip address 172.16.1.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 172.16.1.5 255.255.255.252
 no shutdown
router ospf 1
 network 10.1.0.0 0.0.255.255 area 0
 network 172.16.1.0 0.0.0.7 area 0
end
copy running-config startup-config
```

**Routers R2 and R3**
```cisco
! R2
hostname R2
interface g0/0
 ip address 10.1.40.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 172.16.1.2 255.255.255.252
 no shutdown
router ospf 1
 network 10.1.40.0 0.0.0.255 area 0
 network 172.16.1.0 0.0.0.3 area 0

! R3
hostname R3
interface g0/0
 ip address 10.1.50.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 172.16.1.6 255.255.255.252
 no shutdown
router ospf 1
 network 10.1.50.0 0.0.0.255 area 0
 network 172.16.1.4 0.0.0.3 area 0
```

**Switches SW1–SW3 (VLANs and Trunks)**
```cisco
! SW1, SW2, SW3 – create the same VLANs on all three
vlan 10
 name STAFF
vlan 20
 name STUDENTS
vlan 30
 name SERVERS
vlan 99
 name MGMT

! SW1 – trunks and management IP
interface range g0/1, f0/1-2
 switchport mode trunk
interface vlan 99
 ip address 10.1.99.2 255.255.255.0
 no shutdown
ip default-gateway 10.1.99.1

! SW2 – access ports and uplink (SW3 uses VLAN 20/30)
interface g0/1
 switchport mode trunk
interface range f0/1-6
 switchport mode access
 switchport access vlan 10
interface vlan 99
 ip address 10.1.99.3 255.255.255.0
 no shutdown
ip default-gateway 10.1.99.1

! SW3
interface range f0/1-6
 switchport mode access
 switchport access vlan 20
interface range f0/7-9
 switchport mode access
 switchport access vlan 30
```

**Switches SW4–SW6 and End Devices**
```cisco
! SW4 (SW5 = 10.1.40.3, SW6 = 10.1.50.2 with gateway 10.1.50.1)
interface vlan 1
 ip address 10.1.40.2 255.255.255.0
 no shutdown
ip default-gateway 10.1.40.1
```
- **PCs and servers:** Set the static IP, mask, and default gateway from the Addressing Table (`Desktop` → `IP Configuration`).

#### Part 3: Verification & Testing
- **Routers:** `show ip interface brief`, `show ip route`, `show ip ospf neighbor`
- **Switches:** `show vlan brief`, `show interfaces trunk`
- **PCs:** Ping the gateway, ping across VLANs (`PC1` ↔ `PC7`), and ping across WAN (`PC1` ↔ `PC13`, `PC1` ↔ `SRV4`)
- **Traceroute:** `tracert PC1 → PC13` (expected hops: `10.1.10.1`, `172.16.1.2`, `10.1.40.11`) and `PC1 → SRV4` (`10.1.10.1`, `172.16.1.6`, `10.1.50.11`)

### Result
The campus LAN was designed with 30 nodes, segmented into VLANs with router-on-a-stick inter-VLAN routing, and linked across the WAN using OSPF. Connectivity within each VLAN, between VLANs, and across all routers was verified.

---

## Ex. No: 2 – Packet Tracer: Branch Office Network with Static Routing

- **Date:** 11/12/2026
- **Name / Reg. No:** Dhanappriya S - 212224230056

### Objective
- Design a 30-node network with a main (HQ) router and three branch routers.
- Subnet `10.2.0.0/16` LANs and `192.168.2.0/24` WAN links using `/30` subnets.
- Configure static and default routes between HQ and branches.
- Verify end-to-end connectivity using `ping`, `tracert`, and `show ip route`.

### Apparatus / Tools Required
- Cisco Packet Tracer
- 4 Routers (`R-HQ`, `R-B1`, `R-B2`, `R-B3` – 2911; add an `HWIC-2T` serial module to `R-HQ` and `R-B3`)
- 6 Switches (`SW1`–`SW6` – 2960)
- 18 PCs (4 at HQ, 14 remote workstations at the branches) and 2 Servers (`HQ-SRV1`, `HQ-SRV2`) = 20 end devices
- Straight-through, cross-over, and serial DCE/DTE cables

### Network Topology Diagram
<img width="1911" height="1130" alt="image" src="https://github.com/user-attachments/assets/0e8a2854-c56e-44d4-b91c-ee0b4611a585" />

Cabling summary:
- `R-HQ G0/0` ↔ `SW1 G0/1`; `SW1 F0/24` ↔ `SW2 F0/24` (HQ LAN, 4 PCs + 2 servers)
- `R-B1 G0/0` ↔ `SW3 G0/1`; `SW3 F0/24` ↔ `SW4 F0/24` (5 PCs)
- `R-B2 G0/0` ↔ `SW5 G0/1` (5 PCs); `R-B3 G0/0` ↔ `SW6 G0/1` (4 PCs)
- WAN: `R-HQ G0/1` ↔ `R-B1 G0/1`; `R-HQ G0/2` ↔ `R-B2 G0/1`; `R-HQ S0/0/0` (DCE) ↔ `R-B3 S0/0/0`

### Addressing Table

| Device | Interface | IP Address / Gateway |
| :--- | :--- | :--- |
| R-HQ | G0/0 | `10.2.1.1` /24 (GW: N/A) |
| R-HQ | G0/1 | `192.168.2.1` /30 (GW: N/A) |
| R-HQ | G0/2 | `192.168.2.5` /30 (GW: N/A) |
| R-HQ | S0/0/0 | `192.168.2.9` /30 (GW: N/A) |
| R-B1 | G0/0 | `10.2.11.1` /24 (GW: N/A) |
| R-B1 | G0/1 | `192.168.2.2` /30 (GW: N/A) |
| R-B2 | G0/0 | `10.2.12.1` /24 (GW: N/A) |
| R-B2 | G0/1 | `192.168.2.6` /30 (GW: N/A) |
| R-B3 | G0/0 | `10.2.13.1` /24 (GW: N/A) |
| R-B3 | S0/0/0 | `192.168.2.10` /30 (GW: N/A) |
| SW1 | VLAN 1 | `10.2.1.2` /24 (GW: `10.2.1.1`) |
| SW2 | VLAN 1 | `10.2.1.3` /24 (GW: `10.2.1.1`) |
| SW3 | VLAN 1 | `10.2.11.2` /24 (GW: `10.2.11.1`) |
| SW4 | VLAN 1 | `10.2.11.3` /24 (GW: `10.2.11.1`) |
| SW5 | VLAN 1 | `10.2.12.2` /24 (GW: `10.2.12.1`) |
| SW6 | VLAN 1 | `10.2.13.2` /24 (GW: `10.2.13.1`) |
| HQ-PC1–PC4 | NIC | `10.2.1.11` – `.14` /24 (GW: `10.2.1.1`) |
| HQ-SRV1, SRV2 | NIC | `10.2.1.21`, `.22` /24 (GW: `10.2.1.1`) |
| B1-PC1–PC5 | NIC | `10.2.11.11` – `.15` /24 (GW: `10.2.11.1`) |
| B2-PC1–PC5 | NIC | `10.2.12.11` – `.15` /24 (GW: `10.2.12.1`) |
| B3-PC1–PC4 | NIC | `10.2.13.11` – `.14` /24 (GW: `10.2.13.1`) |

### Procedure

#### Part 1: Subnet the Assigned Network

| Segment | Subnet & Usable Range | Purpose |
| :--- | :--- | :--- |
| HQ LAN | `10.2.1.0/24` (`10.2.1.1` – `.254`) | 4 PCs, 2 servers |
| Branch 1 LAN | `10.2.11.0/24` (`10.2.11.1` – `.254`) | 5 PCs |
| Branch 2 LAN | `10.2.12.0/24` (`10.2.12.1` – `.254`) | 5 PCs |
| Branch 3 LAN | `10.2.13.0/24` (`10.2.13.1` – `.254`) | 4 PCs |
| HQ–B1 WAN | `192.168.2.0/30` (`192.168.2.1` – `.2`) | Point-to-point |
| HQ–B2 WAN | `192.168.2.4/30` (`192.168.2.5` – `.6`) | Point-to-point |
| HQ–B3 WAN | `192.168.2.8/30` (`192.168.2.9` – `.10`) | Serial link |

#### Part 2: Configure the Devices

**Router R-HQ**
```cisco
enable
configure terminal
hostname R-HQ
interface g0/0
 ip address 10.2.1.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 192.168.2.5 255.255.255.252
 no shutdown
interface s0/0/0
 ip address 192.168.2.9 255.255.255.252
 clock rate 64000
 no shutdown
exit
ip route 10.2.11.0 255.255.255.0 192.168.2.2
ip route 10.2.12.0 255.255.255.0 192.168.2.6
ip route 10.2.13.0 255.255.255.0 192.168.2.10
end
copy running-config startup-config
```

**Branch Routers (Default Route Back to HQ)**
```cisco
! R-B1
hostname R-B1
interface g0/0
 ip address 10.2.11.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 192.168.2.1

! R-B2 (g0/0 10.2.12.1/24, g0/1 192.168.2.6/30)
ip route 0.0.0.0 0.0.0.0 192.168.2.5

! R-B3 (g0/0 10.2.13.1/24, s0/0/0 192.168.2.10/30, no clock rate – DTE side)
ip route 0.0.0.0 0.0.0.0 192.168.2.9
```

**Switches and End Devices**
```cisco
! Example: SW1 (repeat on SW2–SW6 with the IPs in the Addressing Table)
interface vlan 1
 ip address 10.2.1.2 255.255.255.0
 no shutdown
ip default-gateway 10.2.1.1
```
- **PCs and servers:** Set static IP, mask, and default gateway from the Addressing Table.
- **Optional for extra marks:** Add a backup link `R-B1 G0/2` ↔ `R-B2 G0/2` and a floating static route with administrative distance `150`, then verify it in `show ip route`.

#### Part 3: Verification & Testing
- **Routers:** `show ip interface brief`, `show ip route` (look for `S` and `S*` entries)
- **Switches:** `show vlan brief`
- **Pings:** Ping the gateway, then ping across branches (`B1-PC1` ↔ `B2-PC1`, `B1-PC1` ↔ `B3-PC1`, `HQ-PC1` ↔ `B3-PC1`)
- **Traceroute:** `tracert B1-PC1 → B3-PC1` (expected hops: `10.2.11.1`, `192.168.2.1`, `192.168.2.10`, `10.2.13.11`)

### Result
The branch office network was built with 30 nodes. Static routes at HQ and default routes at each branch gave full reachability between all LANs, confirmed with `ping`, `tracert`, and `show ip route`.

---

## Ex. No: 3 – Packet Tracer: Multi-Layer Enterprise Topology with DHCP and Server Farm

- **Date:** 11/12/2026
- **Name / Reg. No:** Dhanappriya S - 212224230056

### Objective
- Design a 30-node core/distribution/access network with 3 routers and 8 switches.
- Configure VLANs, trunks, OSPF area 0, and DHCP relay (`ip helper-address`).
- Host DHCP, DNS, Web, and FTP servers in a central server farm.
- Verify end-to-end communication using `ping`, `tracert`, and `show` commands.

### Apparatus / Tools Required
- Cisco Packet Tracer
- 3 Routers (`R1`, `R2`, `R3` – 2911)
- 8 Switches: `CSW1`–`CSW2` (core), `DSW1`–`DSW2` (distribution), `ASW1`–`ASW3` (access), `SSW1` (server farm)
- 14 user devices (12 PCs + 2 IoT devices), 4 server-farm servers, and 1 external web server
- Copper straight-through and cross-over cables

### Network Topology Diagram
<img width="1911" height="1130" alt="image" src="https://github.com/user-attachments/assets/d28aa396-2088-4782-b1e2-766edbd5e50e" />



Cabling summary:
- `R1 G0/0` ↔ `CSW1 G0/1` (trunk); `CSW1 F0/1` ↔ `CSW2 F0/1` (trunk)
- `CSW1 F0/2` ↔ `DSW1 F0/1`; `CSW1 F0/3` ↔ `DSW2 F0/1`; `CSW2 F0/2` ↔ `DSW1 F0/2`; `CSW2 F0/3` ↔ `DSW2 F0/2` (all trunks)
- `DSW1 F0/3` ↔ `ASW1 F0/24`; `DSW1 F0/4` ↔ `ASW2 F0/24`; `DSW2 F0/4` ↔ `ASW3 F0/24` (trunks)
- `ASW1`: `PC1`–`PC5` (`F0/1`–`5`, VLAN 10); `ASW2`: `PC6`–`PC10` (`F0/1`–`5`, VLAN 20); `ASW3`: `PC11`, `PC12`, `IoT1`, `IoT2` (`F0/1`–`4`, VLAN 30)
- `R2 G0/0` ↔ `SSW1 G0/1`; servers on `SSW1 F0/1`–`4`; `R3 G0/0` ↔ `ExtWeb` (cross-over)
- `R1 G0/1` ↔ `R2 G0/1`; `R2 G0/2` ↔ `R3 G0/1`; `R1 G0/2` ↔ `R3 G0/2`

### Addressing Table

| Device | Interface | IP Address / Gateway |
| :--- | :--- | :--- |
| R1 | G0/0.10 | `10.3.10.1` /24 (GW: N/A) |
| R1 | G0/0.20 | `10.3.20.1` /24 (GW: N/A) |
| R1 | G0/0.30 | `10.3.30.1` /24 (GW: N/A) |
| R1 | G0/1 | `172.16.3.1` /30 (GW: N/A) |
| R1 | G0/2 | `172.16.3.9` /30 (GW: N/A) |
| R2 | G0/0 | `10.3.100.1` /24 (GW: N/A) |
| R2 | G0/1 | `172.16.3.2` /30 (GW: N/A) |
| R2 | G0/2 | `172.16.3.5` /30 (GW: N/A) |
| R3 | G0/0 | `203.0.113.1` /24 (GW: N/A) |
| R3 | G0/1 | `172.16.3.6` /30 (GW: N/A) |
| R3 | G0/2 | `172.16.3.10` /30 (GW: N/A) |
| DHCP-SRV | NIC | `10.3.100.10` /24 (GW: `10.3.100.1`) |
| DNS-SRV | NIC | `10.3.100.11` /24 (GW: `10.3.100.1`) |
| WEB-SRV | NIC | `10.3.100.12` /24 (GW: `10.3.100.1`) |
| FTP-SRV | NIC | `10.3.100.13` /24 (GW: `10.3.100.1`) |
| ExtWeb | NIC | `203.0.113.10` /24 (GW: `203.0.113.1`) |
| PC1–PC5 (VLAN 10) | NIC | DHCP (`10.3.10.11+`) /24 (GW: `10.3.10.1`) |
| PC6–PC10 (VLAN 20) | NIC | DHCP (`10.3.20.11+`) /24 (GW: `10.3.20.1`) |
| PC11–12, IoT1–2 (VLAN 30) | NIC | DHCP (`10.3.30.11+`) /24 (GW: `10.3.30.1`) |

> Switch management IPs are not used in this lab (all eight switches are Layer-2 only).

### Procedure

#### Part 1: Subnet the Assigned Network

| Segment | Subnet & Usable Range | Purpose |
| :--- | :--- | :--- |
| VLAN 10 | `10.3.10.0/24` (`10.3.10.1` – `.254`) | 5 PCs (DHCP) |
| VLAN 20 | `10.3.20.0/24` (`10.3.20.1` – `.254`) | 5 PCs (DHCP) |
| VLAN 30 | `10.3.30.0/24` (`10.3.30.1` – `.254`) | 2 PCs + 2 IoT (DHCP) |
| Server farm | `10.3.100.0/24` (`10.3.100.1` – `.254`) | DHCP, DNS, Web, FTP |
| External | `203.0.113.0/24` (`203.0.113.1` – `.254`) | Simulated Internet web server |
| R1–R2 / R2–R3 / R1–R3 | `172.16.3.0/30`, `.4/30`, `.8/30` (2 hosts each) | Router links |

#### Part 2: Configure the Devices

**Router R1 (Gateway for User VLANs and DHCP Relay)**
```cisco
hostname R1
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.3.10.1 255.255.255.0
 ip helper-address 10.3.100.10
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.3.20.1 255.255.255.0
 ip helper-address 10.3.100.10
interface g0/0.30
 encapsulation dot1Q 30
 ip address 10.3.30.1 255.255.255.0
 ip helper-address 10.3.100.10
interface g0/1
 ip address 172.16.3.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 172.16.3.9 255.255.255.252
 no shutdown
router ospf 1
 network 10.3.10.0 0.0.0.255 area 0
 network 10.3.20.0 0.0.0.255 area 0
 network 10.3.30.0 0.0.0.255 area 0
 network 172.16.3.0 0.0.0.15 area 0
```

**Routers R2 and R3**
```cisco
! R2
hostname R2
interface g0/0
 ip address 10.3.100.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 172.16.3.2 255.255.255.252
 no shutdown
interface g0/2
 ip address 172.16.3.5 255.255.255.252
 no shutdown
router ospf 1
 network 10.3.100.0 0.0.0.255 area 0
 network 172.16.3.0 0.0.0.15 area 0

! R3
hostname R3
interface g0/0
 ip address 203.0.113.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 172.16.3.6 255.255.255.252
 no shutdown
interface g0/2
 ip address 172.16.3.10 255.255.255.252
 no shutdown
router ospf 1
 network 203.0.113.0 0.0.0.255 area 0
 network 172.16.3.0 0.0.0.15 area 0
```

**Switches**
```cisco
! CSW1, CSW2, DSW1, DSW2, ASW1, ASW2, ASW3 – same VLANs on every one
vlan 10
 name USERS-10
vlan 20
 name USERS-20
vlan 30
 name USERS-30-IOT

! Trunk ports (core and distribution links, access uplinks)
interface range f0/1-4
 switchport mode trunk

! ASW1
interface range f0/1-5
 switchport mode access
 switchport access vlan 10

! ASW2 uses VLAN 20 on f0/1-5; ASW3 uses VLAN 30 on f0/1-4

! SSW1 and CSW1 G0/1: SSW1 needs no VLANs; CSW1 g0/1 is a trunk to R1
interface g0/1
 switchport mode trunk
```

**DHCP Server (`DHCP-SRV` → `Services` → `DHCP`) and DNS**

| Pool | Default Gateway | DNS Server | Start IP | Mask |
| :--- | :--- | :--- | :--- | :--- |
| VLAN10 | `10.3.10.1` | `10.3.100.11` | `10.3.10.11` | `255.255.255.0` |
| VLAN20 | `10.3.20.1` | `10.3.100.11` | `10.3.20.11` | `255.255.255.0` |
| VLAN30 | `10.3.30.1` | `10.3.100.11` | `10.3.30.11` | `255.255.255.0` |

- Turn the DHCP service **ON**, add a DNS record on `DNS-SRV` (e.g., `www.enterprise.local` → `10.3.100.12`), and set all PCs and IoT devices to **DHCP**.
- **Optional IPv6:** Add `2001:db8:3::/64` on the R2–server-farm segment (`ipv6 unicast-routing`, `ipv6 address 2001:db8:3::1/64` on `R2 G0/0`).

#### Part 3: Verification & Testing
- **Routers:** `show ip interface brief`, `show ip route`, `show ip ospf neighbor`
- **Switches:** `show vlan brief`, `show interfaces trunk`
- **PCs:** Run `ipconfig /all` to confirm a DHCP lease, ping the gateway, ping `PC1` ↔ `PC6`, `PC1` → `WEB-SRV`, `PC1` → `ExtWeb`, and open the web page by name in the browser
- **Traceroute:** `tracert PC1 → ExtWeb` (expected hops: `10.3.10.1`, `172.16.3.10`, `203.0.113.10`)

### Result
The multi-layer enterprise topology was implemented with 30 nodes. VLANs, trunks, OSPF, and DHCP relay worked together so that all user devices received addresses from the central server farm and reached every other segment.
