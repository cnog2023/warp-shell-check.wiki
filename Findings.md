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

The elementary objection stands either way: a fluid face against vacuum must carry zero pressure, TOV makes pressure rise inward, so an isotropic hollow fluid shell cannot be static. The paper concedes exactly this and answers with hoop stress. Source: `work/notes/02-hollow-shell.md`, `work/hollow-shell/tov_hollow.py`.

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

The 1D identity and the 3D solver agree to 4e-5 of rho0. In SI the hoop compression peaks at 2.6e39 pascal. The dominant energy condition, every pressure below the local energy density, holds with a factor 2.6 to spare, which is the margin behind the paper's statement that the pressures stay below the energy density.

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

The paper says a material of limited strength can always be accommodated by making the shell large and less compact. Scaling the mass down at fixed geometry, the required strength-to-energy ratio settles at **0.76 times the compactness** 2GM/(Rc²). Reference ratios: steel 7e-13, graphene 6e-10. A graphene-strength shell therefore needs compactness below about 8e-10, which at the paper's 20 m radius is still 1e19 kg at nuclear density, and bringing the density down to graphene's own requires an Earth-sized, Earth-mass shell. What shift such a shell could carry is the computation running now. Source: `work/shell/compactness_scan.py`.

## 7. Counter-rotating rings, taken seriously

Could rotation hold the shell up instead of material strength? One spinning shell supports only its equator. Many rings on many axes, half running each way, cancel the angular momentum and spread the support; the continuum limit is Einstein's 1939 cluster, a swarm of particles on circular orbits with random planes. Every particle is in free fall, so no strength is needed, and the swarm satisfies every energy condition automatically.

| | Fuchs shell as built | Swarm shell, same density |
|---|---|---|
| Radial pressure, peak | 0.077 | 0 |
| Tangential pressure, peak | 0.194 at the inner wall | 0.066 at 18 m |
| Support | material strength | orbital motion, up to 0.46 c at the outer wall |
| Mass | 4.6e27 kg | the same |

The authors' own stress state can be produced by a swarm only if the pressures obey a stricter condition than the one the paper checks; at their smoothing it passes with margin 0.15 while demanding particles at 0.92 c at the inner wall, and a wall a quarter sharper cannot be produced by any swarm. The inner-wall stress spike turns out to be a feature of the construction's isotropic starting guess, not of the problem. Two Jupiters orbiting at half light speed inside a 20 m shell is impossible logistics rather than impossible material; the physics becomes consistent, the engineering no closer. Source: `work/notes/06-counter-rotation.md`, `work/shell/einstein_cluster.py`.

## 9. How much shift the shell can carry, and how that falls with compactness

The paper's remedy for its stress problem is a larger, less compact shell. The remedy is only interesting if such a shell can still carry a meaningful warp shift, so we built the shell at four compactnesses, from the paper's one third down to one hundredth, formed the warp metric at eleven shift values each, and ran three independent checks on every case: WarpFactory's own sampled dominant condition, a direct null check over four thousand directions, and the swarm realisability test.

| Compactness | First failing shift, all three readings | In units of compactness |
|---|---|---|
| 1/3, the paper | between 0.030 and 0.033 | 0.09 to 0.10 |
| 1/10 | between 0.0090 and 0.0100 | 0.09 to 0.10 |
| 1/30 | between 0.0030 and 0.0033 | 0.09 to 0.10 |
| 1/100 | between 0.0009 and 0.0010 | 0.09 to 0.10 |

**The allowed shift is about a tenth of the compactness.** The reason is structural: the shift's momentum density is set by the geometry of the shift profile and grows linearly with the shift, while the energy density that has to carry it is set by the mass. Failure arrives where the momentum density reaches the local energy density, and at that point the stress-energy loses its timelike eigenvector, so the dominant condition, the null condition and the swarm test fail together. The paper's 0.02 passes with every margin at the numerical noise floor; its footnote that 0.02 "is likely not an upper limit" is right by a factor of about 1.6.

Put together with section 6, where the required strength was 0.76 times the compactness: a shell whose material sustains a strength-to-energy ratio s can carry a shift of about 0.13 s. For graphene that is 8e-11, roughly 2.5 centimetres per second. The swarm of section 7 needs no strength and is limited instead by orbital stability near compactness one third, so its ceiling is the paper's, about 0.03, at the paper's two Jupiter masses. Source: `work/matrix/RESULTS.md`.

![Margins collapse onto one curve against shift over compactness; the ceiling scales with compactness](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/matrix/matrix_fine.png)

## 8. Incidental findings worth recording

- WarpFactory's energy-condition sampling demands a GPU as shipped (`getEvenPointsOnSphere(..., 1)`, flag hard-coded) and fails on any machine without one; a one-token shadow copy fixes it.
- WarpFactory's Null and Weak condition maps lower the indices of the frame tensor with the coordinate metric, while its Dominant and Strong maps use the Minkowski metric, which is the consistent choice. A NumPy replica reproduces its Null map to one part in 10^16 and, with Minkowski, the spurious violations vanish. At the paper's own point the maps show no violation, so the published figures stand; above it they fail about 1.5 times too early. A one-line fix, to be reported upstream with the replica. Source: `work/matrix/verify_null_bug.py`.
- One hundred observer directions locate the first failing shift where four thousand do, but underestimate a violation's depth by about a factor two.
- WarpFactory needs the Parallel Computing Toolbox even on the CPU path and the Curve Fitting Toolbox for the shell; neither is in its README.
- The authors' example runs on a "cartoon" grid, 300 by 300 cells at 0.2 m but only 5 cells deep, so only the central plane has a complete stencil. We kept that configuration so the numbers are theirs.
- The two outermost grid cells on every line carry nonsense stresses in vacuum, the stencil artefact the authors say to drop; they are the largest numbers in the raw export.
- The warp shift of 0.02 changes the energy density by at most 0.2 percent and the pressures by at most 1.5 percent of rho0, and adds a circulating momentum density of up to 0.30 rho0.
