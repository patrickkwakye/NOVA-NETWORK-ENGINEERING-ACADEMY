# Scenario 08: 150-Bed Regional Hospital (High Availability & IoMT VRF)

## 1. Concept & Architecture
- **Uptime & Power:** 99.999% availability with Dual Catalyst 9500 Cores connected to A/B hospital backup generator grids.
- **VRF Micro-Segmentation:**
  - VRF_CLINICAL: EHR workstations, nurse stations, doctor tablets.
  - VRF_IOMT: MRI, CT scanners, infusion pumps (isolated from internet; restricted to HL7/PACS ports).
  - VRF_FACILITIES: HVAC, badge readers, nurse call systems (60W UPOE).
- **Wireless Roaming:** Catalyst 9130AXI APs spaced every 35–40 ft (-65 dBm overlap) with **802.11r/k/v** fast transition.
