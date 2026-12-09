# CCNA ITN Final - Packet Tracer Assessment

This repository/document contains the complete network design, Variable Length Subnet Masking (VLSM) calculations, IP addressing scheme, and Cisco IOS configurations for the **Introduction to Networks (ITN) Final Packet Tracer Assessment**.

---

## 📋 Table of Contents
- [Scenario Overview](#-scenario-overview)
- [Part 1: Physical Topology & Cabling](#-part-1-physical-topology--cabling)
- [Part 2: VLSM Subnetting & IP Addressing Scheme](#-part-2-vlsm-subnetting--ip-addressing-scheme)
- [Part 3 & 4: Device Configurations](#-part-3--4-device-configurations)
  - [Router R1 Configuration](#router-r1-configuration)
  - [Switch S1 Configuration](#switch-s1-configuration)
- [Part 5: Host Configuration & Verification](#-part-5-host-configuration--verification)

---

## 🌐 Scenario Overview
* **Base Network:** `192.168.10.0/24`
* **Devices:** 1 Router (`R1`), 1 Switch (`S1`), 2 End Devices (`PC-A`, `PC-B`)
* **Requirements:**
  * **LAN 1:** 100 hosts (First subnet)
  * **LAN 2:** 50 hosts (Second subnet)
  * Direct console connections for initial configuration, SSH enabled for remote management, and port security hardening.

---

## 🔌 Part 1: Physical Topology & Cabling

1. **Equipment Placement:** Place `R1` (Router) and `S1` (Switch) into the main wiring closet equipment rack.
2. **Device Connections:**
   * **R1 `G0/0/1`** $\longleftrightarrow$ **S1 `F0/5`** *(or `G0/1` depending on your specific topology diagram—verify port usage before shutting down unused ports!)* — Copper Straight-Through
   * **S1 `F0/6`** *(or `F0/1` per diagram)* $\longleftrightarrow$ **PC-A `FastEthernet0`** — Copper Straight-Through
   * **R1 `G0/0/0`** $\longleftrightarrow$ **PC-B `FastEthernet0`** — Copper Cross-Over *(Note: Router-to-PC requires a crossover cable)*
   * **Console Cabling:** Connect `PC-A` / `PC-B` RS-232 to `R1` and `S1` Console ports using Console cables.

> **⚠️ Important Note on Switch Ports:** Before executing the `shutdown` command on unused ports on **S1**, check which ports are actively connected to **R1** and **PC-A** in your Packet Tracer workspace (typically `F0/5` and `F0/6`, or `F0/1` and `F0/2`).

---

## 🧮 Part 2: VLSM Subnetting & IP Addressing Scheme

### Subnet Calculations
1. **LAN 1 (100 Hosts Required):**
   * Closest power of 2: $2^7 - 2 = 126 \text{ usable hosts}$ (7 host bits).
   * Subnet Mask: $/25$ (`255.255.255.128`).
   * Network Address: `192.168.10.0/25`
   * Usable Range: `192.168.10.1` – `192.168.10.126`
   * Broadcast Address: `192.168.10.127`

2. **LAN 2 (50 Hosts Required):**
   * Closest power of 2: $2^6 - 2 = 62 \text{ usable hosts}$ (6 host bits).
   * Subnet Mask: $/26$ (`255.255.255.192`).
   * Network Address: `192.168.10.128/26`
   * Usable Range: `192.168.10.129` – `192.168.10.190`
   * Broadcast Address: `192.168.10.191`

### Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0/1` | `192.168.10.1` | `255.255.255.128` | N/A | First host in LAN 1 |
| **R1** | `G0/0/0` | `192.168.10.129` | `255.255.255.192` | N/A | First host in LAN 2 |
| **S1** | `VLAN 1` | `192.168.10.2` | `255.255.255.128` | `192.168.10.1` | Second host in LAN 1 |
| **PC-A** | `NIC` | `192.168.10.126` | `255.255.255.128` | `192.168.10.1` | Last host in LAN 1 |
| **PC-B** | `NIC` | `192.168.10.190` | `255.255.255.192` | `192.168.10.129` | Last host in LAN 2 |

---

## ⚙️ Part 3 & 4: Device Configurations

### Router R1 Configuration

```ios
enable
configure terminal

! Basic Settings
hostname R1
no ip domain-lookup
banner motd # Unauthorized access is strictly prohibited! #

! Security & Passwords
security passwords min-length 10
enable secret ThisisaSecret
service password-encryption

! Console Line Security
line console 0
 password C@nsPassw!
 login
 exit

! SSH Configuration
ip domain-name netsec.com
username netadmin secret Ci$co12345
crypto key generate rsa
1024
ip ssh version 2

! VTY Lines Configuration
line vty 0 15
 transport input ssh
 login local
 exit

! Interface Configurations
interface GigabitEthernet0/0/1
 description Connection to LAN 1 (S1)
 ip address 192.168.10.1 255.255.255.128
 no shutdown
 exit

interface GigabitEthernet0/0/0
 description Connection to LAN 2 (PC-B)
 ip address 192.168.10.129 255.255.255.192
 no shutdown
 exit

end
copy running-config startup-config
```

---

### Switch S1 Configuration

*(Note: Adjust the `interface range` command below if your topology uses different active ports than `F0/5` and `F0/6`.)*

```ios
enable
configure terminal

! Basic Settings
hostname S1
no ip domain-lookup
banner motd # Unauthorized access is strictly prohibited! #

! Security & Passwords
enable secret ThisisaSecret
service password-encryption

! Console Line Security
line console 0
 password C@nsPassw!
 login
 exit

! SSH Configuration
ip domain-name netsec.com
username netadmin secret Ci$co12345
crypto key generate rsa
1024
ip ssh version 2

! VTY Lines Configuration
line vty 0 15
 transport input ssh
 login local
 exit

! SVI & Default Gateway Configuration
interface Vlan1
 description Management SVI
 ip address 192.168.10.2 255.255.255.128
 no shutdown
 exit

ip default-gateway 192.168.10.1

! Secure Unused Switch Ports (Verify active ports first!)
interface range FastEthernet0/1 - 4, FastEthernet0/7 - 24, GigabitEthernet0/1 - 2
 description Unused Port - Intentionally Shutdown
 shutdown
 exit

end
copy running-config startup-config
```

---

## 💻 Part 5: Host Configuration & Verification

### 1. PC IP Configuration
* **PC-A:**
  * **IPv4 Address:** `192.168.10.126`
  * **Subnet Mask:** `255.255.255.128`
  * **Default Gateway:** `192.168.10.1`
* **PC-B:**
  * **IPv4 Address:** `192.168.10.190`
  * **Subnet Mask:** `255.255.255.192`
  * **Default Gateway:** `192.168.10.129`

### 2. Verification Checklist
Run the following tests from **PC-A** and **PC-B** Command Prompts to verify full completion:
- [ ] **Ping Default Gateway:** `ping 192.168.10.1` (from PC-A) and `ping 192.168.10.129` (from PC-B).
- [ ] **Ping Switch S1:** `ping 192.168.10.2` (from both PC-A and PC-B to verify inter-VLAN/remote reachability).
- [ ] **End-to-End Host Ping:** `ping 192.168.10.190` (from PC-A to PC-B).
- [ ] **Verify SSH Access:** Run `ssh -l netadmin 192.168.10.1` and `ssh -l netadmin 192.168.10.2` using password `Ci$co12345`.
- [ ] **Save Configurations:** Ensure `copy running-config startup-config` has been executed on both `R1` and `S1`.
