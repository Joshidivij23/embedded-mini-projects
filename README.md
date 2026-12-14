# Embedded Mini Projects: a dual-axis solar tracker and a GSM motion alarm

Two small Arduino Uno projects, one sketch each, built to practise reading sensors, driving actuators and talking to an
external module with AT commands.

**2** projects · **Arduino Uno** (AVR) · **0** external libraries (only `Servo` and `SoftwareSerial`, which ship with the
Arduino IDE)

**Status: hobby/coursework builds, tested by hand on real hardware.** No automated tests.

| Project | Folder | What it does |
|---|---|---|
| Dual-axis solar tracker | [`solar-tracker/`](solar-tracker/) | Turns a panel toward the brightest light using 4 LDRs and 2 servos |
| GSM home security alarm | [`gsm-home-security/`](gsm-home-security/) | Sends an SMS and rings a phone when a PIR sensor sees motion |

## 1. Dual-axis solar tracker

### How it works

Four LDRs sit in a 2 × 2 grid (top-left, top-right, bottom-left, bottom-right). Every loop the sketch averages each side
and nudges a servo **one degree** toward the brighter side:

- top average vs bottom average → vertical servo
- left average vs right average → horizontal servo

This is a **bang-bang (on/off) step controller**, not PID: each servo moves a fixed 1° in one direction or the other,
with no proportional, integral or derivative term. It is simple and gets there, but it moves slowly (at most about
1° every 60–70 ms from the delays in the loop) and can twitch back and forth around the target because there is no
dead band. Both servos are clamped to software limits of 20°–160° and start at 20°.

### Wiring (from the pin numbers in the sketch)

```mermaid
flowchart LR
  subgraph LDR["4 LDRs, each in a voltage divider"]
    TL["Top-left"]
    TR["Top-right"]
    BL["Bottom-left"]
    BR["Bottom-right"]
  end
  TL -->|A2| UNO["Arduino Uno"]
  TR -->|A1| UNO
  BL -->|A3| UNO
  BR -->|A0| UNO
  UNO -->|D9 PWM| SV["Vertical servo"]
  UNO -->|D10 PWM| SH["Horizontal servo"]
```

The fixed resistor values in the dividers aren't recorded in the code. Power the servos from a separate 5 V supply with a
shared ground if they brown out the Uno.

## 2. GSM home security alarm

### How it works

- The PIR sensor output is read with `analogRead()` on A1. A reading over 250 counts as motion.
- On motion the sketch turns on the LED on D4, sends an SMS ("movement Detected..!") with AT commands, then dials the
  number, keeps the call up for about 50 seconds and hangs up.
- The GSM module talks over `SoftwareSerial` on D7/D8, so the USB serial port stays free for debug output.

### Wiring (from the pin numbers in the sketch)

```mermaid
flowchart LR
  PIR["PIR sensor OUT"] -->|A1| UNO["Arduino Uno"]
  UNO -->|D4| LED["Alert LED"]
  GSM["GSM module<br/>SIM800/SIM900-style"] -->|"module TX → D7 (RX)"| UNO
  UNO -->|"D8 (TX) → module RX"| GSM
```

**Before flashing:** the phone number is a placeholder (`+YYxxxxxxxxxx`) in two places, the SMS (`AT+CMGS`) and the call
(`ATD`). Put your own number in both.

## Build

Open a sketch in the Arduino IDE, set **Tools → Board → Arduino Uno**, and upload. The sketches use AVR-specific code
(`SoftwareSerial` pins, analog pin numbering), so they are not meant for ESP32 or other boards.

## Known limitations

- **Solar tracker:** 1° bang-bang steps, so it is slow and can jitter at the target (a dead band or a proportional step
  would fix both). No position is saved across resets.
- **GSM alarm:** no cooldown beyond the roughly one minute the SMS and call take, so continuous motion sends a new SMS and call
  about once a minute. The module's replies are printed but not checked, so a failed SMS isn't detected.
- Neither project has automated tests; both were checked on real hardware.

## Background

Built as personal/coursework exercises in sensor integration, simple closed-loop control and AT-command communication.
The sketches are my own. In 2026 I tidied this repo with help from an AI assistant (Claude): this README, the folder
rename from `solar-tracking-pid` (the old name wrongly said PID), and making the servos start inside their soft limits.

## License

[MIT](LICENSE)
