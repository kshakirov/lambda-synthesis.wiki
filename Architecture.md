# Architecture

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Architecture-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

The [repository overview](https://github.com/kshakirov/lambda-synthesis/blob/dev/doc/architecture_overview.md) is the source of truth. We separate statics (checking and constructing a typed tree) from dynamics (evaluation or lowering to instructions). This is currently a boundary between experiments, not an end-to-end pipeline.

## Execution machine

There is no Lean executor yet. Historical [StackIR](https://github.com/kshakirov/lambda-synthesis/blob/dev/history/idris/src/idris/StackIR.idr) explored indexing instructions by their input and output stack states. It is not a description of a running VM.

## Elaborator

[IronTree](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree) converts `RawExpr` to `Option (Sigma Expr)`. The `Expr.add` constructor requires two `Expr Ty.nat` operands, so a Boolean node cannot be placed where a numeric operand is required. This is a typing experiment, not an evaluator.

## Lexer and parser

The project has [string and token exercises](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/Tests/ParserTests.lean) and [separate Refal experiments](https://github.com/kshakirov/lambda-synthesis/tree/dev/experiments/refal). There is no complete parser, connection to the elaborator, or Python front end yet. The ordinary `lake test` command does not run the unfinished `ParserTests`.

The [historical Idris 2 manifesto](https://github.com/kshakirov/lambda-synthesis/wiki/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%BD%D1%8B%D0%B9-%D0%BC%D0%B0%D0%BD%D0%B8%D1%84%D0%B5%D1%81%D1%82%3A-%D0%9C%D0%B5%D1%82%D0%B0%E2%80%90%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BF%D1%80%D0%B5%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%A1%D0%B8%D0%BD%D1%82%D0%B5%D0%B7-%D0%A2%D0%B8%D0%BF%D0%BE%D0%B2-%D0%B2-Idris-2) describes the earlier project phase.
