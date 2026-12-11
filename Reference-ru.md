# Практический справочник Lean

[English](https://github.com/kshakirov/lambda-synthesis/wiki/Reference) · [Главная](https://github.com/kshakirov/lambda-synthesis/wiki/Home-ru)

Рабочие заметки для версии Lean, закреплённой в [lean-toolchain](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/lean-toolchain). Из `src/lean4`: `lake build` собирает пакет, `lake test` запускает общий вход, `lake env lean Tests/IronTree.lean` проверяет отдельный файл. `#check` печатает тип, `#eval` вычисляет пример, `#print` показывает определение.

В примерах ниже `let` вводит локальное имя; `inductive` задаёт тип через конструкторы; сопоставление выбирает ветку по конструктору, а рекурсия в `sumList` идёт по хвосту. В `Sigma` тип второго элемента зависит от первого. В `Pi` тип результата может зависеть от аргумента (здесь от типа `α`). `Option` различает наличие результата и его отсутствие. `Id.run do` допускает локальные `let mut` и цикл без `IO`; `greet` уже описывает действие `IO`.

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

Дополнительно: [String.Pos](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions-ru) и [справочник Lean](https://lean-lang.org/doc/reference/latest/).
