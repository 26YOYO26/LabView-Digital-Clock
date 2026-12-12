<div align="center">

# ⏱️ Digital Clock & Stopwatch

### Built from raw logic gates in NI LabVIEW. No ready-made counters. No ready-made decoders.

![LabVIEW](https://img.shields.io/badge/NI-LabVIEW-FFDB00?style=for-the-badge&logo=ni&logoColor=black)
![Design](https://img.shields.io/badge/Design-Gate--Level-111111?style=for-the-badge)
![Display](https://img.shields.io/badge/Display-6%20x%207--Segment%20(TDM)-C0392B?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-4%20Engineers-2E86C1?style=for-the-badge)

*Digital Logic Design · Faculty of Engineering, Alexandria University*

</div>

---

## 📌 What is this?

A **digital clock** and a **stopwatch** in one system. Every block is made of `AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR` and Feedback Nodes. The 7-segment decoder uses **NOR gates only**.

| Mode | What it does |
|---|---|
| 🕒 **Clock** | `HH:MM:SS` on 6 digits. **12 h** (12 → 01, with AM/PM) or **24 h** (23 → 00). |
| ⏱️ **Stopwatch** | Counts up from `00:00:00`. **Start/Stop** (gated clock), **Reset** (asynchronous clear), **Lap/Freeze** (display holds, internal count keeps running). |
| ✨ **Display** | **Time-Division Multiplexing**: one decoder drives 6 digits. **Leading-zero suppression**: `09:05:03` shows as `9:05:03`. |

---

## 🧠 How the signals flow

```mermaid
flowchart LR
    CG["Clock_Gen<br/>1 Hz + scan clock"]:::m1
    TC["Time_Cascade<br/>6 counters"]:::m2
    PIPO["PIPO_Register x6<br/>Lap / Freeze"]:::m2
    SC["Mod6_Counter<br/>scan counter"]:::m1
    MUX["MUX_8to1 x4<br/>one per BCD bit"]:::m4
    DEC["Decoder_3to8<br/>digit enable"]:::m3
    SEG["BCD_to_7Seg_NOR<br/>NOR only + TDS/NDS"]:::m3
    DP["Display_Panel<br/>6 x 7-segment"]:::m3

    CG -- "Time_CLK (gated by RUN)" --> TC
    CG -- "Scan_CLK (never gated)" --> SC
    TC -- "20 data lines" --> PIPO
    PIPO -- "D0..D5" --> MUX
    SC -- "S2 S1 S0" --> MUX
    SC -- "A2 A1 A0" --> DEC
    MUX -- "D C B A" --> SEG
    SEG -- "a..g" --> DP
    DEC -- "enables" --> DP

    classDef m1 fill:#D6EAF8,stroke:#1B4F72,color:#000;
    classDef m2 fill:#D5F5E3,stroke:#196F3D,color:#000;
    classDef m3 fill:#FADBD8,stroke:#922B21,color:#000;
    classDef m4 fill:#FCF3CF,stroke:#9A7D0A,color:#000;
```

🟦 Abozhw · 🟩 Nour · 🟥 Soliman · 🟨 Abdallatif

**Refresh math:** `f_digit = f_scan / 6`. With `f_scan ≥ 360 Hz`, every digit is refreshed at 60 Hz or more, so the eye sees all 6 digits lit at once.

---

## 👥 Team & ownership

> **One owner per VI. One branch per member.**

| | Member | Branch | SubVIs | Report Section |
|---|---|---|---|---|
| 🟦 | **Yusuf Abozhw** | `member1-counters` | `JK_FF.vi` · `Mod10_Counter.vi` · `Mod6_Counter.vi` · `Clock_Gen.vi` | **Section 2:** Flip-Flops, Counters & Clock Generation |
| 🟩 | **Nour Eldeen Mohamed** | `member2-control` | `Time_Cascade.vi` · `PIPO_Register.vi` | **Section 3:** Time Cascading, Control Logic & Lap Register |
| 🟥 | **Mohamed Soliman** | `member3-display` | `BCD_to_7Seg_NOR.vi` · `Decoder_3to8.vi` · `Display_Panel.vi` | **Section 4:** All-NOR 7-Segment Decoder & Display Panel |
| 🟨 | **Yusuf Abdallatif** | `member4-main` | `MUX_8to1.vi` (4 instances) · `Main_Clock_Stopwatch.vi` | **Sections 1 & 5:** System Overview, Multiplexing & Integration |

---

## 📐 Specifications

| Item | Specification |
|---|---|
| **Interface** | Boolean scalars. Connector panes are fixed in `SubVIs/PINOUT_GUIDE.md`. |
| **Hours rollover** | 12 h: `12 → 01` · 24 h: `23 → 00`. The terminal value is detected, and the new value is loaded on the next tick. |
| **Clocks** | `Clock_Gen.vi` gives a 1 Hz time clock (gated by `RUN`) and a scan clock (never gated). |
| **Scan counter** | Mod-6 (`Mod6_Counter.vi`), `f_scan ≥ 360 Hz` (6 × 60 Hz). |
| **Multiplexer** | `MUX_8to1.vi` × 4, one per BCD bit. `D0..D5` = digits, `D6`, `D7` tied to False, `EN` tied to True. |
| **Digit select** | `Decoder_3to8.vi`, 74LS138 style. `Y0..Y5` are active-low and inverted for the display enables. |
| **Zero suppression** | `TDS` input, `NDS` output on `BCD_to_7Seg_NOR.vi`. `TDS` is True only for the hours-tens digit. |
| **Lap / Freeze** | `PIPO_Register.vi` × 6 (one per digit). The `LAP` input holds the displayed value. |
| **Display** | `Display_Panel.vi` (Soliman), placed in `Main_Clock_Stopwatch.vi` (Abdallatif). Each digit holds its value while its enable is False. |
| **Version control** | One owner per VI, one branch per member, Abdallatif integrates on `main`. |
| **Order** | `JK_FF.vi` is pushed first. The other VIs depend on it. |

---

## 🗂️ Repository layout

```
Digital_Clock/
├── Digital_Clock.lvproj          # Project (compiled code separated from source)
├── Main_Clock_Stopwatch.vi       # Top level, owned by Abdallatif
├── SubVIs/
│   ├── PINOUT_GUIDE.md           # Fixed connector panes. Source of truth.
│   ├── JK_FF.vi                  # 🟦 Abozhw
│   ├── Mod10_Counter.vi          # 🟦
│   ├── Mod6_Counter.vi           # 🟦
│   ├── Clock_Gen.vi              # 🟦
│   ├── Time_Cascade.vi           # 🟩 Nour
│   ├── PIPO_Register.vi          # 🟩
│   ├── BCD_to_7Seg_NOR.vi        # 🟥 Soliman
│   ├── Decoder_3to8.vi           # 🟥
│   ├── Display_Panel.vi          # 🟥
│   └── MUX_8to1.vi               # 🟨 Abdallatif
└── Report/
    ├── REPORT.docx               # Final report (Sections 1 to 5)
    └── images/                   # Screenshots used in the report
```

---

## 🔒 Team rules (binding)

1. **Own VIs only.** Never edit a VI you do not own. LabVIEW files are binary and cannot be merged.
2. **Connector panes are frozen.** Follow `SubVIs/PINOUT_GUIDE.md` exactly. A change needs agreement from the whole team.
3. **Gate level only.** Use `AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`, Feedback Nodes and constants. No built-in counters, decoders, comparators or Select nodes. The only exception is the time base inside `Clock_Gen.vi`.
4. **No loops inside SubVIs.** No While Loop, `Wait` or `Stop`. The single loop lives in `Main_Clock_Stopwatch.vi`.
5. **Reentrant everywhere state is stored.** Any VI with a Feedback Node (`JK_FF`, `Mod10`, `Mod6`, `PIPO_Register`, `Time_Cascade`) must use *Reentrant execution → Preallocate clone for each instance*.
6. **Test before you push.** Run each VI in its own small test VI and save a screenshot in `Report/images/`.
7. **Push to your own branch only.** Abdallatif is the only one who merges into `main`.
8. **Report:** write your own section in `Report/REPORT.docx`, with your own screenshots, tables and equations.

---

## 🔁 Workflow

```
Day 1      Agree on PINOUT_GUIDE.md  →  everyone pushes empty stub VIs with the final connectors
Early      Abozhw pushes a working JK_FF.vi (everything else depends on it)
Build      Each member works alone on their own branch against the stubs
Merge      Abdallatif merges into main in this order:
           counters  →  control  →  display  →  main
Test       Integration tests, fixes, final screenshots
Report     Each member finishes their section, Abdallatif assembles the file
```

### ✅ Definition of done (per member)

- [ ] VIs match `PINOUT_GUIDE.md` and use gates only
- [ ] Reentrant is set where required
- [ ] Tested alone, screenshots saved in `Report/images/`
- [ ] Pushed to your own branch
- [ ] Your report section is complete

---

## 🕹️ Controls on the front panel

| Control | Effect |
|---|---|
| `RUN` | Starts or stops the 1 Hz time clock. The scan clock keeps running. |
| `RESET` | Asynchronous clear of all digits. |
| `LAP` | Freezes the displayed value. The internal count keeps going. |
| `H12_24` | Selects 12-hour or 24-hour mode. |

---

## 🎯 Grading

| Weight | Criterion |
|---|---|
| **40 %** | **Engineering complexity.** Gate-level design, All-NOR decoder, multiplexing, zero suppression. |
| **40 %** | **Working operation.** Counting accuracy, reset, instant response of the buttons. |
| **20 %** | **Technical report.** Equations, K-maps, tables and simulation screenshots. |

---

<div align="center">

**Built gate by gate.** 🔧

</div>