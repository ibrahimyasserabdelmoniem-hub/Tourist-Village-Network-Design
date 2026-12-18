 🏝️ Tourist Village Network Design & Implementation

 📌 Project Overview

This project presents the design and implementation of a simulated network infrastructure for a Tourist Village using **Cisco Packet Tracer**.

The main objective is to build a scalable, reliable, and secure network that supports communication between different departments and network segments.

 🏗️ Network Architecture

The network follows a hierarchical **3-Tier Architecture**:

- Core Layer
- Distribution Layer
- Access Layer

 ⚙️ Technical Implementation

 1. IP Addressing & VLANs
- Designed an IP addressing scheme.
- Applied VLSM for efficient IP allocation.
- Created VLANs for network segmentation.
- Configured Inter-VLAN Routing.

 2. Switching & Redundancy
- VLAN Configuration and 802.1Q Trunking.
- EtherChannel using LACP.
- VTP for centralized VLAN management.
- Rapid-PVST for Layer 2 loop prevention.
- Root Bridge and Secondary Root Bridge configuration.
- HSRP (Hot Standby Router Protocol) for gateway redundancy and high availability.

 3. Network Security
- Port Security using Sticky MAC.
- Configured Shutdown, Restrict, and Protect violation modes.
- PortFast and BPDU Guard.
- BPDU Filter.
- Basic switch access security.

 4. Layer 3 Networking
- SVI Configuration.
- Inter-VLAN Routing.
- Default Gateway Configuration.
- End-to-End Connectivity Testing.

 🔒 Network Redundancy & High Availability

Implemented HSRP to provide gateway redundancy and maintain network availability in case of an active gateway failure.

 🧪 Testing & Verification

Performed network connectivity and configuration tests using Cisco Packet Tracer to verify network functionality.

 🛠️ Tools & Technologies

- Cisco Packet Tracer
- Cisco Catalyst Switching
- VLANs & Trunking
- EtherChannel (LACP)
- STP / Rapid-PVST
- HSRP
- Inter-VLAN Routing
- Network Security

 📂 Project Structure

- `Packet-Tracer/` – Main Cisco Packet Tracer project file.
- `Documentation/` – Project presentation and documentation.
- `Screenshots/` – Network topology and configuration/testing screenshots.

 🎯 Project Objectives

- Build a structured and scalable network.
- Implement network segmentation and security.
- Improve network reliability through redundancy.
- Gain practical experience in enterprise networking.

 👨‍💻 Author

Ibrahim Yasser

Network Engineering | CCNA | Routing & Switching

---

*This project was developed for practical learning and hands-on experience with Cisco networking technologies.*
