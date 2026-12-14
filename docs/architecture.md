# From a Python dictionary to a blog post

[Overview](../README.md) · [Main implementation](../research_and_blog_crew/README.md) · [OpenAI implementation](../research_and_blog_crew%20open%20ai/README.md)

Follow the value `AI agents in coding` through the main project. The older Python package follows the same sequence. The V2 files are separate from this execution path.

## 1. What gets assembled

```mermaid
flowchart TD
    P["pyproject.toml"] -->|run_crew| M["main.py"]
    M -->|build| C["ResearchAndBlogCrew"]
    A["agents.yaml"] -->|roles and goals| AG["Agent objects"]
    B["tasks.yaml"] -->|instructions and assignments| TK["Task objects"]
    AG --> K["Sequential crew"]
    TK --> K
    C -->|crew.py| K
    M -->|topic input| S["kickoff"]
    K --> S
    S --> F["blogs/blog.md"]
```

The [entry point](../research_and_blog_crew/pyproject.toml) maps `run_crew` to `research_and_blog_crew.main:run`. In [main.py](../research_and_blog_crew/src/research_and_blog_crew/main.py), the whole launch fits in two lines.

```python
inputs = {"topic": "AI agents in coding"}
ResearchAndBlogCrew().crew().kickoff(inputs=inputs)
```

The key `topic` fills the `{topic}` placeholders in the agent and task text. For example, the role template `Expert report generator on {topic}` becomes `Expert report generator on AI agents in coding`.

## 2. Who does what

The [agent definitions](../research_and_blog_crew/src/research_and_blog_crew/config/agents.yaml) describe expertise and tone. The [task definitions](../research_and_blog_crew/src/research_and_blog_crew/config/tasks.yaml) assign a deliverable to each role.

| Execution order | Task key | Agent key | Requested result |
| --- | --- | --- | --- |
| 1 | `report_task` | `report_generator` | A structured report of about 2,000 words covering facts and future trends |
| 2 | `blog_writing_task` | `blog_writer` | A playful article of about 500 words with a creative heading and simple language |

The `agent` field in each task links the two YAML files. If you rename an agent, update the task assignment, Python method and configuration lookup together.

## 3. How Python connects the pieces

Open [crew.py](../research_and_blog_crew/src/research_and_blog_crew/crew.py) and read from top to bottom.

| Code | Job in this project |
| --- | --- |
| `@CrewBase` | Marks the class that gathers the configuration, agents and tasks. |
| `@agent` | Builds each `Agent` from a named YAML entry. |
| `@task` | Builds each `Task` from its matching configuration. The second one sets the output filename. |
| `@crew` | Assembles the agents and tasks, selects `Process.sequential` and enables verbose logs. |
| `kickoff(inputs=inputs)` | Starts execution for the supplied topic. |

The methods define the report task first because the writer needs its result. Imagine running the writer first. It would receive the topic without the prepared report and could write a different story. There is no explicit `context=[...]` in this code. The workflow relies on the sequential process to carry previous output forward.

## 4. Where the information goes

| Information | Lifetime |
| --- | --- |
| Topic | A Python value supplied for one run. The default is stored in source code. |
| Report | Intermediate task output. There is no configured report file. |
| Article | The writer saves a relative path, `blogs/blog.md`. Run inside the chosen project directory. |
| Previous article | A second run can replace it. Save a copy or compare changes with Git. |

The code does not attach [the example tool](../research_and_blog_crew/src/research_and_blog_crew/tools/custom_tool.py) or register [the preferences file](../research_and_blog_crew/knowledge/user_preference.txt) as a knowledge source. There is no explicit evidence retrieval, fact-checking step or persistent memory in the Python crew.

## 5. Test your understanding

Suppose the article says that AI assistants reduce debugging time by half. Trace that number back through the workflow. A generated report alone cannot establish the claim. A stronger design would keep a source URL next to each finding, give the writer those sources and let a reviewer reject claims with no evidence. [V2](../research_and_blog_crew_v2/README.md) provides profiles for exploring that design.
