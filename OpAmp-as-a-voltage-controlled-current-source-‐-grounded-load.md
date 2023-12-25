Not quite an [Operational transconductance amplifier](https://en.wikipedia.org/wiki/Operational_transconductance_amplifier), but... let's see.

I derived this one from a YouTube vid by [@STEMprof](https://www.youtube.com/@STEMprof), the [Bilateral Current Source (op amp example)](https://www.youtube.com/watch?v=rjHdU1CVCcA) more specifically (he has quite a good number of other interesting designs, worth watching/subscribing). 

<img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/curr-source-01.svg"/>


Now, since the intention is to obtain a constant current source:

* for a practical implementation, one will need to connect a load - the absence of a load is equiv with a load of infinite resistance (and nobody would like to have the opamp raising the V<sub>load</sub> in the hundred kilovolt range to get the airgap to break down and conduct a 0.1mA current, would anyone?). Thus, the R<sub>load</sub> in the schematic.
* a properly designed current source will adjust its voltage with the value of the load to satisfy the designed current <i>no matter the load value</i>. If varying the load causes a variation in the supplied current, we don't have a current source.

Those being said, by invoking Maxima with [the script describing and solving the system of equations for the circuit](https://github.com/acolomitchi/opamps/blob/main/general-feedback/curr-source-01.maxima), one gets

|   |
|:---|
| $$I_{load} = V_i\cdot\frac{R_2\cdot(R_4+R_5)}{(R_2\cdot{R_5}-R_1\cdot(R_3+R_4))\cdot{R_{load}}-R_1\cdot{R_3}\cdot(R_4+R_5)} $$|

The condition of independence of the $I_{load}$ to variations in $R_{load}$ value leads to
|   |
|:---|
| $$R_2\cdot{R_5}-R_1\cdot(R_3+R_4) = 0$$ |

which is what I called ["critically balanced feedback"](https://github.com/acolomitchi/opamps/wiki/Generalized-feedback-on-both-branches-of-an-ideal-opamp#the-critically-balanced-feedback-case) condition. If this condition is met, then the current through the load becomes

|   |
|:---|
| $$I_{load} = V_i\cdot\frac{R_2\cdot(R_4+R_5)}{- R_1\cdot{R_3}\cdot(R_4+R_5)} = -\frac{V_i}{R_3}\cdot\frac{R_2}{R_1}$$ |

As an interesting note: 

## Implementing the circuit with real world (non-ideal) components

Things that can throw a wrench in implementing and using the circuit

* opamp output voltage range - places a limit on the current value that the circuit can deliver by limiting how large the $V_o$ can adjust. Look for the "Output Voltage Swing" or $V_{OH}/V_{OL}$ parameters in the datasheet.
* opamps maximum output current - that's the maximal "current budget" that the opamp is able to use <i>for both the feedback control <b>and</b> the output current</i>; and one needs to stay well below the maximal value. Look for the $I_{SC}$ (short-circuit current) value in the datasheet and expect typical values of the 20mA
* the tolerance values for the resistors and the available ranges - the budget option involves [E12 resistors (with a 10% tolerance) or E24 resistors (with 5% tolerance)](https://en.wikipedia.org/wiki/E_series_of_preferred_numbers#Lists).

The resistor value precision is something that can be worked around using potentiometers, but the voltage swing and the $I_{SC}$ are limitations that are inherent to the choice of opamp and one needs to work within that limits. The formulae for the other voltage/currents in the circuit (assuming the "critically balanced feedback" condition is met):

|   |
|:---|
| $$V_o = -V_i\cdot\frac{R_2}{R_1}\cdot(1 + \frac{R_{load}\cdot(R_3+R_4+R_5)}{R_3\cdot(R_4+R_5)})$$ $$V_o = -V_i\cdot\frac{R_2}{R_1}\cdot(1 + \frac{R_{load}}{R_3\parallel(R_4+R_5)})$$ |
| $$I_3 = -V_i\cdot\frac{R_2}{R_1\cdot{R_3}}\cdot(1+\frac{R_{load}}{R_4+R_5})$$ |
| $$I_4 = -V_i\cdot\frac{R_2}{R_1\cdot{R_3}}\cdot\frac{R_{load}}{R_4+R_5}$$ |
| $$I_2 = -V_i\cdot\frac{1}{R_1} (1 + \frac{R_{load}\cdot(R_3+R_4)}{R_3\cdot(R_4+R_5)})$$ |
| $$V_{load} = -V_i\cdot{R_{load}}\frac{R_2}{R_1\cdot{R_3}}$$ |


**To Be Continued** - it looks like the strategy is to choose an $R_3$ around 1kR and then $R_1+R_2$ and $R_4+R_5$ in the 100kR range. I'll need to confirm it when I get the opamps I ordered
