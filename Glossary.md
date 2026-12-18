# Glossary

**Metric.** The mathematical description of a spacetime's shape: how distances and times are measured at every point. In general relativity you may write down any metric; Einstein's equations then say what matter it requires.

**Stress-energy tensor.** The matter side of Einstein's equations: energy density, momentum density, pressures and shear stresses at each point. Reading it off a chosen metric is what WarpFactory does.

**Energy conditions.** Rules about what ordinary matter can do, each a statement that some combination of energy density and pressures is never negative. Four are used here. Null: light rays always see non-negative energy. Weak: every observer measures non-negative energy density. Dominant: the weak condition plus the requirement that energy never flows faster than light, which in practice means every pressure is smaller in magnitude than the energy density. Strong: gravity attracts. The Alcubierre drive violates all of them; the 2024 shell was claimed to satisfy all of them.

**Trace energy condition.** A stricter rule than the dominant one: the sum of the three pressures stays below the energy density. It is one of the two conditions for the matter to be a swarm of ordinary particles moving slower than light, which is why it appears in the counter-rotation analysis; the other is that the matter pushes in every direction and never pulls (corrected 18 December 2026, when we found that our test had left the second one out).

**Frame dragging.** Moving matter drags space along with it, a little: clocks and light near it are affected by the direction of its motion. The shift inside the 2024 shell is frame dragging by matter circulating in the wall, and the difference in travel time between light sent with it and against it is how it shows.

**Stationary spacetime.** A spacetime that does not change in time when described from a suitable frame. The shell with its constant shift is one; so is a warp bubble moving at a constant speed below light speed. In such a spacetime nothing is transported: it describes an object at rest or in uniform motion.

**Lapse and shift.** Two pieces of the metric in the "3+1" view. The lapse is how fast clocks run compared with coordinate time; the shift is how the spatial grid slides from one instant to the next. Alcubierre's drive is pure shift; the 2024 shell adds a shift inside a massive shell.

**Compactness.** 2GM/(Rc²), how close an object is to being a black hole; one at the horizon. The paper's shell has compactness one third, far beyond any planet or star except neutron stars.

**TOV equation.** Tolman-Oppenheimer-Volkoff: hydrostatic equilibrium in general relativity, how pressure must rise inward to hold a self-gravitating fluid up. Its one-dimensional cousin for anisotropic matter is the identity this project leans on.

**Hoop stress.** Tangential stress in a shell or ring, the kind that holds an arch up. A hollow shell of fluid cannot be static because fluid has no hoop stress; the 2024 shell relies on it.

**Isotropic versus anisotropic pressure.** Isotropic: the same pressure in every direction, as in a fluid. Anisotropic: radial and tangential pressures differ, as in a solid or a swarm of orbiting particles. The shell's construction starts isotropic and ends anisotropic.

**Smoothing.** The construction blurs the sharp edges of its density and pressure profiles with a moving average, four passes, before building the metric. The width of that blur is the only free parameter, and it is what keeps the hoop stress finite.

**Eulerian observer.** The observer at rest in the chosen slicing of spacetime; WarpFactory reports energy density and pressures as this observer sees them.

**Einstein cluster.** A static, spherically symmetric swarm of particles on circular orbits with randomly oriented planes, found by Einstein in 1939. Held up by motion rather than material strength; the continuum version of many counter-rotating rings.

**Junction conditions.** The rules for gluing one spacetime region to another across a surface, for instance a shell's inside to its outside. The critique's Appendix B and the authors' code apply them differently at the shell's inner face.

**Cartoon grid.** WarpFactory's term for a thin slab of grid, here five cells deep, used so that only one plane is computed properly. The authors' example uses it; so do we, to match them.

**Finite differences.** Estimating derivatives from values on a grid. WarpFactory uses a fourth-order version; its error falls sixteenfold each time the grid spacing halves, which is how we know when a residual is numerical noise.
