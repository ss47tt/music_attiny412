# music_attiny412

Polyphonic music player on an ATtiny412, an 8-pin microcontroller with 4 KB of flash and 256 bytes of RAM. Each song is a standalone Arduino sketch converted from a MIDI file. The repo also includes a round 50 mm USB-C powered PCB with a speaker and four LEDs.

<img src="pcb/Monochrome%20Treble%20Clef%20Emblem.png" alt="Treble clef emblem" width="200">

## Songs

The chip holds one song at a time. Each folder contains the sketch, and the `.mid` file of the same name in the repo root is its source.

| Sketch | Voices | Flash (of 4096 bytes) |
| --- | ---: | ---: |
| `believer` | 4 | 2102 |
| `dang_ai_zai_kao_jin` | 3 | 3164 |
| `dao_xiang` | 7 | 2528 |
| `duan_dian` | 6 | 2940 |
| `ge_qian` | 7 | 2466 |
| `gu_dan_xin_shi` | 5 | 2734 |
| `guang_nian_zhi_wai` | 5 | 3846 |
| `jia_yi_bing_ding` | 4 | 2578 |
| `ju_hao` | 4 | 2370 |
| `long` | 5 | 2544 |
| `mu_se_hui_xiang` | 4 | 2268 |
| `ni_gei_wo_ting_hao` | 7 | 4006 |
| `ni_zen_me_she_de_wo_nan_guo` | 10 | 3020 |
| `shi_ni` | 5 | 2762 |
| `someone_you_loved` | 6 | 2620 |
| `take_me_home_country_roads` | 8 | 2538 |
| `ti_mian` | 4 | 2248 |
| `trouble_is_a_friend` | 4 | 2178 |
| `wei_yi` | 6 | 3172 |
| `wo_de_ge_sheng_li` | 4 | 3146 |
| `wo_huai_nian_de` | 6 | 3590 |
| `wo_zou_hou` | 6 | 2892 |
| `yu_ai` | 5 | 3662 |
| `zuo_wei` | 4 | 2322 |

Sizes are from megaTinyCore 2.6.11 at 20 MHz with default options.

## Build and upload

You need the Arduino IDE, [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore), and a UPDI programmer.

1. Install megaTinyCore, following its installation guide.
2. Open a song's `.ino` file.
3. In the **Tools** menu, set:
   - **Board**: ATtiny412/402/212/202
   - **Chip**: ATtiny412
   - **Clock**: 20 MHz internal or 16 MHz internal
   - **millis()/micros() Timer**: the default (TCD0) or Disabled; not TCA0 or TCB0, which the player uses
   - **Programmer**: your UPDI programmer
4. Connect the programmer to the board's UPDI header (+5V, UPDI, GND).
5. Choose **Sketch > Upload Using Programmer**.

The UPDI header's +5V pin connects directly to the chip's supply. Don't power the board from USB and the programmer at the same time.

To compile from the command line:

```sh
arduino-cli compile -b megaTinyCore:megaavr:atxy2:chip=412,clock=20internal believer
```

### Options

Set these near the top of each sketch:

- `VOLUME`: loudness. The valid range varies by song and is given in the comment beside it.
- `REPEAT_SONG`: `1` loops forever, `0` plays once.

## Hardware

### Circuit

| Part | Connection |
| --- | --- |
| ATtiny412 | Pin 1 to +5V, pin 8 to GND, audio out on PA3 (pin 7, Arduino pin 4), UPDI on pin 6 |
| R3 | PA3 to the 2N2222 base |
| 2N2222 | Emitter to GND, collector drives the speaker and LEDs |
| Speaker (8 ohm) | +5V to collector |
| Diode D | Flyback diode across the speaker, cathode to +5V |
| LED1 to LED4, R5 | LEDs in parallel from +5V through the shared resistor R5 to the collector, so they light with the audio signal |
| R4 | In series with the UPDI line |
| R1, R2 | USB-C CC1 and CC2 to GND |
| Cap | +5V to GND |
| Switch | USB 5V to the board's +5V |

The BOM does not list component values. The sketches specify 1 kΩ for R3, and USB-C power sinks use 5.1 kΩ for R1 and R2. Choose R4, R5 and the capacitor to suit your parts.

On a breadboard, you can instead connect a passive piezo between PA3 and GND. Don't connect a 4 or 8 ohm speaker directly to the pin.

### PCB files

The `pcb/` folder contains the EasyEDA Pro exports:

- `Gerber_PCB1_2026-12-28.zip`: fabrication files
- `BOM_Board1_PCB1_2026-12-28.xlsx`: bill of materials
- `PickAndPlace_PCB1_2026_12_28.xlsx`: component positions
- `Monochrome Treble Clef Emblem.png`: emblem artwork

## How it works

- **Output:** TCA0 runs a fast 8-bit PWM on PA3 that acts as a DAC.
- **Mixing:** TCB0 interrupts about 31,250 times a second. Each interrupt advances the square-wave voices and sums them into the PWM duty cycle.
- **Envelope:** each note fades as it plays.
- **Song data:** notes are stored in flash in a compact format tailored to each song. `believer`, for example, stores each distinct bar once and plays the bars from an order table.

## Copyright

The songs belong to their respective copyright holders.
