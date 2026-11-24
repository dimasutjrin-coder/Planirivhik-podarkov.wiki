# Планировщик подарков

Веб-приложение для планирования подарков: списки по получателям и событиям,
статусы подарков (желаемый, в корзине, куплен, подарен), приоритеты, бюджеты
и напоминания о праздниках.

## Документация проекта

- [[Процесс разработки]] — Git workflow, ветки, PR, CI, релизы
- [[Нормализация базы данных]] — ER-модель, 1NF–3NF, схема и индексы
- [[Диаграммы поведения]] — Use Case и Sequence diagrams

## Быстрый старт

1. Открой `index.html` в браузере — сборка не требуется.
2. Введи название подарка и получателя, нажми «Добавить».
3. Отмечай покупку кнопкой «Куплено» — счётчики обновятся автоматически.
4. Фильтруй список кнопками «Все / Ожидают / Купленные».
5. Удаляй ненужные подарки кнопкой «Удалить».

Данные текущей версии хранятся в памяти страницы; серверная модель данных
описана в разделе [[Нормализация базы данных]] и в `database/schema.sql`.

## Артефакты в репозитории

| Артефакт | Ссылка |
|---|---|
| ER-диаграмма | [er_diagram.png](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/blob/main/docs/database/er_diagram.png) |
| DDL-схема базы данных | [database/schema.sql](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/blob/main/database/schema.sql) |
| Тестовые данные | [database/seed_data.sql](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/blob/main/database/seed_data.sql) |
| Use Case диаграмма | [use_case_diagram.png](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/blob/main/docs/behavior/use_case/use_case_diagram.png) |
| Диаграммы последовательности | [docs/behavior/sequence](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/tree/main/docs/behavior/sequence) |
| CI (GitHub Actions) | [ci.yml](https://github.com/dimasutjrin-coder/Planirivhik-podarkov/blob/main/.github/workflows/ci.yml) |

## Репозиторий

<https://github.com/dimasutjrin-coder/Planirivhik-podarkov>
