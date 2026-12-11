# Архитектура

[English](https://github.com/kshakirov/lambda-synthesis/wiki/Architecture) · [Главная](https://github.com/kshakirov/lambda-synthesis/wiki/Home-ru)

[Обзор в репозитории](https://github.com/kshakirov/lambda-synthesis/blob/dev/doc/architecture_overview.md) — источник актуальных сведений. Различаем статику (проверка и построение типизированного дерева) и динамику (вычисление или понижение в инструкции). Пока это граница между этюдами, не сквозной конвейер.

## Вычислительная машина

На Lean исполнитель ещё не написан. Исторический [StackIR](https://github.com/kshakirov/lambda-synthesis/blob/dev/history/idris/src/idris/StackIR.idr) исследовал входные и выходные состояния стека на уровне типов. Это не описание действующего рантайма.

## Элаборатор

[IronTree](https://github.com/kshakirov/lambda-synthesis/wiki/IronTree-ru) преобразует `RawExpr` в `Option (Sigma Expr)`. Узел `Expr.add` требует два аргумента типа `Expr Ty.nat`; булевый узел использовать вместо числового нельзя. Это этюд о типизации, а не вычислитель.

## Лексер и парсер

Есть [черновые этюды строк и токенов](https://github.com/kshakirov/lambda-synthesis/blob/dev/src/lean4/Tests/ParserTests.lean) и [отдельные эксперименты Refal](https://github.com/kshakirov/lambda-synthesis/tree/dev/experiments/refal). Полного парсера, связи с элаборатором и Python-фронтенда пока нет. Общий `lake test` не запускает незавершённый `ParserTests`.

[Исторический манифест Idris 2](https://github.com/kshakirov/lambda-synthesis/wiki/%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%BD%D1%8B%D0%B9-%D0%BC%D0%B0%D0%BD%D0%B8%D1%84%D0%B5%D1%81%D1%82%3A-%D0%9C%D0%B5%D1%82%D0%B0%E2%80%90%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BF%D1%80%D0%B5%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%A1%D0%B8%D0%BD%D1%82%D0%B5%D0%B7-%D0%A2%D0%B8%D0%BF%D0%BE%D0%B2-%D0%B2-Idris-2) показывает прежнюю постановку задачи, а не текущее состояние.
