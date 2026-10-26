# What we are probing

## The claim register, in brief

Every claim under test is quoted with its location in [CLAIMS.md](https://github.com/cnog2023/warp-shell-check/blob/main/CLAIMS.md). Where they stand:

| | Claim | Status |
|---|---|---|
| C1 | The critique: the construction is not a solution of Einstein's equations, by Appendix B | Result: the derivation imposes a condition the code never uses; the elementary objection stands and the paper concedes it. Awaiting the authors' reply |
| C2 | The paper: radial pressure equals the input; tangential pressure spikes at the inner wall | Result: confirmed and sized, 0.194 of rho0 |
| C3 | The paper: every pressure stays below the energy density | Result: true at the authors' setting, margin 2.6; fails for walls sharper than about 2 m |
| C4 | WarpFactory's sampled observer check is sufficient | Partial: 100 directions find the threshold where 4000 do, but underestimate a violation's depth by about two; warpax's exact tests in Part 2 |
| C5 | A shift of 0.02 satisfies all four energy conditions | Result, WarpFactory side: it does, at the noise floor; the ceiling is 0.030 to 0.033, and 0.09 to 0.10 times the compactness in general |
| C9 | WarpFactory's four condition maps are evaluated consistently | Result: the Null and Weak maps use the coordinate metric where the Dominant and Strong use Minkowski; spurious violations above the paper's point, none at it |
| C6 | The "comoving frame" obtained by a Galilean transformation is legitimate | Open; interpretive |
| C7 | The shell is "stable" | Partial: equilibrium by construction; no stability analysis exists; what could supply the stress is the swarm question |
| C8 | The pressure step integrates the TOV equation | Result: the code uses a solid-sphere closed form instead |

## Part 1, done 26 October

**How much shift can the shell carry, and how does that fall with compactness?** The expectation stated here before the data was that the allowed shift falls in proportion to the compactness. It does: between 0.09 and 0.10 times the compactness at every value tested, by three independent readings, which puts a graphene-strength shell at centimetres per second. The warp shell's stress-energy is swarm-realisable exactly as far as it is Type I, so the swarm's ceiling is the same. Details in [Findings](Findings), section 9; register rows C4, C5 and the new C9 updated.

## Next parts

- **Part 2.** warpax's exact energy-condition tests on the same exported slices, against WarpFactory's sampled ones, and the shift threshold from both. Closes C4 and C5.
- **Part 3.** The paper's figures 6, 8 and 9 side by side with ours. Closes the reproduction step.
- **Part 4.** The report, sent to Applied Physics, to Barzegar, Buchert and Vigneron, and to An T. Le with a comment window before anything is called finished; then a Zenodo DOI.

## Questions we will put to the people involved

- To the critique's authors: is your condition a(R1) = 0 meant as a junction condition or as a normalisation? With the lapse normalised at infinity the cavity clock runs at 0.76; what remains of equation (B.6)?
- To the paper's authors: the code's pressure step is a solid-sphere closed form rather than the integration the text describes; intended as an equivalent initial guess? And is the W1 live script the exact configuration behind the paper's figures?
- To An T. Le: may we quote your four-sentence statement of the hollow-shell impossibility, and have you computed the anisotropy of your own reimplementation of the shell?

## What would change our mind

A material model, or a swarm distribution, that supplies the measured stress at a compactness where the shift is not negligible. A flaw in the equilibrium identity or in the replica that both toolkits somehow share. A reading of the critique's Appendix B under which imposing the lapse at two radii is legitimate. We will print any of these next to the result that it changes.
