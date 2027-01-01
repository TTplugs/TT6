# TT6 · R1 for S2400

TT6 is a six-operator synth. FBavg selects either the previous sample or the average of the last two samples for operator 6 feedback.

[Build and installation](../README.md) · [Measurements R1](TT6-resultados.txt)

## Listening test

1. Start with Gain at −12 dB and monitor quietly. Set Algo to 10 (AdditiveAll), Lvl1 through Lvl5 to zero, Rat6 to 1, Lvl6 and Sust to 0.8 and OpMode to 0 (FM). Hold a note.
2. Raise Feedbk from zero to 0.5 and then 1. Toggle FBavg on page 8. Off uses the previous sample from operator 6. On averages the last two and usually softens the highs.
3. Repeat with OpMode 1 (Ring) and 2 (Fold). Some Ring settings hit the output ceiling even at −6 dB. Reduce Gain if necessary. Ring adds one to the amplitude modulation to retain the carrier.
4. Try chords and dense MIDI sequences. TT6 still has eight voices. It reads events directly from the LV2 block, preserving order and timing.

## Panel

| Page | A | B | C | D |
|---|---|---|---|---|
| 1 | Algo | Rat1 | Lvl1 | Dec1 |
| 2 | Rat2 | Lvl2 | Dec2 | Rat3 |
| 3 | Lvl3 | Dec3 | Rat4 | Lvl4 |
| 4 | Dec4 | Rat5 | Lvl5 | Dec5 |
| 5 | Rat6 | Lvl6 | Dec6 | Attack |
| 6 | Sust | Rel | Feedbk | OpMode |
| 7 | Cutoff | Reso | LFOrat | LFOdep |
| 8 | Drive | Gain | Vel | FBavg |

## Design and verification

Feedback runs independently per voice across all 16 algorithms and three modes. In Fan3, operators 2–6 are carriers and operator 1 modulates 2, 3 and 4. This corrects the earlier description while keeping the mix unchanged. The original 31 control indices remain intact. FBavg uses port 34 and defaults to off.

Two Linux ARM64 builds were identical. QEMU comparisons at 48 kHz used 4096 samples per channel of MIDI note 81 with Rat6 at 2, Lvl6 at 0.8 and Sust at 0.85. With Feedbk at zero, all 48 algorithm and mode combinations nulled exactly against the previous binary. At 0.5 and 1 all sounded different. With Feedbk at 1, enabling FBavg reduced the mean share of energy at or above 12 kHz from 51.5% to 41.6% in FM, 44.7% to 1.0% in Ring and 30.8% to 3.0% in Fold. These results apply to this patch. Ring peaked at 1 in both cases.

At 44.1 and 48 kHz, blocks contained 255, 256 or 257 events with note-on and note-off at the last position in successive blocks. Audio started one sample after note-on and every note died away. An instrumented copy covered allocation failure and retry.

Each ALGO row in the [measurement log](TT6-resultados.txt) lists mode, algorithm, Feedbk, peak and high-frequency energy fraction with single-sample feedback, then peak and fraction with FBavg on. Reference TT6.so SHA-256 `dc2204c3ce4be3cd582f7db1060b80bd7d57c8312615a1544acb733178860a64`.

Panel layout, sound and CPU use still need checking on the S2400.

Base revision [TTplugs/TT6](https://github.com/TTplugs/TT6/tree/9d6c8c880eeadd8e8af432bf0ea4228f316c9df8).
