# Lab 02: Redundant Default Gateway (HSRP), OSPF Default Routing & NAT/PAT

## Overview
This lab documents a direct-link campus-to-edge network redesign and incident troubleshooting runbook built around **HSRP**, **OSPF** default route propagation, and **NAT Overload (PAT)**. Based on a Packet Tracer lab originally shared by Keith Barker (`https://www.thekeithbarker.com`), the topology removes an intermediate Layer 2 transit switch, separates host subnets (`VLAN 10` and `VLAN 20`) from routed `/30` point-to-point links, and captures end-to-end fault isolation and verification.

## What Clients Reported
* Users on `VLAN 10` could reach their default gateway (`10.10.0.3`) but could not reach external services (`23.1.2.2`).
* Users experienced intermittent connectivity loss and unstable gateway behavior.
* Redundant edge failover could not be guaranteed across both inside router paths.

## Topology & Evidence Screenshots
* **Topology Diagram:** ![Lab 02 Topology](./screenshots/topology-direct-links.png) — Direct-link layout (`PC1`, `MLS1`, `MLS2`, `/30` links, `edge-router`).
* **Post-Fix Verification:**
  * ![HSRP State](./screenshots/hsrp-standby-brief.png) — `show standby brief` confirming single Active/Standby state.
  * ![Edge Interfaces](./screenshots/edge-sh-ip-int-br.png) — `show ip interface brief` confirming `up/up` interfaces and IPs.
  * ![OSPF & Default Route](./screenshots/mls-ospf-route.png) — `FULL` OSPF adjacencies and `0.0.0.0/0` in the RIB.
  * ![NAT Translations](./screenshots/edge-nat-translations.png) — Active PAT translations and `PC1` reachability to `23.1.2.2`.

## Topology & Addressing Reference

| Device / Segment | Interface | IP Address / Mask | Role |
| :--- | :--- | :--- | :--- |
| **PC1 (VLAN 10 Host)** | `FastEthernet0` | `10.10.0.10/24` | GW: `10.10.0.3` (HSRP VIP); DNS: `23.1.2.2` |
| **VLAN 20 Segment** | Access / SVI | `10.20.0.0/24` | Isolated host subnet (`MLS1` `.11`, `MLS2` `.22`) |
| **MLS1** | `Vlan10` / `Vlan20` | `10.10.0.11` / `10.20.0.11` | HSRP active candidate (priority `105`, preempt) & OSPF node |
| **MLS2** | `Vlan10` / `Vlan20` | `10.10.0.22` / `10.20.0.22` | HSRP standby candidate & OSPF node |
| **edge-router (Link A)** | `GigabitEthernet0/2` | `10.255.0.1/30` | Routed P2P inside interface (`ip nat inside`) |
| **edge-router (Link B)** | `GigabitEthernet0/1` | `10.255.0.5/30` | Routed P2P inside interface (`ip nat inside`) |
| **edge-router (WAN)** | `GigabitEthernet0/0` | `23.1.2.1` | Outside NAT interface (`ip nat outside`) toward `23.1.2.2` |

## Troubleshooting Steps
1. **Confirm Client & Gateway Baseline:** Run `ipconfig /all` and `ping 10.10.0.3` on `PC1` to confirm local IP configuration and gateway reachability.
2. **Audit HSRP State & Layer 2 Path:** Run `show standby brief`, `show interfaces status`, `show spanning-tree vlan 10`, and `show mac address-table vlan 10` on `MLS1` and `MLS2` to verify role ownership, port states, and peer MAC learning.
3. **Inspect OSPF Adjacencies & Routing Tables:** Run `show ip ospf neighbor` and `show ip route` on `MLS1`, `MLS2`, and `edge-router` to confirm `FULL` neighbors and check whether `0.0.0.0/0` is present.
4. **Audit NAT Boundaries & Interface States:** Run `show ip interface brief`, `show ip nat statistics`, and `show ip nat translations` on `edge-router` to confirm `GigabitEthernet0/0` is `outside` and both `GigabitEthernet0/1` and `GigabitEthernet0/2` are `up/up` and marked `inside`.

## Faults Found
* **HSRP Dual-Active / Gateway Contention:** Both `MLS1` and `MLS2` reported `Active` for `10.10.0.3` (`MLS2` showed Standby as `unknown`), causing conflicting gateway behavior and intermittent packet loss.
* **Missing OSPF Default Route Origination:** `MLS1` and `MLS2` lacked a `0.0.0.0/0` route toward `edge-router`, so traffic to `23.1.2.2` never reached NAT and translation tables stayed empty.
* **Incomplete Multi-Link Inside NAT Coverage:** Secondary-path failover risked dropping translations if `GigabitEthernet0/1` or `GigabitEthernet0/2` was down or missing `ip nat inside`.

## Changes Made
* **Aligned HSRP Version:** Updated `interface Vlan10` on both `MLS1` and `MLS2` to `standby version 2` (retaining group `1`, VIP `10.10.0.3`, and priority `105` with `preempt` on `MLS1`), then re-audited `VLAN 10` L2/MAC state and convergence.
* **Enabled OSPF Default Route Advertisement:** Configured `default-information originate always` under `router ospf 1` on `edge-router`.
* **Hardened Inside NAT Interfaces:** Ensured both `GigabitEthernet0/1` (`10.255.0.5/30`) and `GigabitEthernet0/2` (`10.255.0.1/30`) were brought up (`no shutdown`) with `ip nat inside`, while keeping `GigabitEthernet0/0` (`23.1.2.1`) as `ip nat outside`.

    ! On MLS1 and MLS2 (HSRP version alignment)
    MLS(config)# interface Vlan10
    MLS(config-if)# standby version 2

    ! On edge-router (OSPF default origination & inside NAT hardening)
    edge-router(config)# router ospf 1
    edge-router(config-router)# default-information originate always
    edge-router(config-router)# exit
    edge-router(config)# interface GigabitEthernet0/1
    edge-router(config-if)# ip nat inside
    edge-router(config-if)# no shutdown
    edge-router(config)# interface GigabitEthernet0/2
    edge-router(config-if)# ip nat inside
    edge-router(config-if)# no shutdown

## Verification Steps
1. **HSRP Convergence:** Run `show standby brief` on `MLS1` and `MLS2` and confirm a single `Active` (`MLS1`) and `Standby` (`MLS2`) pair for `10.10.0.3`.
2. **OSPF & Default Route:** Run `show ip ospf neighbor` (confirm `FULL`) and `show ip route` on `MLS1` and `MLS2` (confirm `0.0.0.0/0` is learned).
3. **End-to-End Reachability & PAT:** Run `ping 23.1.2.2` from `PC1` with `0%` loss, then run `show ip nat statistics` and `show ip nat translations` on `edge-router` to confirm active translations and both inside interfaces listed.
4. **Failover Test:** Shut down one inside interface on `edge-router` (`GigabitEthernet0/1` or `GigabitEthernet0/2`), repeat `ping 23.1.2.2` from `PC1` to confirm continued reachability, then restore the interface with `no shutdown`.

## Attribution & Simulation Notes
* **Base Lab:** Adapted from Keith Barker's Packet Tracer lab series (`https://www.thekeithbarker.com`).
* **Design Changes:** Removed the intermediate Layer 2 transit switch, isolated `VLAN 10` and `VLAN 20` from `/30` point-to-point links, and recorded live `edge-router` mappings (`Gi0/1`: `10.255.0.5/30`, `Gi0/2`: `10.255.0.1/30`).
* **Simulation Caveat:** Packet Tracer can retain stale control-plane or ARP state after topology edits; always validate fixes with `show` outputs and repeat tests.