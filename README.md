# T40034-12 MEMS VOX GATE — Rev B vs Rev C review (THAT4316 → THAT4315)

Date: 2026-12-03 / 04
Inputs: t40034-12_rev_b.pdf, t40034-12_rev_c.pdf, THAT_4315/4316 datasheets,
PADS netlists T40034-12_REV_B.txt and T40034-12_REV_C-1.txt.

## 1. Changes rev B → rev C (schematic + netlist confirmed)
- U1, U2: THAT4316 → THAT4315 (same QSOP-16 pinout; all signal pins on same nets).
- U15 (OPA2314) added: U15A pin3 ← U2.7 (FILT), pins1/2 → BIAS1 (U2.6);
  U15B pin5 ← U1.7, pins 6/7 → BIAS2 (U1.6); pin8 = 5V, pin4 = GND_SIGNAL.
  Replicates the 4316's internal Vref buffer (4315 Vref is unbuffered).
- Rail split: analog/op-amp/THAT VCC moved 3V3 → 5V. 3V3 remains only on
  U6 output, D6.A, R2/R29, C102/C105, BTP6 (MEMS array power).
- D16: BAT48 → 0 Ω (RES0402). 5V net is now +5VRES directly (not LP2985 output).
- R89 340k → 510k, R105 221k → 360k (comparator network rescaled for 5 V).
- Netlist diff after normalising the rail merge: no other connectivity changes.
- Doc issue: rev C title block still reads REV B, no rev C row in revision table.

## 2. THAT4315 vs THAT4316 audio performance (mic level → output)
| Parameter | 4315 | 4316 |
|---|---|---|
| VCA noise, 0 dB gain | −98 dBV typ | −95 dBV typ |
| Noise vs gain | ~5 dB/10 dB near 0 dB | ~1:1 with gain |
| Compander dynamic range | 120 dB unweighted | 115 dB A-wt |
| THD 1 kHz 0 dB | 0.07 % | 0.03 % |
| Max signal current @5 V | 500 µA pk | 1600 µA pk |
| Gain constant | 6.0 mV/dB | 6.1 mV/dB |
| RMS 0 dB ref current | 7.5 µA | 7.2 µA |
| Time constant | 3467·CT | 3611·CT |
| Supply | 4.5–16 V | 2.7–5.5 V |
| Signal path | non-inverting | inverting |
| Control port Z | high | 500 Ω |
| Vref | unbuffered 20k/20k | buffered 48k/48k |

Conclusion: VCA, RMS detectors and comparator behave the same within tolerance.
Rev C is ~3 dB noisier at 0 dB gain, lower THD, more headroom. Two cascaded
non-inverting 4315 VCAs give same net polarity as two inverting 4316s.
RMS 0 dB shift (−0.36 dB) is common-mode and cancels at the comparator.
Time constant 4 % faster with same 22 µF (inside tolerance). Q1 drain (not gate)
is on comparator + input; power-on mute path unchanged.

## 3. Recommended component changes
Comparator network: R89 (to rail), R105 (to R24/R38 divider) AND R16 (to
comparator output) all inject offsets proportional to the rail and must scale
together by V_rail/3.3. Rev C left R16 at 221k, which widens hysteresis from
~5 mV to ~65 mV and skews thresholds.

Threshold model (V_voice − V_noise re Vref; comparator out low / out high):
| Build | Thresholds |
|---|---|
| Rev B 340k/221k/221k @ 3.3 V | −37.6 / −42.4 mV |
| Rev C as-is 510k/360k/221k @ 5.0 V | −5.4 / −74.8 mV |
| 510k/340k/340k @ 5.0 V | −37.6 / −43.0 mV |
| 487k/316k/316k @ 4.75 V | −37.4 / −42.9 mV |
| 499k/324k/324k @ 4.80 V | −36.9 / −42.3 mV |
| 499k/324k/324k @ 4.85 V | −37.3 / −42.7 mV |
| 499k/330k/330k @ 4.8–4.85 V | −36.9 / −42.2 mV |

Recommendation for measured rail 4.75–4.9 V: R89 = 499k, R105 = 324k (or 330k),
R16 = 324k (or 330k). C15 note: C15 ‖ R16 ‖ D5 sit across U5B (− input to output). Main filter
corner is set by C15 against R19‖R16‖R89 ≈ 7.3k → ~0.73 ms, unchanged by R16.
D5 gives fast gate-ON; gate-OFF (release) is R16·C15: 221k·0.1µ = 22 ms (rev B)
→ 324k·0.1µ = 32 ms. Optional C15 → 0.068 µF restores 22 ms. Detector
attack/release remains the 22 µF CT caps (~76 ms) in both revs.

Not recommended / not needed: C21/C23 (decoupling only), C14/C31 (21.1 µF
exact match, inside tolerance), R13/R87 (4.75k would restore 0 dB level match,
but shift cancels differentially — adjust TP23/BTP15 test limits only).

## 4. Bench check
Verify noise/ripple on the 5V rail: with D16 = 0 Ω the analog section runs
directly from +5VRES rather than a regulated rail — this is the largest
behavioural difference vs rev B and is independent of the 4315 swap.
