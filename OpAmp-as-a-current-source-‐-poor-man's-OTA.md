Not quite an [Operational transconductance amplifier](https://en.wikipedia.org/wiki/Operational_transconductance_amplifier), but... let's see.

I derived this one from a YouTube vid by [@STEMprof](https://www.youtube.com/@STEMprof), the [Bilateral Current Source (op amp example)](https://www.youtube.com/watch?v=rjHdU1CVCcA) more specifically (he has quite a good number of other interesting designs, worth watching/subscribing). Now, focusing on the "current source" part of it, with the following differences from his original design:

* taking a more general approach and search for the general conditions in which the technique works
* using the technique on the non-inverting feedback branch
* finally, I'll make some considerations on the practical implementation

<img src="https://github.com/acolomitchi/opamps/blob/main/general-feedback/curr-source-01.svg"/>

[maxima script defining and solving the eq system for the circuit](https://github.com/acolomitchi/opamps/blob/main/general-feedback/curr-source-01.maxima)


