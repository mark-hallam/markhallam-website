---
title: "What the first night with Nullius found"
date: "2026-12-08"
revised: "2026-12-08"
dek: "The first seven formulas my AI referee approved, in plain words: what each one is for, how much better it is than the one in use, and what was already known. The fuller story is in a later article."
readMinutes: 5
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
