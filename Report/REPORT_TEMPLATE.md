# Technical Report: Gate-Level Digital Clock & Stopwatch in LabVIEW

**Course:** Digital Logic Design (Combinational & Sequential Circuits)  
**Submission Date:** December 15, 2026  

---

## 1. Introduction & System Overview *(Member 4)*
* Brief description of the system objectives, operating modes (12/24-hour Clock vs. Stopwatch with Lap/Freeze), and gate-level design methodology in NI LabVIEW.
* Insert top-level system block diagram here.

---

## 2. Sequential Core: Flip-Flops & Base Counters *(Member 1)*
### 2.1 Edge-Triggered JK Flip-Flop (`JK_FF.vi`)
| $J(t)$ | $K(t)$ | $Q(t)$ | $Q(t+1)$ | Mode |
| :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | $Q(t)$ | $Q(t)$ | Hold |
| 0 | 1 | X | 0 | Reset |
| 1 | 0 | X | 1 | Set |
| 1 | 1 | $Q(t)$ | $\overline{Q(t)}$ | Toggle |

* Explain how positive edge-triggering and asynchronous clear (`CLR`) were implemented in LabVIEW using Feedback Nodes.

### 2.2 Mod-10 (BCD) & Mod-6 Counter Design
* Include State Transition Tables, K-Maps, and synchronous J/K excitation equations (see `SubVIs/PINOUT_GUIDE.md`; mention why synchronous design avoids the `1010`/`110` asynchronous reset glitch).
* Insert LabVIEW Block Diagram screenshots of `JK_FF.vi`, `Mod10_Counter.vi`, and `Mod6_Counter.vi`.

---

## 3. Time Cascading, Control Logic & Lap Register *(Member 2)*
* Explain how Seconds, Minutes, and Hours counters are cascaded via `Carry_Out` and `EN` signals.
* Detail the gated clock control (`Start/Stop`), master `Reset`, and 12/24-hour rollover logic (`13 -> 01` and `24 -> 00`).
* Explain the `PIPO_Register.vi` circuit used for the `Lap/Freeze` feature.
* Insert LabVIEW Block Diagram screenshots of `Time_Cascade.vi` and `PIPO_Register.vi`.

---

## 4. Combinational Display: All-NOR 7-Segment Decoder & Zero Suppression *(Member 3)*
### 4.1 BCD-to-7-Segment Truth Table & POS Derivation
| Decimal | $D C B A$ | $a$ | $b$ | $c$ | $d$ | $e$ | $f$ | $g$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 0110 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0111 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1000 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1001 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

* Show K-Maps (Grouping Zeros) and All-NOR gate implementation for segments `a` through `g`.
* Explain the `TDS` / `NDS` Leading Zero Suppression logic.

---

## 5. Display Multiplexing, Integration & Verification *(Member 4)*
* Explain how Time-Division Multiplexing (`MUX_8to1.vi` + `Decoder_3to8.vi`) reduces hardware from 6 decoders to 1 shared decoder.
* Insert Front Panel screenshots verifying:
  1. Normal Clock counting (`HH:MM:SS`)
  2. Rollover transitions (`59 -> 00`, `12:59:59 -> 01:00:00` or `23:59:59 -> 00:00:00`)
  3. Stopwatch mode with `Start/Stop`, `Lap/Freeze`, `Reset`, and Leading Zero Suppression.
