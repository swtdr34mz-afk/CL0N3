# HANDOFF – more sampler formats (12.12.2026)

## State
- Korg KMP/KSF: PR #3 from an outside contributor (giorgiocampera, his fork). Code reviewed: clean, no network/system
  calls, no workflow changes. Waiting for: his OK to MPL 2.0 (asked in the PR) and the owner's "Approve and run
  workflows". Auto-merge does not take fork PRs - merge by hand when green. Add [minor] to its release note on merge
  (new format -> 1.1.0). The branch `kmp-ksf-export` in this repo is an unused copy of his code.
- Bitwig multisample: PR #4. Button "Bitwig" in row 3 right; row 3 left is for the Korg button. Not yet tried in
  Bitwig itself.
- LICENSE: MPL 2.0 (as T0X1C, PUMP3, V0LT).

## Next (in this order)
1. Device picker instead of format buttons: "Load it on: Kronos / Deluge / MPC / Bitwig / Ableton ..." - sets
   format, rate, mono/stereo, length limits, and shows where the files go on the USB stick / SD card.
   Wait until #3 is merged (its button layout).
2. Synthstrom Deluge (XML sound, sampleRanges; samples under SAMPLES/<name>/).
3. 1010music blackbox/bitbox (preset.xml, multisample cell).
4. Waldorf Quantum/Iridium (.qpat, binary).
5. Ableton Sampler (.adv, gzipped XML - needs a full device template; write our own, do not copy LGPL templates).
6. Logic Sampler (.exs, binary).
Reference for the file layouts: ConvertWithMoss (LGPL-3.0) - read to learn the format, write our own code.
Each new format needs someone with the device/DAW to try it before it is announced (ask on Discord).
Skip: Kontakt, Yamaha Montage/MODX, Roland Fantom (closed formats).
