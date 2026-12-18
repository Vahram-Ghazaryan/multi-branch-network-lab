# Multi-Branch Enterprise Network & Security Lab

**Languages:** English ([README.md](README.md)) | Հայերեն ([README.hy.md](README.hy.md))

**Author:** Baroyan Edmon

---

![Enterprise Network Topology](topology/topology-diagram.png)

## About the Project

This repository presents a Cisco Packet Tracer laboratory simulating a multi-branch corporate network with centralized services, dynamic routing, external internet access, and segmented security policies. It is designed around core CCNA enterprise networking concepts and includes the complete Packet Tracer topology, exported device configurations, and test verification screenshots.

### Scope of the Lab
- **Sites modeled:** Head Office (`HQ`) with a Data Center, two branch offices (`Branch A` and `Branch B`), and a simulated `ISP`
- **Routing & redundancy:** Full-mesh `/30` WAN interconnects running single-area OSPF (Area 0) with ECMP support and default route advertisement
- **Switching & segmentation:** Department-based VLAN isolation with IEEE 802.1Q trunking and Router-on-a-Stick (RoAS) inter-VLAN routing
- **Centralized services:** Cross-subnet DHCP relay, internal DNS resolution (`www.company.local`), and an intranet HTTP/HTTPS portal hosted on `HQ-Server`
- **Edge connectivity & security:** NAT/PAT overload for internet access (`8.8.8.8`) and an extended ACL policy restricting inter-department traffic

---

## Addressing & Subnet Design

All enterprise LANs are allocated from `192.168.0.0/16`, while point-to-point WAN and ISP links use `/30` transit subnets.

| Location / Link | Function / Department | VLAN | Subnet / Prefix | Default Gateway | Host / Interface IPs |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **HQ** | Server Farm / Data Center | VLAN 1 (SVI) | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.2` – `192.168.10.254` |
| **Branch A (`Branch 1`)** | Sales | VLAN 10 | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.2` – `192.168.20.254` |
| **Branch A (`Branch 1`)** | HR | VLAN 20 | `192.168.21.0/24` | `192.168.21.1` | `192.168.21.2` – `192.168.21.254` |
| **Branch A (`Branch 1`)** | IT | VLAN 30 | `192.168.22.0/24` | `192.168.22.1` | `192.168.22.2` – `192.168.22.254` |
| **Branch B (`Branch 2`)** | Sales | VLAN 10 | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.2` – `192.168.30.254` |
| **Branch B (`Branch 2`)** | HR | VLAN 20 | `192.168.31.0/24` | `192.168.31.1` | `192.168.31.2` – `192.168.31.254` |
| **Branch B (`Branch 2`)** | IT | VLAN 30 | `192.168.32.0/24` | `192.168.32.1` | `192.168.32.2` – `192.168.32.254` |
| **WAN Link 1** | HQ ↔ Branch A | — | `10.0.0.0/30` | — | `10.0.0.1` (HQ), `10.0.0.2` (Branch A) |
| **WAN Link 2** | HQ ↔ Branch B | — | `10.0.0.4/30` | — | `10.0.0.5` (HQ), `10.0.0.6` (Branch B) |
| **WAN Link 3** | Branch A ↔ Branch B | — | `10.0.0.8/30` | — | `10.0.0.9` (Branch A), `10.0.0.10` (Branch B) |
| **ISP Transit** | HQ Edge ↔ ISP | — | `200.1.1.0/30` | — | `200.1.1.2` (HQ), `200.1.1.1` (ISP) |
| **Simulated Internet** | ISP Loopback0 | — | `8.8.8.8/32` | — | `8.8.8.8` |

---

## Architecture Breakdown

### 1. Layer 2 Segmentation (VLANs & Trunks)
Each branch switch (`Branch1-SW1`, `Branch2-SW1`) separates user traffic into three broadcast domains:
- **VLAN 10** — Sales
- **VLAN 20** — HR
- **VLAN 30** — IT

End-device interfaces are assigned explicitly as access ports, while switch-to-router uplinks carry all VLANs over IEEE 802.1Q trunks (`switchport mode trunk`).

### 2. Inter-VLAN Routing (Router-on-a-Stick)
Both branch routers (`Branch1-R1` and `Branch2-R1`) terminate 802.1Q subinterfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.30`), providing dedicated default gateways for every department VLAN via `encapsulation dot1Q <vlan-id>`.

### 3. Dynamic Routing with OSPF Area 0
- `HQ-R1`, `Branch1-R1`, and `Branch2-R1` participate in **OSPF Process 1 (Area 0)**.
- Redundant `/30` WAN paths form a triangle between the three sites, enabling **Equal-Cost Multi-Path (ECMP)** forwarding.
- External reachability is distributed from the HQ edge router using default route propagation (`default-information originate`).

### 4. NAT/PAT Edge Translation
`HQ-R1` acts as the internet edge gateway using **NAT Overload (PAT)** (`ip nat inside source list 1 interface Gi0/0 overload`). Internal private addresses from `192.168.0.0/16` are translated to the edge public address so hosts across all branches can reach `8.8.8.8`.

### 5. Head Office Data Center & Core Services
- **Server Gateway:** `HQ-R1` provides the Data Center default gateway (`192.168.10.1`) via `interface Vlan1` (using an HWIC switchport module).
- **Web Portal:** `HQ-Server` (`192.168.10.100`) hosts the company intranet web portal over HTTP/HTTPS.
- **Internal DNS:** An A-record maps `www.company.local` to `192.168.10.100`.
- **Centralized DHCP Relay:** DHCP pools reside on `HQ-Server`. Branch router subinterfaces forward client DHCP requests across routed boundaries with `ip helper-address 192.168.10.100`.

### 6. Inter-Department Security Policy (Extended ACL)
An inbound extended access list (`access-list 100`) is applied to `Branch1-R1` interface `Gi0/0.10`:
```ios
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.21.0 0.0.0.255
access-list 100 permit ip any any
```
This policy blocks Branch A Sales (`192.168.20.0/24`) from directly accessing Branch A HR (`192.168.21.0/24`) while allowing access to `HQ-Server`, DNS, and the internet.

---

## Verification Matrix

| # | Test Scenario | Source | Destination | Expected Outcome | Status | Evidence |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| 1 | Internet reachability via NAT/PAT | `PC-Sales-A` | `8.8.8.8` | `Reply from 8.8.8.8` (0% loss) | PASS | `test-results/ping-internet-test.png` |
| 2 | Cross-branch server connectivity | `PC-Sales-A` | `192.168.10.100` | `Reply from 192.168.10.100` | PASS | `test-results/ping-server-test.png` |
| 3 | Internal DNS & intranet portal | `PC-Sales-A` | `www.company.local` | Portal loads successfully | PASS | `test-results/web-portal-test.png` |
| 4 | Extended ACL isolation (Sales → HR) | `PC-Sales-A` | `192.168.21.10` | `Destination host unreachable` | PASS | `test-results/acl-block-test.png` |

### Screenshots

**1. Internet Access (`ping 8.8.8.8`)**  
![Internet Ping Test](test-results/ping-internet-test.png)

**2. HQ Data Center Access (`ping 192.168.10.100`)**  
![Server Ping Test](test-results/ping-server-test.png)

**3. Intranet Web Portal (`www.company.local`)**  
![Web Portal Test](test-results/web-portal-test.png)

**4. Extended ACL Block (`ping 192.168.21.10`)**  
![ACL Block Test](test-results/acl-block-test.png)

---

## Key Implementation Notes & Lessons Learned

- **Default route injection in OSPF:** Edge routers must explicitly advertise the default route (`default-information originate`) so branch sites can forward internet-bound traffic automatically.
- **Correct NAT interface roles:** Every internal interface carrying private traffic toward the ISP must be marked `ip nat inside` for PAT translation to apply properly.
- **Wildcard mask accuracy in ACLs:** Using a `/16` wildcard (`0.0.255.255`) unintentionally matched HQ server traffic; narrowing the rule to `/24` (`0.0.0.255`) isolated only the target HR subnet.
- **Saving configurations before hardware changes:** Always run `write memory` before powering off routers to install HWIC modules in Packet Tracer.

---

## Running the Lab

1. Download or clone this repository to your local machine.
2. Launch **Cisco Packet Tracer** (version **8.0** or later recommended).
3. Open [`packet-tracer/multi-branch-network-lab.pkt`](packet-tracer/multi-branch-network-lab.pkt).
4. Wait roughly 30–40 seconds for OSPF neighbor adjacencies and STP links to converge.
5. Verify from a branch workstation (for example, `PC-Sales-A`):
   - Set IPv4 configuration to **DHCP** to obtain an address from `HQ-Server`.
   - In **Command Prompt**, run `ping 8.8.8.8`, `ping 192.168.10.100`, and `ping 192.168.21.10` (expected to be blocked by ACL 100).
   - In **Web Browser**, navigate to `http://www.company.local`.

---

## Project Layout

```text
multi-branch-network-lab/
├── README.md                          # English documentation
├── README.hy.md                       # Armenian documentation
├── .gitignore                         # Ignored temporary and OS files
├── packet-tracer/
│   └── multi-branch-network-lab.pkt   # Cisco Packet Tracer project file
├── topology/
│   └── topology-diagram.png           # Full network topology diagram
├── configs/
│   ├── HQ-R1.txt                      # Head Office router configuration
│   ├── Branch1-R1.txt                 # Branch A router configuration (RoAS, OSPF, DHCP relay, ACL 100)
│   ├── Branch1-SW1.txt                # Branch A switch configuration (VLANs, trunk)
│   ├── Branch2-R1.txt                 # Branch B router configuration (RoAS, OSPF, DHCP relay)
│   ├── Branch2-SW1.txt                # Branch B switch configuration (VLANs, trunk)
│   └── ISP-R1.txt                     # ISP router configuration (Loopback 8.8.8.8)
└── test-results/
    ├── ping-internet-test.png         # Internet ping verification
    ├── ping-server-test.png           # Server farm ping verification
    ├── web-portal-test.png            # Intranet portal verification
    └── acl-block-test.png             # Extended ACL block verification
```

---

## Author

**Baroyan Edmon**
