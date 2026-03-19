# PDSCH DMRS Position 0 (pos0) Support Analysis — NVIDIA Aerial L1

## Terminology Clarification

In 3GPP, there are two different "position" concepts for PDSCH DMRS:

1. **`dmrs-TypeA-Position`** (RRC IE): Can be `pos2` or `pos3`, meaning the first DMRS
   symbol is at OFDM symbol 2 or 3. There is no `pos0` — symbol 0 is never valid for
   PDSCH typeA mapping per TS 38.211 sec 7.4.1.1.2.

2. **`pdsch-DMRS-AdditionalPosition`** (RRC IE): Can be `pos0`, `pos1`, `pos2`, or `pos3`,
   meaning 0, 1, 2, or 3 additional DMRS symbols beyond the first. `pos0` = single DMRS
   symbol only (no additional positions).

## 1. FAPI Interface — `dl_dmrs_sym_pos` Field

The PDSCH PDU structure is defined in:
- `cuPHY-CP/scfl2adapter/lib/scf_5g_fapi/scf_5g_fapi.h` (struct `scf_fapi_pdsch_pdu_end_t`)

Key field:
```c
uint16_t dl_dmrs_sym_pos;  // DMRS symbol position bitmap (14 LSBs, one per OFDM symbol)
```

The L2 computes DMRS symbol positions per 3GPP tables and encodes them as a bitmask.
The L1 does NOT interpret `dmrs-TypeA-Position` or `pdsch-DMRS-AdditionalPosition` — it
only receives the resulting bitmask.

## 2. Validation Rules in Aerial L1

### FAPI Adapter Validation (`scf_5g_fapi_dl_validate.cpp:464-479`)

| Check                | Condition                                    | Result     |
|----------------------|----------------------------------------------|------------|
| Non-zero             | `dl_dmrs_sym_pos == 0`                       | REJECT     |
| Fits in 14 symbols   | `dl_dmrs_sym_pos > ((1 << 14) - 1)`         | REJECT     |

### cuPHY Runtime Check (`cuPHY/src/cuphy/utils.cuh:264`)

```c
if (first_set_DMRS_bit < pdsch_start_sym)  // REJECT
```
The first DMRS symbol must be >= PDSCH start symbol.

### No minimum DMRS count beyond 1

The kernel uses `__builtin_popcount(dmrs_bitmask)` to count DMRS symbols and processes
them generically. A single DMRS symbol is valid.

## 3. Single DMRS (additionalPosition=pos0) — SUPPORTED

For typeA, single-symbol DMRS at the first position:

- `dmrs-TypeA-Position = pos2` → `dl_dmrs_sym_pos = 0x0004` (bit 2)
- `dmrs-TypeA-Position = pos3` → `dl_dmrs_sym_pos = 0x0008` (bit 3)

The cuPHY PDSCH DMRS kernel (`pdsch_dmrs.cu:119-148`) iterates through the bitmask
and classifies each symbol as data or DMRS. No minimum beyond 1 is enforced.

## 4. Known Limitations

| Limitation                        | Detail                                                        | Source File                          |
|-----------------------------------|---------------------------------------------------------------|--------------------------------------|
| CDM groups without data = 3       | Not supported for Type I DMRS (only 1 or 2)                  | `scf_5g_fapi_dl_validate.cpp:504`   |
| DMRS at OFDM symbol 0             | Not valid per 3GPP for typeA; L1 enforces DMRS >= start_sym  | `utils.cuh:264`                      |
| PUSCH dmrsMaxLen > 1              | Marked TODO for advanced channel estimation                   | `pusch_utils.hpp:441`                |

## 5. Conclusion

**Aerial L1 fully supports PDSCH DMRS with `pdsch-DMRS-AdditionalPosition = pos0`**
(single DMRS symbol, no additional positions). The FAPI `dl_dmrs_sym_pos` bitmask is the
sole interface — the L2 computes symbol positions and the L1 processes whatever valid
bitmask it receives. No workaround is needed.
