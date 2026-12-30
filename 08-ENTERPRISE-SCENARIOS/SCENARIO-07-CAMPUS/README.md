# Scenario 07: Multi-Building Campus (Three-Tier Routed Access)

## 1. Concept & Architecture
- **Scale:** 4 buildings within a 1.5 km radius supporting 2,500+ users.
- **Hardware:** Dual Catalyst 9500-48Y4C Core, Building Distribution Catalyst 9300-48S, Access Catalyst 9200-48P.
- **Point-to-Point Links:** Underground armored OS2 Single-Mode Fiber ring using /31 Layer 3 routed links running **OSPF Area 0 + BFD (<50ms failover)** to eliminate inter-building Spanning Tree loops, backed by 60GHz rooftop wireless bridges.
