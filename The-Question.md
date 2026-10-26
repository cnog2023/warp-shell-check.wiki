# The question

## Warp drives in one paragraph

In 1994 Miguel Alcubierre wrote down a spacetime in which a bubble of flat space moves through the universe faster than light while its passengers feel nothing. General relativity lets you write down any geometry you like; it then tells you what matter would have to exist to produce it. For Alcubierre's bubble the answer was matter with negative energy density, which nothing known provides, in planetary quantities. Every later "warp drive" metric for twenty-five years had the same problem, and the energy conditions, the rules that say what ordinary matter can and cannot do, became the field's test of physicality.

## The 2024 claim

Applied Physics, a research group in the United States, built WarpFactory, a MATLAB toolkit that takes a metric on a grid, computes the matter it needs, and checks the energy conditions. With it, Fuchs, Helmerich, Bobrick, Sellers, Melcher and Martire published "Constant Velocity Physical Warp Drive Solution" (Classical and Quantum Gravity, 2024). Their idea: start from something that is obviously ordinary matter, a hollow spherical shell, and add the warp ingredient, a so-called shift, only inside it, where the shell's positive energy can pay for it. Their worked example is a shell between 10 and 20 metres in radius with the mass of 2.4 Jupiters, carrying a shift of two percent of the speed of light, and the paper reports that all four energy conditions hold everywhere. The abstract calls it "a stable matter shell".

Two things the paper is careful to say and readers often miss. It only analyses constant velocity; acceleration is listed as the field's foremost open problem. And the shell is not an ordinary fluid: the paper states that holding a hollow shell up needs hoop stress, a tangential pressure different from the radial one, and that Einstein's equations, not a material model, supply the final pressures.

## The 2026 critique

In February 2026 Barzegar, Buchert and Vigneron published a systematic review of the warp literature with thirty-seven numbered errors. Several target this paper. Their Appendix B argues that the shell construction "is not a solution to Einstein's equations" because its pressure step cannot satisfy the boundary conditions. More broadly they argue that reading matter off a chosen metric, with no law saying what that matter is, proves nothing about physicality, and that "most claims regarding physical warp drives must be reassessed".

## The toolkit that could decide it

Also in February 2026, An T. Le released warpax, a Python toolkit that checks energy conditions exactly rather than by sampling observers as WarpFactory does, and that can import WarpFactory's output. He reimplemented the shell, found its pointwise energy conditions satisfied, and wrote plainly that his tests "do not resolve" the question of whether the shell's matter matches what the paper says it is.

## The gap

So: the authors concede the final matter differs from their starting fluid and never quantify the difference. The critics argue it is fatal and never compute it. The one person with the right tool computed something else. The number is the tangential pressure the shell needs, how big it is relative to the shell's own energy density, where it sits, and how it depends on the construction's one free parameter, the smoothing of the walls. That is a one-dimensional calculation on the authors' own profiles, confirmed by their own three-dimensional solver, and it runs on a laptop.

That is what this project set out to measure, and has now measured. The [Findings](Findings) page has the numbers. [What we are probing](What-We-Are-Probing) has what comes next.

## Why bother, if the answer is "impractical"

Because the field argues in words and the words have gone round in circles. A verified number, with its error bars and its scaling law, is something all three parties can check and none has supplied. It will not make a warp drive. It will make one small corner of the literature honest, and it was done by two outsiders with free tools, which says something about what is possible now.
