# General case 
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/gen-feedback.svg"/></td>

<td width="42%">Assumptions:<ul>
<li>ideal opamp
<li>$R_3$ is finite - that is to say the negative feedback always exists
<li>ideal voltage sources in V<sub>a</sub> and V<sub>b</sub> - that is, sources that can provide or sink any amount of current necessary to keep their voltages constant (a simple voltage divider may <i>not always</i> be able to do it)</li> 
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = V_a\cdot\frac{R_2\cdot (R_3+R_4)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}} -V_b\cdot\frac{{R_3}\cdot(R_1+R_2)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}$$ |
| $$V = \frac{V_a\cdot{R_2}\cdot{R_4} - V_b\cdot{R_1}\cdot{R_3}}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}, I_a = \frac{R_3\cdot(V_a - V_b)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}, I_b = \frac{R_2\cdot(V_a - V_b)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}}$$ |

## The "critically balanced feedback" case

A special case is encountered when $R_2/R_1 = R_3/R_4$, in which case the $R_1\cdot{R_3} - {R_2}\cdot{R_4}$ numerator i all of the above solutions becomes $0$. In this case, the only situation in which the opamp can make the voltages at its positive and negative inputs equal (with $V$) is when the $V_a$ and $V_b$ are equal one with the other (and the opamp is happily doing nothing, with a $V_0 = 0$ at its output).

If $V_a \neq V_b$, the opamp will raise its $V_0$ output to $\infty$ or lower it to $-\infty$, but in this case the difference between its positive and negative inputs will remain constant <i>(to be demonstrated)</i> due to its feedback paths being balanced too well.

# The usual configurations as particular cases of the general one

## Inverting amplifier
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/inverting-amp.svg"/></td>

<td>Particular case with:<ul>
<li>R<sub>1</sub> = 0</li>
<li>R<sub>2</sub> = &infin; thus I<sub>a</sub> = 0</li>
<li>V<sub>a</sub> = 0
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = -V_b\cdot \lim_{R_2\to\infty}\frac{{R_3}\cdot(R_1+R_2)}{{R_2}\cdot{R_4}-{R_1}\cdot{R_3}} = -V_b\cdot \lim_{R_2\to\infty}\frac{{R_3}\cdot(R_1/R_2 + 1)}{{R_4}-{R_1}\cdot{R_3} / {R_2}} = - V_b\cdot\frac{R_3}{R_4}$$ |

## Non-inverting amplifier
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/inverting-amp.svg"/></td>

<td>Particular case with:<ul>
<li>R<sub>1</sub> = 0</li>
<li>R<sub>2</sub> = &infin; <small>(not that it would matter even if/when finite)</small></li>
<li>V<sub>b</sub> = 0
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = V_a\cdot\lim_{R_2\to\infty}\frac{R_2\cdot (R_3+R_4)}{{R_2}\cdot{R_4}} = V_a\cdot\frac{(R_3+R_4)}{R_4}$$ |


## Buffer amplifier
<table style="border-style:none"><tr><td><img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/buffer-amp.svg"/></td>

<td>Particular case of non-inverting amplifier with:<ul>
<li>R<sub>3</sub> = 0 (or whatever value)</li>
<li>R<sub>4</sub> = &infin;</li>
</ul>
</td></tr></table>

|  |
|:---|
| $$V_0 = V_a\cdot\\lim_{R_4\to\infty}\frac{(R_3+R_4)}{R_4} = V_a$$ |


