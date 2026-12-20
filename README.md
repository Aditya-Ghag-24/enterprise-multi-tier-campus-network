# Enterprise Multi-Tier Campus Network (Cisco Modeling Labs)

<img width="1004" height="370" alt="Screenshot 2026-12-20 at 3 19 27 PM" src="https://github.com/user-attachments/assets/c994daaf-0b4c-4a92-8004-782add7da734" />


A 5-node hierarchical enterprise campus network deployed in **Cisco Modeling Labs (CML)** demonstrating automated VLAN propagation (**VTPv2**), Layer 2 trunk and DTP hardening, **VLSM** addressing, hybrid inter-VLAN routing (**SVIs + Router-on-a-Stick**), and static transit routing between campus and branch subnets.

## Architecture & Topology

```text
                       +----------------------+
                       |       R1-Edge        |
                       |   (Branch / ROAS)    |
                       | E0/0.30: 10.10.0.225 |
                       | E0/0.40: 10.10.0.241 |
                       | E0/0.99: 10.10.0.194 |
                       +----------+-----------+
                                  | E0/0 (802.1Q Trunk, Native VLAN 99)
                                  | Allowed: 30,40,99
                                  | E0/0
                       +----------+-----------+
                       |       Core-SW        |
                       | (L3 Switch / VTP Svr)|
                       |  Vlan10: 10.10.0.1   |
                       |  Vlan20: 10.10.0.129 |
                       |  Vlan99: 10.10.0.193 |
                       +----+------------+----+
                 E0/1 (Trunk)|            | E0/2 (Trunk)
             Allowed: 10-40,99|          | Allowed: 10-40,99
                         E0/0 |          | E0/1
              +---------------+--+    +--+---------------+
              |     Dist-SW1     |    |     Dist-SW2     |
              |   (VTP Client)   |    |   (VTP Client)   |
              +--------+---------+    +------------------+
                       | E0/1 (Access, VLAN 10, PortFast)
                       | E0/0
              +--------+---------+
              |     Host-PC      |
              | 10.10.0.10/25    |
              | GW: 10.10.0.1    |
              +------------------+
```

### Device Roles

| Node | Role | Key Functions |
| :--- | :--- | :--- |
| **`Core-SW`** (`iol-l2-0`) | Layer 3 Core Switch | `ip routing`, SVI gateways (`Vlan10/20/99`), VTPv2 Server (`CORP.LOCAL`), static routes to branch subnets |
| **`Dist-SW1`** (`iol-l2-1`) | Distribution / Access Switch | VTPv2 Client, 802.1Q uplink trunk, hardened access port (`Et0/1`) in `VLAN 10` with PortFast |
| **`Dist-SW2`** (`iol-l2-2`) | Distribution Switch | VTPv2 Client, validates simultaneous VLAN database synchronization across multiple switches |
| **`R1-Edge`** (`iol-0`) | Edge / Branch Router | Router-on-a-Stick (`E0/0.30`, `E0/0.40`, `E0/0.99 native`), static return routes to campus subnets |
| **`Host-PC`** (`iol-1`) | Simulated Endpoint | `VLAN 10` workstation (`10.10.0.10/25`) used for end-to-end ICMP reachability testing |

## VLSM Addressing Plan (`10.10.0.0/24`)

| VLAN | Name | Subnet / CIDR | Subnet Mask | Gateway IP | Routing Method |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **10** | `SALES` | `10.10.0.0/25` | `255.255.255.128` | `10.10.0.1` (`Core-SW`) | Layer 3 SVI |
| **20** | `ENGINEERING` | `10.10.0.128/26` | `255.255.255.192` | `10.10.0.129` (`Core-SW`) | Layer 3 SVI |
| **99** | `NATIVE_MGMT` | `10.10.0.192/27` | `255.255.255.224` | `10.10.0.193` / `.194` | SVI + Sub-int Transit |
| **30** | `BRANCH_HR` | `10.10.0.224/28` | `255.255.255.240` | `10.10.0.225` (`R1-Edge`) | ROAS (`E0/0.30`) |
| **40** | `BRANCH_GUEST` | `10.10.0.240/29` | `255.255.255.248` | `10.10.0.241` (`R1-Edge`) | ROAS (`E0/0.40`) |

## Layer 2 Security Hardening Checklist

* **DTP Disabled:** Applied `switchport nonegotiate` on all trunk and access ports to prevent dynamic trunk negotiation attacks.
* **Explicit Port Modes:** Hardcoded `switchport mode trunk` (802.1Q encapsulation) on uplinks and `switchport mode access` on endpoint ports.
* **Native VLAN Relocation:** Moved the native VLAN off default `VLAN 1` to dedicated `VLAN 99` (`NATIVE_MGMT`) across all trunks and `R1-Edge`'s `E0/0.99 native` sub-interface.
* **VLAN Pruning / Least Privilege:** Restricted allowed VLANs on every trunk (`30,40,99` toward `R1-Edge`; `10,20,30,40,99` toward distribution switches).
* **VTP Authentication:** Protected the `CORP.LOCAL` VTPv2 domain with an MD5-hashed domain password.

## Verification Commands & Results

```ios
! 1. VTP Synchronization (Dist-SW1 & Dist-SW2)
show vtp status
show vlan brief

! 2. Trunking & Native VLAN Enforcement (Core-SW & Dist-SW1)
show interfaces trunk
show interfaces Ethernet0/1 switchport

! 3. Routing Tables & Transit Reachability (Core-SW & R1-Edge)
show ip interface brief
show ip route

! 4. End-to-End Connectivity (Host-PC -> R1-Edge Branch Subnets)
ping 10.10.0.225   ! Success rate is 100 percent (5/5)
ping 10.10.0.241   ! Success rate is 100 percent (5/5)
```

## Notes & Troubleshooting Lessons Learned

* **Native VLAN Mismatch Recovery:** Initial trunk bring-up logged `CDP-4-NATIVE_VLAN_MISMATCH` on `Core-SW Et0/2` until `Dist-SW2 Et0/1` was updated from default VLAN `1` to `99`, after which STP unblocked the port (`SPANTREE-2-UNBLOCK_CONSIST_PORT`).
* **IOL Endpoint Default-Gateway Quirk:** Using an IOS/IOL router image with `no ip routing` caused direct ARP requests for off-subnet IPs (`Incomplete` ARP entries). Re-enabling `ip routing` with a static default route (`ip route 0.0.0.0 0.0.0.0 10.10.0.1`) restored full end-to-end forwarding without replacing the lightweight node.
