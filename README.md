# 12 V class AB audio amplifier

## 1. Circuit characteristics

The amplifier has the following characteristics:
- supply voltage 12 V, from one adapter;
- stereo input from a 3.5 mm jack, mixed to mono;
- load: 8 Ω speaker, connected through a capacitor;
- only discrete parts, without integrated circuits;
- class AB output stage;
- DC voltage at the output close to VCC / 2;
- speaker protection: a relay connects the speaker about 0.26 s after power-up;
- supply for the 5 V relay module, made on the board from 12 V;

The board uses only THT parts. The circuit was simulated in LTspice and the board was designed in KiCad.

## 2. Circuit description

The amplifier has a common emitter voltage stage (Q2) and a class AB output stage with two complementary emitter followers (Q3, Q4: one NPN and one PNP).

### Schematic

![Schematic](Poze/schema_electrica.png)

*Schematic (KiCad)*

The circuit blocks are:
- audio input (J1, R2, R3, C4), which mixes the left and right channels into mono and blocks the DC voltage;
- voltage amplifier (Q2, R4, R5, R6, R8, C8, C7), which gives the voltage gain;
- output stage (R7, D2, D3, Q3, Q4), which gives the current for the speaker;
- output network (C10, R9, C9), which blocks the DC voltage for the speaker and keeps the output stable at high frequencies;
- speaker protection (R10, C11, Q5), which turns on the relay module (J3) with a delay, and the relay contact (J2) connects the speaker (J4);
- voltage regulator (R1, D1, Q1, C1, C2, C3), which makes the supply for the relay module from 12 V;
- supply (J5, C5, C6), which brings 12 V to the board and filters it;

### Operation

R4, R5 and R6 set the DC voltage on the base of Q2, and R8 sets the current of Q2. This current flows through R7, D2 and D3 => the DC voltage at the output is about 6.7 V, close to VCC / 2.

In AC, C8 bypasses R8 => Q2 has a high gain. The signal from the collector of Q2 goes to the bases of Q3 and Q4:

positive half-wave at the output => Q3 conducts and pushes current into the speaker

negative half-wave at the output => Q4 conducts and pulls current from the speaker

D2 and D3 keep about 1.24 V between the bases of Q3 and Q4 => both transistors conduct a small current without signal => there is no crossover distortion (class AB).

C10 blocks the DC voltage of the output => only the audio signal reaches the speaker. R9 – C9 (Zobel network) keep the load resistive at high frequencies, where the impedance of the speaker coil is high.

At power-up Q2 starts to conduct only after C4 charges (about 9 ms) => the output first goes up towards 12 V and then comes down to 6.7 V. The relay keeps the speaker disconnected during this time:

C11 charges through R10 => V(C11) reaches 0.65 V => Q5 pulls the IN pin of the relay module to GND => the relay closes => the speaker is connected after about 0.26 s

Q1 and the Zener diode D1 make the supply for the relay module from 12 V.

## 3. Calculations

The calculations are done for VCC = 12 V, RL = 8 Ω and VT = 25 mV. For the 2N2222: β = 200, VBE = 0.65 V. For the TIP31C and TIP32C: β = 100, |VBE| = 0.6 V. For the 1N4148: VD = 0.62 V. The full calculation, step by step, is in [Calcul_Analitic.docx](Calcul_Analitic.docx).

Voltage regulator, with the relay module on (IE1 = 66 mA):

IR1 = (VCC − VZ) / R1 = (12 − 5.1) / 330 = 20.9 mA

V(5V) = VZ − VBE1 = 5.1 − 0.7 = 4.4 V > 3.75 V => the relay closes (it needs 75 % of 5 V)

PQ1 = (12 − 4.4) · 66 mA = 0.5 W => Q1 heats up by 0.5 · 62.5 = 31 °C => no heatsink is needed

Input mixer: R2 = R3 => the two channels are added with the same weight:

Vmix = (VL + VR) / 2, with the source resistance Rs = R2 ∥ R3 = 500 Ω

DC point of Q2. The divider R4 – (R5 + R6) is replaced by its Thevenin equivalent:

VTH = VCC · (R5 + R6) / (R4 + R5 + R6) = 12 · 10.22 / 110.22 = 1.113 V, RTH = R4 ∥ (R5 + R6) = 9.27 kΩ

IC2 = β · (VTH − VBE) / (RTH + (β + 1) · R8) = 200 · (1.113 − 0.65) / (9.27 kΩ + 201 · 150 Ω) = 2.35 mA

VOUT = VCC − R7 · IC2 − VBE3 = 12 − 2 kΩ · 2.35 mA − 0.6 = 6.70 V, close to VCC / 2

Output stage:

VD2 + VD3 = 2 · 0.62 = 1.24 V > VBE3 + VEB4 = 0.6 + 0.6 = 1.2 V => Q3 and Q4 both conduct without signal (class AB)

On the positive half-wave the base current of Q3 comes only through R7:

(VCC − VOUT − VBE3 − Vp) / R7 = Vp / (β · RL) => Vp = (12 − 6.7 − 0.6) / (1 + 2 kΩ / 800 Ω) = 1.34 V

On the negative half-wave Q2 can pull much more current => the output is limited first on the positive half-wave:

Pmax = Vp² / (2 · RL) = 1.34² / 16 = 0.11 W

Gain. The output stage is an emitter follower => its input resistance is β · RL = 100 · 8 = 800 Ω, in parallel with R7:

gm2 = IC2 / VT = 2.35 mA / 25 mV = 94 mS

Av = −gm2 · (R7 ∥ β · RL) = −94 mS · (2 kΩ ∥ 800 Ω) = −94 mS · 571 Ω = −53.7 => 34.6 dB

The amplifier is inverting (the signal is shifted by 180°). With the mixer at the input (Rs = 500 Ω) and the input resistance of Q2 (RTH ∥ β / gm2 = 1.73 kΩ):

Av' = Av · 1.73 / (1.73 + 0.5) = −41.7 => 32.4 dB

Zobel network:

fZ = 1 / (2π · R9 · C9) = 1 / (2π · 10 Ω · 100 nF) = 159 kHz

Speaker protection delay. Q5 turns on when V(C11) reaches VBE5 = 0.65 V:

τ = R10 · C11 = 100 kΩ · 47 µF = 4.7 s

td = −τ · ln(1 − VBE5 / VCC) = −4.7 · ln(1 − 0.65 / 12) = 0.26 s

## 4. Simulations

The simulations are done in LTspice, with the TIP31C and TIP32C models written in the .asc files. In the amplifier simulations the source V2 is connected directly to C4, and the voltage regulator is simulated alone.

### 4.1 Voltage regulator

`.op`

![LTspice schematic, voltage regulator](Poze/schema_ltspice_stabilizator.png)

*LTspice schematic of the voltage regulator*

![Operating point of the voltage regulator](Poze/sim_01_stabilizator_op.png)

*Operating point, without load*

Without load Q1 does not conduct (Ic = 7 pA) => V(out) = 5.05 V, the Zener voltage. With the relay module, the output drops by VBE1 => V(out) = 4.4 V, enough for the relay (it closes at 3.75 V).

### 4.2 Transient analysis

`.tran 0.5 0.4`, V2 = SINE(0 0.01 1K) => 10 mV, 1 kHz at the input

![LTspice schematic, transient analysis](Poze/schema_ltspice_tran.png)

*LTspice schematic for the transient analysis*

![Voltage on the speaker, 0 … 400 ms](Poze/sim_02_tran_0-400ms.png)

*Voltage on the speaker V(vout), 0 … 400 ms*

![Voltage on the speaker, 390 … 400 ms](Poze/sim_03_tran_390-400ms.png)

*Voltage on the speaker V(vout), 390 … 400 ms*

The voltage on the speaker is between +0.41 V and −0.54 V => Av = 0.95 V / 0.02 V = 47.4 (33.5 dB).

On the positive half-wave Q3 conducts and pushes current into the speaker, and on the negative half-wave Q4 conducts and pulls current from the speaker.

### 4.3 AC analysis

`.ac dec 100 10 1Meg`, V2 = AC 1

![LTspice schematic, AC analysis](Poze/schema_ltspice_ac.png)

*LTspice schematic for the AC analysis*

![Gain and phase on the speaker](Poze/sim_04_ac.png)

*Gain and phase on the speaker V(vout), cursor in the middle of the band*

![Cut-off frequencies](Poze/sim_05_ac_banda.png)

*Cursors at the −3 dB points*

In the middle of the band the gain is 34.3 dB and the phase is −180.7° => the amplifier is inverting.

At 363 Hz and at 63 kHz the gain drops to 31.3 dB, 3 dB lower => the band is 363 Hz … 63 kHz.

### 4.4 Power on the speaker and on the output transistors

`.tran 0.5 0.4`, the same signal as in 4.2

![Power on the speaker](Poze/sim_06_putere_difuzor.png)

*Power on the speaker: V(vout) · I(R_difuzor)*

![Power in Q3](Poze/sim_07_putere_q3.png)

*Power in Q3: VCE · IC + VBE · IB*

![Power in Q4](Poze/sim_08_putere_q4.png)

*Power in Q4: VEC · IC + VEB · IB*

Power on the speaker: peaks of 37 mW on the negative half-wave and 21 mW on the positive one:

V² / R_difuzor = 0.542² / 8 = 36.7 mW

V² / R_difuzor = 0.407² / 8 = 20.7 mW

Peak power in Q3: 0.25 W. Peak power in Q4: 0.42 W.

All peaks are much below 2 W, the limit of the TO-220 case without heatsink => Q3 and Q4 do not need a heatsink.

## 5. PCB

The board was designed in KiCad, on 2 layers, with a size of 75.0 × 45.0 mm and a thickness of 1.6 mm. All tracks are on F.Cu, and B.Cu is only the ground plane (GND). The board has no vias.

### Track width

The track width was chosen by the current in each net:
- 1.0 mm (Power class) for 12V and 5V, which carry the supply current: about 0.1 A, most of it for the relay module;
- 1.0 mm for the track between the emitters of Q3 and Q4 (OUT);
- 0.254 mm (Default class) for the other signals;

### KiCad design rules

Rules set in Board Setup:
- minimum clearance 0.2 mm;
- net classes Default (0.254 mm) and Power (1.0 mm), with a minimum track width of 0.2 mm;
- minimum copper to board edge clearance 0.5 mm;
- GND zone on B.Cu: hatched, 0.5 mm clearance to other nets, minimum width 0.25 mm, thermal relief 0.5 / 0.5 mm;
- silkscreen text: minimum height 0.8 mm, thickness 0.08 mm;

![Tracks on F.Cu](Poze/pcb_trasee_fcu.png)

*Tracks on F.Cu*

![Ground plane on B.Cu](Poze/pcb_plan_masa_bcu.png)

*Ground plane on B.Cu*

![3D Viewer, top view](Poze/pcb_3d_sus.png)

*3D Viewer: top view*

![3D Viewer, perspective](Poze/pcb_3d_perspectiva.png)

*3D Viewer: perspective*

## 6. Board overview

The board was manufactured and assembled, and it was tested with a 12 V adapter, the relay module and an 8 Ω speaker.

[![Video of the board](https://img.youtube.com/vi/NoykVOBlBgw/hqdefault.jpg)](https://youtube.com/shorts/NoykVOBlBgw)

*Video of the board (YouTube)*

![Manufactured board](Poze/placa_fabricata.png)

*Manufactured board, top and bottom*

![Assembled board](Poze/placa_asamblata.png)

*Assembled board, with the relay module and the speaker*

![Test setup](Poze/montaj_test.png)

*Test setup*


## 7. Repository files

- `KiCad/`: the KiCad project (schematic and PCB);
- `KiCad/Fabricatie/`: Gerber and drill files;
- `LTspice/`: the simulations of the amplifier (Simulare_boxa.asc: transient and power, Simulare_acBode.asc: AC) and of the voltage regulator (Stabilizator_12_5.asc);
- `BOM_Audio_Amplifier12V.xlsx`: parts list (BOM), with values and footprints;
- `Calcul_Analitic.docx`: the full calculation, step by step (in Romanian);
- `Prezentare.docx`: the presentation of the project (in Romanian);
- `Poze/`: the pictures used in this README;
