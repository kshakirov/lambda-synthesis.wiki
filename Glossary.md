# Glossary

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Glossary-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

| Term / Термин | Meaning |
| --- | --- |
| Inductive type / индуктивный тип | A type specified by its constructors and elimination rules. |
| Algebraic data type / алгебраический тип данных | A type whose alternatives are constructed from sums and products; `Option` is a familiar case. |
| Type family / семейство типов | A collection of types selected by arguments, such as `Expr t`. |
| Dependent type / зависимый тип | A type that depends on a term, such as the particular string `s` in `s.Pos`. |
| Parameter / параметр | A family argument shared by its constructors. |
| Index / индекс | A family argument a constructor can refine, such as `Ty.nat` in `Expr.add`. |
| Constructor / конструктор | An operation that creates a value of a type. |
| Dependent pair / зависимая пара | A pair whose second component's type depends on the first: `Sigma`. |
| Pattern matching / сопоставление с образцом | Case analysis by value shape; it can refine indices in indexed types. |
| Elaborator / элаборатор | Here, a transformation that produces a typed tree from a raw tree or rejects it. |
| Raw AST / сырой AST | A syntax tree before typechecking. |
| Typed AST / типизированный AST | A tree whose nodes carry checked typing constraints. |
| Proof erasure / стирание доказательств | Removal of proofs not needed for execution from the computational representation. |
| Definitional equality / дефиниционное равенство | Equality Lean recognizes through computation and conversion rules without a separate proof at the point of use. |
| Lowering / понижение | Translation into a lower-level representation. |
| Markov normal algorithm / НАМ | An ordered collection of rewriting rules with an explicit application strategy. |
