# Research

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Research-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

These questions matter independently of the implementation. A sketch is not evidence that a hypothesis holds.

- **Computational models:** what does typed composition guarantee when instructions are indexed by their input and output stack shapes? Starting point: the [StackIR étude](https://github.com/kshakirov/lambda-synthesis/wiki/Experiments).
- **Type theory:** which rules are best captured by type-family indices, and which should be checked separately?
- **Dependent types:** how does an index tie a value to its tree or string? Evidence comes from [IronTree](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree) and [String.Pos](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions).
- **Program semantics:** what must be preserved from raw trees through typed trees to instructions? Correctness of the full translation has not been established.
- **Lean runtime and implementation:** how are terms, proofs, and local mutation represented before and after compilation? A successful `#eval` does not establish execution cost.
