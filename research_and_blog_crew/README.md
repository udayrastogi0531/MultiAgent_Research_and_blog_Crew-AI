# Research and Blog Crew

[All versions](../README.md) · [Sample article](blogs/blog.md) · [Python source](src/research_and_blog_crew/)

Start here to run or edit the two-agent workflow. Give it a topic in Python. The first agent prepares a report, then the second turns that report into an article for beginners.

## First run in PowerShell

Use Python 3.10–3.13 and [uv](https://docs.astral.sh/uv/getting-started/installation/). The commands below start in the repository root. Open a fresh terminal if another project’s virtual environment is active.

```powershell
Set-Location .\research_and_blog_crew
uv sync --locked --python 3.11
uv run --locked python -c "from importlib.metadata import version; print(version('crewai'))"
```

The [lockfile](uv.lock) selects CrewAI **1.15.52**. The [project dependencies](pyproject.toml) include the LiteLLM and tools extras. Installing those extras makes integrations available. The two agents here have no search tools attached.

## Choose a provider

Neither [agent definition](src/research_and_blog_crew/config/agents.yaml) sets an explicit model. Pick one setup below. Use a local `.env` in this folder, keep it out of Git and replace the placeholder in your editor. A live run sends prompts to the provider and may incur usage charges.

**OpenAI.** For the default OpenAI setup, add this line to `.env` and keep the existing agent definitions.

```dotenv
OPENAI_API_KEY=replace_with_your_key
```

**Groq.** Put this line in `.env` instead.

```dotenv
GROQ_API_KEY=replace_with_your_key
```

In [agents.yaml](src/research_and_blog_crew/config/agents.yaml), add an `llm` field under **each** existing agent at the same indentation as `role`. Keep each role, goal and backstory. The excerpt uses the model identifier from the V2 profiles. Choose a model your account can access.

```yaml
report_generator:
  llm: "groq/openai/gpt-oss-120b"
  # Keep the existing fields here.

blog_writer:
  llm: "groq/openai/gpt-oss-120b"
  # Keep the existing fields here.
```

A key supplies credentials. The `llm` field selects which provider and model each agent requests. See [CrewAI model configuration](https://docs.crewai.com/en/concepts/llms).

## Generate and inspect the article

The output path is fixed. Copy the current sample outside the project if you want to keep it before running again.

```powershell
uv run --locked --env-file .env run_crew
Get-Item .\blogs\blog.md | Select-Object LastWriteTime, Length
Get-Content .\blogs\blog.md -TotalCount 12 -Encoding utf8
```

A sample already exists, so check the command exit status and modification time. To see what changed, run `git --no-pager diff -- blogs/blog.md`.

## Try one change at a time

| Experiment | Edit | What to check |
| --- | --- | --- |
| Change the subject | In [main.py](src/research_and_blog_crew/main.py), replace `AI agents in coding` with `How a browser remembers a login`. | Does the title and opening reflect the new topic? |
| Change the reader | Adjust `blog_writer.backstory` in [agents.yaml](src/research_and_blog_crew/config/agents.yaml) and the audience in [tasks.yaml](src/research_and_blog_crew/config/tasks.yaml). | Does the vocabulary suit the new reader? |
| Shorten the blog | Change both `description` and `expected_output` for `blog_writing_task`. | Are the main ideas still present? The word count is a target. |
| Keep the report | Set `output_file="blogs/report.md"` on the first task in [crew.py](src/research_and_blog_crew/crew.py). | After the next successful run, compare the two files for missing or invented claims. |

The last experiment requires a code edit. Out of the box, only the article has a configured output path.
