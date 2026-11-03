# Systems on Chip (SoCs)

The HADES research group designs, models, and prototypes dependable, high-performance Multi-Processor Systems-on-Chip (MPSoCs) based on open computer architectures such as RISC-V. Our platforms target safety-critical, mixed-criticality, and mission-critical domains including aerospace, automotive, and railway systems.

---

## 🚀 Featured SoC Platforms

Below is the catalog of MPSoC platforms developed and researched within the HADES group:

- [**METASAT**](metasat.md): An open-architecture, mixed-criticality onboard processor platform developed in the Horizon Europe METASAT project, combining multi-core RISC-V processors, SPARROW AI acceleration, and open GPU technology for space and aviation applications.
- [**SELENE**](selene.md): An open-source, FPGA-synthesizable, heterogeneous RISC-V SoC platform engineered for safety-critical real-time systems, integrating lockstep execution (SafeLS) and contention-bounded interconnects across space, automotive, and railway standards.
- [**SafeTSoC**](safetsoc.md): A high-integrity safety-critical RISC-V MPSoC platform developed at BSC incorporating Safety Island architectures, runtime timing interference accounting, and advanced fault-tolerance mechanisms.

---

## 🧩 Architectural Focus Areas

- **Fault-Tolerant & Lockstep Multi-Core Architectures**: Enabling spatial and temporal redundancy with low hardware overhead while mitigating Common Cause Failures (CCFs).
- **Safety Islands & Heterogeneous Isolation**: Physical and logical separation of critical supervisory monitoring functions from compute-intensive machine learning or payload clusters.
- **Timing Predictability & Interference Monitoring**: Real-time bounded contention on shared buses and memory controllers to satisfy hard real-time guarantees.
