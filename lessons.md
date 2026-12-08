# Lessons Learned & Known Workarounds

## Voci registrate

### [2026-12-08] Verify bit_length on 256-bit primes (Linux)
- **Autore**: Bob Linux
- **Area**: math
- **Sintomo**: Leading zero bits lower effective bit_length
- **Causa radice**: Unmasked randbits
- **Soluzione / Workaround**: Set MSB with (1 << (bits - 1)) | 1
