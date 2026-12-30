<div align="center">

# ðŸŒ NOVA Network Engineering Academy
### Hands-On Enterprise Infrastructure, Interactive 42U Rack Simulation & Certification Lab Platform

[![Cisco CCNA 200-301](https://shields.io)](./10-CERTIFICATION-ACADEMY/CISCO-CCNA-200-301)
[![CompTIA Network+](https://shields.io)](./10-CERTIFICATION-ACADEMY/COMPTIA-NETWORK-PLUS-N10-009)
[![Multi-Vendor](https://shields.io)](./07-MULTI-VENDOR-ACADEMY)
[![Interactive Simulator](https://shields.io)](./05-NETWORK-SIMULATOR)

**Architected & Maintained by [Patrick Kwakye](https://github.com)**  
*IT Support Specialist & Cybersecurity Practitioner*

</div>

---

## ðŸ“– Overview

**NOVA Network Engineering Academy** is an end-to-end network engineering laboratory, interactive hardware simulator, and enterprise architecture knowledge base. Built from the perspective of a **Network Infrastructure Specialist**, it bridges the gap between certification theory (**Cisco CCNA 200-301** & **CompTIA Network+ N10-009**) and real-world physical and logical deployments.

Rather than relying purely on abstract diagrams, NOVA emphasizes **physical rack assembly, structured cabling, dual A/B power redundancy, multi-vendor switching/wireless, zero-trust segmentation, and live Performance-Based Question (PBQ) troubleshooting**.

---

## ðŸš€ Core Platform Pillars

* **ðŸ–¥ï¸ Interactive 42U Rack & Cisco IOS CLI Simulator (`05-NETWORK-SIMULATOR`)**  
  Browser-based front/rear rack elevation builder with drag-and-drop hardware mounting, SVG BÃ©zier patch cabling (Cat6A, OM4 Fiber, 10G DAC, A/B Power), thermal/weight engineering audits, and a live CLI console.
* **ðŸ¢ 10 Real-World Enterprise & SME Deployment Blueprints (`08-ENTERPRISE-SCENARIOS`)**  
  Full greenfield designs covering concept, Bill of Materials (BoM), IP/VLAN/VRF schemes, Point-to-Point links, and CLI/GUI configurationsâ€”from 45-user cloud-first SMEs without Active Directory to 500-user HQs, multi-building campuses, and HIPAA-grade hospitals.
* **ðŸ”Œ Physical Layer & Cable Termination Labs (`06-CABLE-TERMINATION-LABS`)**  
  Hands-on TIA-568A/B pinout verification, patch panel punch-down discipline, SFP/SFP+ transceiver matching, and PoE/PoE+/UPOE power budgeting.
* **ðŸ–¨ï¸ Enterprise Print Engineering & Cloud Print Security (`09-PRINTER-ENGINEERING`)**  
  Deployment architectures for workgroup laser printers, A3 MFPs, thermal/wide-format plotters, VLAN isolation, mDNS reflection, and serverless cloud printing (Universal Print, Printix, IPPS/AirPrint).
* **ðŸŽ“ Certification & PBQ Assessment Engine (`10-CERTIFICATION-ACADEMY` & `13-ASSESSMENT-ENGINE`)**  
  Domain-mapped study labs, MCQs, and timed PBQ fault-injection tickets modeled after CompTIA Network+ N10-009 and Cisco CCNA 200-301 v1.1.

---

## ðŸ—‚ï¸ Repository Architecture

| Module | Directory | Description |
| :--- | :--- | :--- |
| **Governance** | [`00-PROJECT-GOVERNANCE`](./00-PROJECT-GOVERNANCE) | Architecture decisions (`DECISIONS.md`), build status, AI engineering guidelines (`CLAUDE.md`), and backlog. |
| **Architecture** | [`01-ENGINEERING-ARCHITECTURE`](./01-ENGINEERING-ARCHITECTURE) | System blueprints, collapsed-core vs. three-tier campus standards, and high-availability patterns. |
| **Backend & API** | [`02-DATABASE-AND-API`](./02-DATABASE-AND-API) | Schema models and REST endpoints for tracking lab telemetry, device states, and student progress. |
| **UI / UX Design** | [`03-UI-UX-DESIGN`](./03-UI-UX-DESIGN) | Component design systems, rack elevation visual standards, and dark-mode NOC terminal themes. |
| **LMS Core** | [`04-LMS-CORE`](./04-LMS-CORE) | Curriculum sequencing, learning path modules, and lab completion tracking. |
| **Network Simulator** | [`05-NETWORK-SIMULATOR`](./05-NETWORK-SIMULATOR) | Interactive 42U rack builder, device library, SVG cable engine, protocol emulation, and fault injection. |
| **Cabling Labs** | [`06-CABLE-TERMINATION-LABS`](./06-CABLE-TERMINATION-LABS) | Structured cabling standards, Cat6A/OM4/OS2 fiber testing, and MDF/IDF rack dressing drills. |
| **Multi-Vendor** | [`07-MULTI-VENDOR-ACADEMY`](./07-MULTI-VENDOR-ACADEMY) | Configuration playbooks across **Cisco**, **Ubiquiti UniFi**, **TP-Link Omada**, **Ruijie Reyee**, and **Grandstream GWN**. |
| **Enterprise Scenarios**| [`08-ENTERPRISE-SCENARIOS`](./08-ENTERPRISE-SCENARIOS) | 10 end-to-end deployment scenarios (Micro-Business, Cloud-First SME, Enterprise HQ, Branch, Campus, Healthcare, Industrial, Fortune 500). |
| **Print Engineering** | [`09-PRINTER-ENGINEERING`](./09-PRINTER-ENGINEERING) | Enterprise MFP integration, cross-VLAN firewall rules, Follow-Me pull printing, and serverless SME cloud print. |
| **Certifications** | [`10-CERTIFICATION-ACADEMY`](./10-CERTIFICATION-ACADEMY) | Complete domain breakdowns for **Cisco CCNA 200-301** and **CompTIA Network+ N10-009**. |
| **Security** | [`11-NETWORK-SECURITY`](./11-NETWORK-SECURITY) | 802.1X/MAB Network Access Control (NAC), ACLs, firewall hardening, and zero-trust contractor isolation. |
| **Automation** | [`12-AUTOMATION-AND-MONITORING`](./12-AUTOMATION-AND-MONITORING) | **Python**, **PowerShell**, REST APIs, **SNMPv3**, and **Syslog** observability scripts. |
| **Assessments** | [`13-ASSESSMENT-ENGINE`](./13-ASSESSMENT-ENGINE) | Interactive **PBQs**, practical labs, MCQs, and full-length mock certification exams. |
| **Portfolio** | [`14-STUDENT-PORTFOLIO`](./14-STUDENT-PORTFOLIO) | Exportable runbooks, rack elevation diagrams, and network audit reports for job readiness. |
| **QA & Testing** | [`15-TESTING-AND-QA`](./15-TESTING-AND-QA) | Automated validation suites for simulator CLI parsers, subnet calculators, and lab grading logic. |
| **Deployment** | [`16-DEPLOYMENT`](./16-DEPLOYMENT) | Containerization, static hosting, and CI/CD pipeline workflows. |
| **Documentation** | [`17-DOCUMENTATION`](./17-DOCUMENTATION) | User guides, lab instructor manuals, and CLI command references. |

---

## ðŸ› ï¸ Quick Start: Launch the 42U Rack & CLI Simulator

You can run the interactive simulator locally with zero dependencies:

1. Clone the repository:
   ```bash
   git clone https://github.com
   cd NOVA-NETWORK-ENGINEERING-ACADEMY
   ```
2. Open `05-NETWORK-SIMULATOR/index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. Select a scenario preset (**500-User Enterprise MDF** or **45-User Cloud SME**), toggle between **Front View (Data)** and **Rear View (A/B Power)**, click **`>_ CLI`** on any switch or firewall, or click **Inject PBQ** to practice live fault troubleshooting.

---

## ðŸ‘¨â€ðŸ’» Author & Maintainer

**Patrick Kwakye**  
IT Support Specialist & Cybersecurity Practitioner focused on securing systems, hardening enterprise networks, and building practical engineering tools.  
* GitHub: [@patrickkwakye](https://github.com)
* Related Projects: [Windows-Endpoint-Triage](https://github.com) â€¢ [NOVARIS-ENTERPRISE](https://github.com)
