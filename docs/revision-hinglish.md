# CrewAI revision in Hinglish

[Project overview](../README.md) · [Code walkthrough](architecture.md) · [Common errors](troubleshooting.md)

**Ek line mein** — Main ek topic deta hoon. Pehla agent us par report banata hai. Doosra agent us report ko beginner-friendly blog mein badalta hai. Final article `blogs/blog.md` mein save hota hai.

## Pehle example samjho

Maan lo topic hai **How does GPS work?** Report mein satellites, signals aur timing ka detail ho sakta hai. Writer ko isi material se chhota article banana hai. Woh shuruaat kar sakta hai, “Phone ko kaise pata chalta hai ki tum kis road par ho?”

Yeh ek practice example hai. Repo mein actual default topic **AI agents in coding** hai. Uska [saved blog](../research_and_blog_crew/blogs/blog.md) padhkar dekho ki writer ne technical idea samjhane ke liye kaunsi analogy use ki.

## Six concepts yaad rakho

| Term | Simple meaning | Is project mein |
| --- | --- | --- |
| Agent | Kaam kaun karega? | `report_generator` aur `blog_writer` |
| Task | Usse banana kya hai? | Pehle detailed report, phir short article |
| LLM | Text kaun generate karta hai? | Agent ke through call hone wala language model |
| Tool | Agent bahar se data kaise la sakta hai? | V2 analyst profile mein search aur scraping tools listed hain |
| Crew | Agents aur tasks ko ek saath kaun organize karta hai? | `ResearchAndBlogCrew().crew()` |
| Process | Kaam kis order mein hoga? | `Process.sequential` |

## Code kis order mein padhu?

1. [main.py](../research_and_blog_crew/src/research_and_blog_crew/main.py) kholo. `inputs` mein topic dekho. `kickoff` se execution start hota hai.
2. [agents.yaml](../research_and_blog_crew/src/research_and_blog_crew/config/agents.yaml) mein `role`, `goal` aur `backstory` dekho. Role agent ka kaam batata hai, goal uska objective aur backstory uska approach.
3. [tasks.yaml](../research_and_blog_crew/src/research_and_blog_crew/config/tasks.yaml) mein har task ka `agent` match karo. `description` kaam samjhata hai aur `expected_output` result ka target batata hai.
4. [crew.py](../research_and_blog_crew/src/research_and_blog_crew/crew.py) mein `@agent`, `@task` aur `@crew` dekho. Yahin task order aur output path milenge.
5. [blog.md](../research_and_blog_crew/blogs/blog.md) padho. Ab reverse socho. Agar language bahut technical hai, pehle writer ka prompt aur task instructions check karo.

## Interview ke liye 30-second answer

> I built a two-agent CrewAI workflow that turns a topic into a blog draft. The first agent produces a detailed report. The second uses that report to write a shorter article for beginners. I kept the roles and task instructions in YAML and used Python to run the tasks in sequence. Only the final Markdown article is saved by default. One limitation is that the Python workflow has no live search tool attached, so I would verify factual claims before publishing.

## Khud ko test karo

<details>
<summary>1. Agar dono agents parallel chale toh kya problem hogi?</summary>

Writer ko report ready hone se pehle kaam mil sakta hai. Is workflow mein second task ko first task ka output chahiye. Isi dependency ki wajah se sequential process fit hota hai.

</details>

<details>
<summary>2. Report generate hui, lekin report.md kahan hai?</summary>

Pehle task ke paas file path nahi hai. Report intermediate context ban jaati hai. Agar alag file chahiye toh pehle task mein bhi `output_file` set karo.

</details>

<details>
<summary>3. Kya yeh RAG project hai?</summary>

Python crew mein retrieval step, vector index ya retrieved documents ka setup nahi dikhta. Sirf `knowledge/` folder hone se RAG implement nahi hota.

</details>

<details>
<summary>4. Kya V2 ke search tools Python agents bhi use karenge?</summary>

Dono Python crews apni YAML files load karti hain. V2 ka JSONC profile unse connected nahi hai. Search ke liye tool ko running agent ke saath configure karna padega.

</details>

<details>
<summary>5. Agar 500 ki jagah 800 words aa gaye toh kya check karoge?</summary>

Pehle `description` aur `expected_output` check karunga. Dono prompt instructions hain. Strict limit ke liye output ka word count validate karna aur zarurat par bounded rewrite karwana padega.

</details>

<details>
<summary>6. Article mein koi latest statistic aaye toh verify kaise karoge?</summary>

Original source kholo. Date, sample size aur claim ka context check karo. Agar evidence nahi milta toh number hatao ya review ke liye flag karo. Do agents ka agree karna independent verification nahi hai.

</details>

## Five-minute practice

Topic ko `How does GPS work?` se replace karo. Run se pehle predict karo ki kaunsi file change hogi. Model call ke bina practice karni ho toh [saved draft](../research_and_blog_crew/blogs/blog.md) mein ek claim, ek analogy aur ek sentence identify karo jise tum aur simple likh sakte ho.
