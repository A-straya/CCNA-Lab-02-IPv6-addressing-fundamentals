[![CCNA Lab 02 — IPv6 Addressing + Static Routing](assets/banner.svg)](assets/banner.svg)

![protocol](https://img.shields.io/badge/PROTOCOL-IPv6%20STATIC%20ROUTING-00e5ff?style=for-the-badge&labelColor=010b0e)
![sites](https://img.shields.io/badge/SITES-CASA%20%E2%87%84%20RABAT-ffb703?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/AUTHOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### Lab 02 — IPv6 Addressing & Static Routing

*Two sites, two routers, one WAN link. CASA and RABAT each serve two local networks — the job is to plan the full IPv6 addressing scheme, bring up IPv6 routing on both routers, and configure static routes so every PC on either side can reach every PC on the other.*

---

## `0x00` — Scenario

A small enterprise has two sites, **CASA** (Casablanca) and **RABAT**, each with its own router and two local networks behind it. The two routers are connected directly over a serial WAN link. Nothing routes between any of the four local networks yet — that's the task.

**Given instructions:**
- Routers take the **first usable address** in each of their LAN subnets.
- On the WAN link, **CASA takes the first address**, **RABAT takes the second**.
- **CASA** uses the link-local address **FE80::1** on every interface; **RABAT** uses **FE80::2** on every interface.

---

## `0x01` — Objectives

- [ ] Plan the full IPv6 addressing scheme from the subnets given in the topology
- [ ] Enable IPv6 routing on both **CASA** and **RABAT**
- [ ] Configure a static IPv6 route between the two routers
- [ ] Verify full reachability between PC1, PC2, PC3, and PC4

---

## `0x02` — Devices

| Device | Role | Quantity |
|---|---|---|
| Cisco 1941 Routers | CASA, RABAT | 2 |
| Cisco 2960 Switches | S1, S2, S3, S4 | 4 |
| PCs | PC1, PC2, PC3, PC4 | 4 |

---

## `0x03` — Topology

[![CASA/RABAT IPv6 topology](assets/topology.svg)](assets/topology.svg)

🟢 LAN access &nbsp;·&nbsp; 🔵 router-to-switch &nbsp;·&nbsp; 🟠 WAN serial link (static IPv6 route)

```
2001:DB8:ACAD:11::/64                                      2001:DB8:ACAD:21::/64
  PC1 --- Fa0 --- S1 --- Gig0/0                      Gig0/0 --- S3 --- Fa0 --- PC3
                           \                              /
                           CASA ====Se0/0/0=====Se0/0/0 RABAT
                           /                              \
  PC2 --- Fa0 --- S2 --- Gig0/1                      Gig0/1 --- S4 --- Fa0 --- PC4
2001:DB8:ACAD:12::/64              2001:DB8:ACAD:10::/64              2001:DB8:ACAD:22::/64
```

---

## `0x04` — IPv6 Addressing Plan

### Router interfaces

| Router | Interface | Network | Address | Link-Local |
|---|---|---|---|---|
| CASA | Gig0/0 (→ S1) | 2001:DB8:ACAD:11::/64 | 2001:DB8:ACAD:11::1 | FE80::1 |
| CASA | Gig0/1 (→ S2) | 2001:DB8:ACAD:12::/64 | 2001:DB8:ACAD:12::1 | FE80::1 |
| CASA | Se0/0/0 (→ RABAT) | 2001:DB8:ACAD:10::/64 | 2001:DB8:ACAD:10::1 | FE80::1 |
| RABAT | Gig0/0 (→ S3) | 2001:DB8:ACAD:21::/64 | 2001:DB8:ACAD:21::1 | FE80::2 |
| RABAT | Gig0/1 (→ S4) | 2001:DB8:ACAD:22::/64 | 2001:DB8:ACAD:22::1 | FE80::2 |
| RABAT | Se0/0/0 (→ CASA) | 2001:DB8:ACAD:10::/64 | 2001:DB8:ACAD:10::2 | FE80::2 |

### PC addressing

| PC | Network | Address | Default Gateway |
|---|---|---|---|
| PC1 | 2001:DB8:ACAD:11::/64 | 2001:DB8:ACAD:11::19 | 2001:DB8:ACAD:11::1 |
| PC2 | 2001:DB8:ACAD:12::/64 | 2001:DB8:ACAD:12::29 | 2001:DB8:ACAD:12::1 |
| PC3 | 2001:DB8:ACAD:21::/64 | 2001:DB8:ACAD:21::39 | 2001:DB8:ACAD:21::1 |
| PC4 | 2001:DB8:ACAD:22::/64 | 2001:DB8:ACAD:22::49 | 2001:DB8:ACAD:22::1 |

---

## `0x05` — Configuration Steps

### Step 1 — Enable IPv6 routing on both routers
```
CASA(config)# ipv6 unicast-routing
RABAT(config)# ipv6 unicast-routing
```

### Step 2 — Configure CASA's interfaces
```
CASA(config)# interface gigabitEthernet 0/0
CASA(config-if)# ipv6 address 2001:DB8:ACAD:11::1/64
CASA(config-if)# ipv6 address FE80::1 link-local
CASA(config-if)# no shutdown
CASA(config-if)# exit

CASA(config)# interface gigabitEthernet 0/1
CASA(config-if)# ipv6 address 2001:DB8:ACAD:12::1/64
CASA(config-if)# ipv6 address FE80::1 link-local
CASA(config-if)# no shutdown
CASA(config-if)# exit

CASA(config)# interface serial 0/0/0
CASA(config-if)# ipv6 address 2001:DB8:ACAD:10::1/64
CASA(config-if)# ipv6 address FE80::1 link-local
CASA(config-if)# no shutdown
CASA(config-if)# exit
```

### Step 3 — Configure RABAT's interfaces
```
RABAT(config)# interface gigabitEthernet 0/0
RABAT(config-if)# ipv6 address 2001:DB8:ACAD:21::1/64
RABAT(config-if)# ipv6 address FE80::2 link-local
RABAT(config-if)# no shutdown
RABAT(config-if)# exit

RABAT(config)# interface gigabitEthernet 0/1
RABAT(config-if)# ipv6 address 2001:DB8:ACAD:22::1/64
RABAT(config-if)# ipv6 address FE80::2 link-local
RABAT(config-if)# no shutdown
RABAT(config-if)# exit

RABAT(config)# interface serial 0/0/0
RABAT(config-if)# ipv6 address 2001:DB8:ACAD:10::2/64
RABAT(config-if)# ipv6 address FE80::2 link-local
RABAT(config-if)# no shutdown
RABAT(config-if)# exit
```

### Step 4 — Configure static routes
On **CASA**, point to RABAT's two remote networks via the WAN link:
```
CASA(config)# ipv6 route 2001:DB8:ACAD:21::/64 2001:DB8:ACAD:10::2
CASA(config)# ipv6 route 2001:DB8:ACAD:22::/64 2001:DB8:ACAD:10::2
```

On **RABAT**, point to CASA's two remote networks:
```
RABAT(config)# ipv6 route 2001:DB8:ACAD:11::/64 2001:DB8:ACAD:10::1
RABAT(config)# ipv6 route 2001:DB8:ACAD:12::/64 2001:DB8:ACAD:10::1
```

### Step 5 — Configure every PC
On each PC: **Desktop → IP Configuration → Static**, using the values from the PC addressing table in `0x04`.

---

## `0x06` — Verification

```
show ipv6 interface brief
show ipv6 route
ping
traceroute
```

- [ ] `show ipv6 route` on CASA shows static (`S`) routes to both RABAT networks
- [ ] `show ipv6 route` on RABAT shows static (`S`) routes to both CASA networks
- [ ] PC1 can ping PC2, PC3, and PC4
- [ ] PC4 can ping PC1, PC2, and PC3
- [ ] `traceroute` from PC1 to PC4 shows the path through CASA → RABAT

---

## `0x07` — Key Concepts Practiced

| Concept | Where it's used |
|---|---|
| IPv6 addressing & subnetting | Assigning each LAN its own /64 |
| Link-local addressing | FE80::1 / FE80::2 configured per-router |
| `ipv6 unicast-routing` | Enabling IPv6 forwarding on a Cisco IOS router |
| Static IPv6 routing | Reaching remote /64 networks across a WAN link |
| Verification | `show ipv6 route`, `ping`, `traceroute` |

---

## `0x08` — Repository Structure

```
CCNA-Lab-02-IPv6-Routing/
├── README.md
├── CCNA-Lab-02-IPv6-Routing.pkt
└── assets/
    ├── banner.svg
    └── topology.svg
```

---

🌐 Cisco Packet Tracer lab · IPv6 addressing & static routing · for learning purposes only
Maintained by **A-straya**
