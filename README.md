# Multi-Site-Enterprise-Network-OSPF-EIGRP-RIP-GRE

Two sites (Cairo and Alexandria) connected through a simulated ISP using a
GRE tunnel, with multiple routing protocols and a summarized design. Built in GNS3.

[[Screenshot From 2026-12-08 16-16-12.png](https://github.com/AhmedMohamed-80/Multi-Site-Enterprise-Network-OSPF-EIGRP-RIP-GRE/blob/d49d63bfb33a7b547ce07fd00eeb2767edb95fd3/Screenshot%20From%202026-12-08%2016-16-12.png)](https://github.com/AhmedMohamed-80/Multi-Site-Enterprise-Network-OSPF-EIGRP-RIP-GRE/blob/56a00be7c21d4eac17d0173f25e07cffde70bea3/Topology.png)

## What's implemented
- OSPF multi-area: Area 0, 15, 25, 30 (Total Stub), 35 (NSSA), 45 (Total Stub)
- OSPF virtual link BR-R1 <-> BR-R4 through Area 25 (attaches Area 15 to Area 0)
- GRE tunnel EDGE-Cairo <-> EDGE-Alex with OSPF over Tunnel0 (point-to-point)
- RIP v2 area: redistributed into OSPF, leaf receives a default route only
- EIGRP domain: redistribution with OSPF, default-only summary toward leaf routers
- Route summarization on ABRs/ASBRs (/22 loopback blocks)

## Design decisions
- Underlay (100.0.x.x) is kept out of OSPF to avoid recursive routing.
- Edge/transit routers keep full tables; leaf routers use a default route.
- Tunnel MTU 1476 and TCP MSS 1436 to account for GRE overhead.

## Addressing
| Link | Network |
|---|---|
| GRE tunnel | 172.16.0.0/30 |
| Cairo WAN | 100.0.0.0/30 |
| Alex WAN | 100.0.1.0/30 |

## Verification
| Check | Command |
|---|---|
| Tunnel state | `show interface tunnel0` |
| Adjacencies | `show ip ospf neighbor` |
| Virtual link | `show ip ospf virtual-links` |
| Routes | `show ip route` |
| Path | `traceroute 35.1.1.1` (from R5, crosses 172.16.0.1) |



## Repo contents
- `configs/`: final running config per router
- `docs/`: GNS3 portable project

