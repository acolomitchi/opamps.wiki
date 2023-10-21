# General case 
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/gen-feedback.svg"/></td>

<td>Assumptions:<ul>
<li>ideal opamp
<li>$R_3$ is finite - that is to say the negative feedback always exists
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = V_a\cdot\frac{R_2\cdot (R_3+R_4)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}} -V_b\cdot\frac{{R_3}\cdot(R_1+R_2)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}$$ |
| $$V = \frac{V_a\cdot{R_2}\cdot{R_4} - V_b\cdot{R_1}\cdot{R_3}}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}, I_a = \frac{R_3\cdot(V_a - V_b)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}, I_b = \frac{R_2\cdot(V_a - V_b)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}$$ |

# Inverting amplifier
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/inverting-amp.svg"/></td>

<td>Particular case of the above with:<ul>
<li>R<sub>1</sub> = 0</li>
<li>R<sub>2</sub> = &infin;</li>
<li>V<sub>a</sub> = 0
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = -V_b\cdot \lim_{R_2\to\infty}\frac{{R_3}\cdot(R_1+R_2)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}} = -V_b\cdot \lim_{R_2\to\infty}\frac{{R_3}\cdot(R_1/R_2 + 1)}{{R_4}-{R_1}\cdot{R_3} / {R_2}} = - V_b\cdot\frac{R_3}{R_4}$$ |


