# Lab 01: Multi-Switch VLAN 10 Propagation, DHCP & Web Server Reachability

> *Topology and troubleshooting scenario adapted from a Practical Networking (`practicalnetworking.net`) VLAN reachability exercise, extended to a 4-switch (`SW1`–`SW4`) transit path with end-to-end fault isolation and verification documented independently.*

---

## 1. Incident Summary & Objective
A wireless client (`Laptop`) connected via an Access Point (`AP`) across a four-switch transit path (`SW1` → `SW2` → `SW3` → `SW4`) was unable to obtain a valid IPv4 address via DHCP or load the internal web page hosted on `Srvr` (`10.67.83.35`).

- **Target Network (VLAN 10):** `10.67.83.32/27` (Subnet Mask: `255.255.255.224` | Usable Host Range: `10.67.83.33`–`10.67.83.62`)
- **Server IP (`Srvr`):** `10.67.83.35/27` (Hosting HTTP and DHCP services for VLAN 10)
- **Resolution Goal:** Restore end-to-end Layer 1/Layer 2 connectivity across VLAN 10 so the client receives a valid DHCP lease and loads `http://10.67.83.35`.

---

## 2. Network Topology & Interface Mapping

![Network Topology](screenshots/topology.png)

| Segment / Device | Interface | Port Mode | VLAN | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Laptop ↔ AP** | `Wireless0` | Wireless | VLAN 10 | Wireless client bridged via Access Point |
| **AP ↔ SW1** | `SW1 Fa0/1` | Access | VLAN 10 | Edge access port connecting AP to `SW1` |
| **SW1 ↔ SW2** | `SW1 Fa0/2` ↔ `SW2 Fa0/1` | 802.1Q Trunk | VLAN 10 allowed | Inter-switch transit link |
| **SW2 ↔ SW3** | `SW2 Fa0/2` ↔ `SW3 Fa0/1` | 802.1Q Trunk | VLAN 10 allowed | Inter-switch transit link |
| **SW3 ↔ SW4** | `SW3 Fa0/2` ↔ `SW4 Fa0/1` | 802.1Q Trunk | VLAN 10 allowed | Inter-switch transit link |
| **SW4 ↔ Srvr** | `SW4 Fa0/2` ↔ `Srvr Fa0` | Access | VLAN 10 | Server edge port (`10.67.83.35/27`) |

---

## 3. Structured Troubleshooting Methodology

### Step 1: Layer 1 Wireless Association & Client IP Check
- **Observation:** `Laptop` was initially not associated with the wireless Access Point (`AP`). After resetting/re-associating the wireless adapter, `Laptop` connected at Layer 1/2 to the AP.
- **IP Inspection (`ipconfig`):** `Laptop` self-assigned an APIPA address (`169.254.33.149/16`), confirming DHCP Discover broadcasts were not reaching `Srvr` (even though DHCP services were enabled on `Srvr`).

### Step 2: Isolating DHCP vs. Path Connectivity
- **Isolation Test:** Temporarily configured a static IPv4 address (`10.67.83.36`, mask `255.255.255.224`) on `Laptop` to bypass DHCP and test direct IP reachability to `Srvr` (`10.67.83.35`).
- **Result:** `ping 10.67.83.35` failed (`Request timed out`), confirming a Layer 2 forwarding break along the switch path.

### Step 3: Edge Access Port Verification (`SW4` & `SW1`)
- **Checked `SW4` (`show vlan brief`):** Verified `Fa0/2` (connected to `Srvr`) was active and properly assigned to **VLAN 10**.
- **Checked `SW1` (`show vlan brief`):** Discovered **VLAN 10 did not exist** in `SW1`'s local VLAN database, leaving `Fa0/1` (connected to `AP`) in default VLAN 1.
- **Action Taken on `SW1`:** Created VLAN 10 and configured `Fa0/1` as a static access port in VLAN 10. Re-tested `ping 10.67.83.35`—still failing, indicating an issue on the intermediate transit switches.

### Step 4: Trunk & VLAN Database Verification Across Transit Switches (`SW1`–`SW4`)
- **Checked `show interfaces trunk` on `SW1` and `SW4`:** Confirmed uplink interfaces were operating in `trunking` mode.
- **Checked `show interfaces trunk` and `show vlan brief` on `SW2` and `SW3`:** Identified that while inter-switch links were trunking, **VLAN 10 was missing from the local VLAN databases on both `SW2` and `SW3`**, preventing VLAN 10 frames from forwarding across the transit trunks.

---

## 4. Root Causes Identified
1. **Layer 1 Wireless Disassociation:** Client laptop was not initially associated with the AP.
2. **Missing Edge Access VLAN (`SW1`):** `SW1 Fa0/1` (facing the AP) was not assigned to VLAN 10, and VLAN 10 did not exist on `SW1`.
3. **Missing Transit VLAN Database Entries (`SW2` & `SW3`):** VLAN 10 was not created on intermediate switches `SW2` and `SW3`, causing 802.1Q trunks to drop VLAN 10 traffic (including DHCP broadcasts and unicast ICMP/HTTP frames) between `SW1` and `SW4`.

---

## 5. Remediation Commands Applied

### On `SW1` (Create VLAN 10 & Assign Edge Access Port)
```cisco
SW1> enable
SW1# configure terminal
SW1(config)# interface FastEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# end
SW1# write
```

### On `SW2` (Create VLAN 10)
```cisco
SW2> enable
SW2# configure terminal
SW2(config)# vlan 10
SW2(config-vlan)# end
SW2# write
```

### On `SW3` (Create VLAN 10)
```cisco
SW3> enable
SW3# configure terminal
SW3(config)# vlan 10
SW3(config-vlan)# end
SW3# write
```
## 6. Post-Fix Verification & Commands

### On `SW1` (VLAN 10 Verification)
```cisco
SW1> enable
SW1# show vlan brief
```
### On `SW2` (Switch Trunk Verification)
```cisco
SW2> enable
SW2# show interface trunk
```
### On `SW3` (Switch Trunk Verification)
```cisco
SW3> enable
SW3# show interface trunk
```

### On Client `Laptop` (Ping, DHCP & Web Page Verification)
```
ping 10.67.83.35
ipconfig
```

![DHCP and Ping Verification](screenshots/dhcp-and-ping-verification.png)
![Web Server Verification](screenshots/web-page-verified.png)