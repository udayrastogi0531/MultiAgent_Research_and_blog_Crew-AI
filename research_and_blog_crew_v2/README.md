# V2 · Research, writing and editing profiles

[All versions](../README.md) · [Agent definitions](agents/) · [Run the Python crew](../research_and_blog_crew/README.md)

V2 contains three JSONC profiles. They describe who could perform each job. This directory has no checked-in task definitions, crew entry point or output path. Use it to study agent design. Choose the Python crew for an end-to-end run.

## Read a profile

JSONC allows comments. Lines beginning with `//` in these files show examples or optional settings. The active `llm` value in all three is `groq/openai/gpt-oss-120b`. All three set `verbose` and `allow_delegation` to `false`.

| Profile | Goal | Active tools |
| --- | --- | --- |
| [Senior Research Analyst](agents/senior_research_analyst.jsonc) | Collect and structure findings on `{topic}`. The profile also sets `planning` to `true`. | `SerperDevTool`, `ScrapeWebsiteTool` |
| [Professional Blog Content Writer](agents/professional_blog_content_writ.jsonc) | Develop a clear article with examples and a search-friendly structure. | Empty list |
| [Senior Content Editor and SEO Specialist](agents/senior_content_editor_and_seo_.jsonc) | Review accuracy, phrasing, structure and readability. | Empty list |

## Proposed handoff

This diagram describes a possible implementation. The profiles alone do not execute these steps.

```mermaid
flowchart TD
    T["Topic"] --> R["Research analyst"]
    R --> E["Evidence with source links"]
    E --> W["Writer"]
    W --> D["Draft"]
    D --> C["Editor"]
    E --> C
    C --> Q{"Claims supported?"}
    Q -->|Yes| F["Reviewed article"]
    Q -->|No| R
```

An editor with no search tool needs the evidence as well as the draft. For example, if the writer says an agent cuts coding time by 40%, the editor needs the original study and its scope. Without that evidence, remove the figure or flag it for review.

## What a runner would need

1. Load the profiles, supply `{topic}`, initialize the model and configure the research tools with the required credentials.
2. Define ordered tasks and pass a list of claims with their source URLs to the writer and editor.
3. Set a limit on revision attempts. Route unresolved claims to a human reviewer.
4. Save the reviewed Markdown and its sources, then test both a supported claim and an unsupported one.

A tool name in a profile shows intent. A recorded tool call and its result would show what the agent actually retrieved.
