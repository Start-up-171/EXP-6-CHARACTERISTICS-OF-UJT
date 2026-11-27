# EXP-6-CHARACTERISTICS-OF-UJT
1. AIM
To plot the characteristics of UJT (2N2446) and to determine the intrinsic stand-off ratio from the graph.
2. APPARATUS REQUIRED
S. No.	Components	Specification	Qty.
1	UJT	2N2446	1
2	Resistor	1 kΩ	2
3	Regulated dual power supply	Dual (0–30) V	1
4	Voltmeter	0–30 V	2
5	Ammeter	0–30 mA	1
6	Connecting wires & Bread Board	As required	As required
3. THEORY
UJT is the Uni Junction Transistor. It is a three-terminal device. The three terminals are emitter, base 1 and base 2. The equivalent circuit consists of two resistors, one variable resistor and one fixed resistor. The ratio of internal resistance is referred to as intrinsic stand-off ratio (η). It is defined as the ratio of the variable resistance to the total resistance.
Due to the existing PN junction, there will be a voltage drop. If voltage is applied to the emitter, the device will not turn on until the input voltage is less than the drop across the diode plus the drop at the variable resistance R1.
When the device is turned on, holes move from emitter to base resulting in a current flow. Due to the sudden increase in charge concentration in the base region, conductivity increases. This causes a drop at base 1. If we further increase the emitter voltage, the device undergoes saturation. Hence UJT has three operating regions: (i) cut-off region, (ii) negative resistance region and (iii) saturation region.
4. CIRCUIT DIAGRAM
 
Reference circuit diagram reproduced from the supplied record.
5. UJT EQUIVALENT CIRCUIT
The UJT equivalent circuit consists of the inter-base resistance RBB divided into two portions, RB1 and RB2, with the emitter PN junction represented by a diode.
<img width="1907" height="1011" alt="exp 6 1 " src="https://github.com/user-attachments/assets/428abdb9-a6e3-4303-beae-21ef72ee27d4" />

6. UJT CHARACTERISTIC CURVE
The emitter characteristic is plotted between emitter voltage VE and emitter current IE. The curve contains the cut-off region, peak point, negative resistance region, valley point and saturation region.
 <img width="1904" height="1001" alt="exp 6" src="https://github.com/user-attachments/assets/664ae52a-91c7-459f-9cf3-c162f6a30f3d" />
 <img width="1907" height="1001" alt="exp 6 2" src="https://github.com/user-attachments/assets/4680645f-f0a4-47b2-9754-6fc41f7bfd95" />


Reference model graph from the supplied record.
7. PROCEDURE

* 2N2646 UJT Model - LTspice 26

.SUBCKT X2N2646 1 2 3

DE 1 4 EMITTER
VE 4 5 DC 0
HVE 6 0 VE 1K
RVE 0 6 1MEG
BBB 5 7 I=0.00028*V(5,7)+0.00575*V(5,7)*V(6)
CBB 5 7 35P

RB1 7 2 RMOD 38.15
RB2 3 5 RMOD 2.518K

.MODEL RMOD R (R=1 TC1=0.01)
.MODEL EMITTER D (IS=21.3P N=1.8)

.ENDS X2N2646


11. RESULT
The characteristics of UJT were plotted and the intrinsic stand-off ratio was found.
Intrinsic stand-off ratio, η = 0.56
Peak voltage, VP = 3.3 V
