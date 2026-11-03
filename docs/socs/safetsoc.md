# SafeTSoC Platform

The **SafeTSoC platform** is a safety-critical multi-processor System-on-Chip (MPSoC) architecture researched and designed by the HADES research group at the Barcelona Supercomputing Center (BSC).

---

## 🔒 Overview

SafeTSoC addresses the challenge of running critical, certified applications alongside compute-intensive workloads on modern multi-core RISC-V platforms. By blending hardware-enforced isolation, fine-grained temporal monitoring, and configurable fault tolerance, SafeTSoC targets high-integrity embedded domains such as automotive autonomous driving systems, space avionics, and railway control.

---

## ⚙️ Key Architectural Features

- **Safety Island Architecture**: Incorporates an isolated, highly dependable Safety Island subsystem operating alongside high-performance processing clusters, providing runtime supervisory control and safety shutdown mechanisms.
- **Timing Interference Controllability & Observability**: Integrated support for hardware-level contention monitoring (such as **SafeSU**) and verification traffic injection (**SafeTI**) to guarantee real-time predictability under worst-case execution conditions.
- **Fault-Tolerant Execution Modes**:
    - Reconfigurable lockstep and staggered execution to detect transient and permanent faults without requiring full hardware duplication across all cores.
    - Diversity enforcement and measurement to counter Common Cause Failures (CCFs).
- **Standards Compliance & Certification Support**: Designed to comply with ISO 26262 ASIL-D, IEC 61508, and ECSS safety objectives.

---

## 🔗 Public Repositories & Resources

- **Public Repository Status**: SafeTSoC platform integration repositories and documentation are being prepared for public open-source release.
- **Associated Hardware IPs**: The modular safety and monitoring building blocks used within SafeTSoC (including SafeSU, SafeTI, SafeDE, SafeDM, and SafeLS) are openly accessible in the [bsc-loca GitHub Organization](https://github.com/bsc-loca/) and detailed in our [Hardware IPs](../ips/index.md) section.
- **Contact & Access**: For collaborative inquiries or platform access, please reach out to the HADES research team via our [Team Contact page](../team.md).
