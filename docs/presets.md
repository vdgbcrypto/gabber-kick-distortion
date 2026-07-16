# Gabber Kick Distortion — Preset Reference

This effect is the **second half** of the gabber kick chain: the `Gabber Kick Generator`
produces the body, this plugin distorts it. The 20 gabber/hardcore presets that drive
BOTH plugins live in the generator repo:

- https://github.com/vdgbcrypto/gabber-kick-generator/blob/main/docs/gabber-presets.md
- https://github.com/vdgbcrypto/gabber-kick-generator/blob/main/docs/gabber-presets.json

Those rows include the Distortion parameters below (the Generator rows feed this plugin
upstream):

| Param | Range | Notes |
|---|---|---|
| `DRIVE` | 0 – 11 | Pre-EQ gain + asym `tanh` drive. 2–4 = clean-ish, 6–8 = classic, 9–11 = destroyed/terrorcore |
| `CROSSOVER` | 50 – 150 Hz | Sub/top split — keep sub clean, distort top |
| `SUB_MIX` | 0 – 1 | Clean sub return. ≈1.0 = sub-heavy, ≈0.25 = distortion-dominant |
| `OUT_GAIN` | −24 – 0 dB | Master volume (set negative to avoid clip on hot input) |
| `CLIP_MODE` | 0 = Hard, 1 = Soft | Hard = punchy/square (Rotterdam), Soft = round/controlled (modern) |

## Quick pairing examples (Generator → Distortion)

- **Rotterdam Stamp**: Generator (180/3/55/200/0/3/0.30) → DRIVE 6, CROSSOVER 90, SUB_MIX 0.60, OUT_GAIN −9, CLIP 0
- **DJ Promo Terror**: Generator (260/2/49/160/1/2/0.40) → DRIVE 10, CROSSOVER 100, SUB_MIX 0.35, OUT_GAIN −16, CLIP 0
- **Parisian Rumble** (deepest): Generator (130/5/43.7/320/0/2/0.12) → DRIVE 2, CROSSOVER 55, SUB_MIX 1.00, OUT_GAIN −3, CLIP 1

Full 20-row tables with every value are in the generator repo's `docs/gabber-presets.*`.
