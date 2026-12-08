# TB20 Extension Blueprint: ECG Health-Node & Disaster-Prevention Mesh

> **Note:** This document is a **Reference Architecture** for community/research extension under the **MIT License** and the **AS-IS / No Liability** terms in `README.md`.

---

## 1. Disaster-Prevention & Emergency SOS Mesh (`TB20-Node`)
- **Transport**: Dual-Mode Failover (`LORA_DIRECT` → `MESH_RELAY` when no ACK).
- **6-Byte Packet Mapping**:
  - `Byte 0`: Slot / Command ID (`SOS`, `FLOOD`, `FIRE`, `QUAKE`)
  - `Bytes 1–4`: Compact Coordinates / Delta
  - `Byte 5`: Status Flags + Checksum
- **Power & Protection**:
  - `nRF52840` + `SX1262` + `Buck Converter (>90% eff.)` + `Supercapacitor` (prevents brownout during 100mA+ TX bursts).
  - **Series Fuse (`30m`)**: Drops any malformed/oversized (`> 6B`) frame in `0ms`.
  - **Clone-and-ACK (`60m`)**: Holds replica in non-volatile Flash/FRAM until `ACK` returns from destination.

---

## 2. Non-Invasive ECG / Heart-Rate Extension
- **Sensors**:
  - `MAX30102` (Optical PPG Heart Rate + SpO2) — low-cost, wrist/finger contact.
  - `MAX30003` (Single-Lead Dry-Electrode ECG) — ultra-low power.
- **Edge Processing (Zero-Cloud)**:
  - Raw ECG waveforms are **never** transmitted over the 6-Byte pipe.
  - On-chip `OFFLINE_RULE` computes `BPM` and anomaly flags, packing only a **6-Byte alert** (e.g. `HR_ALERT + BPM + ID`) for immediate transmission, while storing full history locally for later BLE/USB sync.
