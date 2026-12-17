# quality-gate-lab

Учебный проект: функции расчёта кешбэка и скидки, на которых я настроил Quality Gate. Локальная проверка сделана через pre-commit, серверная через GitHub Actions.

## Как запустить

```bash
python -m venv .venv
.venv\Scripts\activate
pip install ruff pytest pre-commit
pre-commit install
pytest
```

## Практическая работа 1. Локальный Quality Gate: pre-commit + Ruff + Pytest

Стартовый код с ошибками лежит в первом коммите `0f3b4f4 chore: initial cashback service`. Хуки описаны в `.pre-commit-config.yaml`: `ruff --fix`, `ruff-format` и `pytest`.

Как всё прошло на самом деле:

1. **Первая попытка коммита** (`git add .pre-commit-config.yaml cashback.py`). Хуки ruff и ruff-format написали «no files to check» и пропустились: `cashback.py` не менялся после первого коммита, поэтому в индекс попал только конфиг. Коммит остановил pytest: `assert 6.0 == 6.25`. Лог: [docs/logs/02_commit_try1.txt](docs/logs/02_commit_try1.txt).
2. **Прогон по всем файлам.** Чтобы ruff проверил весь код, я запустил `pre-commit run --all-files`.
   - ruff сам исправил 6 ошибок: убрал `import os, sys` и `Dict`, заменил `List[float]` на `list[float]`.
   - ruff-format собрал сигнатуру функции в одну строку.
   - Остались F841 (`debug_var`) и E712 (`is_vip == True`), pytest снова упал.

   Лог: [docs/logs/03_run_all_files.txt](docs/logs/03_run_all_files.txt).
3. **Вторая попытка коммита.** ruff-format прошёл (Passed), ruff и pytest упали (Failed): ruff на F841 и E712. Лог: [docs/logs/04_commit_try2.txt](docs/logs/04_commit_try2.txt).
4. **Исправление вручную.** Удалил `debug_var`, заменил `is_vip == True` на `is_vip` и `round(total, 0)` на `round(total, 2)`. Коммит `c031d66 feat: configure pre-commit and fix cashback rounding` прошёл все три хука. Лог: [docs/logs/05_commit_final.txt](docs/logs/05_commit_final.txt).

## Практическая работа 2. Серверный Quality Gate: GitHub Actions CI

Конвейер описан в `.github/workflows/ci.yml` (коммит `f705d3c ci: add github actions quality gate`). Он выполняет три шага: `ruff format --check .`, `ruff check .` и `pytest`.

**Найденная проблема.** Шаг `pytest` в CI запускается без `python -m`, и тесты не находят модуль: `ModuleNotFoundError: No module named 'cashback'` ([лог 09](docs/logs/09_ci_before_pythonpath.txt)). Хук pre-commit этого не показывал: там стоит `python -m pytest`, а он сам добавляет текущую папку в путь поиска модулей. Я добавил в `pyproject.toml` настройку `pythonpath = ["."]` (коммит `d7cf1c2`), и после этого все шаги прошли ([лог 10](docs/logs/10_ci_main.txt)).

**Pull Request.** Изменения шли из ветки `feat/discount-calculator`: [Pull Request #1](https://github.com/AJKSLEGION123/quality-gate-lab/pull/1).

- `182d053 feat: add discount calculator`. Коммит сделан с `--no-verify`: в функции лишние пробелы и неиспользуемая переменная `unused_note`. Конвейер останавливается на первом шаге `ruff format --check .` с сообщением «1 file would be reformatted» ([лог 11](docs/logs/11_ci_dirty.txt)).
- `44dd3e5 fix: format discount function and add unit test`. Удалил `unused_note`, выполнил `ruff format .`, после чего `ruff check .` вернул «All checks passed», и добавил тест `test_calculate_discount`. Обычный коммит прошёл хуки, а все шаги конвейера дали 3 passed ([лог 14](docs/logs/14_ci_fixed.txt)).

Логи 09–14 записаны локально: я прогнал те же шаги из `ci.yml` на Python 3.11, как в CI, в чистой копии нужного коммита.
