# Findings

Everything below is reproducible from the repository; each section names the file that holds the full numbers. "rho0" is the peak energy density of the smoothed shell, 1.36e40 J/m³ at the authors' settings; pressures are quoted as fractions of it unless stated.

## 1. MATLAB and Python compute the same thing to the last digit

The question "is precision lost by moving the solver out of MATLAB" was answered with a measurement. WarpFactory's solver was ported line for line to NumPy and both were run on an Alcubierre bubble with a closed-form answer, on identical grids.

| Quantity | MATLAB R2026b, on GitHub's runner | NumPy port |
|---|---|---|
| Peak exact energy density | 1.9287662009388742e+39 | 1.9287662009388742e+39 |
| Max error over peak | 0.16329873156634336 | 0.16329873156634336 |
| RMS error over peak | 0.016803895148880661 | 0.016803895148880678 |

The method's real limits are elsewhere: grid resolution sets a percent-level error at the authors' standard spacing, double precision has a floor near 1e-8, and single precision, the default of most Python GPU libraries, cannot even represent the output. Source: `work/precision-probe/RESULTS.md`.

## 2. The critique's derivation and the authors' code disagree about a boundary condition

The critique's Appendix B imposes a lapse of exactly one at the shell's inner face as well as the Schwarzschild match outside, and derives a negative pressure at the inner face. The lapse of a static spacetime can be normalised once; WarpFactory normalises it outside and lets the cavity's clock run slow, at 0.76 of the rate at infinity. Three values of the inner pressure, for the paper's shell:

| Route | Inner-face pressure over rho0 |
|---|---|
| TOV integrated inward from zero outer pressure, lapse matched outside (what the paper's text describes) | +0.073 |
| WarpFactory's actual code | +0.095 |
| The critique's equation (B.6) | -0.184 |

The elementary objection stands either way: a fluid face against vacuum must carry zero pressure, TOV makes pressure rise inward, so an isotropic hollow fluid shell cannot be static. The paper concedes exactly this and answers with hoop stress. Source: `work/notes/02-hollow-shell.md`, `work/hollow-shell/tov_hollow.py`. **Update, 27 October:** asked about it, the critique's authors replied that imposing a lapse of one at the inner face is indeed an imprecision and a loss of generality, which they have removed in a revised version to appear on arXiv within weeks; they add that other mistakes in the paper remain and that the broader message of their Error 18 stands, which is also our reading.

## 3. The code does not do what the text says, in one step

The paper says the initial pressure comes from integrating the TOV equation with the shell's own enclosed mass. The code uses the closed-form pressure of a uniform solid sphere, masked to the shell; at the inner face the two differ by a factor 1.29. Since the profile is then smoothed four times and only serves as a starting guess, this is a text-versus-code discrepancy, not an error in the final object. Everything else in the construction our replica reproduces to 1e-13. Source: `work/shell/compare_profiles.py`.

## 4. What the shell requires: the measurement

The construction fixes the energy density and the radial pressure to its smoothed inputs by design. The only new matter it demands is the tangential pressure, which an equilibrium identity fixes from the same profiles. We computed it that way and read it off WarpFactory's three-dimensional solver independently.

| | Fraction of rho0 | Where |
|---|---|---|
| Radial pressure, peak | 0.077 | 12.1 m |
| Tangential pressure, peak (hoop compression) | 0.194 | 10.3 m, the inner wall |
| Tangential pressure, minimum (slight tension) | -0.009 | 19.1 m |
| Largest pressure relative to the local energy density | 0.385 | 9.6 m |

The 1D identity and the 3D solver agree to 4e-5 of rho0. In SI the hoop compression peaks at 2.6e39 pascal. The dominant energy condition, every pressure below the local energy density, holds with a factor 2.6 to spare, which is the margin behind the paper's statement that the pressures stay below the energy density. These numbers are at the published live script's smoothing; the paper's own figures were made with a slightly narrower one, at which the spike is 0.211 of rho0 (section 11, added 27 October).

![The static shell at the authors' configuration](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shell/hoop_stress.png)

Source: `work/shell/RESULTS.md`, `work/shell/hoop_stress.py`.

## 5. The construction's one knob is what buys the energy conditions

The walls are smoothed by a moving average, and the paper says the smoothing was iterated until the energy conditions held. Sweeping it with the validated replica:

| Inner-wall width, 10 to 90 percent | Tangential pressure, peak | Largest pressure over local energy density |
|---|---|---|
| 0.7 m | 1.28 | 2.86 |
| 1.4 m | 0.66 | 1.44 |
| 2.7 m | 0.35 | 0.74 |
| 5.4 m, the authors' setting | 0.19 | 0.39 |
| 9.3 m | 0.13 | 0.16 |

The hoop stress scales as one over the wall width while the wall is thin, and the dominant energy condition fails below about two metres. Smoothing also adds mass: 1.9 percent at the authors' setting, 28 percent at the widest. Source: `work/shell/sweep_smoothing.py`.

## 6. The paper's remedy, quantified

The paper says a material of limited strength can always be accommodated by making the shell large and less compact. Scaling the mass down at fixed geometry, the required strength-to-energy ratio settles at **0.76 times the compactness** 2GM/(Rc²). Reference ratios: steel 7e-13, graphene 6e-10. A graphene-strength shell therefore needs compactness below about 8e-10, which at the paper's 20 m radius is still 1e19 kg at a thousandth of nuclear density, and bringing the density down to graphene's own requires an Earth-sized, Earth-mass shell. Shrinking the shell does not help: every ratio depends on the compactness alone, and the same shell scaled to half a metre needs the same strength and carries the same shift, with 3e17 kg at nuclear density. What shift such a shell could carry is the computation running now. Source: `work/shell/compactness_scan.py`.

## 7. Counter-rotating rings, taken seriously

Could rotation hold the shell up instead of material strength? One spinning shell supports only its equator. Many rings on many axes, half running each way, cancel the angular momentum and spread the support; the continuum limit is Einstein's 1939 cluster, a swarm of particles on circular orbits with random planes. Every particle is in free fall, so no strength is needed, and the swarm satisfies every energy condition automatically.

| | Fuchs shell as built | Swarm shell, same density |
|---|---|---|
| Radial pressure, peak | 0.077 | 0 |
| Tangential pressure, peak | 0.194 at the inner wall | 0.066 at 18 m |
| Support | material strength | orbital motion, up to 0.46 c at the outer wall |
| Mass | 4.6e27 kg | the same |

The authors' own stress state is another matter. A swarm can produce a stress state only if the pressures obey a stricter condition than the one the paper checks, and only if nothing in it pulls. The first holds at their smoothing with margin 0.15 (while demanding particles at 0.92 c at the inner wall). The second does not: the construction is under a slight pull between 18 and 20 m, and there no swarm produces it (corrected 18 December; until then this paragraph gave the first condition as sufficient; section 15). The inner-wall stress spike turns out to be a feature of the construction's isotropic starting guess, not of the problem. Two Jupiters orbiting at half light speed inside a 20 m shell is impossible logistics rather than impossible material; for the plain matter shell the physics becomes consistent, the engineering no closer. The warp shift is a separate question, and a swarm does not carry it (section 15). One more thing the numbers say: a compactness of one third means the outer radius is six times GM/c², which is exactly the innermost stable circular orbit of the shell's own mass, so the paper's outer wall sits where the swarm's outermost orbits are just barely stable, and any more compact swarm would have unstable outer orbits (a reading of the cluster literature, not a stability analysis of ours). Source: `work/notes/06-counter-rotation.md`, `work/shell/einstein_cluster.py`.

![Two ways to hold up the shell: an elastic solid with hoop compression at its inner wall, and a swarm of particles in orbit](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shell/matter_models.png)

## 9. How much shift the shell can carry, and how that falls with compactness

The paper's remedy for its stress problem is a larger, less compact shell. The remedy is only interesting if such a shell can still carry a meaningful warp shift, so we built the shell at four compactnesses, from the paper's one third down to one hundredth, formed the warp metric at eleven shift values each, and ran two independent checks on every case: WarpFactory's own sampled dominant condition and a direct null check over four thousand directions. (A third, listed here until 18 December as a "swarm realisability test", was half of that test; it fails in the same place. Section 15.)

| Compactness | First failing shift, both readings | In units of compactness |
|---|---|---|
| 1/3, the paper | between 0.030 and 0.033 | 0.09 to 0.10 |
| 1/10 | between 0.0090 and 0.0100 | 0.09 to 0.10 |
| 1/30 | between 0.0030 and 0.0033 | 0.09 to 0.10 |
| 1/100 | between 0.0009 and 0.0010 | 0.09 to 0.10 |

**The allowed shift is about a tenth of the compactness.** The reason is structural: the shift's momentum density is set by the geometry of the shift profile and grows linearly with the shift, while the energy density that has to carry it is set by the mass. Failure arrives where the momentum density reaches about half of the local energy density (corrected 18 December: not the energy density itself), and at that point the stress-energy loses its timelike eigenvector, so the dominant condition and the null condition fail together. The paper's 0.02 passes with every margin at the numerical noise floor; its footnote that 0.02 "is likely not an upper limit" is right by a factor of about 1.6.

Put together with section 6, where the required strength was 0.76 times the compactness: a shell whose material sustains a strength-to-energy ratio s can carry a shift of about 0.13 s from the weight of the shell alone. For graphene that would be 8e-11, roughly 2.5 centimetres per second. Corrected 18 December (section 15): the matter that circulates to make the shift needs strength of its own, which lowers the figure to about a micrometre per second; and the swarm of section 7 does not inherit the paper's ceiling of 0.03, as this paragraph said, because free-falling particles carry only about a tenth of the flow the shift needs. Source: `work/matrix/RESULTS.md`, `work/shift-matter/RESULTS.md`.

![Margins collapse onto one curve against shift over compactness; the ceiling scales with compactness](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/matrix/matrix_fine.png)

## 10. The independent toolkit, run exactly, agrees on every point

WarpFactory decides an energy condition at a grid cell by trying 100 observer directions at 10 speeds and keeping the worst. warpax, An T. Le's Python toolkit, decides it for every observer at once: in the right frame each condition becomes the question whether a 4-by-4 matrix can be made positive by one scalar, which a theorem (the S-lemma) settles without sampling anything and without any cap on observer speed. We handed warpax the same stress-energy WarpFactory had computed, at the same 57,000 cells of the central plane, for all 44 cases of the refined scan and the 24 of the coarse one, by two independent routes: the frame components directly, and the coordinate components rebuilt through WarpFactory's own tetrad, which we ported and checked. The two routes agree to one part in 10^15 of rho0, and warpax's algebraic classification of every cell agrees with our own reading from Part 1. "Exact" here means the observer problem; the stress-energy is still WarpFactory's finite-difference result on its grid, with its noise of about 1e-7 of rho0.

| | WarpFactory's sampled check (Part 1) | warpax, every observer (Part 2) |
|---|---|---|
| The paper's shift, 0.02, all four conditions | passes, margins at the noise floor | passes, margins at the noise floor, 1.2e-7 to 2.2e-7 of rho0 |
| First failing shift at the paper's compactness | between 0.030 and 0.033 | between 0.030 and 0.033 |
| In units of compactness, at all four compactnesses | 0.09 to 0.10 | 0.09 to 0.10, for each of the four conditions |
| Where it fails | | the inner wall at right angles to the shift, 12.3 m out, where the momentum density reaches half the energy density; every failing cell has lost its rest frame (Hawking-Ellis Type IV), and no cell that keeps one fails |

Claims C4 and C5 are closed: the paper's shift satisfies all four conditions for every observer in both toolkits, and the ceiling is where Part 1 put it.

![The central plane at the paper's shift and at the first failing one, seen by the exact check and by the sampled one](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/matrix/exact_maps.png)

*Top row: the paper's shift. Bottom row: the first failing one. Left: the momentum density the shift adds, which peaks in the inner wall at right angles to the direction of travel. Middle: warpax's exact dominant-condition margin, red where some observer sees a violation. Right: WarpFactory's sampled map at the same cells, with the cells only the exact check catches in yellow.*

**What the sampled check misses.** It never misses a failing case, but at the first failing shift the violating region is a thin rim with shallow margins, and there it misses cells:

| Compactness | Cells the exact check flags at the first failing shift | Missed by WarpFactory's dominant map | Depth seen by 100 directions, as a fraction of the exact one |
|---|---|---|---|
| 1/3, the paper | 456 | 5 percent | 93 percent |
| 1/10 | 156 | 20 percent | 78 percent |
| 1/30 | 96 | 27 percent | 59 percent |
| 1/100 | 76 | 66 percent | 44 percent |

One step further up the shift the misses are 3 to 5 percent and the depth is within 4 percent; pooled over every violating case of the coarse scan, with margins up to 80 times rho0, the sampled map misses 0.13 percent of the cells. The sampled check is adequate for the pass-or-fail verdict on a case at this resolution, and not for counting cells or sizing violations near the threshold, the same order of shortfall Le reports for a different metric (93.4 percent detection at a thousand directions). The "factor two" in depth we reported in section 8 on 26 October was a normalisation of WarpFactory's null vectors, not a sampling effect; the sentence there is corrected.

![Exact and sampled margins against shift over compactness, the depth of the null violation, and the miss fraction per case](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/matrix/exact_fine.png)

Source: `work/matrix/RESULTS.md` section 7, `work/matrix/exact_conditions.py`, `work/matrix/exact_maps.py`.

## 11. The paper's own figures next to ours, and what the differences turned out to be

The paper's Figures 4 to 10 are line plots along the y-axis at the authors' configuration: the construction's inputs, the static shell's metric, stress-energy and energy conditions, and the warp shell's metric, stress-energy and energy conditions at the shift of 0.02. We drew the same panels from the Part 1 export on the same axes and put each next to the original (the arXiv version is CC BY 4.0). Every panel is the same picture: the same features at the same radii. Because the paper's curves are vector paths in the PDF, we also read their values exactly rather than by eye, calibrating each panel on its tick marks; baselines that must be zero read zero to a part in ten thousand of the axis.

![Figure 6 of the paper next to ours: the static shell's energy density and pressures along the y-axis](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/wf-reproduction/pairs/fig06_pair.png)

![Figure 9 of the paper next to ours: the warp shell's energy density, pressures, momentum and shears](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/wf-reproduction/pairs/fig09_pair.png)

![Figure 10 of the paper next to ours: the warp shell's four sampled energy conditions](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/wf-reproduction/pairs/fig10_pair.png)

The other pairs are in the repository under `work/wf-reproduction/pairs/`. The exact reading showed something the eye only hints at: the unsmoothed inputs agree to a part in ten thousand, so it is the same shell, but every amplitude in the paper sits 1 to 11 percent above ours, and the excess grows with the sharpness of the feature, 1 percent on the energy-density peak, 2.5 percent on the radial pressure, 10 percent on the hoop-stress spike, 6 percent on the momentum lobes. The cause is in the paper's own input curves: its smoothed density and pressure are narrower than what the published live script produces (inner wall 4.65 m wide against 5.36 m). The construction has exactly two free numbers at fixed geometry and mass, the two smoothing spans, and fitting them to the paper's curves with our validated replica gives spans of 6100 and 3540 samples in a ratio of 1.723, which is the "approximately 1.72" the paper states in a footnote, where the published code carries 1.79 and a span of 4000. Figures 4 and 6 give the same spans independently. Rebuilt at those spans, the replica reproduces the paper's smoothed inputs to 0.02 percent, its hoop-stress spike to 0.14 percent, its wall width to three millimetres and its metric peak to a part in ten thousand.

| | Published live script | Fitted to the paper's figures | The paper's figures, digitised |
|---|---|---|---|
| Smoothing spans, density and pressure | 7160 and 4000 samples, ratio 1.79 | 6100 and 3540, ratio 1.72 | |
| Inner wall, 10 to 90 percent of the plateau | 5.36 m | 4.65 m | 4.65 m |
| Hoop-stress spike, as a fraction of the peak energy density | 0.194 | 0.212 | 0.211 |
| Peak of g22 | 1.421 at 21.7 m | 1.431 at 21.4 m | 1.431 at 21.4 m |

So the published script is not quite the configuration behind the figures: the figures were smoothed about 12 percent less, at the ratio the paper states rather than the one the code has, and their lines were sampled every two millimetres through the centre where the script's grid has 0.2 m cells and no cell at the centre. The physics is unchanged; the hoop stress the shell needs is 0.211 of its peak energy density at the figures' setting rather than the 0.194 of section 4, and the strength a material would need follows it. For the conclusions of this project a tenth on the sharpest feature changes nothing; what matters is that anyone rerunning the published script, as we did, gets the script's numbers rather than the paper's. The figures also settle two earlier points from the paper's own hand: Figure 4's pressure step at the inner radius is the solid-sphere closed form of section 3, and Figures 7 and 10's Null and Weak panels plateau at 2.8 rather than 7 (in units of 10^39 J/m³) because they carry the index inconsistency of section 8. New register row C10. The "same picture" verdict planned for Carlos's eye is decided by these numbers instead, at his request: a non-physicist cannot judge which difference is significant, and with the curves digitised there is nothing left for the eye to add. The numbers behind every pair are in `work/wf-reproduction/comparison.xlsx`. Source: `work/wf-reproduction/RESULTS.md`, `side_by_side.py`, `digitise_paper.py`, `fit_smoothing.py`.

## 12. Does a flattened shell carry more shift? (27 October)

Bobrick and Martire, whose 2021 paper is the framework the shell paper builds on, flatten the Alcubierre bubble along its direction of motion, find its (negative) energy divided by the flattening factor, and write that the same "likely holds" for positive-energy drives. We tested it on the one positive-energy warp shell that exists numerically. A massive shell cannot be flattened the way a shape function can: the empty space around a mass has a fixed form, and squashing it fills it with matter, so a genuinely oblate shell with its own exterior field is a problem in Einstein's equations that neither toolkit solves and that Bobrick and Martire themselves defer. What can be built with the paper's own method is a shell whose cavity and inner wall are reshaped while the exterior stays exactly as it is, so the mass stays exactly what it was. We rebuilt the shell in NumPy that way (the spherical version matches WarpFactory's own export to three parts in 10^11 and reproduces every Part 1 number), reshaped the cavity by axis ratios from 0.5 to 1.25 along the shift, and scanned the shift for each; warpax's exact test confirms the verdict at each bracket.

| Cavity axis ratio (along the motion over across it) | At zero shift | Last passing shift | First failing shift |
|---|---|---|---|
| 0.5 and 0.7 | fail: the wall at the poles would have to carry pressure above its energy density (dominant condition broken by 0.90 and 0.18 rho0) | | |
| 0.8 | passes | 0.0300 | 0.0333 |
| 0.85 | passes | 0.0333 | 0.0350 |
| 0.92 | passes | 0.0300 | 0.0333 |
| 1.0, the paper's sphere | passes | 0.0300 | 0.0317 |
| 1.15 | passes | 0.0267 | 0.0300 |
| 1.25 | fails (dominant condition broken by 3.2 rho0) | | |

The energy conditions allow the cavity to be reshaped by about 15 to 20 percent either way at this compactness. Within that, a 15 percent flattening raises the ceiling by about 10 percent and a 15 percent stretch lowers it by the same; flattening by 20 percent gains nothing, because a second part of the equatorial wall fails first. The shift adds the same momentum density whatever the shape, 0.15 rho0 per 0.01 of shift; what the reshaping changes is the energy density at the critical site, the inner wall at right angles to the motion, by about 15 percent, and that is the whole effect. The mass does not change at all. Every reshaped shell also breaks the trace condition at the polar wall, so none of them could be held up by the swarm of section 7; only a material carrying pressures near its own energy density could. Reshaping the whole wall instead of the cavity, with the transition moved into the outer wall, gives negative energy density at zero shift. So the ceiling of section 9 is robust to a reshaping of ±15 percent within one step, and nothing like the Alcubierre saving appears: that saving shrinks a volume integral of a wall-local density, while the shell's mass is fixed by its exterior and its ceiling by a wall-local ratio. New register row C11. Source: `work/oblate-shell/RESULTS.md` and `oblate_shell.py`; `work/notes/13-flattened-shell.md`.

![The shift ceiling against the cavity's axis ratio: the worst point's null margin against shift per ratio, and the pass/fail bracket per ratio with Part 1's spherical bracket dashed](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/oblate-shell/ceiling_vs_ratio.png)

## 13. Is the shell stable? What the thin-shell version says (9 December)

The paper calls its shell "stable", meaning that it is in balance. Being in balance is not the same as staying there: a pencil on its tip is in balance too. In October 2026 a short paper by Anuar Idrissov solved the simplest version of this shell exactly: all the matter in an infinitely thin wall, flat space inside, the field of a mass outside, which it calls "the simplest model of a subluminal warp drive". It builds on two earlier papers about thin walls of this kind. Three things follow for us.

**A third check of our main number.** For the thin wall, the sideways squeeze it must carry follows from a formula with no simulation, and the only inputs are the mass and how slowly clocks run inside. We had measured that clock rate: 0.762. The formula then predicts that the wall's sideways pressure, added up through its thickness, is 0.078 of its energy density added up the same way. Our measurement gives 0.077. The hoop stress now rests on three routes: the equilibrium identity, the authors' own solver, and the textbook thin-shell conditions.

**A second demand on the material.** For the shell to hold its radius when nudged, the wall must be stiff, and stiffness is measured by the speed of sound in it. At the paper's mass the sound speed must exceed about 0.37 of the speed of light; in general its square, as a fraction of light speed squared, must exceed about 0.24 times the compactness. We re-derived the paper's formula from scratch and it agrees to fifteen digits. Like the strength requirement of section 6 and the shift ceiling of section 9, it falls in proportion to the compactness.

**A fluid wall wrinkles.** Yang, Bonga and Pan (2023) showed that a thin wall under sideways pressure is unstable to wrinkling at small scales, and Pitre, Schneider and Poisson (2026) found, by computer, a growing disturbance at every larger angular scale they tested for exactly this configuration when the wall is a fluid, in Newtonian gravity as well. The growth time is about the free-fall time, a tenth of a microsecond for a shell of this size and mass, shorter for small wrinkles, and friction does not stop it. One caveat they state themselves: an earlier study of a similar shell with a different interior found no such instability, and they believe it was missed there without showing so. The remedies those authors name are a wall with bending or shear stiffness, a solid rather than a fluid, or a wall thick enough. Our shell has the unstable combination, positive energy with sideways compression, but its wall is half its radius and its pressures are unequal, and for that case the 2023 paper says the behaviour is "currently unknown".

| | Thin shell, from the formulas | Our thick shell |
|---|---|---|
| Sideways pressure over energy density, added up through the wall | 0.078 | 0.077 |
| Mass per unit area | 1.58e24 kg/m² | 1.66e24 kg/m² |
| Sound speed needed to hold the radius | above 0.37 c at the matching radius of 16.2 m | no analysis that we know of |
| With a fluid wall | found unstable at every angular scale examined | "currently unknown" for a thick wall with unequal pressures |

So the paper's "stable" rests on balance alone, the thin fluid version of its shell has been found unstable in two independent analyses, and whether a solid or thick wall escapes is open. That makes the elastic-shell question of section 7 the one that matters next. One correction to our own text came out of this: the paper's shell is about 660,000 times denser than an atomic nucleus, where one sentence of our draft report had said "nuclear density". Source: `work/notes/16-thin-shell-stability.md`, `work/stability/thin_shell_benchmark.py`.

![Left: the thin-shell formula for the hoop stress with our measurement on it. Right: how stiff the wall must be for the shell to hold its radius](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/stability/thin_shell_benchmark.png)

## 14. A solid wall: first look at Le's elastic shell (14 December, a short first pass)

An T. Le's second paper works out a shell made of an ideal elastic solid in real equilibrium, with the same proportions as the paper's shell (inner radius half the outer one) but a hundred times less compact. Three things came out of a first, short pass.

**His example runs here and gives his numbers.** We ran his published example from a copy: nine seconds, identical to twelve digits.

**A properly balanced solid needs about a quarter of the peak stress.** In his shell the largest sideways pressure, as a fraction of the energy density, is 0.18 times the compactness. The paper's construction needs 0.76 at the same compactness, because it concentrates the stress at the inner wall where a solid in equilibrium spreads it. The comparison is not like for like (another density profile, one choice of material), and it changes no conclusion: graphene would then allow a compactness of about 3e-9 instead of 8e-10, still a hundred million times short of the paper's shell.

**Whether a solid wall is stable is still open, and the author says so.** Le proves that his solid shell holds its radius when nudged, for weak gravity only, and that twisting disturbances cannot grow. For the shape-changing kind, the one that wrinkles thin fluid shells (section 13), he writes that stability is unresolved, and he warns that results for thin shells cannot be carried over to a thick solid without a separate derivation. That caution covers the thin-shell numbers of section 13 as well.

One check on ourselves: the thin-shell formula of section 13 matches our hoop stress within one percent at every compactness we scanned, but it is 16 percent off for Le's shell. The match belongs to the paper's construction, not to thick shells in general, and we have not worked out why the two differ.

**The same solid carries the paper's compactness, on paper.** Turning gravity up in Le's own equations, with his benchmark material unchanged, we find balanced shells up to a compactness of at least 0.47, past the paper's 1/3. Near 1/3 the wall is squeezed by about a fifth and its peak sideways pressure is about 0.09 of its energy density, less than half of the 0.19 the paper's construction needs. This is a first result that still has to be checked: our solving method is confirmed only on Le's own benchmark, the material is an idealised solid in which sound travels at 0.58 of light speed, pushed far beyond the small deformations its law was written for, and nothing in it says the shell is stable.

Not done yet: that result checked and run exactly at the paper's compactness, and a figure. Source: `work/notes/17-elastic-shell-first-pass.md`, `work/elastic/`, `work/stability/thin_shell_scan.py`.

## 15. The shift itself: what it asks of the matter, what a better design buys, what a passenger gains (18 December)

Everything above measures the wall. This part takes the "warp" apart: the shift inside the cabin. It answers three questions, closes the oldest open row of our register (C6), and corrects three statements of our own.

**What the shift is made of.** In general relativity a shift of this kind is to moving matter what a magnetic field is to an electric current. For any spacetime that does not change in time there is an exact formula for the flow of energy that a given shift requires. We evaluated it for the paper's shell and compared it, point by point, with what the authors' own solver computes: the two agree to one part in a hundred thousand. Two things follow, with no approximation.

- The energy flows in closed loops, like a smoke ring: forward through the inner part of the wall, outward at the front, back through the outer part, inward at the rear. The paper mentions a "circulation pattern"; the formula says one comes with any shift at all.
- If the matter of the wall is at rest, there is no shift. Not a small one: none. What is left can be removed by resetting clocks. (This holds for an isolated object without a horizon, whose shift dies out far away: the case here.)

For the paper's shift the whole mass of the shell, 2.4 Jupiters, goes once around every two millionths of a second, and the matter moves at 0.39 of light speed forward and 0.27 back.

![The energy flow a shift of 0.02 requires, drawn as flow lines in a plane through the axis, and the speed of the matter along a line across the wall](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/circulation.png)

**Where the limit on the shift comes from.** The same formula predicts the largest shift the shell can carry before an energy condition fails, from the one-dimensional profiles alone: 0.0988 times the compactness in weak gravity, and 0.088 at the paper's compactness against 0.091 in the full computation. The "tenth of the compactness" of section 9 is now derived, not only scanned.

**The moving matter has to hold itself together.** Matter that streams around a bend without pushing on its surroundings has to be pulled along its path, like a rope running over a pulley. The paper's construction offers nothing else to do the pulling, so its matter is under tension along the flow, and the tension grows with the square of the shift. The solver's output shows that tension: in weak gravity it follows the rope formula closely, and at the paper's compactness, where the wall is already squeezed along the flow, it is about half of the formula's. For real materials it lowers the shift a shell could carry from the "centimetres per second" of section 9, which counted only the weight of the shell, to about a micrometre per second for graphene.

![Left: the tension the circulating matter must hold, against the shift, measured in the solver's output and from the formula. Right: the largest shift real materials would allow](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/strength_law.png)

**No kind of matter we looked at does both jobs,** holding a hollow shell and carrying the flow.

- A solid at rest holds the shell and gives no shift. The elastic shell of section 14 is therefore a model of the plain matter shell and never of the warp shell, however stable it turns out to be.
- A fluid can flow, and stars with this kind of inner circulation have been computed; they are filled balls. But we find no way for a fluid without friction to enclose an empty cabin on the axis of motion, whether it rests or flows steadily (added later on 18 December). The reason is the one that lets a fountain rise to the water level of its tank and no higher. Where the axis of motion meets the wall of the cabin, a flowing fluid has to stand still, and against an empty cabin it has no pressure. The same holds where the axis leaves the shell on the outside. The stream along the axis joins the two points, and a stream can join two places where the fluid rests without pressure only if they lie at the same height in the shell's own gravity. By the same rule no place on the outside of the shell lies higher than the outer of the two points. But the highest place on the outside of a body lies above every place within it. In the paper's shell the fluid would have to climb through the wall against a height worth 7 percent of its own rest energy, starting from nothing; put as a pressure, it would have to pull where a fluid can only push. For a shell made of fluid, of any outline, this follows from two classical results, Bernoulli's theorem and the maximum principle for the gravitational potential, as long as the flow is steady, the same all the way around the axis, and does not also spin about it. In Newton's gravity the argument is complete under the conditions listed in the note. In Einstein's it leaves one case that we could neither construct nor rule out: a gas, around a cabin that is exactly free of gravity and exactly empty, in a flow so fast that the dragging of space by the flow outweighs the pull of the matter somewhere in the body. This is an argument on paper and not a computed model. It does not cover a cabin kept under pressure, a ring-shaped cabin around fluid that streams along the axis through the middle of the body, a body shaped like a ring (which has no closed cabin), a flow that also spins, a fluid with friction, or a fluid held between solid walls, which is the frame of the last item.
- Particles in free fall need no strength (section 7). We followed 12,000 orbits inside the shell with the shift switched on and let a computer choose the best possible mixture of them, never putting more energy anywhere than the shell has there. The best mixture carries about a tenth of the flow the shift needs (between 5 and 13 percent, depending on how the estimate is made). With the shift switched off, the same procedure finds none, within its error of two to three percentage points, as it should. For a less compact shell the particles carry less, in proportion: 2 percent at a compactness of one tenth.
- A frame with something pumped through it: the frame has to carry the rope tension above.

![Along the axis of the paper's shell, clocks run faster the further out through the wall one goes (blue). A fluid that starts at rest and without pressure at the cabin's face could only reach places where they run slower (orange)](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/fluid_bernoulli.png)

![Left: the flow the shift needs at each distance from the centre, and what the best mixture of free-fall orbits delivers. Right: the answer against the number of orbits offered](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/swarm_orbits.png)

**How much a better design buys.** The paper calls its shift "very conservative" and holds that optimising the profiles is a way of "possibly reducing required mass by orders of magnitude". For spherical designs in weak gravity the problem is linear, so the best design can be computed. The best shift profile for the paper's shell carries 1.6 to 2.1 times more shift, confirmed in the full 3D calculation with the second toolkit. With the density profile free as well, the mass for the same shift and cabin could fall to about a sixth of the published one; a factor 1.6 of that is margin the paper's design already has. That figure assumes a wall whose pressures are small against its energy density, as in a shell at rest. With any pressures the energy conditions allow, the same calculation gives at most twice as much: a twelfth to a thirteenth of the published mass, and we built no design that reaches it. A factor of two in shift and of six to thirteen in mass, not orders of magnitude.

![Left: the paper's shift profile and the two best ones. Right: the largest shift each design carries](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/best_profile.png)

**What a passenger gains.** The critique says the paper's "comoving frame" is illegitimate; the paper builds everything on it. Each side turns out to be right about a different thing.

- For a constant speed below light speed the comoving frame is legitimate: in it the spacetime really does not change in time. Above light speed that breaks down outside the bubble.
- For exactly that reason such a spacetime contains no motion, as the critique says, taking up a point made earlier by Santiago and colleagues. The shell with its shift is an object at rest, or in uniform motion, which is the same thing.
- The critique is also right that it matters which observers are meant. The ones the paper's equation (8) follows are not at rest in the cabin: they drift forward at 2.6 percent of light speed and are inside the matter of the wall about a microsecond later. Passengers who stay in the cabin are different observers.
- The paper is right that the shift is more than a relabelling. Light sent through the shell along the shift arrives sooner than light sent against it, and no change of coordinates removes the difference. We get 6.84 nanoseconds for it on a far-away clock where the paper states 7.6, and could not reproduce the 7.6. A clock next to the shell, where the paper reads the time, shows less than 6.84, not more. The paper's table has three other warp metrics for comparison: one row we reproduce, the other two only one at a time, with two different ways of reading the test, so the table does not tell us how the difference is defined. We will ask.

Against empty space, light through the shell arrives later, with the shift or without: the shell's mass delays it by 46.8 nanoseconds across 40 metres, and the shift gives back 3.4 in one direction and adds 3.4 in the other. A better design would not change the picture: for any spherical design of this kind in weak gravity, the shift gives back at most 41 percent of the delay that the mass causes.

![Time for light to cross 40 m: empty space, the shell without shift, and the shell with the shift in both directions](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/light_time.png)

So at constant speed the shift carries nobody anywhere and saves no time. The one use for it is named in the paper's own discussion, together with its difficulty: letting passengers fall along, weightless, while something else pushes the shell, at a cost in mass that the paper itself says "becomes quickly untenable". The effect behind it is known physics. What we add is a number for the scale: to drag the cabin along by one metre per second, a fifth of Jupiter's mass has to flow through the wall every second. And a remark: the shell should not be able to start itself by spinning up its matter, because the momentum of an isolated object is conserved. We did not model the acceleration phase; that sentence rests on the conservation law, not on a computation of ours.

**Three corrections to our own earlier statements,** now marked where they stood (sections 7 and 9, the draft report, the notes):

1. Our test for "can a swarm of particles produce this stress?" checked half of the condition. A swarm also cannot pull, and the paper's shell is under a slight pull in its outer fifth. The paper's own stress state therefore cannot be produced by a swarm. Einstein's cluster of section 7 is a different stress state and is unaffected.
2. The shell fails where the momentum density reaches about half of the local energy density, not all of it.
3. "2.5 centimetres per second for graphene" left out the rope tension. It is about a micrometre per second.

Limits: the orbit experiment is a search over a limited library of orbits, not a proof; the best profiles are confirmed in 3D as profiles, not as the best possible ones; the mass bound covers spherical designs in weak gravity; the rope tension belongs to the paper's way of adding the shift and to weak gravity; the 41 percent is a weak-gravity figure; "no shift from matter at rest" is exact; the statement about fluids is an argument on paper, not a computed model, for a fluid without friction in steady flow that is the same all around the axis and does not spin about it, it leaves one case open in Einstein's gravity, and we made no systematic search for it in the literature; the entries on free particles and on a frame are what we examined; none of this proves that no matter can do both; everything is at constant speed.

**Checked before publication.** A second instance of Claude, which had no part in the work and was given the files and not the conclusions, checked the note behind this section line by line. Every quotation and every table stood. It found one false sentence of ours (which half of the swarm test fails at the ceiling), one bound that was wrong by a factor of two (on the light delay), one overstatement about the paper's table, an error of 0.06 nanoseconds in the light times, and a summary that said more than the body in several places. All were corrected before this section went up; the list is in the note, section 12. The part on fluids, added later the same day, was checked three more times in the same way. The first of these checks found that the general claim of our draft did not follow from its argument, and supplied a step. The second confirmed every number and found that this step fails for a gas around a cabin that is exactly free of gravity, and that one of our tests was weaker than we had described; it also supplied the argument that closes that gap in Newton's gravity. The third tried to break the repaired argument and could not; it found a mislabelled example, a missing condition, and sentences on this page that said more than the note. The text above is the corrected one. Source: `work/notes/19-the-shift-and-its-matter.md`, `work/shift-matter/RESULTS.md`.

## 16. A side measurement: how the "Jupiter to Voyager" chart of 2013 is built (18 December)

This section is not about the shell. Harold White's 2013 NASA slides, "Warp Field Mechanics 102: Energy Optimization", carry the "Jupiter to Voyager" chart: the negative mass that an Alcubierre bubble 10 m across needs at an apparent ten times light speed, drawn against the thickness of the bubble's wall, with a picture of Jupiter joined to the start of the top curve and a picture of a Voyager probe to the end of the bottom one. We read the slides in October (section 12 came out of that reading) and left one thing open. The chart has six curves, one for each value of a "bulk velocity" dU/dt, a speed along an extra dimension, and the slides give no formula for how that speed enters the mass. So we measured the chart.

**How.** The slide exists only as an image. A script finds the chart's grid lines and calibrates both axes on them (they follow a straight logarithmic scale to within 0.03 of a power of ten), picks out the six curves by the colour of their markers, and measures how far each one lies below the top curve in two ways: from isolated markers, and from the middle of the curve in every column of pixels. One check does not use the grid: the dot the slide puts at Jupiter reads 1.81e27 kg, and the slide prints 1.9e27.

**Each lower curve is the top one times (1 − (dU/dt)²/c²)².** The distance below the top curve is the same at every wall thickness, to about 0.01 of a power of ten. In powers of ten, with three rules for comparison:

| dU/dt on the slide | Measured from markers | Measured from columns | (1 − (dU/dt)²/c²)² | (1 − (dU/dt)²/c²) | (1 − dU/dt/c)² |
|---|---|---|---|---|---|
| 0.9 c | 1.457 | 1.473 | 1.442 | 0.721 | 2.000 |
| 0.999 c | 5.395 | 5.397 | 5.398 | 2.699 | 6.000 |
| 0.99999 c | 9.392 | 9.395 | 9.398 | 4.699 | 10.000 |
| 0.9999999 c | 13.389 | 13.395 | 13.398 | 6.699 | 14.000 |
| 0.999999999 c | 17.393 | 17.395 | 17.398 | 8.699 | 18.000 |

Four curves agree with the first rule to within 0.01 of a power of ten. The fifth, 0.9 c, is off by 0.015 and 0.03, about one pixel of the image, and that curve's markers are triangles, whose coloured part sits below their centre. The other rules we tried miss by half a power of ten or more.

**Where that factor comes from, in our reading.** The slides borrow a model with one extra dimension. In it, a light ray that also moves along the extra dimension advances along ordinary space more slowly: on our own "brane", at the speed of light times the square root of 1 − (dU/dt)²/c² (slide 12). The slides call the constant c⁴/8πG, which sets how much energy it takes to curve space, the "stiffness" of spacetime (slide 9), and say that letting dU/dt approach c reduces it (slide 14). Put the slowed speed in place of c in that constant and it falls by exactly (1 − (dU/dt)²/c²)², the factor measured. The slides do not write this step down, and we found no other route to the spacing.

**What the papers behind it say.** For the extra dimension the slides cite a 2006 conference paper by White and Davis, which takes its geometry from a 2000 paper by Chung and Freese; we read both in full. Chung and Freese is a proposal in cosmology: in the early universe a signal could leave our three dimensions, travel along a second brane where distances are shorter, and come back, which would explain why distant parts of the sky look alike. It says nothing about warp bubbles or about the energy needed to curve space, its authors report that they did not find a continuous path of this kind that returns beyond the ordinary horizon, and they require that the shortcut not be usable today. White and Davis draw a parallel between that geometry and the Alcubierre bubble and discuss the opposite case, far from our brane, where light advances faster; no formula in the paper connects dU/dt with an energy or a mass. A third paper, White 2003, is where the "boost" of the 2006 paper comes from. It is behind a paywall, and we read only its abstract and its list of four references, none of them about extra dimensions. So the rule behind the five lower curves is not stated in the slides and not derived in the two cited papers we could read; the slides themselves ask how the scenario could be physically established (slide 14).

**The top curve is not the standard one either.** The top curve involves no extra dimension; in October we described it as general relativity's own saving from a thicker wall. Measured, it differs from the standard result in two ways. The standard total for the Alcubierre bubble (Pfenning and Ford 1997) falls in proportion to one over the wall thickness as long as the wall is thin compared with the radius. The chart's curve has that shape for thickness fractions above about 0.05, but for thinner walls it falls as one over the thickness squared, so that from the thinnest wall to the thickest it drops by 7.2 powers of ten where the formula drops by 4.7. And for the bubble in the chart's title, which we read as a radius of 5 m and a bubble speed of 10 c, the formula gives about 8.5 powers of ten more mass than the chart wherever the two curves have the same shape: about 4e28 kg for the thickest wall, where the chart shows about 1e20 kg. The slides give no formula for the curve, and we could not reproduce either its level or its thin-wall behaviour. The difference in level is close to the number of metres per second in the speed of light (8.48 powers of ten); that may be a coincidence or a matter of units, and we cannot tell from the slides.

**Scale.** Jupiter to Voyager is 24.4 powers of ten by the masses the slides print (1.9e27 kg and 722 kg), and the chart's two ends are 24.6 apart. Of these, 7.2 are the top curve falling as the wall thickens, and 17.4 are the factor above at dU/dt = 0.999999999 c.

**Our judgement.** The 17.4 powers of ten rest on one step, the slowed speed of a light ray put in place of the constant c, that is neither stated in the slides nor derived in the sources we could read. In Chung and Freese's model that speed says where a ray is heading, not how hard space is to bend. We therefore use no number from the five lower curves, and we quote the top curve only together with the two differences above. For the shell of this project nothing changes: the chart concerns the negative energy of the Alcubierre bubble, and nothing in it lowers the mass of a positive-energy shell. Our October sentence about the chart is corrected on the page [What we are probing](What-We-Are-Probing). We have not put these questions to the author.

Limits: the slide is an image, read to about one pixel, 0.02 of a power of ten; the first point of the top curve and the last point of the bottom curve lie under the slide's own red dots and were not measured directly; the reading of the horizontal axis as wall thickness over radius is ours, because the slides do not define it; White 2003 was not read in full. Source: `work/notes/18-white-chart-reading.md`, `work/white-chart/RESULTS.md`, `digitise.py`, `plot_chart.py`.

![Left: the six curves of the chart as measured from the slide's image, with the top curve moved down by (1 − (dU/dt)²/c²)² drawn in black over each lower one. Right: the top curve against Pfenning and Ford's total for the bubble in the chart's title](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/white-chart/chart_measured.png)

## 17. Switching the shift on (22 December)

The paper models its shell at constant velocity only. It says that it does not model the acceleration phase, assumes that free passengers keep zero momentum along the shift through it, adds that this "is not a requirement in general solutions", and names as "the key question" whether the "spinning-up" of the warp drive moves the entire structure forward without ejecting anything. We followed the smallest case that can be done exactly: the paper's own shell, kept where it is and in its shape, while the shift grows from zero to the paper's 0.02.

**What is put in.** The shell stays in place and the field outside it never changes. We prescribe that; it is not a result. So this computation does not answer the key question. For it there is the conservation of total momentum, which the paper points to itself: an isolated body that sends nothing out does not start moving as a whole. We cite that law and do not derive it.

**First way: every moment is one of the paper's own solutions.** This satisfies the paper's assumption exactly. Whatever floats in the cabin is then set moving forward relative to the shell without feeling a force, and with the full shift on it moves at 2.6 percent of light speed, 7,869 km/s. Whatever is held to the shell feels a push for as long as the shift changes, as in a vehicle that accelerates backwards. The two do not come together. At a push of one Earth gravity the paper's shift takes 9.3 days on the cabin's clock to switch on, and anything loose has fallen to the front wall after 1.4 seconds. To be still afloat at the end, the push on anything held has to reach several hundred billion gravities at some moment; at a steady pace the switch-on is then over in about a microsecond. So at any pace a person could bear, everything in the cabin ends up held by the wall, feels the push throughout, and is at rest in the shell at the end. The shell was kept in place throughout, as said above.

**Second way: the wall's clock rates tilted.** An independent check of this part found a second history with the same start, the same end, the same shell and the same outside. In it, while the shift changes, clocks towards the front run a little faster than clocks towards the rear (by one part in 10^15 over ten metres at a pace of one gravity). Then a body floating at the centre of the cabin does not move at all, and a body held there feels nothing; elsewhere in the cabin a loose body ends at rest in the shell, a third of a millimetre nearer the centre for every metre of its distance from it. We recomputed it and it stands. The paper names this freedom itself: a "spatially varying lapse" in the passenger volume. With the tilt the other way round, the floating body ends at 5.2 percent.

**So what the cabin feels depends on the wall.** The two ways differ by passing stresses in the wall that are tiny at any bearable pace: at one gravity, 7 parts in 10^15 of the wall's energy density in the first way and 4 parts in 10^14 in the second. Neither the paper nor this project solves a law of motion for the wall's matter, so nothing here says which way a wall would go. The first satisfies the paper's assumption and asks the wall for the smaller passing stress; neither fact says what a wall of matter would do.

**The energy conditions hardly limit the pace.** All four keep holding down to a switch-on in 13 nanoseconds in the first way and 79 in the second, on a far-away clock; the strong condition is the first to fail. At that limit the passing stress is about half the wall's peak energy density; it is below 1 percent of it for a switch-on slower than 0.7 microseconds in the first way and 3.9 in the second. What the conditions limit is the size of the shift (section 9), not how fast it comes.

**Our reading.** By itself the shift is not a drive. Under the paper's assumption it is a difference in velocity that switching it on puts between the shell and whatever floats in the cabin: 2.6 percent of light speed at the paper's point, about 4 percent at most for this shell within the energy conditions, about a micrometre per second for a wall of a real material (section 15). The observers that the paper's equation (8) follows are the bodies this produces, and they cross the cabin. The one use the paper names for the shift is to spare the passengers the push while something else accelerates the shell. That is not computed here, and the push still has to move 2.4 Jupiter masses: an ideal rocket whose exhaust is light would turn 15 to 27 Earth masses into light to bring the shell to 2 to 3.5 percent of light speed, three candidate speeds for using the paper's shift once; which of them applies is not computed.

**How it was checked.** The cabin's law by algebra and by following a body through the 3D metric with the second toolkit (they agree to 9 billionths of a metre over 3 metres); the push by algebra and from the toolkit's own derivatives (twelve digits); the extra stress in the wall by a closed formula and by exact differentiation (3 parts in 10^15); the fastest pace of the first way by two routes, which share the stress-energy of the shell at constant shift and differ in everything that depends on the pace. For the second way the body's rest is shown by algebra and in the 3D metric; its stress and its fastest pace rest on one computation of the stress-energy here, and the independent check's own code, which is not kept in the repository, gave the same two numbers. Two independent checks ran before publication. The first found no error in a number or a derivation and changed the conclusions in seven places, of which the second way is the first. The second, on the rewritten text, corrected four statements and a number of wordings.

Limits: two prescribed histories of one shell that stays in place, with no model of the wall's matter; test bodies; no radiation; a shell that is pushed or sheds mass is not computed; a full cycle of on and off is not followed. Source: `work/notes/20-switching-the-shift-on.md`, `work/spin-up/`; [REPORT.md](https://github.com/cnog2023/warp-shell-check/blob/main/REPORT.md), section 4.9.

![Left: the shell and its cabin in the first way of switching on, with a loose body drifting forward and a held body feeling a push. Middle: the distance a loose body moves during a fast switch-on, about three metres in the first way and none in the second. Right: the push on a held body against the time the switch-on takes, from 800,000 gravities for one second to one gravity for 9.3 days](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/spin-up/spin_up.png)

## 18. Pushing the shell while the shift grows (22 December)

Section 17 kept the shell where it is. The paper also names the other case: something pushes the shell, as a rocket would, and the growing shift "cancels out the acceleration effects for passengers inside". It doubts that this works out, because of the matter and the ejected mass it would take, and it adds that a metric for it "has not been done in detail before beyond simple photon rockets". We followed one case that can be done exactly.

**What is put in.** One prescribed history. At every moment, as far-away observers count time, the shell and its field are the paper's own solution as it looks to observers it passes at the speed of that moment, with the shift of that moment. For a constant speed and shift this is exactly the paper's solution. For a changing speed it is our prescription, not a result: there is no rocket, no exhaust and no model of the wall's matter in it.

**The shift can spare the cabin's contents the push, once.** In this history whatever floats in the cabin stays exactly where it is, and whatever is held feels nothing, when the shift keeps step with the shell's speed: shift = 0.58 × speed (0.58 is the square of the cabin's clock rate, 0.76). The paper's shift of 0.02 is used up when the shell has gained 3.4 percent of light speed, 10,333 km/s. Pushed at one Earth gravity, that takes 12.2 days as seen from far away, 9.3 days on the cabin's clock. Without the shift, in the same history, held things feel the push and loose things fall back, in the end at 7,871 km/s. Followed through the 3D metric during a very fast push, a loose body stays within 3 billionths of a metre of its place while the shell moves 5.25 metres.

**Tilted clock rates do the same without the shift.** In a second history, again prescribed, clocks towards the front of the wall run a little slower than clocks towards the rear while the shell speeds up. Then a body at the centre of the cabin also stays where it is, with no shift at all and with no limit on the speed gained. Elsewhere in the cabin a loose body ends at rest in the shell, a third of a millimetre nearer the centre for every metre of its distance along the push, as far-away observers measure it. At a push of one gravity this asks the wall for a passing stress of about 4 parts in 10^14 of its energy density; whether matter can supply it was not tested. So the growing shift is one way of sparing the cabin's contents a push, not the only one, and it is the one that runs out. With part of the tilt the same shift covers more speed, so the 3.4 percent belongs to the first history, not to the shell.

**The push still has to be paid.** One gravity for a shell of 2.4 Jupiter masses is a force of 4.5 × 10^28 newtons. An ideal rocket whose exhaust is light would shine with the output of 35 billion Suns for those 12 days and turn 27 Earth masses of fuel into light, an extra 3.5 percent on top of the shell's mass, with or without the shift. On the paper's worry about the ejected mass: with light as exhaust, the most economical kind, one use of the paper's shift costs a few percent of the shell's mass; with an exhaust slower than about 5 percent of light speed it costs more than the shell itself. Either way what makes it large is the shell.

**Where this history is not a rocket.** Einstein's equations say what a prescribed history asks for. Here: nothing in the cabin, little in the wall (about one part in 10^15 of its energy density at one gravity), but in the empty space outside the shell a stress where far-away observers see no energy: at one gravity a tension of 2 to 8 × 10^24 pascal at 30 metres from the centre, depending on the direction. That violates the energy conditions however small it is, so matter that obeys them cannot supply it. Added up over a sphere around the shell, that stress hands the shell momentum at its mass times its acceleration, to seven digits, through every sphere we tried from 28 metres to 30 kilometres. Our reading: in this history the surrounding space does the pushing, because the outer field is made to move rigidly with the shell. A shell pushed by exhaust or by contact would have a different outer field, which we did not construct.

**The paper's remark on moving the centre, computed.** The paper says that simply moving the centre of the solution through the time slices "requires a negative energy density throughout space". The paper's sentence is about a centre that accelerates while the shift grows. We computed the simpler case it is compared with, the shell without shift moved at a constant 3.4 percent of light speed, and find it there: outside the shell the energy density is negative at every point we sampled, about 3 millionths of the wall's peak density at 30 metres and falling off outwards (on the axis itself the formula gives zero). The empty space is asked for a momentum density as well, 7 thousandths of the wall's peak density at the same place. The history above avoids this at constant speed because it moves the solution the way relativity prescribes, clocks included.

**Our reading.** Section 17 left one use for the shift: a difference in velocity between the shell and what floats in it. Here that use has numbers in one history: the cabin's contents float through a gain of 3.4 percent of light speed. Four things limit what it is worth. The 3.4 percent belongs to the way the history is prescribed. Tilted clock rates in the wall, also prescribed, do the same with no shift and without running out. The push costs the same with or without the shift. And nothing here says a wall of matter and a real rocket would follow this history; the stress it asks of empty space says that as it stands they would not.

**How it was checked.** The cabin's laws by algebra and by following bodies through the 3D metric with the second toolkit (billionths of a metre); the push on a held body by algebra and from the toolkit's own derivatives (thirteen digits); the stress of first order, and its sum over spheres, by the closed formula of section 17 and by exact differentiation (1.5 parts in 10^14); the moved centre by a formula from the constraint equation and by the toolkit (2 parts in 10^11). Force, power and fuel are textbook arithmetic from the shell's mass. Two independent checks by fresh agents ran before publication. The second found one wrong calculation: a sum over a sphere around the shell used the wrong weights and gave 96 percent where the right ones give 100. The other changes are to the text: the stresses depend on the direction, moving the centre also needs a momentum density in empty space, and the tilted clock rates are a second prescription, not a property of a wall. The list is in the note, section 11.

Limits: one prescribed history of one shell, with no rocket, no exhaust and no model of the wall's matter; the stress was sampled on five lines through the shell, at first order in the pace; whether matter can supply the tilt was not tested; the energy conditions inside the wall during a push were not examined; test bodies; no radiation. Source: `work/notes/21-pushing-the-shell.md`, `work/pushed-shell/`; [REPORT.md](https://github.com/cnog2023/warp-shell-check/blob/main/REPORT.md), section 4.10.

![Left: the shell gaining speed, with a loose body in the cabin that stays put if the shift grows in step and falls back without it. Middle: the change of position of a loose body in the cabin during a fast push: it falls back three metres without the shift and stays with the shift growing in step or, at the centre, with the clock rates tilted. Right: the power of an ideal light rocket against the push, 35 billion Suns at one gravity](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/pushed-shell/pushed_shell.png)

## 19. The field around a shell pushed by its own light (22 December, a first pass)

Section 18 pushed the shell in a history that had no rocket in it, and found the push arriving through empty space as a stress that ordinary matter cannot supply. The paper says of a rocket-like solution that the metric for it "has not been done in detail before beyond simple photon rockets". We took the simple photon rocket and put in the shell's mass.

**What is put in.** Kinnersley's photon rocket (1969): an exact solution of Einstein's equations for a body of any mass, on any path, that is pushed by the light it gives off. We use it as the field outside the shell and nothing more. We wrote the solution down as we remember it from the literature and did not read the original papers, so it stands on our own verification: by algebra it solves Einstein's equations with outgoing light as the only content of space, and the second toolkit confirms that to 15 digits for a body accelerated in two directions while its mass changes.

**Outside there is only light.** The space around the body holds light streaming outward and nothing else. The light is treated as rays leaving the body's centre, not as a full electromagnetic field. Added up over all directions, it carries off exactly the momentum the body gains. So the stress that section 18's history asked of empty space belongs to that prescription, not to pushing a body of this mass, as far as the space outside goes.

**The price: three times the fuel of a perfect beam.** In this solution the light goes out in all directions, most of it backward. Its energy density is nowhere negative only if the body turns mass into light at three times the rate of a perfectly directed beam, or faster. Below that rate the solution needs negative energy in a cone ahead of the body. For a gain of 3.4 percent of light speed, one use of the paper's shift in section 18's history, that is 83.5 Earth masses of fuel, 10.9 percent of the shell's mass, against 26.9 Earth masses for a perfect beam. The factor three belongs to this solution's pattern of light, not to rockets in general; we did not look for an exact solution with a better directed exhaust. The perfect beam's figure is plain momentum balance, not a solution of Einstein's equations. Either way the body loses about a tenth of its mass during the push, so it is not the paper's shell of fixed mass.

**The scale of the light.** At one Earth gravity the least rate is 4 × 10^37 watts, the output of 105 billion Suns. Where the paper's wall ends, 20 metres from the centre, that is a flux a black body would give off at about 20 billion kelvin (21.5 for someone standing there, 19 as counted from far away). This is a scale, not a model of the wall.

**What this does not say.** It is the field outside only. Which wall gives off this light and carries the push, what passengers in the cabin feel, and what the shift adds are open.

**How it was checked.** The solution by algebra in coordinates that move with the body, and by the second toolkit's exact differentiation in ordinary coordinates, at 400 points, above and below the threshold rate; below it both find the negative energy density at the same 124 points. Fuel, power and temperature are arithmetic from the shell's mass. An independent check by a fresh agent ran before publication. It derived the solution again with its own code and found no wrong sign, formula or number. It corrected how the light's density near the shell was stated (we had given it as counted from far away, a third less than someone standing there measures) and several wordings. The list is in the note, section 9.

Limits: a first pass; the field outside only; one exact solution with one pattern of light; no wall, no cabin, no shift; gravitational radiation not examined. Source: `work/notes/22-pushed-by-its-own-light.md`, `work/photon-rocket/`.

![Left: the shell with the light it gives off drawn around it, most of it backward and none straight ahead, while the shell gains speed. Right: fuel for a gain of 3.4 percent of light speed, 26.9 Earth masses for a perfectly directed beam and 83.5 for this exact solution](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/photon-rocket/photon_rocket.png)

## 8. Incidental findings worth recording

- WarpFactory's energy-condition sampling demands a GPU as shipped (`getEvenPointsOnSphere(..., 1)`, flag hard-coded) and fails on any machine without one; a one-token shadow copy fixes it.
- WarpFactory's Null and Weak condition maps lower the indices of the frame tensor with the coordinate metric, while its Dominant and Strong maps use the Minkowski metric, which is the consistent choice. A NumPy replica reproduces its Null map to one part in 10^16 and, with Minkowski, the spurious violations vanish. At the paper's own point the maps show no violation, so the published figures stand; above it they fail about 1.5 times too early. A one-line fix, to be reported upstream with the replica. Source: `work/matrix/verify_null_bug.py`.
- One hundred observer directions locate the first failing shift where four thousand do. The "factor two" in depth recorded here on 26 October was WarpFactory's normalisation of its null vectors, not sampling; the real shortfall is 7 percent at the paper's compactness and large only where the violation is shallow (section 10, corrected 27 October).
- WarpFactory needs the Parallel Computing Toolbox even on the CPU path and the Curve Fitting Toolbox for the shell; neither is in its README.
- The authors' example runs on a "cartoon" grid, 300 by 300 cells at 0.2 m but only 5 cells deep, so only the central plane has a complete stencil. We kept that configuration so the numbers are theirs.
- The two outermost grid cells on every line carry nonsense stresses in vacuum, the stencil artefact the authors say to drop; they are the largest numbers in the raw export.
- The warp shift of 0.02 changes the energy density by at most 0.2 percent and the pressures by at most 1.5 percent of rho0, and adds a circulating momentum density of up to 0.30 rho0.
