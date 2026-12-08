---
title: "Better formulas, found using AI"
date: "2026-12-08"
revised: "2026-12-08"
dek: "AI can invent a scientific formula in a second, and it sounds just as sure when it is wrong. I built a free tool that checks the formula instead of trusting it. In its first day it approved ten formulas that are far more accurate than the ones scientists use now. Here is what that means in plain words, and how you can join in."
readMinutes: 11
category: "Research"
number: 19
---

Ask an AI for a formula and it will give you one in a second. It will also explain, calmly and clearly, why the formula is right. The trouble is that it sounds exactly the same when the formula is wrong.

So I built a referee. It is called Nullius, from an old science motto that means "take nobody's word for it". You give it a formula. It does not read the explanation. It runs three checks, and the formula either passes or it is thrown out.

On its first day, the referee approved ten formulas that are much more accurate than the ones scientists and engineers use today. This page explains what that means, without the maths.

<aside style="margin:40px 0;padding:24px 28px;border:1px solid #ebeaed;border-radius:14px;background:#fafafa;max-width:64ch;"><div style="font-size:13px;font-weight:600;letter-spacing:0.04em;color:#6b7280;margin-bottom:14px;">AT A GLANCE</div><dl style="margin:0;font-size:16px;line-height:1.55;color:#2c2c54;"><dt style="font-weight:600;color:#0f1419;">Built</dt><dd style="margin:0 0 10px 0;">7 December 2026, in one sitting with Claude</dd><dt style="font-weight:600;color:#0f1419;">First results</dt><dd style="margin:0 0 10px 0;">8 December 2026, within eighteen hours of the first commit</dd><dt style="font-weight:600;color:#0f1419;">Passed all three checks</dt><dd style="margin:0 0 10px 0;">Ten formulas, each within 0.1% of the exact answer</dd><dt style="font-weight:600;color:#0f1419;">Tools</dt><dd style="margin:0 0 10px 0;">Claude Code on a Claude Max subscription (Claude Fable 5.2), Grok Build, about US$110 of Claude API credit</dd><dt style="font-weight:600;color:#0f1419;">Open</dt><dd style="margin:0;">Apache 2.0, with a public ledger of every law judged</dd></dl></aside>

## The problem these formulas solve

Scientists who design things like computer chips, power cables and superconducting magnets need to turn a measurement into a useful number, many times a day. For example: I measured this voltage, so how much heat are the electrons carrying?

Physics has an exact answer to each of these questions. But the exact answer is slow and awkward. It needs a computer to grind through a long calculation every single time.

So people use a shortcut: a short formula you can type into a spreadsheet. Shortcuts are fast, but they are only roughly right. Some are a few percent off. One popular shortcut is 15% off in part of its range. In careful work, that error ends up inside the result.

## What Nullius found

Ten new shortcuts. Each is about as short as the old one, and each is far closer to the exact answer.

<div style="overflow-x:auto;margin:28px 0;"><table style="width:100%;border-collapse:collapse;font-size:16px;line-height:1.45;"><tr><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">What the formula works out</th><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">Formula people use today</th><th style="text-align:left;padding:10px 12px 10px 0;border-bottom:1px solid #d1d5db;font-size:13px;font-weight:600;color:#6b7280;">New formula</th></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How strong a magnet a superconductor can take before it stops working, as it warms up</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">15% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.0005% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How strongly a superconductor holds its special state, as it warms up</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">1.9% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.01% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How much a metal wire resists electricity as temperature changes</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">about 3% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.0065% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How much of a material's heat is carried by its electrons</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">3.65% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.05% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">A score used to rank materials that turn heat into electricity</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">about 3% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.06% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">A correction needed to count the charge carriers in a material</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">0.69% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.03% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How the voltage a material gives from heat depends on how it is doped</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">0.2% to 2% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.04% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">How heavy the charge carriers behave</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">2.7% off</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.04% off</td></tr><tr><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;">Two further versions of the heat formula, for other kinds of material</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;white-space:nowrap;">none found</td><td style="padding:10px 12px 10px 0;border-bottom:1px solid #ebeaed;vertical-align:top;font-weight:600;white-space:nowrap;">0.014% and 0.056% off</td></tr></table></div>

"Off" means the biggest gap between the shortcut and the exact answer. In the first row, the shortcut used today can be wrong by 15 parts in 100. The new one is wrong by at most 5 parts in a million.

Why does that matter? Superconductors run MRI scanners and quantum computers. The heat-and-electricity materials turn waste heat into power. The people who design these use the shortcuts every day. A better shortcut means their numbers stop carrying an error that came from the formula and not from the material.

## How the trick works

Each of these questions has two easy ends. At one end the material behaves like a simple metal. At the other end it behaves like a simple insulator. Physics already knows the exact answer at both ends. The hard part is the middle.

The new formulas take the exact answer at each end and join them with a smooth switch, like a dimmer that fades from one to the other. Almost every number in them comes straight from the exact theory. Only two numbers, the ones that set where and how fast the switch turns, are tuned.

## A surprise: two different problems are the same problem

Some of the formulas had pieces that cancelled out to exactly zero, and nobody had asked why. Asking led somewhere I did not expect.

One of the measurements above is the voltage a material gives when one side is hot. It turns out that this voltage follows exactly the same rule as something that looks unrelated: the amount of disorder in a thin, flat layer of gas. Physicists worked out the rule for that gas decades ago.

So a curve that labs fit by computer today has an exact, short formula that was sitting in a different part of physics. The same curve also describes how vibrations inside a metal slow down an electric current. Three topics that are taught separately are one piece of mathematics.

## What I am claiming, and what I am not

I want to be careful here, because this is where AI projects usually overreach.

- **These are not new laws of nature.** They are better shortcuts for calculations physics already knew how to do the slow way.
- **Most of the ingredients were already published.** The exact answers at the two ends are in textbooks. The idea of joining two ends with a switch is other scientists' idea. I list them all at the bottom.
- **What seems to be new** is the specific formulas, how accurate they are, and the link to the flat layer of gas. For each result, one AI searched the scientific literature, and then a second AI from a different company was told to attack the claim. Neither found these formulas in print.
- **I cannot promise they are the first.** A few textbooks and paid-access papers were never read. Each write-up lists them. The honest claim is "not found in what we checked".

## How the referee checks a formula

Three checks, in order.

1. **Do the units make sense?** You cannot add metres to seconds. A separate program that checks mathematical proofs confirms that both sides of the formula measure the same kind of thing.
2. **Does it work on numbers it has never seen?** The formula is tuned on half of the data and tested on the other half.
3. **Does it behave correctly at the extremes?** It must match the exact theory at both ends, and approach each end in the right way.

Then come the checks on the checker. For every result there is a second program, written separately, that recalculates everything from scratch. And I ran an audit that recalculated every number printed in the write-ups. The audit found two mistakes of our own. Both are fixed, in public, and fixing one of them made a formula four times better.

## How it was made

I am a founder, not a physicist. I built Nullius on 7 December 2026 in one sitting, working with Claude, and saved the first version at 10:59 that night. Then I handed the project to Claude Code and went to bed. By the next evening the ten formulas had passed.

It ran on ordinary paid accounts that anyone can buy:

- **Claude Code** on a Claude Max subscription, using the model Claude Fable 5.2 throughout.
- **Grok Build**, a second coding agent from a different maker.
- About **US$110** of extra Claude credit, for runs where the AI proposes formulas by itself and the referee judges them.

The way of working is simple to describe. One AI runs the project. For each question it starts a fresh AI with written instructions, then checks the answer with its own calculation. Before anything is called a result, another AI searches for whether someone has already published it. A second AI from a different company, Grok Build, reviewed the work independently. Where the two disagreed, the more cautious version went on the page.

Ten formulas and one unexpected link, in a day, on two subscriptions. I never ran out of ideas to test. I ran out of usage: the subscription hit its limit twice that day, and everything stopped until it reset.

## Join in

That is why this is open to everyone. One person's AI allowance is the bottleneck, and the method works on anyone's account.

- **Check a result.** Every write-up names one small program. Run it and see the numbers for yourself. If something is wrong, say so.
- **Read what I could not.** Each write-up lists the books and papers nobody on this project could open. If you can get into a university library and one of them already contains a formula, tell me. The page will be corrected and you will be credited.
- **Lend your AI usage.** You do not send me anything. You run Nullius on your own computer with your own Claude account, or with any other AI by pasting its prompts in. You pick an open problem and how many rounds to run. Your password and keys never leave your computer.
- **Add to the public record.** Everything you test, pass or fail, can go into a shared public list with your name on it. Each entry is automatically re-checked before I accept it, and Nullius reads the list first, so it never spends your usage on a formula someone has already tested. The latest results are on the [findings page](https://mark-hallam.github.io/nullius-ledger/), which rebuilds itself.
- **Bring a problem.** If your field uses a rough formula or a lookup table for something that can be calculated exactly, it is a candidate.

To start, you need a computer with Python, and GitHub's command-line tool if you want to send your results in:

```bash
git clone https://github.com/mark-hallam/nullius && cd nullius
pip install -e ".[all]"
gh repo fork mark-hallam/nullius-ledger --clone
nullius loop bcs-gap --rounds 3 --ledger nullius-ledger
nullius submit runs/bcs-gap/<run> --ledger nullius-ledger --contributor <you> --open-pr
```

The first two lines install it. The third makes your own copy of the shared list. The fourth lets your AI propose formulas while the referee judges them. The last sends what you found.

If a hundred people each spent one evening's AI allowance on a different problem, checked by a referee that takes nobody's word for it, the shared list would hold more checked results in a week than I can produce in a year.

## The formulas, before and after

You do not need to read these to follow the story. They are here so anyone can see exactly what changed, and copy the new one. In each pair the first is the formula people type today and the second is the one the referee approved. "Off" is the biggest gap from the exact answer.

**1. How strong a magnet a superconductor can take, as it warms up**

Used today, 15% off:

```
H_c(T) = H_c(0) (1 - t^2)                                  t = T/T_c
```

New, 0.0005% off:

```
H_c(T) = H_c(0) sqrt( w Hi + (1 - w) Lo )                   t = T/T_c,  L = ln(1/t)

Hi = 3.0159912 t^2 L^2 exp(0.4540086 L + 0.0920241 L^2 + 0.0211161 L^3 + 0.00406162 L^4)
Lo = 1 - 2.1148126 t^2 + 8 (t/a) K1(a/t) + 8 K0(a/t)^2 - 4 (t/a) K1(2a/t)       a = 1.7638770
w  = exp( -(0.705 (1/t - 1))^10.2 )                         K0, K1: Bessel functions
```

**2. How strongly a superconductor holds its special state, as it warms up**

Used today, 1.9% off:

```
Delta(T) = 1.764 k_B T_c tanh( 1.74 sqrt(1/t - 1) )        t = T/T_c
```

New, 0.01% off:

```
Delta(T) = 1.763877 k_B T_c [ w H + (1 - w) Lo ]            t = T/T_c,  L = ln(1/t)

H  = t sqrt( 3.0159912 L exp(0.6810129 L + 0.1582828 L^2 + 0.0357996 L^3) )
Lo = 1 - sqrt(3.562145 t) exp(-1.763877/t) (1 - t/14.11102)
w  = exp( -(0.6 (1/t - 1))^5 )
```

**3. How much a metal wire resists electricity as temperature changes**

Used today, about 3% off:

```
rho(T) = A (T/Theta)^5 J(Theta/T), with J replaced by a ratio of two polynomials
that has 12 fitted numbers (Goetsch and co-authors, 2012; too long to print here)
```

New, 0.0065% off:

```
rho(T) = A (T/Theta)^5 J(x)                                 x = Theta/T
J  = w H + (1 - w) L,        w = 1 / (1 + sinh(x/4.405)^9.55)

H  = (x^4/4) (1 - 13 x^2/720) / (1 + 3 x^2/80)
L  = 124.4313306 - exp(-x) (x^5 + 5 x^4 + 20 x^3 + 60 x^2 + 120 x + 120)
```

**4. How much of a material's heat is carried by its electrons**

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

**5. A score used to rank materials that turn heat into electricity**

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

**6. A correction needed to count the charge carriers in a material**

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

**7. How the voltage a material gives from heat depends on how it is doped**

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

**8. How heavy the charge carriers behave**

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

**9. The heat formula again, for two other kinds of material**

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

In the formulas that use `s`: `s` is the voltage the material gives per degree of temperature difference, divided by 86.17 microvolts per degree. `exp` is the exponential function, `ln` the natural logarithm, `sinh` and `tanh` the hyperbolic functions on any scientific calculator.

## For specialists

The plain names above stand for these, each with its full statement, formula, proof and check program: the BCS thermodynamic critical field and energy gap; the Bloch-Grüneisen resistivity; and, for a single parabolic band, the Lorenz number from the Seebeck coefficient (acoustic, polar-optical and ionised-impurity scattering), the weighted mobility, the Hall factor, the Seebeck coefficient against carrier density, and the Seebeck effective mass. The link is that the acoustic-phonon Seebeck coefficient is the entropy per particle of a two-dimensional ideal Fermi gas, which also equals a Bloch-Grüneisen integral. All percentages are the largest relative error against exact theory over the whole range. Where a published paper states its own accuracy, that is quoted in the write-up; otherwise the figure is this project's measurement.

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
