# Experiments

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Experiments-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

Use a common record for each étude: **objective → initial conditions → method → implementation → results → conclusions → open questions**.

- **Elaborator:** [IronTree — raw to typed AST](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree). Literals, nested sums, and rejection of Boolean operands.
- **Lexer, parser, and Lean:** [dependent string positions](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions). Reading a character and advancing a valid position.
- **Refal:** [`assign.ref` and `skipWs.ref`](https://github.com/kshakirov/lambda-synthesis/tree/dev/experiments/refal) are rewriting exercises, not part of the Lean pipeline.

## Execution Machine

**Archived, Idris 2.** In [StackIR](https://github.com/kshakirov/lambda-synthesis/blob/dev/history/idris/src/idris/StackIR.idr), `PushInt` extends the type-level stack shape with `TyInt` and `AddInt` consumes two such entries and produces one. `Code.Step` connects an instruction's output to the remaining code's input. Execution trials still used an ordinary `List Int`; the typed executor was not completed in that file. Porting the experiment to Lean remains open.
