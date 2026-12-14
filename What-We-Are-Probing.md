# What we are probing

## The claim register, in brief

Every claim under test is quoted with its location in [CLAIMS.md](https://github.com/cnog2023/warp-shell-check/blob/main/CLAIMS.md). Where they stand:

| | Claim | Status |
|---|---|---|
| C1 | The critique: the construction is not a solution of Einstein's equations, by Appendix B | Result: the derivation imposes a condition the code never uses; the elementary objection stands and the paper concedes it. The critique's authors replied on 27 October that the condition is an imprecision, removed in a revision to appear within weeks, and that the broader message of Error 18 stands |
| C2 | The paper: radial pressure equals the input; tangential pressure spikes at the inner wall | Result: confirmed and sized, 0.194 of rho0 at the live script's smoothing, 0.211 at the figures' (Part 3) |
| C3 | The paper: every pressure stays below the energy density | Result: true at the authors' setting, margin 2.6; fails for walls sharper than about 2 m |
| C4 | WarpFactory's sampled observer check is sufficient | Closed: it finds every failing case and the same threshold as warpax's exact check, but misses 5 to 66 percent of the violating cells at the first failing shift, 1 to 5 percent beyond it, 0.1 percent when the violation is deep; the "factor two" in depth was a normalisation, the real shortfall is 7 percent at the paper's compactness |
| C5 | A shift of 0.02 satisfies all four energy conditions | Closed, both toolkits: it does, for every observer, with every margin at the noise floor; the ceiling is 0.030 to 0.033, and 0.09 to 0.10 times the compactness in general |
| C9 | WarpFactory's four condition maps are evaluated consistently | Result: the Null and Weak maps use the coordinate metric where the Dominant and Strong use Minkowski; spurious violations above the paper's point, none at it |
| C6 | The "comoving frame" obtained by a Galilean transformation is legitimate | Open; interpretive |
| C7 | The shell is "stable" | Partial: equilibrium by construction, with no stability analysis in the paper or the critique. The thin-shell version needs a wall with sound speed above 0.37 c to hold its radius and, with a fluid wall, was found unstable at every angular scale examined (2023 and 2026 papers); whether a thick or solid wall escapes is open, and the author of the elastic-shell paper says so himself. [Findings](Findings), sections 13 and 14 |
| C8 | The pressure step integrates the TOV equation | Result: the code uses a solid-sphere closed form instead, and so does the paper's own Figure 4 |
| C10 | The published live script is the configuration behind the paper's figures | Result: the figures were smoothed 12 percent less, at the ratio 1.72 the paper states rather than the code's 1.79, and sampled every 2 mm; every amplitude difference follows. A question for the authors |
| C11 | Bobrick and Martire: flattening a drive along its motion makes it more efficient, which "likely holds" for positive-energy drives too | Result: at fixed mass, flattening the shell's cavity by 15 percent raises the shift ceiling by about 10 percent and stretching it lowers it by the same; the energy conditions cap the reshaping at 15 to 20 percent; the mass cannot fall this way at all |

## Part 1, done 26 October

**How much shift can the shell carry, and how does that fall with compactness?** The expectation stated here before the data was that the allowed shift falls in proportion to the compactness. It does: between 0.09 and 0.10 times the compactness at every value tested, by three independent readings, which puts a graphene-strength shell at centimetres per second. The warp shell's stress-energy is swarm-realisable exactly as far as it is Type I, so the swarm's ceiling is the same. Details in [Findings](Findings), section 9; register rows C4, C5 and the new C9 updated.

## Part 2, done 27 October

**Does an exact test agree with the sampled one?** warpax's S-lemma margins, every observer at once, were run on the same stress-energy at the same 57,000 cells per case, 68 cases, by two independent routes that agree to one part in 10^15. They put the first failing shift where Part 1 did, between 0.09 and 0.10 times the compactness, for each of the four conditions, and pass the paper's 0.02 for every observer. The sampled check misses cells only on the shallow rim of a violating region, 5 to 66 percent of them at the first failing shift and almost none once the violation is deep. On the way we found that the "factor two" in depth reported after Part 1 was a normalisation of WarpFactory's null vectors, and corrected it. Details in [Findings](Findings), section 10; register rows C4 and C5 closed.

## Part 3, done 27 October

**Do we get the paper's pictures?** The paper's Figures 4 to 10 were put next to ours from the same export: the same picture in every panel. Reading the paper's curves exactly off the PDF showed the same shell (its unsmoothed inputs agree with ours to a part in ten thousand) with amplitudes 1 to 11 percent above ours, growing with the sharpness of the feature, and the construction's replica traced all of it to the figures having been made with a smoothing 12 percent narrower than the published live script's, at the span ratio the paper states rather than the one the code carries. With that smoothing the replica reproduces the paper's hoop-stress spike to 0.14 percent. Details in [Findings](Findings), section 11; register row C10 added, C2 and C8 extended. The verdict per pair is numerical, at Carlos's request; the numbers are in the repository's `comparison.xlsx`.

## Part 4, begun 27 October

**The write-up and the contact.** The draft report is in the repository ([REPORT.md](https://github.com/cnog2023/warp-shell-check/blob/main/REPORT.md)): the question, the method, the numbers of Parts 1 to 3 with their sources, our interpretation labelled as ours, the register in one table, and an empty appendix for the replies. The letters to An T. Le and to Barzegar, Buchert and Vigneron were sent on 27 October; the letter to the paper's authors goes with the draft, together with the two WarpFactory defects as issues if they agree. Two-week comment window; replies quoted verbatim only with permission; then a Zenodo DOI.

## A side question, 27 October

**Does a flattened shell carry more shift?** Asked after reading Bobrick and Martire, who flatten the Alcubierre bubble and divide its energy by the flattening factor. The shell's cavity and inner wall were reshaped by axis ratios from 0.5 to 1.25 along the shift, with the exterior, and so the mass, held fixed; the energy conditions allow about 15 to 20 percent either way, and within that a 15 percent flattening buys about 10 percent of shift while a 15 percent stretch loses the same. A genuinely oblate shell with its own exterior field is a problem in Einstein's equations outside both toolkits. Details in [Findings](Findings), section 12; register row C11.

## Questions put to the people involved (sent 27 October, except the paper's authors, pending)

- To the critique's authors: is your condition a(R1) = 0 meant as a junction condition or as a normalisation? With the lapse normalised at infinity the cavity clock runs at 0.76; what remains of equation (B.6)?
- To the paper's authors: the code's pressure step is a solid-sphere closed form rather than the integration the text describes, and your Figure 4 shows the closed form; intended as an equivalent initial guess? And your Figures 4 to 10 fit smoothing spans of 6100 and 3540 samples, ratio 1.72 as your footnote says, sampled every 2 mm through the centre, where the published W1 live script uses 7160 and 4000, ratio 1.79, on 0.2 m cells: which settings produced the figures?
- To An T. Le: may we quote your four-sentence statement of the hollow-shell impossibility, and have you computed the anisotropy of your own reimplementation of the shell?

## Investigations that led nowhere, kept on purpose

- **Could the shell's mass-energy come from something other than orbiting matter?** (27 October 2026.) Seven arXiv papers Carlos had been pointed to, on energy bounds, quantum measurement of gravity, emergent gravity and gravitational-wave detection limits, were fetched, read and indexed. None offers a source: four measure gravity or measure with it, two bound what a measurement can resolve, and the emergent-gravity one changes the explanation of attraction, not the accounting of energy. The scale gaps are 49 to 58 orders of magnitude. Field energy at the shell's density would need 2e17 tesla or 6e25 volts per metre, far past where the vacuum itself breaks down, and a pure field cannot reproduce the shell's stress pattern anyway. Within known physics the material-free way to hold the shell up remains matter in orbit. Two of the seven titles on the list did not match their arXiv ids. `work/notes/11-energy-sources-reading.md`.
- **White's NASA warp papers, Bobrick and Martire, Lentz.** (27 October 2026.) Three more papers Carlos asked about, plus the 2025 paper that settles the third. White 2011 lowers the Alcubierre bubble's negative energy by thickening its wall and proposes detecting a tiny field around a capacitor ring; Bobrick and Martire is the parent of the shell paper and finds that positive energy buys only time dilation in a spherical shell, which our shift ceiling quantifies; Lentz names the literature's one ordinary-matter source for a warp geometry, a plasma with electromagnetic fields, and three groups (Santiago et al. 2022, Barzegar et al. 2026, Celmaster and Rubin 2025) have since shown that the geometry is not a solution of Einstein's equations with that source. White's 2013 slides carry the "Jupiter to Voyager" chart: within general relativity the thick wall takes a 10 m bubble at an apparent 10 c from about 1e27 to about 1e20 kg of negative mass; the rest of the fall, to about a tonne, is an extra-dimensional conjecture. None of it lowers the mass of a positive-energy shell; the one trick that transfers, flattening, is the side question above. `work/notes/12-white-bobrick-lentz-reading.md`, `work/notes/13-flattened-shell.md`.

## What would change our mind

A material model, or a swarm distribution, that supplies the measured stress at a compactness where the shift is not negligible. A flaw in the equilibrium identity or in the replica that both toolkits somehow share. A reading of the critique's Appendix B under which imposing the lapse at two radii is legitimate. We will print any of these next to the result that it changes.
