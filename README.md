# Emitter follower lab bench

An interactive version of Lab work 6 (Emitter Follower). Change a component and the circuit, waveforms and step-by-step solution update together.

It is one HTML file with no libraries, no build step and no internet requirement.

To install it or publish it on GitHub Pages, see [INSTALL.md](INSTALL.md).

## What you can do

| Section | Use it to |
|---|---|
| Lab bench | Set R1, R2, RE, RL, RG, β, VCC and the source voltage. Resistors show their real color bands. |
| Step-by-step solution | See AV, zin and zout solved line by line with your values. |
| Measure the impedances | Repeat procedures 4.2 and 4.3 with a virtual variable resistor. |
| CE amplifier with emitter follower | Compare gain with and without the follower from 10 Ω to 10 kΩ, and see clipping. |
| Measured against theory | Enter measurements and get the percentage error. |

## Equations

`//` means "in parallel with".

```text
VBB  = VCC · R2 / (R1 + R2)
IE   = (VBB − VBE) / RE
re'  = 26 mV / IE
re   = RE // RL
AV   = re / (re' + re)
zin  = R1 // R2 // β(re' + re)
zout = RE // (re' + (RG // R1 // R2) / β)
```

## Check values

With the lab values (R1 = 10 kΩ, R2 = 22 kΩ, RE = RL = 1 kΩ, VCC = 6 V, β = 323.5):

| Quantity | Theory | Measured | Error |
|---|---:|---:|---:|
| AV | 0.985 | 1 | +1.5 % |
| zin | 6.599 kΩ | 7.1 kΩ | +7.6 % |
| zout, RG = 50 Ω | 7.685 Ω | 11.105 Ω | +44.5 % |
| zout, RG = 2.25 kΩ | 12.669 Ω | 21.368 Ω | +68.7 % |

## Model limits

- VBE is fixed at 0.7 V and the thermal voltage at 26 mV.
- Capacitors are treated as AC shorts, so there is no frequency response.
- DC base current is ignored, as in the lab sheet.
- Clipping levels are estimates from the bias point.
- The source voltage is set before RG, so vin on the bench is slightly lower than the source.

## Files

```text
index.html    the whole app
README.md     this file
INSTALL.md    installation and GitHub Pages steps
```
