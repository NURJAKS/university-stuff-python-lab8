# Lab 8 — CS50P Problem Set 8

Solutions and unit tests for CS50P Problem Set 8 (Object-Oriented Programming).

## Files

- `seasons.py` — Prompts for a date of birth in `YYYY-MM-DD` format and outputs age in minutes as English words using `datetime.date` and `inflect`.
- `test_seasons.py` — Unit tests for date parsing, minute calculation, and word conversion in `seasons.py`.
- `jar.py` — `Jar` class implementing a cookie jar with capacity validation, `deposit`, `withdraw`, `capacity`, `size`, and `__str__`.
- `test_jar.py` — Unit tests covering initialization, string formatting, deposits, withdrawals, and `ValueError` edge cases.

## Usage

Install dependencies:

```bash
pip install inflect pytest
```

Run `seasons.py`:

```bash
python3 seasons.py
```

Run tests:

```bash
pytest test_seasons.py
pytest test_jar.py
```
