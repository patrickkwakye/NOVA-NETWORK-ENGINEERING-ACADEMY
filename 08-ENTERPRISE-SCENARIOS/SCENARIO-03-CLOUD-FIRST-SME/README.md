# Scenario 03: 45-User Cloud-First SME (No Active Directory)

## 1. Concept & Requirements
- **Headcount:** 45 users (macOS & Windows laptops) on a single floor.
- **Identity & Apps:** Google Workspace / Microsoft 365 (zero on-premises Windows Servers or Active Directory).
- **Goals:** Cloud RADIUS Wi-Fi authentication, isolated VLANs for printers/IoT and guests, and serverless cloud printing.

## 2. Logical Architecture & VLAN Plan

| VLAN | Name | Subnet | Gateway | Security Policy |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Staff_LAN_WiFi | 192.168.10.0/24 | 192.168.10.1 | WPA3-Enterprise via Cloud RADIUS (JumpCloud/Entra) |
| **20** | Printers_IoT | 192.168.20.0/24 | 192.168.20.1 | Inbound TCP 631/9100 from VLAN 10; mDNS enabled; No LAN pivot |
| **30** | Guest_WiFi | 192.168.30.0/24 | 192.168.30.1 | Client isolation; RFC1918 blocked; 25 Mbps cap |

## 3. Bill of Materials (BoM)
- **Gateway/NGFW (1x):** Ubiquiti Dream Machine Pro Max or Cisco Meraki MX68
- **PoE+ Switching (2x):** UniFi Pro Max 48 PoE or Meraki MS130-48P (10G SFP+ DAC interconnect)
- **Wireless APs (4x):** UniFi U7 Pro or Meraki MR44
- **Cloud Print:** Microsoft Universal Print / Printix + IPPS (TCP 631)
