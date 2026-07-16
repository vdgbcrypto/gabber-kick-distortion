# Gabber Kick Distortion

JUCE 8 / C++ VST3 **distortion effect** for hardcore / gabber kicks.

## What it does

Takes an incoming kick (or any signal), splits it with a **Linkwitz-Riley crossover** into a clean sub (< CROSSOVER) and a distorted top band, then sums them back for a punchy, distorted gabber character.

DSP chain:
1. **LR4 Crossover** (50–150 Hz) — clean sub vs. top split (phase-coherent summation).
2. **Top path:** pre-EQ peaking boost (Q=2.0) → asymmetric `tanh` waveshaper (drive ∝ DRIVE).
3. **Sub path:** clean low end returned at SUB_MIX.
4. **Master:** OUT_GAIN (dB→linear) → selectable clipper (Hard clip @ −0.1 dB / Soft tanh).
5. **VU meters** (input / output) — sample-rate-independent envelope followers.

## Parameters

| Param | Range | Default | Notes |
|---|---|---|---|
| `DRIVE` | 0.0 – 11.0 | 5.0 | Pre-EQ gain + waveshaper drive |
| `CROSSOVER` | 50.0 – 150.0 Hz | 90.0 | Sub/top split |
| `SUB_MIX` | 0.0 – 1.0 | 0.7 | Clean sub return amount |
| `OUT_GAIN` | −24.0 – 0.0 dB | −3.0 | Master volume |
| `CLIP_MODE` | 0 = Hard, 1 = Soft | 0 | Hard = punch, Soft = round |

## Build (Windows / MSVC)

```bat
:: Requires JUCE 8 at C:\JUCE and Visual Studio 2022+ (cl 14.x)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target GabberKickDistortion_VST3
```

Copy the resulting `.vst3` to your VST3 folder, e.g.:
`C:\Users\<user>\AppData\Local\Programs\Common\VST3`

## License

MIT — see [LICENSE](LICENSE).

## Acknowledgements

Built with the Hermes VST Architect protocol: real MSVC compile + `dsp_test` numerical verification.
