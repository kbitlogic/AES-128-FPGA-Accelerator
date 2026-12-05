# Architecture Notes

## AES-128 datapath

AES-128 transforms a 128-bit state using a 128-bit cipher key and ten rounds. The encryption sequence is:

1. Initial AddRoundKey.
2. Rounds 1–9: SubBytes, ShiftRows, MixColumns, AddRoundKey.
3. Round 10: SubBytes, ShiftRows, AddRoundKey (no MixColumns).

The repository separates encryption and decryption RTL into `RTL_ENCRYPTION/` and `RTL_DECRYPTION/`.

## Vitis HLS integration

`VITIS_ENCRYPTION/` and `VITIS_DECRYPTION/` contain wrapper and black-box integration sources. Their folder-level READMEs describe the intended flow to generate AXI4-Lite interfaces and package the RTL as IP for Vivado.

## Board-level integration

The broader project setup uses a PYNQ-Z2 board. The runtime software, generated Vivado block design, exported `.bit`/`.hwh` files, and laptop-side Streamlit application were not included in the repository ZIP reviewed for this update. Add those exact final artifacts and their verified setup steps when ready; do not substitute generated or placeholder files.
