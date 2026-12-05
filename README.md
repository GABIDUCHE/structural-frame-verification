# Structural Frame Verification

An academic personal project from my Naval Engineering studies at the Universidad Politécnica de Cartagena. I built a numerical cross-check for a plane frame so that changes in geometry, loading and supports can be checked against mechanics rather than accepted from a single solver.

| Stage | Implemented approach |
| --- | --- |
| Model | Linear elastic 2D frame elements with axial and bending stiffness, plus planar truss elements. |
| Solve | Transform element stiffness into global coordinates, assemble the system, apply support constraints and solve the free degrees of freedom. |
| Verify | Check axial displacement, a tip-loaded cantilever, global equilibrium, support reactions, moment transfer and virtual work. |

## Stack and architecture

Python, NumPy and pytest. The local project separates the element formulation, assembly and analytical verification. It compares numerical results with hand-derived relations and checks equilibrium and limits before accepting a result.

## Evaluation

Five local pytest checks passed. For a minimal independent check of the approach, use a cantilever of length 2 m, tip load 100 N and flexural rigidity 20,000 N·m². Linear beam theory gives a downward displacement magnitude of 13.333 mm at the tip, using PL³/(3EI). This illustrative value is independent of the assessed coursework inputs.

The private coursework implementation runs with Python and NumPy. Its verification suite runs with pytest. This case study describes the workflow and check design. Assessed inputs, solution files and class materials stay local.

**Status.** Verified academic prototype for the modeled linear elastic cases. Next work would separate arbitrary geometry and loads from the model-specific solver setup.

