# warp-shell-check

**An independent, reproducible check of the "physical warp drive" shell of Fuchs et al. (2024), using the authors' own toolkit and an independent one, by a hobbyist and an AI.**

In 2024 a team at Applied Physics published a warp-drive spacetime they called physical: a shell of ordinary matter with a small "warp" shift inside, satisfying all the energy conditions. In February 2026 three relativists published a 33-page critique saying the construction is not even a solution of Einstein's equations. A third researcher built a toolkit that could decide the matter and wrote that his tests did not. Nobody had published the one number the dispute turns on: **what matter does the shell actually require?**

This project measures it. Everything here can be rerun from the [repository](https://github.com/cnog2023/warp-shell-check).

## Where things stand (18 December 2026)

- The shell, built with the authors' own code at their own settings, is held up by a tangential compression of about **a fifth of its peak energy density**, concentrated in the inner wall. Two independent computations agree to one part in ten thousand. [Findings](Findings), section 4.
- That stress is about **a billion times** beyond what the strongest known material can bear relative to its own energy density, and the paper's remedy, a larger and less compact shell, buys relief only in proportion to the compactness. [Findings](Findings), section 6.
- The critique's central derivation imposes a boundary condition the authors' code never uses, and gets the sign of the inner pressure wrong. Its broader objection, that no matter model is named, stands. Asked, the critique's authors agreed on 27 October and are removing the condition in a revised version. [Findings](Findings), section 2.
- For the plain matter shell, a matter model that needs no material at all does exist: a swarm of orbiting particles, the continuum version of counter-rotating rings. It supports the shell's density, not the paper's own stress state, and it does not carry the warp shift. [Findings](Findings), sections 7 and 15.
- The warp shift the shell can carry is **proportional to its compactness**, about a tenth of it, by two independent readings and the exact test of the second toolkit; the paper's 0.02 passes, with a ceiling of 0.030 to 0.033. Combined with the strength the material needs, a shell made of the strongest known material could carry a shift of about a micrometre per second (corrected 18 December from "centimetres"). [Findings](Findings), sections 9 and 15.
- Two defects in the authors' toolkit were found along the way: its energy-condition sampling demands a GPU, and two of its four condition maps lower indices with the wrong metric, which makes them fail about 1.5 times too early above the paper's own point. The published figures are unaffected. [Findings](Findings), section 8.
- The independent toolkit agrees, exactly: warpax's observer-free test on the same cells puts the ceiling where the authors' sampled check does, for each of the four conditions, and passes the paper's shift for every observer. The sampled check turns out to miss up to two thirds of the violating cells at the very first failing shift and almost none beyond it. [Findings](Findings), section 10.
- The paper's own figures, put next to ours, are the same pictures, and reading them exactly off the PDF explains their slightly larger amplitudes: the figures were made with a smoothing about 12 percent narrower than the code the authors published, at the span ratio their text states rather than the one their code carries. With that setting our replica reproduces their hoop-stress spike to a part in a thousand. [Findings](Findings), section 11.
- Two readings at Carlos's request found nothing that would supply the shell's stress-energy by other means: seven papers on energy bounds, quantum measurement and emergent gravity, then White's NASA warp papers with Bobrick-Martire and Lentz, whose plasma source three groups have found not to be a solution. The one energy-saving trick those papers offer, flattening the drive, was tested on the shell: at fixed mass it moves the shift ceiling by about ten percent either way, and the energy conditions allow no more than 15 to 20 percent of reshaping. The chart in White's 2013 slides was then measured (18 December): each of its lower curves is the top one times (1 − (dU/dt)²/c²)², a rule the slides do not state and the cited papers we could read do not contain, and its top curve lies about 8.5 powers of ten below the standard formula for the same bubble. None of it concerns the shell. [Findings](Findings), sections 12 and 16; [What we are probing](What-We-Are-Probing).
- Is the shell stable? The paper says so without an analysis. The thin-walled version of the shell has been analysed since: its formulas reproduce our hoop stress to about one percent, it holds its radius only if sound travels through the wall at more than a third of light speed, and with a fluid wall it was found to wrinkle at every scale examined, in a tenth of a microsecond or less. Whether a solid or thick wall escapes is open. [Findings](Findings), section 13.
- A first look at a solid wall (14 December): Le's elastic-shell example reproduces here to twelve digits, a properly balanced solid needs about a quarter of the peak stress of the paper's construction, and its author states that the shape stability of a thick solid shell is unresolved. [Findings](Findings), section 14.
- The warp shift itself, taken apart (18 December). It exists only while the matter of the wall circulates like a smoke ring: at the paper's shift the whole 2.4 Jupiters once around every two millionths of a second. Matter at rest gives no shift at all, and none of the kinds of matter we examined both holds the shell and carries that flow. A better design buys a factor of two in shift and of six to thirteen in mass, not the "orders of magnitude" the paper holds possible. And at constant speed the shift moves nobody: light through the shell arrives later than through empty space, with the shift or without. Three of our own earlier statements were wrong and are corrected. The acceleration phase, the one place where the paper itself sees a use for the shift, is not modelled here. [Findings](Findings), section 15.
- A draft report is written and the people involved are being asked to comment before anything is called finished: letters went to the author of warpax and to the critique's authors on 27 October, the letter to the paper's authors goes with the draft. [REPORT.md](https://github.com/cnog2023/warp-shell-check/blob/main/REPORT.md) is the draft; replies will be recorded in its appendix. [What we are probing](What-We-Are-Probing).

![The static shell: energy density, radial and tangential pressure, with the 3D solver's dots on the 1D curve](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shell/hoop_stress.png)

![What the shift asks of the shell's matter: to circulate like a smoke ring](https://raw.githubusercontent.com/cnog2023/warp-shell-check/main/work/shift-matter/circulation.png)

## Pages

- [The question](The-Question): the story so far, for someone who has never heard of a warp shell.
- [How we work](How-We-Work): the rules, the tools, the plan, and who does what.
- [Findings](Findings): every result so far, with the numbers and where they come from.
- [What we are probing](What-We-Are-Probing): the open claims, the running computation, the next parts.
- [Glossary](Glossary): the dozen terms that keep coming up.

## Who

Carlos Nogueira, a software engineer in Frankfurt and a lifelong science-fiction reader, gives the time, the project planning and the compute budget. Claude Code (Anthropic's Fable model) does the reading, the calculations and most of the writing; Carlos reads, decides and signs everything that leaves the project. Neither has any affiliation with Anthropic's research, with Applied Physics, with the critique's authors or with the warpax project. It is a hobby, done carefully.

## Rules we hold ourselves to

A claim is quoted and located before it is tested. Every headline number is computed twice, by different means. Every number in these pages names the file it came from in the repository. Both sides of the dispute are quoted the same way, and everything will be sent to them before it is called finished.
