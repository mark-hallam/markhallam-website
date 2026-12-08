---
title: "Nullius: an open referee for AI-proposed physics, and ten closed forms from its first day"
date: "2026-12-08"
dek: "I built a referee that will not take an AI's word for a law of physics. In its first day it passed ten formulas that are up to thirty thousand times closer to exact theory than the ones in use, and turned up a link between two problems that are taught apart. Everything is open, and you can run it on your own account."
readMinutes: 9
category: "Research"
number: 19
---

An AI can propose a law of physics in a second and defend it in fluent prose. That is the problem. The write-up reads the same whether the law is right or wrong.

So I built a referee. Nullius takes a proposed law and puts it through three gates. A proof checker (Lean) must certify that the units on both sides agree. The law must hold on data it was not tuned on. And it must meet exact theory at each limit, including the way it approaches the limit. A law that fails any gate is recorded as dead, with the reason. The name is the old motto of the Royal Society: take nobody's word for it.

This page is what the referee passed in its first day, what was already known, and how you can join in.

<aside style="margin:40px 0;padding:24px 28px;border:1px solid #ebeaed;border-radius:14px;background:#fafafa;max-width:64ch;"><div style="font-size:13px;font-weight:600;letter-spacing:0.04em;color:#6b7280;margin-bottom:14px;">AT A GLANCE</div><dl style="margin:0;font-size:16px;line-height:1.55;color:#2c2c54;"><dt style="font-weight:600;color:#0f1419;">Built</dt><dd style="margin:0 0 10px 0;">7 December 2026, in one sitting with Claude</dd><dt style="font-weight:600;color:#0f1419;">First results</dt><dd style="margin:0 0 10px 0;">8 December 2026, within eighteen hours of the first commit</dd><dt style="font-weight:600;color:#0f1419;">Passed all three gates</dt><dd style="margin:0 0 10px 0;">Ten closed-form formulas, each within 0.1% of exact theory</dd><dt style="font-weight:600;color:#0f1419;">Tools</dt><dd style="margin:0 0 10px 0;">Claude Code on a Claude Max subscription (Claude Fable 5.2), Cursor Pro (Grok), about US$110 of Claude API credit</dd><dt style="font-weight:600;color:#0f1419;">Open</dt><dd style="margin:0;">Apache 2.0, with a public ledger of every law judged</dd></dl></aside>

## What it found

Laboratories turn measurements into material properties with a handful of standard relations. The exact versions have no closed form, so people type a fitted formula, or read a table. Each relation has two ends that are known exactly. The method here writes both ends as exact series in the quantity the lab measures, and joins them with one switch that has two tuned numbers.

<div style="overflow-x:auto;margin:28px 0;"><table style="width:100%;border-collapse:collapse;font-size:16px;line-height:1.45;"><tr><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">Quantity</th><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">New closed form</th><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">Formula in use, or best found in print</th></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Critical field of a superconductor against temperature</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.0005%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">the parabola: up to 15%</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Energy gap of a superconductor against temperature</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.010%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">0.29% (Langmann and Triola, 2023); the usual tanh formula: 1.9%</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Resistivity of a metal against temperature (Bloch-Grüneisen)</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.0065%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">about 3% (Goetsch and co-authors, 2012)</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Lorenz number from the Seebeck coefficient</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.05%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">0.33% (Kim and co-authors, 2015, long fit); their short fit, the one in use: 3.65%</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Weighted mobility</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.06%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">1.25% to 3% (Snyder and co-authors, 2020)</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Hall factor</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.03%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">0.69% (Lim and co-authors, 2022)</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Seebeck coefficient from carrier density</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.04%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">0.2% to 2% (Zhu and co-authors, 2021)</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Seebeck effective mass</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.04%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">2.7% (Snyder, Pereyra and Gurunathan, 2022)</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Lorenz number, polar-optical scattering</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.014%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">no Seebeck-based formula found</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Lorenz number, ionised-impurity scattering</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.056%</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">no Seebeck-based formula found</td></tr></table></div>

Every percentage is the largest error against exact single-band or weak-coupling theory, over the whole range. Where a paper states its own accuracy I quote it. Where it does not, the figure is this project's measurement of the printed formula, and the write-up says so.

Here is one of them, the critical field of a superconductor, with `t = T/T_c` and `L = ln(1/t)`:

```
H_c(T) = H_c(0) sqrt( w Hi + (1 - w) Lo )

Hi = 3.0159912 t^2 L^2 exp(0.4540086 L + 0.0920241 L^2 + 0.0211161 L^3 + 0.00406162 L^4)
Lo = 1 - 2.1148126 t^2 + 8 (t/a) K_1(a/t) + 8 K_0(a/t)^2 - 4 (t/a) K_1(2a/t),    a = 1.7638770
w  = exp( -(0.705 (1/t - 1))^10.2 )
```

`K_0` and `K_1` are standard Bessel functions. Every number except 0.705 and 10.2 is exact, a combination of Euler's constant and zeta values. The gap formula gives device quantities directly as well: the critical current of a Josephson junction and the kinetic inductance of a superconducting film come out within 0.013%, where the usual formula is 2.7% off.

## Two problems that turned out to be one

Several of the series had terms that vanish exactly, and nobody had asked why. Asking led somewhere I did not expect.

For the commonest kind of scattering, the Seebeck coefficient of a semiconductor is exactly the entropy per particle of an ideal gas in two dimensions. The equation of state of that gas is known in closed form. So the Seebeck coefficient against conductivity, the curve every thermoelectrics paper plots and fits numerically, has an exact formula:

```
s = pi^2/(3 G) + ln(1 - e^-G) - (2/G) Li_2(e^-G)        s = |S| e/k_B,   G = sigma/sigma_E0
```

The same function can be written with the Bloch-Grüneisen integral, the one that describes how lattice vibrations resist a current in a metal. Electrons and vibrations obey opposite statistics, and here they give the same curve. Two rows of the table above, found separately, are the same mathematics.

There is also an exact relation between conductivity, the Seebeck coefficient and the Lorenz number along a series of doped samples, which holds whatever the scattering exponent, and a one-line rule for which series terms vanish. [The write-up](https://github.com/mark-hallam/nullius/blob/main/docs/findings/exact-relations.md) states each one and what it is good for.

## What is claimed, and what is not

These are formulas for standard models, the same models the formulas in use were fitted to. They are not new laws of nature. A real crystal departs from the model by more than any of these errors. The gain is that the formula stops adding an error of its own.

Most of the ingredients were in print. The limits are textbook. Joining two ends with a switch is the method of Snyder's group and of Pässler. The mathematics of the two-dimensional gas goes back to May in 1964. For each result a separate literature search was run, and then a second reviewer, from a different AI maker, attacked the claims. That review cut several of them down, and the pages now say exactly what was found in print and what was not.

What the searches did not find is the series written in the measured quantity, the joined closed forms at this accuracy, and the reading of the Seebeck coefficient as a two-dimensional entropy. Several books and a few papers behind paywalls were not read, and each page lists them. The claim is "not found in the sources checked". It is not "first".

## How it was checked

- **Lean certificates.** One per formula, in the repository, each re-checkable in a second.
- **Three gates** on every law, with the formulas in use judged by the same gates.
- **An independent script per result** that imports none of the referee's code and recomputes everything at 30 to 50 digits.
- **A second independent calculation** of the headline numbers, written separately.
- **An audit.** Every number printed in the write-ups was recomputed from scratch. It found two real errors of ours, both from one slip in a check script. Both are corrected in the open, and one correction improved a result from 0.38% to 0.09%.
- **The referee checks itself.** `nullius verify` proves its kernel theorems and measures how often it wrongly kills a true law. 202 tests run on Linux and on Apple silicon.

## How it was made

I am a founder, not a physicist. I built Nullius on 7 December 2026 in one sitting with Claude, and committed it at 10:59 that night. Then I handed it to Claude Code and went to bed.

The work since has run on ordinary accounts: Claude Code on a Claude Max subscription, with Claude Fable 5.2 throughout, and Cursor on a Pro plan with Grok. About US$110 of Claude API credit paid for the automated campaigns in which a model proposes laws and the gates judge them.

The pattern that worked is the one I use for everything. One agent runs the project. It hands each question to a fresh investigator with a written brief, checks the answer with code of its own, and sends a separate agent to search the literature before anything is called a result. A second agent from a different maker, Cursor with Grok, ran its own verification across the code and wrote the prior-art reports. Where the two disagreed, the stricter reading went on the page.

Ten formulas and one connection, in a day, on two subscriptions. The limit was never ideas. It was usage: the subscription cap was reached twice that day, and the work stopped until it reset.

## Join in

That is why this is open. One person's allowance is the bottleneck, and the method runs on anyone's.

- **Check a result.** Each [write-up](https://github.com/mark-hallam/nullius/tree/main/docs/findings) names a script. Run it. If a number is wrong, open an issue.
- **Read what I could not.** Each page lists the papers and books that were not opened. If you have library access and one of them already holds a formula, that is a contribution, and the page will be corrected and credit you.
- **Run a campaign on your own account.** `scripts/discover.py` points your own Claude, Cursor or API usage at an open problem, with a spending cap you set. `nullius loop` does a single session. Nothing passes through me, and no key leaves your machine.
- **Add to the ledger.** `nullius submit` sends what you judged, survivors and kills alike, to the [public ledger](https://github.com/mark-hallam/nullius-ledger). Every record is re-judged automatically before it is accepted and carries your name. A dead law recorded is a law nobody has to pay to try again.
- **Bring a problem.** A pack is one file: a relation that can be computed exactly, the formula people use for it, and its limits. If your field has a fitted formula or a lookup table where both ends are known, it is a candidate.

```bash
git clone https://github.com/mark-hallam/nullius && cd nullius
pip install -e ".[all]"
nullius judge bcs-critical-field candidates/bcs_critical_field.json
nullius loop bcs-gap --rounds 3
```

If a hundred people each spent one evening's allowance on a different problem, with a referee that takes nobody's word, the ledger would hold more checked results in a week than I can produce in a year.

## Sources

**The project**

- Code, Apache 2.0: [github.com/mark-hallam/nullius](https://github.com/mark-hallam/nullius)
- Every write-up, with its proof and check script: [docs/findings](https://github.com/mark-hallam/nullius/tree/main/docs/findings)
- The public ledger: [github.com/mark-hallam/nullius-ledger](https://github.com/mark-hallam/nullius-ledger)
- How the referee is verified: [docs/VERIFICATION.md](https://github.com/mark-hallam/nullius/blob/main/docs/VERIFICATION.md)
- The earlier page on the first seven results: [What a frontier lab would type](/writing/what-the-first-night-with-nullius-found)

**The write-ups**

- [Critical field of a superconductor](https://github.com/mark-hallam/nullius/blob/main/docs/findings/bcs-critical-field.md)
- [Superconducting gap](https://github.com/mark-hallam/nullius/blob/main/docs/findings/bcs-gap.md)
- [Bloch-Grüneisen resistivity](https://github.com/mark-hallam/nullius/blob/main/docs/findings/bloch-gruneisen.md)
- [Lorenz number](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-seebeck.md) and [other scattering](https://github.com/mark-hallam/nullius/blob/main/docs/findings/lorenz-other-scattering.md)
- [Weighted mobility](https://github.com/mark-hallam/nullius/blob/main/docs/findings/weighted-mobility.md)
- [Hall factor](https://github.com/mark-hallam/nullius/blob/main/docs/findings/hall-factor.md)
- [Seebeck coefficient from carrier density](https://github.com/mark-hallam/nullius/blob/main/docs/findings/pisarenko.md)
- [Seebeck effective mass](https://github.com/mark-hallam/nullius/blob/main/docs/findings/seebeck-mass.md)
- [Exact relations behind the closed forms](https://github.com/mark-hallam/nullius/blob/main/docs/findings/exact-relations.md)
- [Einstein relation](https://github.com/mark-hallam/nullius/blob/main/docs/findings/einstein-relation.md), where a 1989 formula is already as accurate

**Earlier work these results rest on**

- Kim, Gibbs, Tang, Wang and Snyder, *APL Materials* 3, 041506 (2015): the Lorenz number from the Seebeck coefficient.
- Snyder, Snyder, Wood, Gurunathan, Snyder and Niu, *Advanced Materials* 32, 2001537 (2020): weighted mobility.
- Kang and Snyder, arXiv:1710.06896 (2017): the charge-transport model.
- Lim and co-authors, *ACS Applied Energy Materials* 5, 4036 (2022): the Hall factor from the Seebeck coefficient.
- Zhu and co-authors, *npj Computational Materials* 7, 116 (2021); Novitskii and Mori, arXiv:2502.03837 (2025): the Seebeck coefficient against carrier density.
- Snyder, Pereyra and Gurunathan, *Advanced Functional Materials* 32, 2112772 (2022): the Seebeck effective mass.
- Chang and Izabelle, *Journal of Applied Physics* 65, 2162 (1989): the Fermi level and the Einstein relation.
- Price, *IBM Journal of Research and Development* 1, 147 (1957); Das Sarma and Lin, arXiv:2610.41101 (2026): the Lorenz number as a variance, and its series.
- Pässler, *Recent Progress in Materials* 3(4), 042 (2021): the two-branch method, for the Debye function.
- Goetsch, Anand, Pandey and Johnston, *Physical Review B* 85, 054517 (2012); Deutsch, *Journal of Physics A* 20, L811 (1987): the Bloch-Grüneisen function.
- Abrikosov, Gor'kov and Dzyaloshinskii, *Methods of Quantum Field Theory in Statistical Physics* (1965); Vagov, Shanenko, Milošević, Axt and Peeters, *Physical Review B* 85, 014502 (2012); Wilson and Das, arXiv:1404.5787 (2014): the two ends of the superconducting gap and critical field.
- Langmann and Triola, *Physical Review B* 108, 104503 (2023); Gross and co-authors, *Zeitschrift für Physik B* 64, 175 (1986): earlier gap formulas.
- Johnston, *Superconductor Science and Technology* 26, 115011 (2013); Sheahen, *Physical Review* 149, 368 (1966): the critical field.
- Viefers, Ravndal and Haugset, arXiv:hep-th/9408011 (*American Journal of Physics*, 1995); May, *Physical Review* 135, A1515 (1964); Lee, *Physical Review E* 55, 1518 (1997): the two-dimensional ideal gases and their equivalence.
