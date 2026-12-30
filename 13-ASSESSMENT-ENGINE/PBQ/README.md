# Performance-Based Questions (PBQ) Lab Bank

## PBQ-01: Enterprise MDF Uplink & VLAN Isolation Outage
- **Symptom:** Finance users on SW-ACCESS-01 (Gi1/0/2) receive a 10.10.99.x Guest IP and cannot reach 10.10.60.10.
- **Root Cause:** Port Gi1/0/2 was assigned to VLAN 99 instead of VLAN 20, and trunk Te1/1/1 was administratively shut down.
- **Resolution Commands:**
  \\\ios
  enable
  configure terminal
  interface Gi1/0/2
   switchport access vlan 20
  interface Te1/1/1
   no shutdown
  end
  copy running-config startup-config
  \\\

## PBQ-02: Dual-PSU Rack Power Redundancy Audit
- **Symptom:** A firmware reboot on PDU-A takes down SW-CORE-02.
- **Root Cause:** Both PSU-A and PSU-B on SW-CORE-02 were plugged into PDU-A.
- **Resolution:** Move PSU-B IEC C14 cord to PDU-B (backed by APC-UPS-B).
