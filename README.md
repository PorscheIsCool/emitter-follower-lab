# Emitter follower lab bench

An interactive version of Lab work 6 (Emitter Follower). Change a component and the circuit, waveforms and step-by-step solution update together.

It is one HTML file with no libraries, no build step and no internet requirement.

To install it or publish it on GitHub Pages, see [INSTALL.md](INSTALL.md).

## What you can do

| Section | Use it to |
|---|---|
| Lab bench | Set R1, R2, RE, RL, RG, β, VCC and the source voltage. Resistors show their real color bands. |
| Your report values | Fill in Tables 1 to 4 and get the percentage error. |
| Step-by-step solution | See AV, zin and zout solved line by line with your values. |
| Measure the impedances | Repeat procedures 4.2 and 4.3 with a virtual variable resistor. |
| CE amplifier with emitter follower | Compare gain with and without the follower from 10 Ω to 10 kΩ, and see clipping. |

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

## Entering your values

No results are included. Every measurement box starts empty.

1. Enter the last two digits of your student ID. The page sets vs = 0.90 + digits/100 Vpp.
2. Enter the β you measured last week.
3. Fill in Tables 1 to 4 one box at a time. Press Enter to go to the next box.

Theory, targets, zout = R/19, power, gain and error are calculated as you type. Until you enter your own vs and β, the lab bench uses the examples 1.00 Vpp and β = 100.

Values are saved only in your own browser. They are not uploaded to GitHub, and other visitors see empty tables.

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
