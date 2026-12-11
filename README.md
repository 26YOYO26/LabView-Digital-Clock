# Digital Clock & Stopwatch with Multiplexed 7-Segment Display (LabVIEW)

Gate-level implementation of a **Digital Clock / Stopwatch** built from primitive logic gates and edge-triggered flip-flops in NI LabVIEW.

---

## 1. System Architecture
* **Sequential Core:** Edge-triggered JK Flip-Flops (`JK_FF.vi`), cascaded `Mod-10` and `Mod-6` counters for seconds, minutes, and hours (12/24-hour mode), gated clock control (`Start/Stop`, `Reset`, `Clock/Stopwatch` mode), and `PIPO` registers for `Lap/Freeze` functionality.
* **Combinational Display & Multiplexing:** Universal **All-NOR** `BCD-to-7-Segment` decoder (POS form) with Leading Zero Suppression (`TDS`/`NDS`), paired with a time-division multiplexing stage (`Mod-6` scan counter, four `8-to-1 MUXs`, and a `3-to-8 Line Decoder`).

---

## 2. Repository Structure
```text
LabVIEW-Digital-Clock/
├── .gitattributes              # Marks LabVIEW binaries (.vi, .ctl, .vit) safely for Git
├── .gitignore                  # Ignores LabVIEW machine-specific files (.aliases, .lvlps)
├── README.md                   # Project setup, pinout contract, and Git workflow
├── Digital_Clock.lvproj        # Main LabVIEW project file (Member 4 manages)
├── Main_Clock_Stopwatch.vi     # Top-level integrated VI (Member 4 manages)
├── SubVIs/
│   ├── PINOUT_GUIDE.md         # Exact pin mapping & Boolean equations for every SubVI
│   ├── JK_FF.vi                # [Member 1] Edge-triggered JK Flip-Flop
│   ├── Mod10_Counter.vi        # [Member 1] Synchronous BCD (0-9) Counter
│   ├── Mod6_Counter.vi         # [Member 1] Synchronous Mod-6 (0-5) Counter
│   ├── PIPO_Register.vi        # [Member 2] 4-bit Parallel-In Parallel-Out Register (Lap/Freeze)
│   ├── Time_Cascade.vi         # [Member 2] Cascaded HH:MM:SS + Control Logic
│   ├── BCD_to_7Seg_NOR.vi      # [Member 3] All-NOR 7-Segment Decoder + TDS/NDS
│   ├── MUX_8to1.vi             # [Member 4] 8-to-1 Multiplexer
│   └── Decoder_3to8.vi         # [Member 4] 3-to-8 Line Decoder (74LS138 style)
└── Report/
    └── REPORT_TEMPLATE.md      # Pre-divided technical report template for all 4 members
```

---

## 3. Role Modules & Branch Mapping
| Name | Git Branch | LabVIEW SubVIs | Report Section |
| :--- | :--- | :--- | :--- |
| **YUSUF ABOZHW** | `member1-counters` | `JK_FF.vi`, `Mod10_Counter.vi`, `Mod6_Counter.vi` | Section 2: Flip-Flops & Base Counters |
| **NOUR ALDIN MOHAMED** | `member2-control` | `Time_Cascade.vi`, `PIPO_Register.vi` | Section 3: Time Cascading, Control & Lap |
| **MOHAMED SOLIMAN** | `member3-display` | `BCD_to_7Seg_NOR.vi` + 7-Segment LED Cluster | Section 4: All-NOR Decoder & Zero Suppression |
| **YOUSSEF ABDALLATIF** | `member4-main` | `MUX_8to1.vi`, `Decoder_3to8.vi`, `Main_Clock_Stopwatch.vi` | Section 1 & 5: Multiplexing & System Integration |

---

## 4. Interface Contract (Boolean Pinout Table)
All wires between SubVIs **must** remain standard `Boolean` scalars with the exact Connector Pane terminals already wired in the stub VIs so everyone can work in parallel without broken wires.

| SubVI Name | Inputs (Boolean) | Outputs (Boolean) |
| :--- | :--- | :--- |
| `JK_FF.vi` | `J`, `K`, `CLK`, `CLR` | `Q`, `Q_bar` |
| `Mod10_Counter.vi` | `CLK`, `EN`, `CLR` | `Q3`, `Q2`, `Q1`, `Q0`, `Carry_Out` |
| `Mod6_Counter.vi` | `CLK`, `EN`, `CLR` | `Q2`, `Q1`, `Q0`, `Carry_Out` |
| `Time_Cascade.vi` | `CLK`, `START_STOP`, `RESET`, `MODE`, `H12_24` | `SU3..SU0`, `ST2..ST0`, `MU3..MU0`, `MT2..MT0`, `HU3..HU0`, `HT1..HT0` |
| `PIPO_Register.vi` | `D3`, `D2`, `D1`, `D0`, `LOAD`, `CLK` | `O3`, `O2`, `O1`, `O0` |
| `BCD_to_7Seg_NOR.vi` | `D`, `C`, `B`, `A`, `TDS` | `a`, `b`, `c`, `d`, `e`, `f`, `g`, `NDS` |
| `MUX_8to1.vi` | `D0`..`D7`, `S2`, `S1`, `S0`, `EN` | `Y` |
| `Decoder_3to8.vi` | `A2`, `A1`, `A0`, `G1`, `G2A`, `G2B` | `Y0`..`Y7` (active-low, 74LS138 style) |

---

## 5. Team Git Workflow
1. **Clone & Open Project:** Run `git clone <repo-url>` and open `Digital_Clock.lvproj` in NI LabVIEW.
2. **Switch to Your Branch:** Create and checkout your assigned branch (`git checkout -b memberX-...`).
3. **Implement Gate Logic:** Open your assigned stub SubVIs inside `SubVIs/`, delete the temporary `False` constant wired to the outputs, and build the primitive gate logic according to `SubVIs/PINOUT_GUIDE.md`. **Do not modify** the Connector Pane terminal order or edit another member's VIs.
4. **Prevent Binary Merge Conflicts:** Keep `File -> VI Properties -> General -> Separate compiled code from source file` enabled on any modified VI.
5. **Document & Push:** Fill in your assigned section in `Report/REPORT_TEMPLATE.md` (with equations and Block Diagram screenshots) and push your branch to GitHub for final integration on `main`.
