# IronTree — from raw to typed AST

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

**Objective and input.** Check literals and addition without evaluating the expression. Raw `RawExpr` trees admit both valid expressions and combinations such as `3 + true`.

**Implementation.** In [IronTree.lean](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/Tests/IronTree.lean), `Ty` contains `nat` and `bool`, and `Expr : Ty → Type` is indexed by the expression's type. `TypedExpr = Sigma Expr` ties the index to the tree. `Sigma.fst` extracts the index; `Sigma.snd` extracts the tree at that index. Matching `⟨Ty.nat, x⟩` refines the type of `x` to `Expr Ty.nat`.

**Method.** Start with literals and addition of two literals. Then try recursion on one side. A pattern requiring `Expr.natLit` rejected nested sums: their type was numeric, but the node was `Expr.add`. Matching the index instead made both one-sided cases work. The general branch recursively checks both operands without inspecting their shape.

**Results.** `(3 + 5) + (3 + 5)` is accepted and yields the projected type `some Ty.nat`; `(3 + 5) + (3 + true)` yields `none`. The `#eval` projection through `Sigma.fst` shows the index, not a computed sum or the complete tree.

```sh
cd src/lean4
lake build
lake env lean Tests/IronTree.lean
```

**Conclusion.** Check a subtree's type, not its syntactic shape. The typed constructor preserves the established contract for subsequent stages.

**Open questions.** Better error reporting, variables, name binding, and integration with an executor.
