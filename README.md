# sabiá

A SAT solver that proves its answers :)

## What?

`sabiá` is a CDCL SAT solver written from scratch in Go, using only the standard
library, with an incremental API and a single binary that reads DIMACS. Every
"satisfiable" comes with a model and every "unsatisfiable" comes with a proof
that a separate tool can check.

## Why?

`werb` resolves dependencies; at scale, that's a SAT problem. `sabiá` is the
engine underneath: a solver strong enough for competition benchmarks and honest
enough that you never have to trust it.

## Hardcore feature

A modern solver, not a textbook one:

- Two-watched-literal propagation, learned-clause minimization, VSIDS and VMTF
  heuristics, and Luby and glucose-style restarts
- Clause database management by LBD with tiered retention
- Inprocessing: vivification, bounded variable elimination and subsumption
- DRAT proof output that stays correct through every inprocessing step
- An incremental API with assumptions, plus a dependency resolver built on it
  that explains every conflict in plain words

## Verifiable

- Every unsatisfiable result on the benchmark set produces a DRAT proof that
  `drat-trim` verifies, and every satisfiable result's model is checked.
- With the same time limit and machine, `sabiá` solves more instances than
  MiniSat 2.2 on the SAT Competition 2022 main-track benchmarks.
- 24 hours of fuzzing with `cnfuzz` produces no disagreement with Kissat.
- The resolver handles the full Homebrew core formula graph, with any
  unsatisfiable request explained by a minimal set of conflicting constraints.

## Scope

About 5 weeks: core CDCL; heuristics and restarts; clause management;
inprocessing and DRAT; incremental API and resolver; benchmarks and fuzzing.
