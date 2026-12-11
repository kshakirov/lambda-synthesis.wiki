# Dependent String Positions

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

**Objective.** Understand what `s.Pos` guarantees and why reading or advancing still needs another proof.

**Initial conditions and implementation.** Extract the first two character accesses from [ParserTests.lean](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/Tests/ParserTests.lean). This snippet runs independently of the unfinished loop in that file.

```lean
def source : String := "push 123 add 345 256"

#eval source.startPos.get (by decide)
#eval (source.startPos.next (by decide)).get (by decide)
```

**Results.** The first call prints `'p'` and the second prints `'u'`. An `s.Pos` is valid for that particular string `s`, including its past-the-end position. Both `get` and `next` require evidence of `pos ≠ s.endPos`; for these concrete positions `by decide` supplies the proof. See the [Lean String API](https://lean-lang.org/doc/api/Init/Data/String/Basic.html).

**Conclusion.** A valid position and a readable character position are different. String positions respect UTF-8 character boundaries; a byte offset is not automatically a character position.

**Open questions.** Traversing input unknown in advance and choosing a lexer interface. This is not a runtime benchmark.
