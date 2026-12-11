# Эксперименты

[English](https://github.com/kshakirov/lambda-synthesis/wiki/Experiments) · [Главная](https://github.com/kshakirov/lambda-synthesis/wiki/Home-ru)

Каждый этюд описываем одинаково: **цель → исходные условия → методика → реализация → результаты → выводы → открытые вопросы**.

- **Элаборатор:** [IronTree — от сырого дерева к типизированному](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree-ru). Проверили литералы, вложенные суммы и отказ на булевом операнде.
- **Лексер, парсер и Lean:** [зависимые позиции строк](https://github.com/kshakirov/lambda-synthesis/wiki/Dependent-String-Positions-ru). Отдельный этюд о чтении символа и переходе к следующей позиции.
- **Refal:** [`assign.ref` и `skipWs.ref`](https://github.com/kshakirov/lambda-synthesis/tree/dev/experiments/refal) — небольшие этюды переписывания, пока не часть Lean-конвейера.

## Execution Machine

**Архив, Idris 2.** В [StackIR](https://github.com/kshakirov/lambda-synthesis/blob/dev/history/idris/src/idris/StackIR.idr) `PushInt` добавляет к форме стека `TyInt`, а `AddInt` требует две верхние ячейки `TyInt` и оставляет одну. `Code.Step` связывает выход инструкции со входом продолжения. Пробное исполнение ещё использовало обычный `List Int`; полноценный типизированный исполнитель в этом файле не завершён. Перенос эксперимента в Lean — открытый вопрос.
