# Scenario 05: 500-User Enterprise HQ (Multi-Department)

## 1. Concept & Requirements
- **Scale:** 500 users across 3 floors (Executive, Finance, HR, Engineering, Sales, Guest).
- **Architecture:** Two-Tier Collapsed Core with Active/Passive HA Edge Firewalls, StackWise Core, and Active Directory / NPS RADIUS.

## 2. IP Addressing & VLAN Segmentation (10.10.0.0/16)

| VLAN | Department | Subnet | Gateway (HSRP) | Policy |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Network_Mgmt | 10.10.10.0/24 | 10.10.10.1 | SSH/SNMPv3 from IT Jump Host only |
| **20** | Finance_HR | 10.10.20.0/23 | 10.10.20.1 | Extended ACL blocks lateral traffic from VLAN 40 |
| **30** | Engineering_IT | 10.10.30.0/23 | 10.10.30.1 | Access to Dev/Server VLAN 60 |
| **40** | Sales_General | 10.10.40.0/22 | 10.10.40.1 | Standard corporate internet & AD access |
| **50** | Voice_VoIP | 10.10.50.0/23 | 10.10.50.1 | QoS Expedited Forwarding (DSCP EF) |
| **60** | Servers_AD | 10.10.60.0/24 | 10.10.60.1 | Domain Controllers, DHCP, DNS, Print Server |
| **99** | Guest_WiFi | 10.10.99.0/22 | 10.10.99.1 | Direct NAT to WAN; RFC1918 denied |

## 3. Core Cisco IOS-XE Snippet
\\\ios
ip routing
interface Vlan20
 ip address 10.10.20.1 255.255.254.0
 ip helper-address 10.10.60.10
!
interface range TenGigabitEthernet1/1/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,99
 channel-group 1 mode active
\\\
"@

  "08-ENTERPRISE-SCENARIOS\SCENARIO-06-MULTI-BRANCH\README.md" = @"
# Scenario 06: Regional Branch Offices (SD-WAN & Hub-and-Spoke)

## 1. Concept & Architecture
- **Scale:** 30–50 users per branch with Dual-ISP failover (Primary Fiber + 5G/LTE backup).
- **Hardware:** Cisco Catalyst 8200 / FortiGate 60F SD-WAN Edge, Catalyst 9200L-48P, 3x Catalyst 9115AXI APs (FlexConnect).
- **Point-to-Point WAN:** Encrypted IPsec/GRE tunnels over Dual-ISP to HQ (10.20.0.0/22 Branch 1, 10.30.0.0/22 Branch 2) with Direct Internet Access (DIA) breakout for Microsoft 365 and Zoom.
