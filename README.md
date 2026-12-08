# TB20-Standalone — 6-Byte Wormhole Pipe & Micro-Kernel

Zero-Dependency, Local-First, Open-Source (MIT) architecture for ultra-compact **6-Byte** packet transport with **Series Fuse** protection and **Clone-and-ACK** zero-loss reliability.

## Features
- **O(1) Micro-Kernel** (`core/kernel.js`): Constant-memory Bounded Ring Buffer + `Map` command dispatch.
- **6-Byte Hex Codec** (`core/codec6b.js`): Compact 6-Byte binary frame encoder/decoder.
- **Physics & Time-Dilation Science Lab** (`lab6b.html`, `core/physicsPipe6b.js`):
  - **6 Parallel Wormhole Lanes** (`Lane 0..5`)
  - **Series Fuse (`30m`)**: Immediately trips and ejects bloated/malformed packets (`> 6B`).
  - **Clone-and-ACK (`60m`)**: Holds a `USER_CLONE` at `60m` while the main packet continues to `100m`; retires clone on `ACK`, or launches clone if main packet drops mid-pipe.
- **Zero-Allocation Benchmark** (`bench6b.mjs`):
  - Tested at **144,000,000 packets** in **1.28s** (**112.8M+ pkt/sec**) with **4.26 MB** constant heap RAM.

## Quick Start
```bash
# Run local web control panel & Science Lab
python -m http.server 8081
# Open http://localhost:8081/lab6b.html

# Run 144M packet benchmark
node bench6b.mjs
```

## License
MIT License — Free to use, modify, and distribute. Published as open Prior Art.

## Disclaimer & Limitation of Liability

**IMPORTANT — PLEASE READ CAREFULLY:**

1. **AS-IS / NO WARRANTIES:** This software, architecture, simulation, and all associated documentation ("the Materials") are provided strictly **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express, implied, or statutory, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, reliability, or non-infringement.
2. **NO LIABILITY:** In no event shall the authors, contributors, or copyright holders be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, without limitation, loss of life, personal injury, property damage, loss of data, business interruption, or hardware failure) however caused and on any theory of liability, whether in contract, strict liability, or tort, arising in any way out of the use or inability to use the Materials, even if advised of the possibility of such damage.
3. **NOT FOR LIFE-CRITICAL OR MEDICAL USE:** The Materials constitute a theoretical **Reference Architecture and Simulation** only. They are **NOT** certified, approved, or intended for use in life-support, emergency rescue, medical, aviation, nuclear, or other high-risk / life-critical systems where failure could result in death, personal injury, or severe environmental or property damage.
4. **ASSUMPTION OF RISK & REGULATORY COMPLIANCE:** Any party deploying, modifying, or adapting these concepts onto physical hardware or radio frequencies assumes **100% of all legal, regulatory, and operational risks**, and is solely responsible for obtaining all required certifications and complying with local laws and telecommunications regulations.
