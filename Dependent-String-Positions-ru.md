# Зависимые позиции строк

[English](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions) · [Главная](https://github.com/kshakirov/lambda-synthesis/wiki/Home-ru)

**Цель.** Понять, что гарантирует `s.Pos` и почему для чтения или шага вперёд требуется ещё одно доказательство.

**Исходные условия и реализация.** Взяли первые два обращения к символам из [ParserTests.lean](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/Tests/ParserTests.lean). Минимальный фрагмент запускается отдельно от незавершённого цикла в этом файле.

```lean
def source : String := "push 123 add 345 256"

#eval source.startPos.get (by decide)
#eval (source.startPos.next (by decide)).get (by decide)
```

**Результаты.** Первый вызов печатает `'p'`, второй — `'u'`. `s.Pos` — допустимая позиция именно в строке `s`, в том числе позиция сразу после последнего символа. И `get`, и `next` требуют свидетельство `pos ≠ s.endPos`; для этих конкретных позиций его строит `by decide`. См. [API строк Lean](https://lean-lang.org/doc/api/Init/Data/String/Basic.html).

**Вывод.** Допустимая позиция и позиция, из которой можно прочесть символ, — разные понятия. Учитываем границы символов UTF-8, а не обращаемся к каждому байту как к отдельному символу.

**Открыто.** Обход неизвестной заранее строки и выбор интерфейса для лексера. Этот этюд не является замером рантайма.
