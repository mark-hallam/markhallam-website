---
title: "What the first night with Nullius found"
date: "2026-12-08"
revised: "2026-12-08"
dek: "The first seven formulas my AI referee approved, in plain words: what each one is for, how much better it is than the one in use, and what was already known. The fuller story is in a later article."
readMinutes: 8
category: "Case study"
number: 18
---

This page covers the first night. The full story, with ten formulas, how it was made and how to join in, is here: [Better formulas, found using AI](/writing/nullius-an-open-referee-for-ai-proposed-physics).

## The idea

AI can invent a scientific formula in a second, and it sounds just as sure when it is wrong. I wanted a referee that would check the formula and ignore the confident write-up. That referee is Nullius. The name is an old science motto: take nobody's word for it.

It runs three checks. Do the units make sense, confirmed by a separate program that checks mathematical proofs. Does the formula work on numbers it was never shown. And does it match exact theory at the extremes. I built it with Claude, and the code is free and open.

## What these formulas are for

Some materials turn heat into electricity. Warm one side and a voltage appears. Scientists who study them take a few measurements and then need to work out other things they cannot measure directly, such as how much of the heat is carried by electrons.

Physics has an exact way to work each of these out, but it is slow, so people type a short formula that is roughly right. The first night, Nullius approved seven short formulas that are much closer to the exact answer.

## The first one, as an example

A lab measures the voltage a material gives from heat. It then wants to know how much heat the electrons carry. The shortcut most labs type dates from 2015 and is up to 3.65% off. The same authors gave a longer one that is 0.33% off. This one is at most 0.05% off:

<figure class="formula">
<img class="formula-light" src="/assets/nullius/lorenz-light.png" width="1680" height="928" alt="L equals (k_B over e) squared, times C plus (M minus C) over 1 plus (sinh s over 0.635) to the 7. M equals pi squared over 3, minus s squared. C equals 2 plus one quarter e to the (2 minus s). s equals the absolute value of S, times e over k_B.">
<img class="formula-dark" src="/assets/nullius/lorenz-dark.png" width="1680" height="928" alt="" aria-hidden="true">
<figcaption>Lorenz number</figcaption>
</figure>

You do not need to read it. The point is that it is short enough to paste into a spreadsheet, and nearly every number in it comes straight from the exact theory. Only two numbers, 0.635 and 7, were tuned.

An earlier attempt was within 0.1% and the referee still rejected it, because it behaved wrongly at one extreme. That is the referee doing its job.

## All seven

"Off" means the biggest gap between the shortcut and the exact answer.

- **How much heat the electrons carry.** New formula 0.05% off; the one in use 3.65% off.
- **The same, for two other kinds of material.** New formulas 0.014% and 0.056% off. Using the standard formula on these materials is up to 33% and 50% off.
- **A score for ranking these materials.** New formula 0.06% off; the one in use about 3% off.
- **A correction for counting the charge carriers.** New formula 0.03% off; a 2022 formula 0.69% off.
- **How the voltage depends on how the material is doped.** New formula 0.04% off; the two textbook formulas are up to 13% off in the range that matters, and a 2021 formula 0.2% to 2% off.
- **How heavy the charge carriers behave.** New formula 0.04% off, with a shorter version 0.09% off; the one in use 2.7% off.
- **How quickly carriers spread out.** New formula 0.037% off. A formula from 1989 is already about this accurate, so this one is not an improvement and I do not count it as one.

## The formulas, before and after

You do not need to read these to follow the story. They are here so anyone can see exactly what changed, and copy the new one. In each pair the first is the formula people type today and the second is the one the referee approved. "Off" is the biggest gap from the exact answer.

**1. How much of a material's heat is carried by its electrons**

Used today, 3.65% off:

```
L = 1.5 + exp( -|S| / 116 )                                L in 10^-8 W Ohm/K^2, S in µV/K
```

New, 0.05% off:

```
L = (k_B/e)^2 [ C + (M - C) / (1 + (sinh(s)/0.635)^7) ]     s = |S| e/k_B   (S is the measured voltage per degree; k_B/e = 86.17 µV/K)

M = pi^2/3 - s^2
C = 2 + exp(2 - s)/4
```

**2. The heat formula again, for two other kinds of material**

Used today, up to 33% and 50% off (the standard formula, used outside the material it was made for):

```
L = 1.5 + exp( -|S| / 116 )
```

New, 0.014% and 0.056% off:

```
L = (k_B/e)^2 [ C + (M - C) / (1 + (sinh(s)/a)^m) ]

First kind:    M = pi^2/3 - s^2/5
               C = 3 + (13/1728) u^2 / (1 + (11/52) u)                    u = exp(3 - s),  a = 0.864, m = 5.88
Second kind:   M = pi^2/3 + s^2/15 + 16 s^4 / (225 pi^2)
               C = 4 - u/8 + (347/15552) u^2 / (1 + (701/2776) u)         u = exp(4 - s),  a = 3.16,  m = 4.6
```

**3. A score used to rank materials that turn heat into electricity**

Used today, about 3% off:

```
mu_w = K sigma g,      K = 3 h^3 / (8 pi e (2 m_e k_B T)^(3/2))
g = exp(s - 2) / (1 + exp(-5 (s - 1)))  +  (3 s/pi^2) / (1 + exp(5 (s - 1)))
```

New, 0.06% off:

```
mu_w = K sigma g,      K as before
g = C + (M - C) / (1 + (2 sinh(s/2)/0.72)^7.5)

M = 3 s/pi^2
C = exp(s - 2) - exp(2 - s)/72
```

**4. A correction needed to count the charge carriers in a material**

Used today, 0.69% off:

```
r_H = 1.17 - 0.216 / (1 + exp( (|S| - 101) / 67.1 ))       S in µV/K
```

New, 0.03% off:

```
r_H = C + (M - C) / (1 + ((3/2) sinh(s/2))^4.8)             u = exp(2 - s)

M = 1 + 3 s^2 / (4 pi^2)
C = (3 pi/8) (1 - (3 sqrt(2)/4 - 1) u)
```

**5. How the voltage a material gives from heat depends on how it is doped**

Used today, up to 13% off (textbook pair); 0.2% to 2% (2021):

```
s = 2 - ln p                 lightly doped        p = n/N_c  (how heavily doped)
s = pi^2 / (3 t)             heavily doped        t = (3 sqrt(pi) p/4)^(2/3)
s = ln(1.075 + e^2/p)        Zhu and co-authors, 2021
```

New, 0.04% off:

```
s = C + (M - C) / (1 + (9.04/p)^7)

C = 2 - ln p + p (0.146447 + 0.036502 p) / (1 + 0.336092 p + 0.013859 p^2)
M = (pi^2 / (3 t)) (1 + pi^2 / (12 t^2))
```

**6. How heavy the charge carriers behave**

Used today, 2.7% off:

```
m*/m_e = 0.924 (300 K/T) (n_H / 10^20 cm^-3)^(2/3) q
q = 3 (exp(s - 2) - 0.17)^(2/3) / (1 + exp(-5 (s - 1/s)))  +  s / (1 + exp(5 (s - 1/s)))
```

New, 0.09% off (a longer version: 0.04%):

```
m* = (h^2 / (2 k_B T)) (n_H / (4 pi))^(2/3) q               u = exp(2 - s)
q = C + (M - C) / (1 + (s/0.926)^6.66)

M = (3/2)^(2/3) (3 s/pi^2) (1 + 3 s^2/(8 pi^2))^(-2/3)
C = (3 sqrt(pi)/4)^(2/3) exp(2 (s - 2)/3) (1 - 0.0614325 u) / (1 + 0.0766387 u)
```

**7. How quickly charge carriers spread out**

Used today, 0.05% off (a 1989 formula, already this good; it is not printed here because only its summary could be read). The simple textbook rule is::

```
D/mu = k_B T / e
```

New, 0.037% off (about the same as the 1989 formula, so not an improvement):

```
D/mu = (k_B T/e) [ M + (C - M) / (1 + (u/7)^5.5) ]           u = n/N_c,  v = (3 sqrt(pi) u/4)^(2/3)

C = 1 + (sqrt(2)/4) u + (3/8 - 2 sqrt(3)/9) u^2 + (3/8 + 5 sqrt(2)/16 - sqrt(6)/3) u^3
M = 2 v/3 + pi^2 / (18 v)
```

In the formulas that use `s`: `s` is the voltage the material gives per degree of temperature difference, divided by 86.17 microvolts per degree. `exp` is the exponential function, `ln` the natural logarithm, `sinh` and `tanh` the hyperbolic functions on any scientific calculator.

## What was already known

Most of it. The exact theory is in textbooks, and so are the answers at the two extremes that each formula joins together. Other scientists had already published shortcuts that join the two ends; theirs were less accurate. Each write-up names them.

What a literature search on 8 December 2026 did not find is these specific formulas. Some books and paid-access papers were not read, and each write-up lists them. So the claim is "not found in what we checked". It is not "first".

These are also formulas for a simplified model of a material, the same model the existing shortcuts were built for. A real crystal is more complicated than the model. The gain is that the formula stops adding an error of its own.

## How the numbers were checked

Every percentage on this page comes from a separate program that does not use the referee's code. It works out the exact answer to many more digits than a calculator holds and reports the biggest gap.

Later the same day an audit recalculated every number in the write-ups from scratch. It found two mistakes of ours, and this page was corrected. One fix made the shorter carrier-weight formula four times better.

The referee's own tests, 202 of them, pass on both Linux and Mac.

## For specialists

In order above: the Lorenz number from the Seebeck coefficient for a single parabolic band with acoustic-phonon scattering; the same for polar-optical-like and ionised-impurity scattering; the weighted mobility; the Hall factor; the Seebeck coefficient against carrier density (the Pisarenko relation); the Seebeck effective mass; and the generalised Einstein relation. Errors are the largest relative error against the exact Fermi-Dirac integrals over the whole range. Where a paper states its own accuracy the write-up quotes it; otherwise the figure is this project's measurement of the printed formula.

## Sources

- Lorenz number, the series, and the longer form: [docs/findings/lorenz-seebeck.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md)
- Weighted mobility: [docs/findings/weighted-mobility.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md)
- Hall factor: [docs/findings/hall-factor.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md)
- Seebeck coefficient from carrier density: [docs/findings/pisarenko.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md)
- Lorenz number for other scattering: [docs/findings/lorenz-other-scattering.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md)
- Einstein relation and the Fermi level: [docs/findings/einstein-relation.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md)
- Seebeck effective mass: [docs/findings/seebeck-mass.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md)
- The repository, Apache 2.0: [github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius)
