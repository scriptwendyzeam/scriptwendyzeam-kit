# scriptwendyzeam-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m scriptwendyzeam_kit.cli --help
```

```python
from scriptwendyzeam_kit.core import ScriptwendyzeamTool

tool = ScriptwendyzeamTool()
print(tool)
```

## Layout

```
scriptwendyzeam_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 scriptwendyzeam
