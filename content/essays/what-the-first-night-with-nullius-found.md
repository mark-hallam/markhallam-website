---
title: "What a frontier lab would type"
date: "2026-12-08"
revised: "2026-12-08"
dek: "Seven closed forms from the first night Nullius ran. What a lab would type, what was already in print, and the check beside the formula."
readMinutes: 7
category: "Case study"
number: 18
---

A lab measures the Seebeck coefficient, the voltage a temperature difference makes, and then it needs the Lorenz number. Multiply that by the electrical conductivity and the temperature and you have the electronic thermal conductivity. Subtract it from the measured thermal conductivity and what remains is the lattice. The formula people type for this is a fit from 2015. On the model it was fitted to, its largest error is 3.65%, at 217 µV/K.

I wanted a referee that would refuse a formula on the strength of a confident write-up. An AI can propose a law in a second. I want that law checked on numbers it was never shown, by a second program written apart from the first. That referee is Nullius. The first night it ran, it came back with seven results. This is how I would hand them to a lab.

## What the lab is trusting

Nullius puts a proposed law through three gates. The units have to agree, and a Lean proof checker confirms that. The law has to hold on data it was not tuned on. It has to meet the exact theory at each limit, including the way it gets there.

The name is the old motto: take nobody's word for it. The code is open, under the Apache 2.0 licence. I built it with Claude. The gates do the judging.

[Nullius on GitHub](https://github.com/mark-hallam/nullius). The write-ups are in [docs/findings](https://github.com/mark-hallam/nullius/tree/main/docs/findings).

## The number they type first

One parabolic band, acoustic-phonon scattering. That is the model behind the 2015 fit, and it is the model in the figure. Set `s = |S| e / k_B`, with `k_B/e = 86.1733 µV/K`.

<figure class="formula">
<img class="formula-light" src="/assets/nullius/lorenz-light.png" width="1680" height="928" alt="L equals (k_B over e) squared, times C plus (M minus C) over 1 plus (sinh s over 0.635) to the 7. M equals pi squared over 3, minus s squared. C equals 2 plus one quarter e to the (2 minus s). s equals the absolute value of S, times e over k_B.">
<img class="formula-dark" src="/assets/nullius/lorenz-dark.png" width="1680" height="928" alt="" aria-hidden="true">
<figcaption>Lorenz number</figcaption>
</figure>

That is the number a lab pastes into the notebook. On 20,000 points, from 0.001 µV/K to 4050 µV/K, the largest error is 0.050%, at 55 µV/K. The 2015 fit is Kim and co-authors, *APL Materials*.

Both ends are the ends of the exact integral. In a metal the Lorenz number is Sommerfeld's value minus `s` squared, up to a remainder that is exponentially small. That approximation was already in print. In a semiconductor the series kept here is `2 + exp(2 - s) / 4`, and on this expansion the next two powers are zero. That series, written in the Seebeck coefficient, was not found in the sources checked. The two numbers in the switch, 0.635 and 7, were chosen to make the largest error as small as possible.

A longer form from the same night stays inside 0.005% on the simulation gate. The short form in the figure is the one to paste. The series, the table, and the script are in the [write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md).

An earlier version stayed inside 0.1%, and the gates still killed it. The approach to the semiconductor limit was wrong. The formula above is the one that got through.

## How a lab would use the other six

Same setting unless the line says otherwise: one parabolic band, acoustic-phonon scattering. The percentage is the largest error against the exact integrals.

**The scattering is something else.** Polar-optical scattering, or ionised impurities, and the formula above is the wrong model: 32.7% off and 49.5% off at the far end of the grid. A lab that knows its scattering switches. The closed forms for those two are 0.0136% off at 40 µV/K, and 0.0562% off at 101 µV/K. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md).

**Ranking one material against another.** Weighted mobility is the number the field compares. Snyder, Snyder, Wood, Gurunathan, Snyder and Niu (2020) already join the two ends and state that their fit is within 3% above 20 µV/K. On this grid that fit is 3.2% off in the range they stated, and it is not the formula to use for a metal. The closed form is 0.057% off at its worst, at 89 µV/K. The correction past their classical end, and the switch, were not found in the sources checked. The reduced chemical potential comes out of the same expression, with no root to solve: `eta = ln(exp(1/g) - 1)`. That misses the exact level by 0.00062, as a fraction of the larger of 1 and the level. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md).

**A Hall reading into a carrier density.** The Hall voltage gives a density `n_H`. The true density is that times the Hall factor. The exact factor runs from 1 in a metal to 3π/8, about 1.178, in a non-degenerate semiconductor. Setting it to 1 or to 1.18 misses an end by about 15% and 18%. Those two limits, and the integral that connects them, were already in print. A sigmoid published in 2022 is 0.69% off at the edge of the grid, and it does not land on either limit. The short closed form is 0.031% off at its worst, at 51 µV/K, and the density is `n = r_H / (e |R_H|)`. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md).

**Seebeck against doping.** This is the curve in the papers. The two textbook formulas are each good at one end. In the middle, where the materials work, the better of the two is 13% off in the Seebeck coefficient, at 145 µV/K. Novitskii and Mori had already put that gap at about 13% near the same place. The formula for the whole range takes a carrier density and returns the Seebeck coefficient. Its largest error is 0.0395%, at 74 µV/K. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md).

**Diffusion, and where the Fermi level sits.** The Einstein relation ties the diffusion coefficient to the mobility as the doping changes. The closed form is 0.037% off at its worst. A companion formula for the Fermi level misses the exact level by 0.00002, as a fraction of the larger of 1 and the level. The classical series is Joyce and Dixon's, and the radicals through the fourth term are already in print. Nilsson's formula from 1973 is one earlier closed form. On the range used here it misses the level by up to 0.006 and the Einstein ratio by 0.8%, which is this project's own differentiation of it, not a number Nilsson stated. Chang and Izabelle, Van Cong and Debiais, Antia, and Fukushima are tighter on the errors they state. Tables of coefficients beat a short formula. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md).

**A mass from two measurements.** The Seebeck effective mass is read from the Seebeck coefficient and the Hall density. The 2022 formula is 2.70% off at its worst, and it has no real value below about 20 µV/K. The form the gates kept is 0.039% off, at 50 µV/K. The script shipped with the write-up checks a shorter form. An audit later the same day found that its second-order coefficient had been mis-derived; corrected, the short form is 0.09% off at 107 µV/K. The 0.039% figure is the longer form. [Write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md).

## The check beside the formula

Lean checks that the units agree. That is the whole of the proof. I compiled the seven certificate files in the repository. Each one goes through. Each one depends only on `propext`, `Classical.choice` and `Quot.sound`, the three axioms the project treats as standard. A certificate says the two sides of the law have the same physical dimension.

The 0.039% effective-mass law has no certificate file. The same unit gate accepted it inside the test suite.

The percentages on this page come from scripts that do not import the referee. They evaluate the exact integrals at high precision and report the largest error. I re-ran those scripts, and the gate tests, before writing the numbers above.

On the commit that published the formulas, the suite passed on GitHub: 178 tests, on Linux and on Apple silicon, and the referee's own quick check passed on both.

## The honest part

These are closed forms for a model, the same model the formulas in use were fitted to. A real crystal is a harder object than that model. The gain is that the formula stops adding an error of its own, and the limits it approaches are the right limits.

The integrals, and the limits at each end, were already in print. Kim, Snyder and his coauthors, May and Snyder, Joyce and Dixon, and the textbooks had the pieces. What a search on 8 December 2026 did not find is the series written in the Seebeck coefficient or the carrier density, and the fitted switch that joins the two ends. Kim's supplement, Lim's paper, the 2022 mass paper, and the standard books were not opened. "Not found in the sources checked" is the claim. "Unpublished" and "first" are not.

The two numbers in each switch were chosen to make the largest error as small as possible. The write-up for each formula names the predecessor.

## The code

[github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius). If you check one file first, make it a write-up in [docs/findings](https://github.com/mark-hallam/nullius/tree/main/docs/findings), then run the script it names.

## Sources

- Lorenz number, the series, and the longer form: [docs/findings/lorenz-seebeck.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md)
- Weighted mobility: [docs/findings/weighted-mobility.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md)
- Hall factor: [docs/findings/hall-factor.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md)
- Seebeck coefficient from carrier density: [docs/findings/pisarenko.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md)
- Lorenz number for other scattering: [docs/findings/lorenz-other-scattering.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md)
- Einstein relation and the Fermi level: [docs/findings/einstein-relation.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md)
- Seebeck effective mass: [docs/findings/seebeck-mass.md](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md)
- The repository, Apache 2.0: [github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius)
