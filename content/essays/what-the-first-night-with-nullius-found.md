---
title: "What the first night with Nullius found"
date: "2026-12-08"
dek: "A referee that does not take an AI-proposed law on trust. The first night it found closed forms for numbers thermoelectrics labs still estimate by a fit, within 0.06% of exact theory."
readMinutes: 6
category: "Case study"
number: 18
---

A thermoelectrics lab measures the Seebeck coefficient, how much voltage a temperature difference makes, and then estimates how much of the heat is carried by the electrons. The estimate uses a fitted formula from 2015. It is within 3.65% of the exact answer for the model it was fitted to. There is no closed form in the textbooks, so the fit is what people type.

I wanted a referee that would not take a formula's word for it. An AI can propose a law in a second. The useful question is whether the law holds on numbers it was not shown, and whether a separate check agrees. That referee is Nullius. The first night it ran, it came back with seven results.

## What Nullius is

Nullius puts a proposed law through three gates. The units have to be consistent, and a Lean proof checker confirms that. The law has to survive on data it was not tuned on. And it has to stay close to the exact theory out at the limits, not only in the middle, where a fit looks good.

The name is the old motto: take nobody's word for it. The code is open, under the Apache 2.0 licence. Each result below has a write-up in the repository, and a script that does not import the referee, so anyone can re-run the arithmetic.

I built it with Claude. The gates do the judging.

[Nullius on GitHub](https://github.com/mark-hallam/nullius). The write-ups are in [docs/findings](https://github.com/mark-hallam/nullius/tree/main/docs/findings).

## The Lorenz number

This is the one the lab types in. With `s = |S| e / k_B`:

```
L = (k_B/e)^2 * [ C + (M - C) / (1 + (sinh(s) / 0.635)^7) ]

M = pi^2/3 - s^2                 metals
C = 2 + exp(2 - s) / 4           semiconductors
```

It is within **0.05% for every value of S**. The 2015 formula, Kim et al. in *APL Materials*, is within 3.65%.

Both branches are exact statements, up to terms that are tiny. For metals, the Lorenz number is Sommerfeld's value minus `S` squared, and the error is exponentially small. For semiconductors, the second- and third-order corrections vanish, so `2 + exp(2 - s) / 4` is right through the third order. The two numbers in the switch, 0.635 and 7, were chosen to minimise the largest error. The branches were derived.

A longer form from the same night, found by letting Claude propose and the gates judge, is within 0.004%. The short one above is the one to type into a spreadsheet. The series, the table, and how to re-check it are in the [write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md).

My first version was accurate to 0.06% everywhere, and Nullius still killed it. Far out in the semiconductor limit, the way it approached the limit was wrong. The kill pointed at the fix: a switch that fades faster. The formula above is the one that survived.

## The other six

Same setting unless the line says otherwise: one parabolic band, acoustic-phonon scattering. The percentage is the largest error against the exact integrals.

**Weighted mobility**, the number thermoelectric materials are compared by. A 2020 fit is within 3.2% above 20 µV/K, and worse for metals. The closed form is within **0.06% for every S**. The reduced chemical potential falls out of it, with no root-finding: `eta = ln(exp(1/g) - 1)`. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md).

**Hall factor**, which turns a Hall measurement into a true carrier density. In practice it is set to 1, off by up to 15% in a lightly doped sample, or to 1.18, off by up to 18% in a heavily doped one. A fitted sigmoid published in 2022 is within 0.69%. The closed form is within **0.03% for every S**. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md).

**Seebeck coefficient from the carrier density**, the curve every thermoelectrics paper plots. The two textbook formulas are each good at one end. Between them, where the materials work, the better of the two is off by up to 13%. One formula is within **0.04% at every doping**. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md).

**The Lorenz number when electrons scatter a different way.** The acoustic formula above is then the wrong model: off by up to 33% for polar-optical-like scattering, and up to 50% for ionised impurities. Closed forms for those two are within **0.014%** and **0.056%**. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md).

**The Einstein relation, and the Fermi level.** How diffusion and mobility stay tied as a semiconductor is doped, within **0.04%** at every carrier density. The Fermi level from that density, to **0.002%**. The best full-range closed form I measured against, Nilsson's from 1973, is 0.8% and 0.006. The write-up names that prior art on purpose. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md).

**Seebeck effective mass**, read from the Seebeck coefficient and the Hall carrier density. The 2022 formula in use is within 2.70%, and has no real value below about 20 µV/K. A closed form is within **0.04% for every S**. The automated campaign found it: Claude proposing, the gates judging, by adding the leading exponentially small term on the metallic side. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md).

## How the checking works

Lean checks that the units are consistent. Nullius's three gates accept the closed form and reject the formula in general use. A separate script, which does not use the referee's code, evaluates the exact integrals at high precision over thousands of points and reports the largest error.

On the commit that published these, the test suite passed on GitHub: 178 tests, on Linux and on Apple silicon, and the referee's own quick check passed on both.

## The honest part

These are closed forms for a model, the same model the formulas in use were fitted to. A real crystal leaves that model by more than 0.05%. The gain is that the formula no longer adds an error of its own, and its limits are exact.

I searched the literature. I found the formulas people use, tests of them, and extensions to other band shapes, and I did not find these. Some papers I could not open. A search is not a guarantee. A specialist should confirm a result before anyone calls it unpublished in print.

The two numbers in each switch were chosen to make the largest error as small as possible. The series behind the branches are derived. Where a result has prior art, the write-up says so. Fitted tables of the inverse Fermi-Dirac integral are more accurate than the Einstein-relation formula here. They are tables of coefficients, not a short formula with exact limits, and the write-up says that too.

## The code

[github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius). If you check one file first, make it a write-up in [docs/findings](https://github.com/mark-hallam/nullius/tree/main/docs/findings), then run the script it names.

## Sources

- The Lorenz number, the series, and the 0.004% form: [docs/findings/lorenz-seebeck.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md)
- Weighted mobility: [docs/findings/weighted-mobility.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md)
- Hall factor: [docs/findings/hall-factor.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md)
- Seebeck coefficient from carrier density: [docs/findings/pisarenko.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md)
- Lorenz number for other scattering: [docs/findings/lorenz-other-scattering.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md)
- Einstein relation and the Fermi level: [docs/findings/einstein-relation.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md)
- Seebeck effective mass: [docs/findings/seebeck-mass.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md)
- The repository, Apache 2.0: [github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius)
