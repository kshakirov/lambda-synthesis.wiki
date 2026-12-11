# Lean Language Reference

[Русский](https://github.com/kshakirov/lambda-synthesis/wiki/Reference-ru) · [Home](https://github.com/kshakirov/lambda-synthesis/wiki/Home)

Practical notes for the Lean version pinned in [lean-toolchain](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/lean-toolchain). From `src/lean4`, run `lake build` to build, `lake test` for the common test entry point, or `lake env lean Tests/IronTree.lean` to check one file. `#check` displays a type, `#eval` evaluates an example, and `#print` displays a definition.

Below, `let` introduces a local name; `inductive` describes a type through its constructors; matching selects a branch by constructor, and `sumList` recurses on the tail. A `Sigma` second component depends on the first. A `Pi` result type can depend on its argument (here on the type `α`). `Option` distinguishes success from absence. `Id.run do` allows local `let mut` and a loop without `IO`; `greet` is an actual `IO` action.

```lean
def double (n : Nat) : Nat :=
  let x := n
  x + x
#eval double 3

inductive TinyToken where
  | push
  | number (n : Nat)
  deriving Repr

def tokenValue : TinyToken → Nat
  | .push => 0
  | .number n => n
#eval tokenValue (.number 3)

def sumList : List Nat → Nat
  | [] => 0
  | x :: xs => x + sumList xs
#eval sumList [1, 2, 3]

def indexed : Sigma (fun n : Nat => Fin (n + 1)) := ⟨2, 1⟩
#check indexed.2
#eval indexed.1

def keep : (α : Type) → α → α := fun _ x => x
#eval keep Nat 3

#eval "123".toNat?
#eval "x".toNat?

def countChars (s : String) : Nat := Id.run do
  let mut count := 0
  for _ in s do
    count := count + 1
  return count
#eval countChars "abc"

def sample : String := "Lean"
#check String.Pos
#eval sample.startPos.get (by decide)
#eval (#[1, 2] : Array Nat).push 3

def greet : IO Unit := IO.println "Lean"
#eval greet
```

See also [String.Pos](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions) and the [Lean language reference](https://lean-lang.org/doc/reference/latest/).
