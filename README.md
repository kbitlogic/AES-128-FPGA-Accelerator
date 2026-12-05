# AES-128 FPGA Accelerator

A modular AES-128 hardware implementation using Verilog RTL and Vitis HLS, targeting the Xilinx Zynq-7000 platform (PYNQ-Z2 / `xc7z020clg400-1`).

> **Repository scope:** This repository currently contains the RTL encryption/decryption designs, Vitis HLS wrapper projects, and architecture/simulation images. The PYNQ runtime agent and Streamlit laptop interface are part of the broader project workflow but were **not present in the ZIP used for this repository update**. They should be added in a separate `SOFTWARE/` directory when their final files are ready.

## Contents

| Directory | Contents |
|---|---|
| `RTL_ENCRYPTION/` | AES-128 encryption RTL modules and testbench |
| `RTL_DECRYPTION/` | AES-128 inverse/decryption RTL modules |
| `VITIS_ENCRYPTION/` | Vitis HLS wrapper, black-box integration and configuration |
| `VITIS_DECRYPTION/` | Vitis HLS decryption wrapper, black-box integration and configuration |
| `images/architecture/` | AES architecture, RTL architecture and simulation images |
| `docs/` | Project architecture and verification notes |

## AES-128 algorithm

AES-128 operates on a 128-bit data block and a 128-bit key. Encryption uses an initial `AddRoundKey`, nine full rounds, and a final round without `MixColumns`.

```text
128-bit plaintext
       |
 Initial AddRoundKey
       |
  Rounds 1 to 9
  SubBytes
  ShiftRows
  MixColumns
  AddRoundKey
       |
   Round 10
  SubBytes
  ShiftRows
  AddRoundKey
       |
128-bit ciphertext
```

Decryption applies the corresponding inverse transformations using the round keys in reverse order.

## Hardware/software integration flow

The HLS directories contain wrappers and black-box integration files intended to expose the RTL cores through an AXI4-Lite interface and package them as IP for Vivado integration.

```text
Verilog AES RTL
      |
Vitis HLS wrapper / black-box integration
      |
AXI4-Lite IP
      |
Vivado Zynq block design
      |
PYNQ-Z2 / Zynq-7000 processing system
      |
Python control software (to be added)
```

## Tools and target

- Verilog HDL
- AMD/Xilinx Vivado
- Vitis HLS
- Target device documented in HLS configuration: `xc7z020clg400-1`
- Target board: PYNQ-Z2

Tool versions can vary by project setup. Refer to the configuration files in each Vitis directory and the corresponding local Vivado project settings.

## Verification

The root project documentation records this AES-128 known-answer test:

| Input | Hexadecimal value |
|---|---|
| Plaintext | `00112233445566778899AABBCCDDEEFF` |
| Key | `000102030405060708090A0B0C0D0E0F` |
| Expected ciphertext | `69C4E0D86A7B0430D8CDB78070B4C55A` |

The encryption RTL folder includes a testbench. See `docs/verification.md` and the folder-specific README files for the documented verification flow. Run the testbench in your configured simulator to reproduce the result.

## Repository layout

```text
.
├── RTL_ENCRYPTION/
├── RTL_DECRYPTION/
├── VITIS_ENCRYPTION/
├── VITIS_DECRYPTION/
├── images/
│   └── architecture/
├── docs/
├── .gitignore
├── LICENSE
└── README.md
```

## Getting started

1. Clone the repository.
2. Open the relevant RTL or Vitis HLS folder.
3. Review its local `README.md` and configuration files.
4. Add the RTL sources to your Vivado/Vitis project using the flow appropriate to your installed tool version.
5. Simulate the RTL and verify against the known-answer vector above before programming the board.

This source repository does not currently include a complete generated Vivado project, exported bitstream, hardware handoff file, or the PYNQ/Streamlit runtime software. These artifacts should only be added when they are the intended reproducible deliverables.

## Roadmap

- [ ] Add final PYNQ-Z2 overlay artifacts (`.bit` and matching `.hwh`) if redistribution is intended.
- [ ] Add PYNQ Python runtime/agent software and setup instructions.
- [ ] Add the Streamlit application and Python dependencies.
- [ ] Document measured FPGA resource utilization and timing from Vivado reports.
- [ ] Document reproducible hardware-vs-software benchmark methodology and measured results.
- [ ] Add screenshots of the completed application and board operation.

## Security note

This repository is an educational hardware-accelerator project. Do not commit secret keys used in real deployments, credentials, Wi-Fi passwords, API tokens, or private configuration files. AES-ECB or other demonstration-only modes should not be used as a substitute for a secure production encryption design.

## License

See [LICENSE](LICENSE).
