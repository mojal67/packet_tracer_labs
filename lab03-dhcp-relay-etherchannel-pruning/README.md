# Lab 03: DHCP Relay (`ip helper-address`), Layer 2 EtherChannel & Trunk VLAN Pruning

## Overview
This lab documents a router-free, NAT-free campus switching redesign and incident troubleshooting runbook built around **Layer 2 EtherChannel (`Port-channel 1`)**, **802.1Q trunk VLAN hygiene**, and **DHCP relay (`ip helper-address`) across SVIs**. Based on a Packet Tracer lab originally shared by Keith Barker (`https://www.thekeithbarker.com`), the topology bundles the redundant links between `SW1` and `SW2` into `Port-channel 1` while keeping `SW3` as the Layer 3 core handling inter-VLAN routing and DHCP relay to `Server1` (`192.168.1.100`).

## What Clients Reported
* Users on `VLAN 10` (`PC1`, `PC3`) could not obtain a `10.16.0.x/24` DHCP lease (falling back to APIPA `169.254.x.x`) and could not reach `Server1` (`192.168.1.100`).
* Users on `VLAN 20` (`PC2`, `PC4`) experienced failed or intermittent DHCP acquisition/renewal and broken cross-switch reachability.
* Local HTTP/web service checks (`TheKeithBarker.com` on `Server1`) and end-to-end pings failed from affected hosts.

## Topology & Evidence Screenshots
* **Topology Diagram:** ![Lab 03 Topology](./screenshots/topology-etherchannel-no-router.png) — Router-free layout (`PC1`–`PC4`, `SW1`, `SW2`, `Port-channel 1`, `SW3`, and `Server1` in `VLAN 777`).
* **Post-Fix Verification:**
  * ![EtherChannel State](./screenshots/sw1-sw2-etherchannel-summary.png) — `show etherchannel summary` confirming `Po1` is active/bundled (`SU` / `P`).
  * ![Trunk Allowed VLANs](./screenshots/sw1-sw2-interfaces-trunk.png) — `show interfaces trunk` confirming VLANs `10,20,777` are allowed on `Port-channel 1` and uplinks.
  * ![SW3 SVI Status](./screenshots/sw3-ip-interface-brief.png) — `show ip interface brief` confirming `Vlan10`, `Vlan20`, and `Vlan777` are `up/up`.
  * ![SW3 DHCP Relay Config](./screenshots/sw3-vlan10-helper-config.png) — `show running-config | section interface Vlan10` confirming `ip helper-address 192.168.1.100`.
  * ![Client DHCP & Reachability](./screenshots/pc-dhcp-lease-and-ping.png) — Valid `10.16.0.x` / `172.16.0.x` leases, `ping 192.168.1.100`, and HTTP access to `Server1`.

## Topology & Addressing Reference

| Device / Segment | Interface | IP Address / Mask | Role |
| :--- | :--- | :--- | :--- |
| **PC1, PC3 (VLAN 10 Hosts)** | `FastEthernet0` | `10.16.0.x/24` (DHCP) | GW: `10.16.0.1`; DNS/Web: `192.168.1.100` |
| **PC2, PC4 (VLAN 20 Hosts)** | `FastEthernet0` | `172.16.0.x/24` (DHCP) | GW: `172.16.0.1`; DNS/Web: `192.168.1.100` |
| **Server1 (VLAN 777)** | `FastEthernet0` | `192.168.1.100/24` | DHCP server (VLAN 10, 20, 777 scopes) & HTTP server |
| **SW1 (L2 Access)** | `Fa0/11`, `Fa0/22` / `Gig0/1` | Layer 2 (`Po1` & Trunk) | Access switch (`PC1`, `PC2`); LACP `Port-channel 1` to `SW2` |
| **SW2 (L2 Access)** | `Fa0/11`, `Fa0/22` / `Gig0/2` | Layer 2 (`Po1` & Trunk) | Access switch (`PC3`, `PC4`, `Server1`); LACP `Port-channel 1` to `SW1` |
| **SW3 (L3 Core)** | `Vlan10` / `Vlan20` / `Vlan777` | `10.16.0.1` / `172.16.0.1` / `192.168.1.1` | Inter-VLAN routing (`ip routing`) & DHCP relay (`ip helper-address`) |

## Troubleshooting Steps
1. **Confirm Client & Lease Baseline:** Run `ipconfig /all` on `PC1`–`PC4` to identify which VLANs are falling back to APIPA (`169.254.x.x`) versus receiving valid leases.
2. **Audit EtherChannel & Trunk Allowed VLANs:** Run `show etherchannel summary` and `show interfaces trunk` on `SW1`, `SW2`, and `SW3` to verify `Port-channel 1` bundling and confirm VLANs `10,20,777` are allowed on all trunks.
3. **Inspect SVI States & DHCP Relay Configuration:** Run `show ip interface brief` and `show running-config | section interface Vlan10` / `Vlan20` / `Vlan777` on `SW3` to confirm `ip routing` is enabled, SVIs are `up/up`, and `ip helper-address 192.168.1.100` is present on client SVIs.
4. **Verify DHCP Server & Reachability:** Confirm `Server1` is reachable on `VLAN 777` (`192.168.1.100/24`) with active DHCP scopes for `VLAN 10`, `VLAN 20`, and `VLAN 777`.

## Faults Found
* **Missing DHCP Relay (`VLAN 10`):** `SW3` `interface Vlan10` was missing `ip helper-address 192.168.1.100`, preventing broadcast DHCP Discover packets from being relayed to `Server1`.
* **EtherChannel Allowed VLAN Pruning (`VLAN 20`):** `Port-channel 1` between `SW1` and `SW2` was missing `VLAN 20` from `switchport trunk allowed vlan`, dropping `VLAN 20` traffic and DHCP relay return paths across the bundle.

## Changes Made
* **Restored `VLAN 20` on `Port-channel 1`:** Updated `interface Port-channel1` on both `SW1` and `SW2` to allow VLANs `10,20,777`.
* **Verified Trunk Uplinks to `SW3`:** Ensured `GigabitEthernet0/1 - 2` trunks allow VLANs `10,20,777`.
* **Restored DHCP Relay on `SW3`:** Enabled `ip routing` and added `ip helper-address 192.168.1.100` on `interface Vlan10` (and confirmed it on `Vlan20`, alongside `Vlan777` as `up/up`).

    ! On SW1 and SW2 (restore VLAN 20 on Port-channel 1)
    SW(config)# interface Port-channel1
    SW(config-if)# switchport mode trunk
    SW(config-if)# switchport trunk allowed vlan 10,20,777

    ! On SW1, SW2, and SW3 (verify trunk uplinks)
    SW(config)# interface range GigabitEthernet0/1 - 2
    SW(config-if-range)# switchport mode trunk
    SW(config-if-range)# switchport trunk allowed vlan 10,20,777

    ! On SW3 (enable routing, SVIs, and DHCP relay)
    SW3(config)# ip routing
    SW3(config)# interface Vlan10
    SW3(config-if)# ip address 10.16.0.1 255.255.255.0
    SW3(config-if)# ip helper-address 192.168.1.100
    SW3(config-if)# no shutdown
    SW3(config)# interface Vlan20
    SW3(config-if)# ip address 172.16.0.1 255.255.255.0
    SW3(config-if)# ip helper-address 192.168.1.100
    SW3(config-if)# no shutdown
    SW3(config)# interface Vlan777
    SW3(config-if)# ip address 192.168.1.1 255.255.255.0
    SW3(config-if)# no shutdown

## Verification Steps
1. **EtherChannel & Trunk Convergence:** Run `show etherchannel summary` and `show interfaces trunk` on `SW1`, `SW2`, and `SW3` to confirm `Port-channel 1` is active/bundled and VLANs `10,20,777` are allowed and forwarding.
2. **SVI & Relay Configuration:** Run `show ip interface brief` and `show running-config | section interface Vlan10` / `Vlan20` on `SW3` to confirm all three SVIs are `up/up` and both client SVIs contain `ip helper-address 192.168.1.100`.
3. **Client DHCP Lease & Reachability:** Run `ipconfig /release` then `ipconfig /renew` on `PC1`–`PC4` to confirm `10.16.0.x` (`VLAN 10`) and `172.16.0.x` (`VLAN 20`) leases, then verify `ping 192.168.1.100` succeeds with `0%` loss.
4. **HTTP Service Check:** Open `TheKeithBarker.com` (`192.168.1.100`) from a client browser in both `VLAN 10` and `VLAN 20` to confirm application-layer reachability.

## Attribution & Simulation Notes
* **Base Lab:** Adapted from Keith Barker's Packet Tracer lab series (`https://www.thekeithbarker.com`).
* **Design Changes:** Bundled `SW1`–`SW2` parallel links (`Fa0/11`, `Fa0/22`) into Layer 2 LACP `Port-channel 1` and explicitly restricted trunk allowed VLANs to `10,20,777` while keeping the topology router-free and NAT-free.
* **Simulation Caveat:** Packet Tracer can retain stale DHCP or ARP state after topology edits; always validate fixes with `show` outputs and repeat `ipconfig /release` and `ipconfig /renew` tests.