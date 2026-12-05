# Verification Notes

## AES-128 known-answer vector

The repository's top-level README records this AES-128 encryption vector:

- Plaintext: `00112233445566778899AABBCCDDEEFF`
- Key: `000102030405060708090A0B0C0D0E0F`
- Expected ciphertext: `69C4E0D86A7B0430D8CDB78070B4C55A`

## Reproducing verification

1. Open the encryption RTL testbench in `RTL_ENCRYPTION/tb_aes_encryption_top.v`.
2. Add the required encryption RTL source files to a Vivado simulation project.
3. Run behavioral simulation.
4. Compare the resulting 128-bit ciphertext with the expected value above.

The decryption folder README describes a corresponding inverse-operation check. Confirm the exact testbench stimulus and output in your local simulator before reporting a PASS in a formal project report.

## Reporting results

Only publish measured latency, throughput, clock frequency, timing slack, power, and resource utilization when supported by actual simulation, synthesis, implementation, or on-board measurement reports. Record the measurement boundary and test conditions alongside each value.
