# TT6 · LV2 for S2400

Six-operator synth with FM, ring modulation and wavefolding. FBavg selects either the previous sample or the average of the last two samples for operator 6 feedback.

[Panel and listening guide](docs/TT6.md) · [R1 measurements](docs/TT6-resultados.txt)

> Saved patches with nonzero Feedbk will sound different. Set Feedbk to zero to restore the previous behaviour.

## S2400 CPU1

**[Download TT6 for ARM64](https://github.com/TTplugs/TT6/releases/download/s2400-cpu1/TT6-S2400-CPU1-ARM64.zip)**

The FM engine reuses operator phase steps and skips unused modulation routes. Existing TT6 R1 presets and the TT6 Converter remain compatible.

The ARM64 builds matched the previous release bit for bit in the audio tests at 44.1 and 48 kHz under QEMU. Actual CPU savings depend on the project and have not been measured on the S2400 DSP card.

## Build and install

On ARM64 Linux, install GNU Make, GCC, G++, pkg-config and the LV2 development headers. Run the following command from a clean checkout.

```sh
make -j1 all
```

The `.lv2` folders are in the project root. Copy each complete plugin folder to the card’s plugin directory, including the `.so` library, `manifest.ttl` and the other `.ttl` file. Move previous versions outside the scan path to avoid duplicate URIs. Rescan the plugins and start at low volume.

## Verification

The R1 ARM64 builds were tested under QEMU at 44.1 and 48 kHz. See the listening guides for settings and measurements. The panel, sound and CPU load still need checking on a physical S2400.

## Algorithm list

```
00 Stack         op1 -> op2 -> op3 -> op4 -> op5 -> op6 (carrier)
01 DoubleStack   op1->op2->op3 (c)  +  op4->op5->op6 (c)
02 Triple2       (op1->op2 c) + (op3->op4 c) + (op5->op6 c)
03 YStack        (op1,op2) -> op3 -> op4 -> op5 -> op6 (c)
04 Branch        op1 -> {op2,op3,op4} all carriers, op5->op6 (c)
05 Fan3          op1 -> {op2,op3,op4}, ops 2..5 carriers
06 Diamond       (op1,op2)->op3, (op3,op4)->op5, ops 5,6 carriers
07 Pair3         (op1->op2 c) + (op3->op4 c) + op5 c + op6 c
08 PyramidA      op1 -> {op2,op3}, (op2,op3)->op4 -> op5 -> op6 (c)
09 PyramidB      op1->op3, op2->op4, (op3,op4)->op5 -> op6 (c)
10 AdditiveAll   6 carriers, no FM
11 OneMod5       op1 modulates ops 2..6 (all carriers)
12 TwoMod4       (op1,op2) modulate ops 3..6 (all carriers)
13 Bell          op1->op2 -> op3 c, op4->op5 c, op6 c
14 EPiano        (op1,op2)->op3 c, (op4,op5)->op6 c
15 Drone         6 carriers, op5 -> op6 (subtle)
```

## Starter patches

A few combinations that work well as starting points:

- **Plucked Tine**: ALGO=07, OP1 ratio=1.0 level=0.9 decay=1500,
  OP3 ratio=14.0 level=0.5 decay=300, OP_MODE=FM, SUSTAIN=0,
  FILTER_Cutoff=12000.

- **Bell**: ALGO=13, OP2 ratio=3.5 level=0.8 decay=2000,
  OP5 ratio=7.0 level=0.7 decay=1500, OP_MODE=FM, SUSTAIN=0,
  FILTER_Cutoff=18000.

- **Warm Pad**: ALGO=10 (additive), all OP levels 0.3-0.6, all decays >5000,
  SUSTAIN=0.7, ATTACK=400, RELEASE=1500, LFO_Rate=0.5, LFO_Depth=0.2.

- **Metallic Lead**: ALGO=11, OP1 ratio=4.99 level=0.6 decay=8000,
  OP_MODE=RingMod, FEEDBACK=0.3, FILTER_Cutoff=8000, FILTER_Res=0.4.

- **Wavefolded Bass**: ALGO=04, OP1 ratio=1.0 level=1.0 decay=8000,
  OP_MODE=WaveFold, OP2-OP4 ratios 0.5/1.0/1.5 levels 0.7/0.5/0.3,
  DRIVE=0.3, FILTER_Cutoff=2000.

## DX7 to TT6 converter

The converter has been moved to the standalone repository: https://github.com/TTplugs/TT6_Converter.

## License

GPL-2.0-only. See `LICENSE`.

[Previous README](https://github.com/TTplugs/TT6/blob/9d6c8c880eeadd8e8af432bf0ea4228f316c9df8/README.md)
