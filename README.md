# EIGRP & eBGP Interconnection Lab

> **Author:** Amirhossein Tavakoli
> **Tool:** Cisco Packet Tracer
> **Level:** Advanced

---

## 📋 Overview

This lab demonstrates communication between two autonomous systems using eBGP while each AS runs EIGRP internally. The topology simulates an ISP-style network where Border Gateway Protocol exchanges routes between different organizations.

---

## 🖧 Topology

![Topology](topology.png)

---

## 🎯 Objectives

- Configure EIGRP inside each AS
- Configure eBGP between border routers
- Advertise local networks
- Exchange routes between AS1 and AS2
- Verify routing tables
- Test end-to-end connectivity

---

## 🔧 Devices Used

| Device | Model | Role |
|--------|-------|------|
| R1 | Cisco 2811 | Internal Router (AS1) |
| R2 | Cisco 2811 | Border Router (AS1) |
| R3 | Cisco 2811 | Border Router (AS2) |
| R4 | Cisco 2811 | Internal Router (AS2) |
| Switch0 | Cisco 2960 | LAN Switch |
| Switch1 | Cisco 2960 | LAN Switch |
| PC0 | PC-PT | Client |
| PC1 | PC-PT | Client |

---

## ⚙️ Key Configurations

### EIGRP Configuration

```bash
Router(config)# router eigrp 100
Router(config-router)# network 172.16.12.0
Router(config-router)# no auto-summary
```

### eBGP Configuration

```bash
Router(config)# router bgp 1
Router(config-router)# neighbor 172.16.23.2 remote-as 2
Router(config-router)# network 192.168.1.0 mask 255.255.255.0
```

---

## ✅ Verification Commands

```bash
Router# show ip bgp summary
Router# show ip bgp
Router# show ip route
Router# show ip eigrp neighbors
```

---

## 🌐 Network Addressing

| Network | Purpose |
|---------|---------|
| 192.168.1.0/24 | LAN AS1 |
| 172.16.12.0/24 | EIGRP AS1 |
| 172.16.23.0/24 | eBGP Link |
| 172.16.34.0/24 | EIGRP AS2 |
| 192.168.4.0/24 | LAN AS2 |

---

## 📁 Files

| File | Description |
|------|-------------|
| `bgp-lab.pkt` | Cisco Packet Tracer project |
| `topology.png` | Network topology |

---

## 📚 Concepts Covered

- EIGRP
- eBGP
- Autonomous Systems
- Dynamic Routing
- Route Advertisement
- Enterprise & ISP Connectivity
