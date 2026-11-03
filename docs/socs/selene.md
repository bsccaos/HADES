# SELENE SoC Platform

The **SELENE SoC platform** (*Self-monitored Dependable platform for High-Performance Safety-Critical Systems*) is an open-source, FPGA-synthesizable, heterogeneous RISC-V System-on-Chip developed under the EU Horizon 2020 SELENE project, with key architectural and dependability contributions from the HADES research group.

---

## 🛡️ Overview

SELENE targets high-performance, safety-critical real-time applications across multiple critical domains, including **aerospace**, **automotive**, and **railway** systems. The platform has been assessed against stringent functional safety standards, including **ECSS** (space), **ISO 26262** (automotive), and **EN 50128** (railway).

---

## ⚙️ Key Architectural Features

- **64-bit RISC-V Multiprocessor Subsystem**: Based on Frontgrade Gaisler's NOEL-V processor core implementation, providing standard RV64GC capabilities.
- **Lockstep & Diversity Enforcement**:
    - Integration of BSC's open-source **SafeLS** (Safe Lockstep Core), featuring hardware staggering registers that desynchronize execution between duplicated cores to mitigate Common Cause Failures (CCFs).
- **Contention-Bounded On-Chip Interconnect**: Advanced AXI/AMBA interconnect mechanisms providing end-to-end Quality-of-Service (QoS) guarantees, bounded cross-core interference, and predictable memory access.
- **Hardware Autonomic Monitoring**: On-chip monitoring features and statistics support to track safety invariants and timing compliance during runtime.
- **Acceleration Support**: Modular interfaces for artificial intelligence and safety-compliant hardware accelerators.

---

## 🔗 Public Repositories & Resources

- **Hardware Repository**: [selene-riscv-platform/selene-hardware](https://gitlab.com/selene-riscv-platform/selene-hardware) on GitLab
- **Project Website**: [https://selene-project.eu/](https://selene-project.eu/)
- **GitLab Project Group**: [selene-riscv-platform](https://gitlab.com/selene-riscv-platform)
