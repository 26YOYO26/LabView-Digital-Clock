# SubVI Implementation & Equations Guide

Follow these specifications when replacing the temporary `False` constants inside your assigned SubVIs in NI LabVIEW.

---

## 1. `JK_FF.vi` *(Member 1)*
* **Inputs:** `J`, `K`, `CLK`, `CLR` (Active-High Asynchronous Reset)
* **Outputs:** `Q`, `Q_bar`
* **Implementation Notes:**
  * Detect rising edge of `CLK` using a **Feedback Node** (`CLK AND NOT(CLK_prev)`).
  * Store current state `Q(t)` in a second **Feedback Node** initialized to `False`.
  * Characteristic Equation on rising edge:
    $$Q(t+1) = (J \cdot \overline{Q(t)}) + (\overline{K} \cdot Q(t))$$
  * If `CLR == True`, force `Q = False` immediately. `Q_bar = NOT(Q)`.

---

## 2. `Mod10_Counter.vi` & `Mod6_Counter.vi` *(Member 1)*
Use **synchronous** J/K excitation equations (all FFs share the same `CLK`). This eliminates `1010`/`110` asynchronous reset glitches and reserves `CLR` strictly for master reset.

* **Mod-10 (BCD):** counts `0000` to `1001`.

| FF | J | K |
| :-- | :-- | :-- |
| Q0 | `EN` | `EN` |
| Q1 | `EN . Q0 . NOT(Q3)` | `EN . Q0` |
| Q2 | `EN . Q0 . Q1` | `EN . Q0 . Q1` |
| Q3 | `EN . Q0 . Q1 . Q2` | `EN . Q0` |

  * `Carry_Out = EN . Q3 . Q0` (asserted at state 9 when enabled).
* **Mod-6:** counts `000` to `101`.

| FF | J | K |
| :-- | :-- | :-- |
| Q0 | `EN` | `EN` |
| Q1 | `EN . Q0 . NOT(Q2)` | `EN . Q0` |
| Q2 | `EN . Q0 . Q1` | `EN . Q0` |

  * `Carry_Out = EN . Q2 . Q0` (asserted at state 5 when enabled).

---

## 3. `PIPO_Register.vi` & `Time_Cascade.vi` *(Member 2)*
* **PIPO Register (`Lap/Freeze`):**
  * Uses 4 edge-triggered Flip-Flops (or D-FFs built from `JK_FF.vi` with `K = NOT(J)`).
  * When `LOAD == True` (Normal mode), outputs `O3..O0` follow inputs `D3..D0` on `CLK`.
  * When `LOAD == False` (Lap/Freeze active), outputs hold the latched time while background counters keep running.
* **`Time_Cascade.vi` Pinout:**
  * **Inputs:** `CLK` (1 Hz), `START_STOP`, `RESET`, `MODE` (0 = Clock, 1 = Stopwatch), `H12_24` (1 = 12H, 0 = 24H)
  * **Outputs (20 Boolean scalars):** `SU3..SU0`, `ST2..ST0`, `MU3..MU0`, `MT2..MT0`, `HU3..HU0`, `HT1..HT0`
  * **Gated Clock:** `CLK_G = CLK AND RUN`, where `RUN` is a toggle built from a `JK_FF` (`J = K = START_STOP` rising edge). In Clock mode (`MODE == 0`), `RUN` is forced to `1`.
  * **Synchronous Cascade:** `Sec_U.EN = RUN`, `Sec_T.EN = Sec_U.Carry_Out`, `Min_U.EN = Sec_T.Carry_Out`, `Min_T.EN = Min_U.Carry_Out`, `Hr_U.EN = Min_T.Carry_Out`, `Hr_T.EN = Hr_U.Carry_Out` (all clocked by `CLK_G`).
* **Hours Rollover Condition:**
  * **12-Hour Mode (`H12_24 == 1`):** Reset hours to `01` when `Tens == 1` and `Units == 3` (`13 -> 01`). Initial/reset value in 12H mode starts at `12` or `01` (never `00`).
  * **24-Hour Mode (`H12_24 == 0`):** Reset hours to `00` when `Tens == 2` and `Units == 4` (`24 -> 00`).

---

## 4. `BCD_to_7Seg_NOR.vi` *(Member 3)*
* **Inputs:** `D` (MSB), `C`, `B`, `A` (LSB), `TDS` (This-Digit Suppression)
* **Outputs:** `a`, `b`, `c`, `d`, `e`, `f`, `g`, `NDS` (Next-Digit Suppression)
* **POS Form -> All-NOR Implementation:** Each segment is a product of the maxterms of its `0` rows (don't-cares 10–15 left as 0 cells). Every sum term is built as `NOR(literals)` (giving the *complement* of the sum), and the final gate is a `NOR` of those outputs:
  `seg = P1 . P2 ... = NOR( NOR(lits of P1), NOR(lits of P2), ... )`
  Complemented literals (`A'`, `B'`, ...) come from a 1-input `NOR` (inverter). A single-term segment (`c`) is `NOR(NOR(lits))`.
  * $a = (D+C+B+\overline{A})(D+\overline{C}+B+A)$
  * $b = (D+\overline{C}+B+\overline{A})(D+\overline{C}+\overline{B}+A)$
  * $c = (D+C+\overline{B}+A)$
  * $d = (D+C+B+\overline{A})(D+\overline{C}+B+A)(D+\overline{C}+\overline{B}+\overline{A})$
  * $e = (D+C+B+\overline{A})(D+C+\overline{B}+\overline{A})(D+\overline{C}+B+A)(D+\overline{C}+B+\overline{A})(D+\overline{C}+\overline{B}+\overline{A})(\overline{D}+C+B+\overline{A})$
  * $f = (D+C+B+\overline{A})(D+C+\overline{B}+A)(D+C+\overline{B}+\overline{A})(D+\overline{C}+\overline{B}+\overline{A})$
  * $g = (D+C+B+A)(D+C+B+\overline{A})(D+\overline{C}+\overline{B}+\overline{A})$
* **Leading Zero Suppression Logic:**
  * Blank current digit when `TDS == 1` AND `DCBA == 0000` (`NDS = TDS AND NOT(D) AND NOT(C) AND NOT(B) AND NOT(A)`).
  * If blanked (`NDS == 1`), force all segments `a..g = 0`.

---

## 5. `MUX_8to1.vi` & `Decoder_3to8.vi` *(Member 4)*
* **Display Multiplexing:**
  * A fast `Mod-6` scan counter (`100 Hz`) generates select lines `S2, S1, S0` (`000` to `101`).
  * Four `MUX_8to1.vi` blocks select the active digit's `D, C, B, A` bits (unused inputs `D6, D7` tied to `False`).
  * **74LS138 Polarity:** Enables are `G1` (active-high), `G2A` and `G2B` (active-low), and outputs `Y0..Y7` are **active-low** (selected = `0`). Tie `G1 = True`, `G2A = G2B = False`, and invert `Yn` when driving the active-high 7-segment display cluster enable.
  * `Decoder_3to8.vi` enables one of the 6 7-segment display clusters (`Y0` to `Y5`) per scan cycle.
