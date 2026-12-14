# Troubleshooting the two Python projects

[Overview](../README.md) · [Main setup](../research_and_blog_crew/README.md) · [OpenAI setup](../research_and_blog_crew%20open%20ai/README.md)

Run these checks from the Python project you chose. The repository root contains both projects, and the V2 directory contains agent definitions only.

## Before spending API credits

```powershell
Get-Location
Test-Path .\pyproject.toml
Test-Path .\uv.lock
Get-ChildItem .\src -Directory
uv sync --locked --python 3.11
uv run --locked python -m compileall -q src
git check-ignore .env
```

Both path checks should print `True`. The source folder should contain the correct package for this variant. A successful quiet compilation prints no errors. Compilation checks Python syntax only. Package installation can download dependencies. Neither step calls a language model.

Run this optional check from the same directory to confirm that the configured entry point actually imports.

```powershell
uv run --locked python -c "import tomllib, pathlib, importlib; p = tomllib.loads(pathlib.Path('pyproject.toml').read_text(encoding='utf-8')); m, f = p['project']['scripts']['run_crew'].split(':'); print(m, callable(getattr(importlib.import_module(m), f)))"
```

This check uses Python 3.11 or newer for `tomllib`. Expect the module name followed by `True`. It imports the function without running the crew.

## Find the failing step

| Symptom | What to check |
| --- | --- |
| PowerShell cannot find `uv` | Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and reopen PowerShell. Check `uv --version`. |
| Missing `pyproject.toml` | Enter one of the two Python folders. Quote the path containing `open ai`. |
| Virtual environment mismatch | Open a fresh terminal or deactivate the other environment. Run the selected project’s sync command again. |
| `ModuleNotFoundError` | Check `src` against `pyproject.toml`. The older package uses `reaseach`, the main one uses `research`. |
| Missing API key or authentication error | Check the local file name is `.env`, including on Windows. Match the provider to both agents. Pass `--env-file .env` before `run_crew`. |
| Groq key exists but another provider is requested | Confirm both YAML entries in the main project specify the intended `llm`. V2’s model field applies only to its own profiles. |
| Model unavailable or rate limited | Check account access, the model identifier and quota. Respect any retry delay. A smaller requested report may reduce token usage. |
| Missing template variable | Match the key in the `inputs` dictionary to every placeholder in both YAML files. |
| No new blog | Check the process exit code and last successful task. Look inside the chosen project’s `blogs` directory. A sample exists even before the first run. |
| No separate report | Only the writing task sets `output_file`. See the [report experiment](../research_and_blog_crew/README.md#try-one-change-at-a-time). |
| The `test` or `train` command fails | Both project files list extra script names. Their current `main.py` files define only `run()`. Use `run_crew` for generation. |

## Check a live result

Run this only after configuring credentials. It can replace the tracked sample.

```powershell
$before = (Get-Item .\blogs\blog.md).LastWriteTimeUtc
uv run --locked --env-file .env run_crew
if ($LASTEXITCODE -ne 0) { throw "Crew run failed. Check the first error above." }
$article = Get-Item .\blogs\blog.md
$article.LastWriteTimeUtc -gt $before
$article.Length
git --no-pager diff --stat -- blogs/blog.md
```

A fresh timestamp and nonzero size are useful signals. Read the draft too. Check the topic, examples and sources before publishing. If you share logs, remove credentials and private prompt content.
