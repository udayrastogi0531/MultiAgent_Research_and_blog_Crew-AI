# OpenAI variant · CrewAI 1.3.0

[All versions](../README.md) · [Sample article](blogs/blog.md) · [Source package](src/reaseach_and_blog_crew/)

Use this version to study the same two tasks with an older dependency set. The [writer](src/reaseach_and_blog_crew/crew.py) saves the finished article to `blogs/blog.md`. The longer report stays in the workflow.

## Run separately

Start in a fresh PowerShell terminal at the repository root with [uv](https://docs.astral.sh/uv/getting-started/installation/) installed. The folder name contains spaces, so keep the quotes.

```powershell
Set-Location ".\research_and_blog_crew open ai"
uv sync --locked --python 3.11
```

Create a local `.env` in this folder and add your own OpenAI key in your editor.

```dotenv
OPENAI_API_KEY=replace_with_your_key
```

Check `git check-ignore .env` before committing local changes. The command should print `.env`. Then run the workflow. Provider usage may incur charges, and an existing sample can be overwritten.

```powershell
uv run --locked --env-file .env run_crew
Get-Content .\blogs\blog.md -Encoding utf8 -TotalCount 10
```

## Why the spelling matters

The package here is **`reaseach_and_blog_crew`**. That spelling is shared by three places. Changing just the folder breaks imports.

| Check | Current value |
| --- | --- |
| [Script mapping](pyproject.toml) | `run_crew` points to `reaseach_and_blog_crew.main:run` |
| [Python import](src/reaseach_and_blog_crew/main.py) | `from reaseach_and_blog_crew.crew import ResearchAndBlogCrew` |
| [Package directory](src/reaseach_and_blog_crew/) | `src/reaseach_and_blog_crew/` |

## Compare two drafts

The [main variant](../research_and_blog_crew/README.md) has a separate environment and a different lockfile. Both versions start with `AI agents in coding` and use the same [roles](src/reaseach_and_blog_crew/config/agents.yaml) and [task prompts](src/reaseach_and_blog_crew/config/tasks.yaml). Neither Python variant pins a model inside those prompts.

Read [Code Buddy Robots](blogs/blog.md) alongside [Coding Playgrounds](../research_and_blog_crew/blogs/blog.md). Which analogy explains an agent’s action most clearly? Which claims need a source? The samples do not record the exact model or generation settings, so they cannot establish which model performs better.
