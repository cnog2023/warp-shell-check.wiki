# How we work

## The rules

1. **Quote before testing.** No claim is tested from a summary. Each one is copied from the paper with its section number into the [claim register](https://github.com/cnog2023/warp-shell-check/blob/main/CLAIMS.md) before a test is designed.
2. **Two implementations for every headline number.** The authors' MATLAB toolkit and an independent route: an exact identity, a NumPy replica, or warpax. Agreement within a stated error budget, or an explanation.
3. **Reproducible from the repository.** Every figure and table regenerates from scripts in `work/` with the commands in each folder's README. The MATLAB half runs in GitHub's own continuous integration, where MathWorks licenses MATLAB free for public repositories, so no reader needs a licence to rerun it.
4. **Every number names its source.** File and location, in every document.
5. **Neutral tone.** The paper's authors and the critique's authors are quoted the same way. Nothing is called debunked. Everything goes to all three parties before it is called finished.
6. **Nobody's work is edited.** The two toolkits and the papers are read, quoted and cited; the repository contains only our own files and links to the canonical copies.

## The tools

| Tool | Role | Notes |
|---|---|---|
| WarpFactory (MATLAB, MIT) | The authors' own construction and solver, run unchanged | Needs the Parallel Computing and Curve Fitting toolboxes, neither in its README; runs free on GitHub Actions |
| warpax (Python/JAX, MIT) | Independent energy-condition tests, exact rather than sampled | Imports WarpFactory output; has its own reimplementation of the shell |
| NumPy replica | WarpFactory's 1D construction and its finite-difference solver, ported line for line | Agrees with MATLAB to 1e-13 on the profiles and to 17 digits on the solver |
| Pen and paper | The equilibrium identity that fixes the tangential pressure | The 3D runs confirm it rather than discover it |

## Who does what

Claude Code (Anthropic's Fable model) is in the driving seat technically: it reads the papers, writes and runs the code, and drafts the documents. Carlos Nogueira decides at every gate, reviews every figure and every claim, owns the repository and the e-mail, and signs everything. He has no training in relativity and says so in every message to the people involved; neither of us is affiliated with Anthropic's research, with Applied Physics, with the critique's authors or with warpax.

## The plan and its status

| Step | What | Status |
|---|---|---|
| 0 | Workbench: sources archived and indexed, both toolkits cloned, MATLAB running in CI | done |
| 1 | Close reading; every claim quoted and located | done |
| 2 | Pen and paper on the hollow shell; the critique's derivation assessed | done |
| 3 | The shell rebuilt in WarpFactory at the authors' exact configuration and exported | **done**: the paper's Figures 4 to 10 next to ours (Part 3, 27 October), same pictures, every difference explained by the figures' smoothing |
| 4 | The measurement: tangential pressure from the 1D identity and the 3D solver; smoothing sweep; compactness scan | done for the static shell |
| 5 | Energy conditions cross-checked in both toolkits; the shift threshold | **done**: Part 1 (WarpFactory, 26 October) and Part 2 (warpax, 27 October) agree |
| 6 | Interpretation: what material, or what motion, could supply the stress | begun (the swarm model; the energy-source readings and the flattened-shell test of 27 October found no other supply and no saving worth the name) |
| 7 | Report, adversarial review by all three parties, publication with a DOI | **in progress**: draft report written 27 October; two of three parties written to, the third with the draft; comment window open |

The work proceeds in parts, each one session, each approved separately, so that it can stop at any point and still leave a defensible note. The full plan with gates is [PLAN.md](https://github.com/cnog2023/warp-shell-check/blob/main/PLAN.md); the dated session notes are in [work/notes](https://github.com/cnog2023/warp-shell-check/tree/main/work/notes).

## What this project is not

Not new physics. Not a verdict on warp drives. Not a port of WarpFactory, which warpax has made unnecessary. Not a stability analysis. One measurement, done carefully twice, that three groups have talked past, written up so that anyone can rerun it.
