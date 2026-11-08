# Flatline+: test procedure (v1.0 board)

The order: power, VB, the audio path DC, then the side chain and the LED string, then compression. Each step only needs the ones before it. Numbers come from the schematic; treat them as ±10 %.

**Tools:**
- DMM;
- scope: AC for audio, DC for the side chain;
- 100 Ω for current-limited power;
- a test signal: a sine at ~500 Hz–1 kHz with adjustable level (50 mV to 1 V p-p), or a guitar.

**How it works, in one line:** U1B's gain = 1 + (R7 220k ∥ LDR) / (R6 10k + SUSTAIN). U2 amplifies WET ×9.4 across the bridge. Once that exceeds the LED string's ~4 V, the LEDs light, the LDR drops and the gain falls.

**Pin reminders:**
- **U1 OPA2134, U2 TL072:** pin 8 = V+, pin 4 = GND.
  - A half: out pin 1, − pin 2, + pin 3.
  - B half: + pin 5, − pin 6, out pin 7.
- **U1A:** input buffer, out = **DRY**.
- **U1B:** gain cell, out = **WET**.
- **U2A:** −4.7×, out = **SC_N**.
- **U2B:** inverter, out = **SC_P**.
- **U3 vactrol:** pins 1 / 2 = LED (anode / cathode), pins 3 / 4 = LDR.
- **J1 header:** 1 IN, 2 LED_K, 3 GND, 4 OUT.
- **Pads:** J2 9V, J3 GND, J4 IN GND, J5 OUT GND.
- **LED string:** BR_P (C8 +) → D6 GR LED → U3 LED → **RV2** → BR_N (C8 −).

## 1. Visual

Check:
- U1 / U2 pin 1 against the silkscreen;
- D1 SS14 and the four B5819W bridge diodes (bands);
- C8 / C9 polarity (+ to BR_P);
- the GR LED (D6) and ON LED (D7) polarity;
- the vactrol's orientation (LED pins 1 / 2 vs LDR pins 3 / 4);
- solder bridges on the SOICs.

## 2. Resistance, unpowered

- **+9V (D1 cathode) to GND:** tens of kΩ (the 10k / 10k VB divider is ~20k, plus the chips). Under ~1 kΩ is a short.
- **VB (C4 +) to GND:** ~5–10k (R2 10k, in parallel with R1 and the rail), rising as C4 charges.
- **RV2 trim:** with no power, measure pin 1 to pin 2 (= the resistance in the LED string). **Start at ~500 Ω.** That's the middle of the original 1k trim's range; yours is a 2k, so that's about a quarter turn.

## 3. Current-limited power

9 V through **100 Ω** into J2. Measure the drop across the 100 Ω:

| Drop | Current | Meaning |
|---|---|---|
| **~1.1–1.5 V** | **11–15 mA** | normal at idle: OPA2134 (~8 mA), TL072 (~2.5 mA), ON LED (~1.4 mA, if the footswitch is on) |
| rises with a loud signal | +a few mA | normal: the LED string draws current while compressing |
| > 3 V | > 30 mA | something is wrong: a chip backwards, a short. Power off |

## 4. LEDs

- **ON LED (D7):** +9V → R15 4k7 → D7 → J1 pin 2. Clip pin 2 to pin 3 (or use the footswitch): ~1.4 mA.
- **GR LED (D6):** **off at idle.** It lights only with signal (step 7). Lit with no signal means the LED string has a DC path: check the bridge diodes and U2's outputs (step 6).

## 5. Supply, VB and the audio path DC

| Point | Expect (9 V, no 100 Ω) |
|---|---|
| +9V: U1 pin 8, U2 pin 8 | **~8.7 V** (9 V minus the SS14's ~0.3 V) |
| **VB: C4 +, U2 pins 3 / 5** | **~4.35 V** (half the rail) |
| U1 pin 3 (input, via R4 1M) | VB |
| U1 pins 1 / 2 / 5 (**DRY**) | VB |
| U1 pins 6 (**LDR_A**) / 7 (**WET**) | VB. The gain cell has DC gain = 1, because SUSTAIN's leg goes to VB with no DC path |
| OUT (J1 pin 4), BLEND wiper | **0 V** (C12 / C13 block DC; R13 / R14 1M hold the pot at GND) |

## 6. Side chain DC (U2)

| Point | Expect at idle |
|---|---|
| U2 pins 1 (**SC_N**), 2, 6, 7 (**SC_P**) | **VB** |
| C8 + to C8 − (**BR_P – BR_N**) | **~0 V**: the string is off at idle |
| Bridge junctions (R12 pad 2, U2 pin 1) | ~VB |

U2 pin 1 or 7 near a rail means an inverter has lost its feedback: check R9 47k / R8 10k / C7 220p (U2A) or R10 / R11 10k (U2B).

## 7. Compression (scope)

**Settings:**
- BLEND full **wet** (pin 3 end), VOLUME centre, SUSTAIN minimum;
- RELEASE FAST, TIGHT off (switch closed = off);
- footswitch on.

Feed a 1 kHz sine at **50 mV p-p**. Scope CH1 on DRY (U1 pin 1), CH2 on WET (U1 pin 7), both on AC.

| Point | Small signal (no compression) |
|---|---|
| DRY | = the input |
| WET | **DRY × (1 + 220k / (10k + SUSTAIN))**: ×3 at SUSTAIN min (100k), ×23 at max |
| SC_N (U2 pin 1) | WET × 4.7, inverted |
| SC_P (U2 pin 7) | WET × 4.7, in phase (the opposite of SC_N) |

**Now raise the input level slowly** (or turn SUSTAIN up):
- **WET stops rising at about 0.4–0.5 V peak** (~1 V p-p). Above that, more input gives almost no more output. That's the compression.
- **The GR LED lights** and gets brighter as you push harder.
- **BR_P – BR_N** (DMM DC across C8) sits at **~3.6–4.2 V** while compressing: the GR LED (~1.8 V) + the vactrol LED (~1.8 V) + the drop across RV2.
- **String current = the voltage across RV2 ÷ its resistance:** a few mA. Bright GR LED = hard compression.

**Release:** stop the signal. The GR LED goes out at once, but WET recovers over tens to hundreds of ms (the LDR's slow decay). SLOW (C9 added) holds the string on longer after loud peaks.

**TIGHT:** with TIGHT on, a 100 Hz sine compresses much less than a 1 kHz one. The side chain then has a ~160 Hz high-pass (C14 100n / R8 10k), so bass doesn't pump the compressor.

## 8. Setting RV2 (the 2k trim)

RV2 is in series with the LED string. **Less resistance = more current = harder, faster compression. More = gentler.** The 2k covers the original 1k's range in the first half of its turn; the second half is new ground (lighter compression, slower release). It won't hurt anything at either end: R12 330 Ω limits the current at 0 Ω.

1. Start at **~500 Ω** (step 2).
2. Guitar, BLEND full wet, SUSTAIN at 12 o'clock, RELEASE FAST.
3. **Too much squash or pumping** even at low SUSTAIN: turn RV2 up (more Ω).
4. **The GR LED barely lights** with hard picking, and little compression: turn RV2 down.
5. Aim for: the GR LED flickers on picking at SUSTAIN ~9 o'clock and glows steadily on held chords at ~3 o'clock.
6. Note the final value (power off, measure pin 1 to pin 2) in the results.

## 9. Listening, with guitar

| Control | Expect |
|---|---|
| **SUSTAIN** | min = light levelling (×3); max = long sustain and squash (×23), more hiss. The OPA2134 keeps the hiss down |
| **BLEND** | dry ↔ compressed. The centre = parallel compression: the pick attack comes through over the sustained body. Both paths are in phase, so there's no thin or hollow spot in the middle |
| **VOLUME** | output level. Match it to bypass with BLEND full wet |
| **RELEASE** | FAST = stock Flatline; SLOW = smoother, less "breathing" on chords |
| **TIGHT** | on = the low E and palm-mutes stop pumping the level |
| **GR LED** | follows the compression |

**Listen for:**
- **Pumping or breathing** on chords: TIGHT on, RELEASE SLOW, or more RV2 Ω.
- **Distortion on hard attacks** at high SUSTAIN: the LDR's ~2.5 ms turn-on lets the first transient through. Normal for an optical compressor; less SUSTAIN or more BLEND dry.
- **Late compression** (only the hardest notes squash): R9 47k → 68k raises the side-chain gain (a Design Notes check).
- **Hiss** at full SUSTAIN: it's ×23 gain; compare with bypass at matched volume.
- **Bypass pop** (footswitch).
- **BLEND levels:** dry and wet about equal at matched VOLUME. If the wet side is much quieter at the centre, SUSTAIN needs to come up.

## 10. If something's wrong

| Symptom | Check |
|---|---|
| High current (step 3) | U1 / U2 orientation; SOIC bridges; C1 / C4 / C8 / C9 polarity |
| No sound at all | DRY (U1 pin 1); the input cap C5 / R4; BLEND and VOLUME wiring (OUT = RV4 wiper); J1 pin 4 |
| Dry only, no compression, GR LED never lights | U2 outputs (step 6); the bridge diodes; the GR LED or the vactrol LED in backwards; RV2 open or too high |
| GR LED lights but no compression | the LDR side: U3 pins 3 / 4 to LDR_A / WET; a DIY vactrol leaking light; RV2 too high |
| Always squashed, even quietly | RV2 near 0 Ω; the GR LED or vactrol LED lit at idle (step 4: a bridge diode shorted) |
| WET distorted before it compresses | U1B clipping at high SUSTAIN: check the rail (8.7 V) and VB (4.35 V) |
| RELEASE does nothing | SW1 wiring: C9 is switched in on SLOW; C9 polarity |
| TIGHT does nothing | SW2: closed shorts C14 (off); open = high-pass on |

## Results

| Date | Step | Result |
|---|---|---|
| | 1. Visual | |
| | 2. Resistance (+9V–GND / RV2 start) | |
| | 3. Current | |
| | 4. LEDs | |
| | 5. Supply / VB | |
| | 6. Side chain DC | |
| | 7. Compression: WET limit, BR_P–BR_N | |
| | 8. RV2 final value (2k trim fitted) | |
| | 9. Listening | |
