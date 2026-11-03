# METASAT SoC Platform

The **METASAT SoC platform** is an open-architecture, mixed-criticality onboard processor platform developed in the context of the Horizon Europe **METASAT** project (*Model-based Framework for Testing and Evaluating Advanced Space Architecture Technologies*), coordinated by the Barcelona Supercomputing Center (BSC).

---

## 🛰️ Overview

The METASAT hardware platform prototypes a high-performance embedded System-on-Chip (SoC) designed to meet the computational demands and stringent dependability requirements of the next generation of space missions and aviation systems.

By adopting the open **RISC-V Instruction Set Architecture (ISA)**, METASAT eliminates vendor lock-in and provides a verifiable and extensible computing base for aerospace avionics.

---

## ⚙️ Key Architectural Features

- **RISC-V Multicore Processing**: Built around European space-grade RISC-V processor technology (such as Frontgrade Gaisler's NOEL-V core ecosystem).
- **Heterogeneous Hardware Acceleration**:
    - **SPARROW AI Accelerator**: A dedicated SIMD/vector hardware accelerator tailored for onboard artificial intelligence workloads, including Failure Detection, Isolation, and Recovery (FDIR).
    - **Open-Source GPU Acceleration**: Integration of the open-source Vortex RISC-V GPGPU architecture for high-throughput parallel data processing.
- **Mixed-Criticality Virtualization**: Tight integration with real-time aerospace hypervisors (such as the fentISS XtratuM XNG hypervisor) to isolate safety-critical flight control software from payload and machine learning pipelines.
- **Observability & Verification**: Hardware support for real-time monitoring and multicore contention accounting.

---

## 🔗 Public Repositories & Resources

- **Hardware Repository**: [metasat-public/metasat-hardware](https://gitlab.bsc.es/metasat-public/metasat-hardware) on GitLab BSC
- **Project Website**: [https://metasat-project.eu/](https://metasat-project.eu/)
- **GitLab BSC Organization**: [metasat-public Group](https://gitlab.bsc.es/metasat-public)
