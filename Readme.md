# Company X - Multi-Site Network Design & Implementation

## Overview

This repository contains the comprehensive design, IP addressing scheme, routing configuration, and implementation steps for connecting Company X's local area networks (LANs) across its branch offices in Cairo and Alexandria, Egypt. The network infrastructure is simulated, tested, and validated using **GNS3**.

## Project Objectives

- Design a complete IP addressing scheme using IPv4 with Fixed Length Subnet Masking (FLSM) using `/24` subnets to support up to 254 usable hosts per department.
- Configure Layer 2 switching for distinct departmental LANs.
- Implement **EIGRP** for dynamic intra-site routing within the Cairo autonomous system.
- Implement **eBGP** for external inter-site routing between Cairo and Alexandria across a Service Provider (SP) cloud.
- Execute mutual protocol redistribution to bridge EIGRP and BGP environments.
- Ensure full end-to-end network reachability and absolute convergence.

---

## Network Topology & Device Summary

The network bridges three physical sites and a Service Provider cloud:

- **Cairo Building 1 (B1):** Sales Department (SW1) and HR Department (SW2).
- **Cairo Building 2 (B2):** IT Department (SW3).
- **Alexandria Building 1 (B1):** Operations Department (SW4).
- **Core & WAN:** R3 serves as the Cairo Core/ABR. The Cairo AS (100) connects to the Alexandria AS (200) via a Service Provider AS (500).

### Device Inventory

| Device         | Location / Role                            | AS  |
| :------------- | :----------------------------------------- | :-- |
| **Router R1**  | Cairo B1 Branch Router                     | 100 |
| **Router R2**  | Cairo B2 Branch Router                     | 100 |
| **Router R3**  | Cairo Core & Border Router                 | 100 |
| **Router R4**  | Alexandria B1 Branch Router                | 200 |
| **Router SP**  | Service Provider Cloud Bridge              | 500 |
| **Switches**   | SW1 (Sales), SW2 (HR), SW3 (IT), SW4 (Ops) | -   |
| **PCs (VPCS)** | PC1 through PC8                            | -   |

---

## IP Addressing Scheme

Fixed Length Subnet Masking (FLSM) is applied with a `/24` prefix for LANs and a `/30` prefix for WAN links to conserve IP space.

### 1. LAN & WAN Networks

- **Sales (Cairo B1):** `20.1.1.0/24` (Gateway: `20.1.1.1`)
- **HR (Cairo B1):** `30.1.1.0/24` (Gateway: `30.1.1.1`)
- **IT (Cairo B2):** `40.1.1.0/24` (Gateway: `40.1.1.1`)
- **Operations (Alex B1):** `50.1.1.0/24` (Gateway: `50.1.1.1`)
- **Point-to-Point Links:** R3-to-R1 (`10.1.1.0/30`), R3-to-R2 (`10.1.2.0/30`), R3-to-SP (`10.1.3.0/30`), SP-to-R4 (`10.1.4.0/30`).

### 2. End-Host IP Assignments

| PC Name | Location / Department | Assigned IP | Subnet Mask   | Default Gateway |
| :------ | :-------------------- | :---------- | :------------ | :-------------- |
| **PC1** | Cairo B1 (Sales)      | 20.1.1.2    | 255.255.255.0 | 20.1.1.1        |
| **PC2** | Cairo B1 (Sales)      | 20.1.1.3    | 255.255.255.0 | 20.1.1.1        |
| **PC3** | Cairo B1 (HR)         | 30.1.1.2    | 255.255.255.0 | 30.1.1.1        |
| **PC4** | Cairo B1 (HR)         | 30.1.1.3    | 255.255.255.0 | 30.1.1.1        |
| **PC5** | Cairo B2 (IT)         | 40.1.1.2    | 255.255.255.0 | 40.1.1.1        |
| **PC6** | Cairo B2 (IT)         | 40.1.1.3    | 255.255.255.0 | 40.1.1.1        |
| **PC7** | Alex B1 (Operations)  | 50.1.1.2    | 255.255.255.0 | 50.1.1.1        |
| **PC8** | Alex B1 (Operations)  | 50.1.1.3    | 255.255.255.0 | 50.1.1.1        |

---

## Advanced Routing Architecture

This network successfully bridges two entirely different routing environments through mutual redistribution.

- **Internal Routing - EIGRP (AS 100):** Operates within the Cairo site (R1, R2, R3). The `no auto-summary` command is implemented to ensure classless routing and prevent summarization across major network boundaries.
- **External Routing - eBGP:** Connects Cairo AS (100) to Alexandria AS (200) across the simulated Service Provider AS (500).
- **Protocol Redistribution:** \* Configured strictly on **R3** (the Cairo Core/ABR).
  - **EIGRP into BGP:** R3 injects the internal Cairo LAN routes into the BGP cloud, allowing the Alexandria site to learn paths back to Sales, HR, and IT.
  - **BGP into EIGRP:** R3 redistributes external BGP routes back into EIGRP using a standardized seed metric (`metric 100000 10 255 1 1500`) so the internal Cairo branch routers can route outbound traffic to Alexandria.

---

## Simulation Setup & Deployment (GNS3)

1. **Create Project:** Launch GNS3 and create a blank project (`CompanyX_Network`).
2. **Hardware:** Add 5x Cisco Routers (e.g., c3725/c7200), 4x Ethernet Switches, and 8x VPCS nodes.
3. **Cabling:** Wire the network using FastEthernet interfaces as per the documented topology map.
4. **Router Configuration:** Start all nodes. Apply the documented Cisco IOS configuration blocks (via the CLI console) for R1, R2, R3, SP, and R4 sequentially. Ensure EIGRP, BGP, redistribution, and interface IPs are saved (`write memory`).
5. **PC Configuration:** Assign static IPs to the VPCS units using the terminal syntax: `ip [ip_address] [subnet_mask] [gateway_ip]` followed by the `save` command.

---

## Verification & Network Convergence

To verify the network, run ping tests across the different routing domains.

**Note on Convergence Behavior:**
When performing the initial inter-site ping (e.g., from Cairo PC1 to Alexandria PC7), the first 1–2 packets will typically time out. This is expected "cold-path discovery." The routers must dynamically resolve physical MAC addresses using ARP across EIGRP and BGP boundaries.

Once these hardware paths are learned and cached, subsequent pings will succeed with 0% packet loss, demonstrating absolute bi-directional network convergence.

### Troubleshooting Cheat Sheet

| Problem                         | Likely Cause                                      | Solution                                                                                   |
| :------------------------------ | :------------------------------------------------ | :----------------------------------------------------------------------------------------- |
| **EIGRP neighbors not forming** | AS number mismatch or missing network statements. | Verify `router eigrp 100` is active on R1, R2, R3.                                         |
| **BGP session not established** | Wrong neighbor IP or AS number.                   | Ping the neighbor link directly (e.g., `10.1.3.x`); verify `remote-as`.                    |
| **Inter-site ping fails**       | Missing or incorrect redistribution.              | Verify `redistribute eigrp 100` inside BGP, and `redistribute bgp 100` inside EIGRP on R3. |
| **Interface stays down**        | Port is administratively down.                    | Enter `no shutdown` on the affected router interface.                                      |
