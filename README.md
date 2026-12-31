# madisonroachtfa-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m madisonroachtfa_kit.cli --help
```

```python
from madisonroachtfa_kit.core import MadisonroachtfaTool

tool = MadisonroachtfaTool()
print(tool)
```

## Layout

```
madisonroachtfa_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 madisonroachtfa
