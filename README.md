# Claude Code Study Series

**15 LinkedIn-ready technical articles that explain Anthropic's design paradigms and architecture approach for Claude Code in plain language.**

Each article is a downloadable Word `.doc`, has its own generated cover image, cites its sources, and is organised against the categories of Anthropic's Claude Code documentation. Where the documentation had no suitable category, new categories and sub-categories were created.

Disclaimer: 
1. The course structure is derived from my personal notes and the Anthropic online content I refer to during my work and study. While AI was used to generate the course files, each file was reviewed and updated by me (where necessary) prior to the upload. I am accountable for the content in each of these files and other content in this repo.
2. No AI was used to create the file 'A professional statement of teaching philosophy and research interests.pdf'.  

## Contents

- [Who this is for](#who-this-is-for)
- [Repository layout](#repository-layout)
- [Article catalogue](#article-catalogue)
- [Category map](#category-map)
- [Cover images: extracted content and diagrams](#cover-images-extracted-content-and-diagrams)
- [Source material](#source-material)
- [Where the docs updated the notes](#where-the-docs-updated-the-notes)
- [Limits and caveats](#limits-and-caveats)
- [Publishing tips](#publishing-tips)

## Who this is for

Readers who find Anthropic's suggested design paradigms and architecture for Claude Code hard to follow or relate to. The articles start from a concrete question (for example, *who runs the tool loop?* or *who writes MEMORY.md?*), answer it with an example, and finish with a decision aid.

## Repository layout

```text
.
|-- README.md
|-- 01_...doc  ...  15_...doc               # the 15 articles (Word .doc)
`-- images/                                 # one cover PNG per article (1200 x 627)
```

## Article catalogue

| # | Title | Category | Cover | File |
|---|---|---|---|---|
| 01 | Four Ways to Talk to Claude: Messages API, Python SDK, Agent SDK or Claude Code? | Getting started > Core concepts | [Four Doors Into Claude](images/Four%20Doors%20Into%20Claude.png) | [01_Four_Ways_to_Talk_to_Claude_Messages_API_Python_SDK_Agent_SDK_or_Claud.doc](01_Four_Ways_to_Talk_to_Claude_Messages_API_Python_SDK_Agent_SDK_or_Claud.doc) |
| 02 | Chain of Thought, Prompt Chaining, Workflows, Agents: A Plain-English Decision Guide | Getting started > Core concepts | [Thought, Chains, Workflows, Agents](images/Thought%2C%20Chains%2C%20Workflows%2C%20Agents.png) | [02_Chain_of_Thought_Prompt_Chaining_Workflows_Agents_A_Plain_English_Deci.doc](02_Chain_of_Thought_Prompt_Chaining_Workflows_Agents_A_Plain_English_Deci.doc) |
| 03 | Claude Code Is Not Claude Chat: Where Artifacts, Projects and Research Mode Really Fit | Getting started > Platforms and integrations | [Claude Code is not Claude Chat](images/Claude%20Code%20is%20not%20Claude%20Chat.png) | [03_Claude_Code_Is_Not_Claude_Chat_Where_Artifacts_Projects_and_Research_M.doc](03_Claude_Code_Is_Not_Claude_Chat_Where_Artifacts_Projects_and_Research_M.doc) |
| 04 | Interview First, Plan Second, Code Third: Two Habits That Make Claude Code Safer | Getting started > Use Claude Code | [Interview. Plan. Code](images/Interview.%20Plan.%20Code.png) | [04_Interview_First_Plan_Second_Code_Third_Two_Habits_That_Make_Claude_Cod.doc](04_Interview_First_Plan_Second_Code_Third_Two_Habits_That_Make_Claude_Cod.doc) |
| 05 | Why Claude Code Reads Your CLAUDE.md and Your Python Script Does Not | Getting started > Use Claude Code | [Who Reads Your CLAUDE.md](images/Who%20Reads%20Your%20CLAUDE.md.png) | [05_Why_Claude_Code_Reads_Your_CLAUDE_md_and_Your_Python_Script_Does_Not.doc](05_Why_Claude_Code_Reads_Your_CLAUDE_md_and_Your_Python_Script_Does_Not.doc) |
| 06 | CLAUDE.md vs MEMORY.md: Who Writes What, and Where It Lives | Getting started > Use Claude Code | [CLAUDE.md vs MEMORY.md](images/CLAUDE.md%20vs%20MEMORY.md.png) | [06_CLAUDE_md_vs_MEMORY_md_Who_Writes_What_and_Where_It_Lives.doc](06_CLAUDE_md_vs_MEMORY_md_Who_Writes_What_and_Where_It_Lives.doc) |
| 07 | The Slash and the At Sign: Two Tiny Symbols That Steer Claude Code | Getting started > Use Claude Code | [Slash vs At and @](images/Slash%20vs%20At%20and%20%40.png) | [07_The_Slash_and_the_At_Sign_Two_Tiny_Symbols_That_Steer_Claude_Code.doc](07_The_Slash_and_the_At_Sign_Two_Tiny_Symbols_That_Steer_Claude_Code.doc) |
| 08 | Rules, Commands or Skills? Which Markdown File Belongs in Which .claude Folder | Build with Claude Code > Skills | [Rules, Commands or Skills](images/Rules%2C%20Commands%20or%20Skills.png) | [08_Rules_Commands_or_Skills_Which_Markdown_File_Belongs_in_Which_claude_F.doc](08_Rules_Commands_or_Skills_Which_Markdown_File_Belongs_in_Which_claude_F.doc) |
| 09 | Three Kinds of Fork in Claude Code: Parallel Subagents, Skill Forks and Session Forks | Build with Claude Code > Agents and parallel work | [Three Kinds of Fork](images/Three%20Kinds%20of%20Fork.png) | [09_Three_Kinds_of_Fork_in_Claude_Code_Parallel_Subagents_Skill_Forks_and_.doc](09_Three_Kinds_of_Fork_in_Claude_Code_Parallel_Subagents_Skill_Forks_and_.doc) |
| 10 | Hub-and-Spoke Agents: Who Runs the Orchestrator in the SDK, the Agent SDK and Claude Code? | Build with Claude Code > Agents and parallel work | [Hub and Spoke Agents](images/Hub%20and%20Spoke%20Agents.png) | [10_Hub_and_Spoke_Agents_Who_Runs_the_Orchestrator_in_the_SDK_the_Agent_SD.doc](10_Hub_and_Spoke_Agents_Who_Runs_the_Orchestrator_in_the_SDK_the_Agent_SD.doc) |
| 11 | MCP Without the Mystery: Tools, Resources and Prompts, and Who Controls Each | Build with Claude Code > MCP | [MCP Without the Mystery](images/MCP%20Without%20the%20Mystery.png) | [11_MCP_Without_the_Mystery_Tools_Resources_and_Prompts_and_Who_Controls_E.doc](11_MCP_Without_the_Mystery_Tools_Resources_and_Prompts_and_Who_Controls_E.doc) |
| 12 | Few-Shot Examples or JSON Schema? Use Both, and Iterate Like You Mean It | Build with Claude Code > Guides | [Few-Shot or JSON Schema](images/Few-Shot%20or%20JSON%20Schema.png) | [12_Few_Shot_Examples_or_JSON_Schema_Use_Both_and_Iterate_Like_You_Mean_It.doc](12_Few_Shot_Examples_or_JSON_Schema_Use_Both_and_Iterate_Like_You_Mean_It.doc) |
| 13 | Your Prompt Needs a Test Suite: A Practical Walk-Through of Prompt Evaluation | Build with Claude Code > Guides | [Your Prompt Needs a Test Suite](images/Your%20Prompt%20Needs%20a%20Test%20Suite.png) | [13_Your_Prompt_Needs_a_Test_Suite_A_Practical_Walk_Through_of_Prompt_Eval.doc](13_Your_Prompt_Needs_a_Test_Suite_A_Practical_Walk_Through_of_Prompt_Eval.doc) |
| 14 | Chunking, Embeddings and Search: Three Concepts People Confuse in RAG | Build with Claude Code > Guides | [Chunk. Embed. Search](images/Chunk.%20Embed.%20Search.png) | [14_Chunking_Embeddings_and_Search_Three_Concepts_People_Confuse_in_RAG.doc](14_Chunking_Embeddings_and_Search_Three_Concepts_People_Confuse_in_RAG.doc) |
| 15 | Claude on Google Cloud: Servers, System Prompts, Streaming and Prefill Explained | Getting started > Platforms and integrations | [Claude on Google Cloud](images/Claude%20on%20Google%20Cloud.png) | [15_Claude_on_Google_Cloud_Servers_System_Prompts_Streaming_and_Prefill_Ex.doc](15_Claude_on_Google_Cloud_Servers_System_Prompts_Streaming_and_Prefill_Ex.doc) |

### Cover gallery

| | | |
|---|---|---|
| <img src="images/Four%20Doors%20Into%20Claude.png" width="260" alt="Four Doors Into Claude"><br><sub>01. Four Doors Into Claude</sub> | <img src="images/Thought%2C%20Chains%2C%20Workflows%2C%20Agents.png" width="260" alt="Thought, Chains, Workflows, Agents"><br><sub>02. Thought, Chains, Workflows, Agents</sub> | <img src="images/Claude%20Code%20is%20not%20Claude%20Chat.png" width="260" alt="Claude Code is not Claude Chat"><br><sub>03. Claude Code is not Claude Chat</sub> |
| <img src="images/Interview.%20Plan.%20Code.png" width="260" alt="Interview. Plan. Code"><br><sub>04. Interview. Plan. Code</sub> | <img src="images/Who%20Reads%20Your%20CLAUDE.md.png" width="260" alt="Who Reads Your CLAUDE.md"><br><sub>05. Who Reads Your CLAUDE.md</sub> | <img src="images/CLAUDE.md%20vs%20MEMORY.md.png" width="260" alt="CLAUDE.md vs MEMORY.md"><br><sub>06. CLAUDE.md vs MEMORY.md</sub> |
| <img src="images/Slash%20vs%20At%20and%20%40.png" width="260" alt="Slash vs At and @"><br><sub>07. Slash vs At and @</sub> | <img src="images/Rules%2C%20Commands%20or%20Skills.png" width="260" alt="Rules, Commands or Skills"><br><sub>08. Rules, Commands or Skills</sub> | <img src="images/Three%20Kinds%20of%20Fork.png" width="260" alt="Three Kinds of Fork"><br><sub>09. Three Kinds of Fork</sub> |
| <img src="images/Hub%20and%20Spoke%20Agents.png" width="260" alt="Hub and Spoke Agents"><br><sub>10. Hub and Spoke Agents</sub> | <img src="images/MCP%20Without%20the%20Mystery.png" width="260" alt="MCP Without the Mystery"><br><sub>11. MCP Without the Mystery</sub> | <img src="images/Few-Shot%20or%20JSON%20Schema.png" width="260" alt="Few-Shot or JSON Schema"><br><sub>12. Few-Shot or JSON Schema</sub> |
| <img src="images/Your%20Prompt%20Needs%20a%20Test%20Suite.png" width="260" alt="Your Prompt Needs a Test Suite"><br><sub>13. Your Prompt Needs a Test Suite</sub> | <img src="images/Chunk.%20Embed.%20Search.png" width="260" alt="Chunk. Embed. Search"><br><sub>14. Chunk. Embed. Search</sub> | <img src="images/Claude%20on%20Google%20Cloud.png" width="260" alt="Claude on Google Cloud"><br><sub>15. Claude on Google Cloud</sub> |

## Category map

Base taxonomy: the sidebar of the Claude Code documentation (code.claude.com/docs). Items marked **new** were created because the existing sections were ambiguous for the material.

### Getting started > Core concepts

- **01** Four Ways to Talk to Claude: Messages API, Python SDK, Agent SDK or Claude Code? (sub-category: Choosing your entry point (new sub-category))
- **02** Chain of Thought, Prompt Chaining, Workflows, Agents: A Plain-English Decision Guide (sub-category: Agentic patterns (new sub-category))

### Getting started > Platforms and integrations

- **03** Claude Code Is Not Claude Chat: Where Artifacts, Projects and Research Mode Really Fit (sub-category: Surfaces and features (existing))
- **15** Claude on Google Cloud: Servers, System Prompts, Streaming and Prefill Explained (sub-category: Cloud providers and API fundamentals)

### Getting started > Use Claude Code

- **04** Interview First, Plan Second, Code Third: Two Habits That Make Claude Code Safer (sub-category: Planning workflows)
- **05** Why Claude Code Reads Your CLAUDE.md and Your Python Script Does Not (sub-category: Memory and project instructions)
- **06** CLAUDE.md vs MEMORY.md: Who Writes What, and Where It Lives (sub-category: Memory and project instructions)
- **07** The Slash and the At Sign: Two Tiny Symbols That Steer Claude Code (sub-category: Commands and context targeting)

### Build with Claude Code > Skills

- **08** Rules, Commands or Skills? Which Markdown File Belongs in Which .claude Folder (sub-category: Organising instructions (existing))

### Build with Claude Code > Agents and parallel work

- **09** Three Kinds of Fork in Claude Code: Parallel Subagents, Skill Forks and Session Forks (sub-category: Parallel work and context isolation)
- **10** Hub-and-Spoke Agents: Who Runs the Orchestrator in the SDK, the Agent SDK and Claude Code? (sub-category: Orchestration architectures)

### Build with Claude Code > MCP

- **11** MCP Without the Mystery: Tools, Resources and Prompts, and Who Controls Each (sub-category: MCP concepts and implementation)

### Build with Claude Code > Guides

- **12** Few-Shot Examples or JSON Schema? Use Both, and Iterate Like You Mean It (sub-category: Prompting for structured output (new sub-category))
- **13** Your Prompt Needs a Test Suite: A Practical Walk-Through of Prompt Evaluation (sub-category: Prompt evaluation (new sub-category))
- **14** Chunking, Embeddings and Search: Three Concepts People Confuse in RAG (sub-category: Retrieval-Augmented Generation (new category))

New or extended areas: *Choosing your entry point* and *Agentic patterns* (under Core concepts); *Prompting for structured output*, *Prompt evaluation* and *Retrieval-Augmented Generation* (under Guides); *Cloud providers and API fundamentals* (under Platforms and integrations).

## Cover images: extracted content and diagrams

Images load from the repository's [`images/`](images) folder. For each cover: the text printed on it, a description of its diagram, and the same diagram redrawn as a Mermaid flowchart (rendered natively by GitHub). Every cover also carries a category label at top-left and the footer *Claude Code study series | NN/15*.

### 01. Four Ways to Talk to Claude: Messages API, Python SDK, Agent SDK or Claude Code?

![Four Doors Into Claude](images/Four%20Doors%20Into%20Claude.png)

**Extracted text**

- Category label: CORE CONCEPTS
- Headline: Four Doors Into Claude
- Subtitle: API  |  SDK  |  Agent SDK  |  CLI
- Diagram labels: you run the loop -> Anthropic runs it; Messages API; Python SDK; Agent SDK; Claude Code (highlighted)
- Footer: Claude Code study series | 01/15

**Diagram description:** A rising four-step bar chart from the raw API to Claude Code, with the caption 'you run the loop -> Anthropic runs it'.

**Diagram (redrawn)**

```mermaid
flowchart LR
    A["Messages API<br/>(raw HTTP)"] --> B["Python SDK"] --> C["Agent SDK"] --> D["Claude Code"]
    A -. "you run the loop" .-> B
    C -. "Anthropic runs it" .-> D
```

**Article:** [01_Four_Ways_to_Talk_to_Claude_Messages_API_Python_SDK_Agent_SDK_or_Claud.doc](01_Four_Ways_to_Talk_to_Claude_Messages_API_Python_SDK_Agent_SDK_or_Claud.doc)  
*The names sound alike, but they are four very different architectures. One question sorts them all: who runs the tool loop?*

**Sources cited in this article**

- Self-study notes: ClaudeMessagesAPI vs AnthropicPythonSDK vs ClaudeAgentSDK vs ClaudeCodeCLI.png; client message via claude agent sdk vs anthropic sdk vs anthropic api.png
- Claude Code docs, Agent SDK overview: https://code.claude.com/docs/en/agent-sdk/overview
- Claude Platform docs, Tool use overview: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- Claude Code docs, Use Claude Code features in the SDK: https://code.claude.com/docs/en/agent-sdk/claude-code-features
- Claude Code docs, Quickstart: https://code.claude.com/docs/en/quickstart

**Hashtags:** #ClaudeCode #Anthropic #AIEngineering #AgentSDK #LLM

---

### 02. Chain of Thought, Prompt Chaining, Workflows, Agents: A Plain-English Decision Guide

![Thought, Chains, Workflows, Agents](images/Thought%2C%20Chains%2C%20Workflows%2C%20Agents.png)

**Extracted text**

- Category label: CORE CONCEPTS
- Headline: Thought, Chains, Workflows, Agents
- Subtitle: Who decides the next step?
- Diagram labels: Chain of Thought, 1 call; P1, P2, P3 (prompt chain); Route, Path A, Path B (workflow); Agent, Tool, loop until done
- Footer: Claude Code study series | 02/15

**Diagram description:** Four mini-diagrams: a single Chain of Thought box, a linear P1-P2-P3 chain, a Route box branching to Path A and Path B, and an Agent/Tool loop.

**Diagram (redrawn)**

```mermaid
flowchart LR
    subgraph COT["Chain of Thought: 1 call"]
        T["Chain of Thought"]
    end
    subgraph CHAIN["Prompt chain"]
        P1["P1"] --> P2["P2"] --> P3["P3"]
    end
    subgraph WF["Workflow"]
        R["Route"] --> PA["Path A"]
        R --> PB["Path B"]
    end
    subgraph AG["Agent: loop until done"]
        AGT(("Agent")) --> TL(("Tool"))
        TL --> AGT
    end
```

**Article:** [02_Chain_of_Thought_Prompt_Chaining_Workflows_Agents_A_Plain_English_Deci.doc](02_Chain_of_Thought_Prompt_Chaining_Workflows_Agents_A_Plain_English_Deci.doc)  
*Four buzzwords, one dial: how much of the control flow do you hand to the model?*

**Sources cited in this article**

- Self-study notes: prompt chaining vs chain of thought vs workflows vs agents in claude.png
- Anthropic Engineering, Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- Claude Code docs, Agents and parallel work overview: https://code.claude.com/docs/en/agents

**Hashtags:** #AIAgents #PromptEngineering #Claude #LLMOps #SoftwareArchitecture

---

### 03. Claude Code Is Not Claude Chat: Where Artifacts, Projects and Research Mode Really Fit

![Claude Code is not Claude Chat](images/Claude%20Code%20is%20not%20Claude%20Chat.png)

**Extracted text**

- Category label: PLATFORMS AND INTEGRATIONS
- Headline: Claude Code is not Claude Chat
- Subtitle: Artifacts, Projects, Research
- Diagram labels: Chat; Projects; Research; Artifacts; > Claude Code / $ claude (highlighted terminal)
- Footer: Claude Code study series | 03/15

**Diagram description:** Four surface boxes (Chat, Projects, Research, Artifacts) with an arrow from Artifacts to a dark terminal box reading '> Claude Code $ claude'.

**Diagram (redrawn)**

```mermaid
flowchart LR
    CH["Chat"]
    PR["Projects"]
    RS["Research"]
    AR["Artifacts"] --> CC["> Claude Code<br/>$ claude"]
```

**Article:** [03_Claude_Code_Is_Not_Claude_Chat_Where_Artifacts_Projects_and_Research_M.doc](03_Claude_Code_Is_Not_Claude_Chat_Where_Artifacts_Projects_and_Research_M.doc)  
*Same company, similar names, different surfaces. A feature-by-feature map so you stop looking for buttons that live somewhere else.*

**Sources cited in this article**

- Claude Code docs, Artifacts: https://code.claude.com/docs/en/artifacts
- Self-study notes: ClaudeCodeCLI_vs_modes.png
- Claude Code docs, Platforms and integrations: https://code.claude.com/docs/en/platforms
- Claude Code docs, Let Claude coordinate ongoing work with Projects: https://code.claude.com/docs/en/claude-projects

**Hashtags:** #ClaudeCode #Anthropic #DeveloperTools #AIProductivity

---

### 04. Interview First, Plan Second, Code Third: Two Habits That Make Claude Code Safer

![Interview. Plan. Code](images/Interview.%20Plan.%20Code.png)

**Extracted text**

- Category label: USE CLAUDE CODE
- Headline: Interview. Plan. Code.
- Subtitle: Safer sessions in three moves
- Diagram labels: ?  Interview; [ ]  Plan; </>  Code (highlighted); ask first - read only - then write
- Footer: Claude Code study series | 04/15

**Diagram description:** Three circles joined by arrows: Interview, Plan, Code, with a caption underneath.

**Diagram (redrawn)**

```mermaid
flowchart LR
    I(("?<br/>Interview")) --> P(("[ ]<br/>Plan")) --> C(("&lt;/&gt;<br/>Code"))
    N["ask first - read only - then write"] -.- P
```

**Article:** [04_Interview_First_Plan_Second_Code_Third_Two_Habits_That_Make_Claude_Cod.doc](04_Interview_First_Plan_Second_Code_Third_Two_Habits_That_Make_Claude_Cod.doc)  
*Most failed AI-coding sessions fail before a single line is written. The fix is a conversation, not a bigger prompt.*

**Sources cited in this article**

- Self-study notes: plan mode vs interview pattern in claude.png
- Claude Code docs, Permission modes: https://code.claude.com/docs/en/permission-modes
- Claude Code docs, Common workflows: https://code.claude.com/docs/en/common-workflows

**Hashtags:** #ClaudeCode #AIAssistedCoding #SoftwareEngineering #PlanMode

---

### 05. Why Claude Code Reads Your CLAUDE.md and Your Python Script Does Not

![Who Reads Your CLAUDE.md](images/Who%20Reads%20Your%20CLAUDE.md.png)

**Extracted text**

- Category label: USE CLAUDE CODE
- Headline: Who Reads Your CLAUDE.md?
- Subtitle: Harness vs raw API
- Diagram labels: ~/.claude/CLAUDE.md; ./CLAUDE.md; ./CLAUDE.local.md; loaded by the harness, not by the model; claude -> /memory -> verify
- Footer: Claude Code study series | 05/15

**Diagram description:** A stack of three CLAUDE.md file boxes, a caption about the harness and a terminal strip showing the verify command.

**Diagram (redrawn)**

```mermaid
flowchart TB
    U["~/.claude/CLAUDE.md"] --> PJ["./CLAUDE.md"] --> L["./CLAUDE.local.md"]
    L --> N["loaded by the harness, not by the model"]
    N --> V["claude -> /memory -> verify"]
```

**Article:** [05_Why_Claude_Code_Reads_Your_CLAUDE_md_and_Your_Python_Script_Does_Not.doc](05_Why_Claude_Code_Reads_Your_CLAUDE_md_and_Your_Python_Script_Does_Not.doc)  
*CLAUDE.md is not a model feature. It is a Claude Code feature. That one sentence explains most of the confusion.*

**Sources cited in this article**

- Self-study notes: claude_md-rules.png (Q&A on CLAUDE.md and the Anthropic SDK)
- Claude Code docs, Use Claude Code features in the SDK: https://code.claude.com/docs/en/agent-sdk/claude-code-features
- Claude Code docs, How Claude remembers your project: https://code.claude.com/docs/en/memory
- Self-study notes: claude_md-rules.png (steps to load CLAUDE.md at start-up)
- Claude Code docs, Extend Claude Code: https://code.claude.com/docs/en/features-overview

**Hashtags:** #ClaudeCode #PromptEngineering #AIEngineering #DeveloperExperience

---

### 06. CLAUDE.md vs MEMORY.md: Who Writes What, and Where It Lives

![CLAUDE.md vs MEMORY.md](images/CLAUDE.md%20vs%20MEMORY.md.png)

**Extracted text**

- Category label: USE CLAUDE CODE
- Headline: CLAUDE.md vs MEMORY.md
- Subtitle: You write one. Claude writes the other.
- Diagram labels: CLAUDE.md: You write it / Rules / Every session; MEMORY.md: Claude writes it / Learnings / Index loads; =/=
- Footer: Claude Code study series | 06/15

**Diagram description:** Two side-by-side cards, one per file, separated by a 'not equal' marker.

**Diagram (redrawn)**

```mermaid
flowchart LR
    subgraph A["CLAUDE.md"]
        A1["You write it"] --- A2["Rules"] --- A3["Every session"]
    end
    subgraph B["MEMORY.md"]
        B1["Claude writes it"] --- B2["Learnings"] --- B3["Index loads"]
    end
    A -. "=/=" .- B
```

**Article:** [06_CLAUDE_md_vs_MEMORY_md_Who_Writes_What_and_Where_It_Lives.doc](06_CLAUDE_md_vs_MEMORY_md_Who_Writes_What_and_Where_It_Lives.doc)  
*One file is written by you. The other is written by Claude. Mixing them up is why 'memory' feels unpredictable.*

**Sources cited in this article**

- Claude Code docs, How Claude remembers your project: https://code.claude.com/docs/en/memory
- Self-study notes: memory_mdvsclaude_md.png
- Claude Code docs, Explore the .claude directory: https://code.claude.com/docs/en/claude-directory
- Claude Code docs, VS Code: https://code.claude.com/docs/en/vs-code
- Claude Code docs, Projects: https://code.claude.com/docs/en/claude-projects

**Hashtags:** #ClaudeCode #AIMemory #ContextEngineering #DevProductivity

---

### 07. The Slash and the At Sign: Two Tiny Symbols That Steer Claude Code

![Slash vs At and @](images/Slash%20vs%20At%20and%20%40.png)

**Extracted text**

- Category label: USE CLAUDE CODE
- Headline: Slash vs At: /  and  @
- Subtitle: Commands do. Mentions attach.
- Diagram labels: /  run a command; @  attach context
- Footer: Claude Code study series | 07/15

**Diagram description:** Two giant symbols, a slash and an at sign, each with a one-line caption.

**Diagram (redrawn)**

```mermaid
flowchart LR
    S["/"] --> S1["run a command"]
    AT["@"] --> A1["attach context"]
```

**Article:** [07_The_Slash_and_the_At_Sign_Two_Tiny_Symbols_That_Steer_Claude_Code.doc](07_The_Slash_and_the_At_Sign_Two_Tiny_Symbols_That_Steer_Claude_Code.doc)  
*'/' says do something. '@' says look at this. Add rules, instructions and skills and you have the whole input vocabulary.*

**Sources cited in this article**

- Claude Code docs, Commands: https://code.claude.com/docs/en/commands
- Claude Code docs, Extend Claude with skills: https://code.claude.com/docs/en/skills
- Claude Code docs, Common workflows (file references): https://code.claude.com/docs/en/common-workflows
- Claude Code docs, VS Code: https://code.claude.com/docs/en/vs-code
- Claude Code docs, Connect Claude Code to tools via MCP: https://code.claude.com/docs/en/mcp
- Self-study notes: slash vs mentions.png

**Hashtags:** #ClaudeCode #DeveloperTools #PromptEngineering #AIWorkflow

---

### 08. Rules, Commands or Skills? Which Markdown File Belongs in Which .claude Folder

![Rules, Commands or Skills](images/Rules%2C%20Commands%20or%20Skills.png)

**Extracted text**

- Category label: SKILLS
- Headline: Rules, Commands or Skills?
- Subtitle: Which .claude folder, and why
- Diagram labels: rules/  always or path-scoped; commands/  type a name; skills/  loads on demand
- Footer: Claude Code study series | 08/15

**Diagram description:** Three folder icons labelled rules/, commands/ and skills/ with short descriptions.

**Diagram (redrawn)**

```mermaid
flowchart TB
    R["rules/<br/>always or path-scoped"]
    C["commands/<br/>type a name"]
    S["skills/<br/>loads on demand"]
```

**Article:** [08_Rules_Commands_or_Skills_Which_Markdown_File_Belongs_in_Which_claude_F.doc](08_Rules_Commands_or_Skills_Which_Markdown_File_Belongs_in_Which_claude_F.doc)  
*Three folders, three loading behaviours, one habit that keeps your context window lean.*

**Sources cited in this article**

- Claude Code docs, How Claude remembers your project (rules): https://code.claude.com/docs/en/memory
- Claude Code docs, Extend Claude with skills: https://code.claude.com/docs/en/skills
- Self-study notes: contents of claude_commands_ folder.png; claude_md-rules.png
- Claude Code docs, Explore the .claude directory: https://code.claude.com/docs/en/claude-directory
- Self-study notes: prompt chaining vs structured instructions in claude.md file vs instructions in skills.md .png
- Self-study notes: agentmd_skillmd.png; Claude Code docs, Subagents: https://code.claude.com/docs/en/sub-agents

**Hashtags:** #ClaudeCode #AgentSkills #ContextEngineering #DevEx

---

### 09. Three Kinds of Fork in Claude Code: Parallel Subagents, Skill Forks and Session Forks

![Three Kinds of Fork](images/Three%20Kinds%20of%20Fork.png)

**Extracted text**

- Category label: AGENTS AND PARALLEL WORK
- Headline: Three Kinds of Fork
- Subtitle: Subagents | Skill forks | Session forks
- Diagram labels: subagents; skill fork (highlighted); session fork; one baseline
- Footer: Claude Code study series | 09/15

**Diagram description:** A Y-shaped branching diagram from one baseline node to three fork nodes.

**Diagram (redrawn)**

```mermaid
flowchart BT
    BASE(("one baseline")) --> SUB(("subagents"))
    BASE --> SKILL(("skill fork"))
    BASE --> SESS(("session fork"))
```

**Article:** [09_Three_Kinds_of_Fork_in_Claude_Code_Parallel_Subagents_Skill_Forks_and_.doc](09_Three_Kinds_of_Fork_in_Claude_Code_Parallel_Subagents_Skill_Forks_and_.doc)  
*'Fork' means three different things in Claude Code. Each answers a different question: who shares context, who controls the run, and where do results go?*

**Sources cited in this article**

- Claude Code docs, Create custom subagents: https://code.claude.com/docs/en/sub-agents
- Self-study notes: Spawning parallel subagents via multiple Task calls in a single.png; context-fork vs session-fork.png
- Claude Code docs, Subagents in the SDK: https://code.claude.com/docs/en/agent-sdk/subagents
- Claude Code docs, Extend Claude with skills: https://code.claude.com/docs/en/skills
- Claude Code docs, Manage sessions: https://code.claude.com/docs/en/sessions
- Claude Code docs, Projects: https://code.claude.com/docs/en/claude-projects

**Hashtags:** #ClaudeCode #AIAgents #Subagents #ParallelComputing

---

### 10. Hub-and-Spoke Agents: Who Runs the Orchestrator in the SDK, the Agent SDK and Claude Code?

![Hub and Spoke Agents](images/Hub%20and%20Spoke%20Agents.png)

**Extracted text**

- Category label: AGENTS AND PARALLEL WORK
- Headline: Hub and Spoke Agents
- Subtitle: Orchestrators across the SDKs
- Diagram labels: Hub (highlighted); Search, Review, Test, Docs, SQL, Deploy
- Footer: Claude Code study series | 10/15

**Diagram description:** A hub node with six spokes pointing to worker nodes.

**Diagram (redrawn)**

```mermaid
flowchart LR
    HUB(("Hub")) --> S1(("Search"))
    HUB --> S2(("Review"))
    HUB --> S3(("Test"))
    HUB --> S4(("Docs"))
    HUB --> S5(("SQL"))
    HUB --> S6(("Deploy"))
```

**Article:** [10_Hub_and_Spoke_Agents_Who_Runs_the_Orchestrator_in_the_SDK_the_Agent_SD.doc](10_Hub_and_Spoke_Agents_Who_Runs_the_Orchestrator_in_the_SDK_the_Agent_SD.doc)  
*Every multi-agent design has a hub that coordinates and spokes that specialise. The real question is how much of the hub you must build yourself.*

**Sources cited in this article**

- Self-study notes: HubandSpoke-differentways.png
- Claude Code docs, Subagents in the SDK: https://code.claude.com/docs/en/agent-sdk/subagents
- Claude Code docs, Use Claude Code features in the SDK: https://code.claude.com/docs/en/agent-sdk/claude-code-features
- Claude Code docs, Create custom subagents: https://code.claude.com/docs/en/sub-agents
- Claude Code docs, Agent SDK overview: https://code.claude.com/docs/en/agent-sdk/overview
- Claude Code docs, Agents and parallel work: https://code.claude.com/docs/en/agents

**Hashtags:** #AIAgents #MultiAgent #ClaudeAgentSDK #SoftwareArchitecture

---

### 11. MCP Without the Mystery: Tools, Resources and Prompts, and Who Controls Each

![MCP Without the Mystery](images/MCP%20Without%20the%20Mystery.png)

**Extracted text**

- Category label: MCP
- Headline: MCP Without the Mystery
- Subtitle: Tools | Resources | Prompts
- Diagram labels: Claude Code; MCP Server (highlighted); GitHub / Jira...; Tools: model; Resources: app; Prompts: user
- Footer: Claude Code study series | 11/15

**Diagram description:** Claude Code connected to an MCP server connected to external services, with three primitive labels (Tools, Resources, Prompts) and who controls each.

**Diagram (redrawn)**

```mermaid
flowchart LR
    CC["Claude Code"] --> MS["MCP Server"] --> EXT["GitHub / Jira ..."]
    MS --- T["Tools: model"]
    MS --- RS["Resources: app"]
    MS --- PM["Prompts: user"]
```

**Article:** [11_MCP_Without_the_Mystery_Tools_Resources_and_Prompts_and_Who_Controls_E.doc](11_MCP_Without_the_Mystery_Tools_Resources_and_Prompts_and_Who_Controls_E.doc)  
*MCP is not 'just tool use'. The difference is who does the work, and the three server primitives tell you the rest.*

**Sources cited in this article**

- Self-study notes: MCP01.png; MCP02.png; ClaudeonGCP03.png (MCP vs tool use)
- Claude Code docs, Connect Claude Code to tools via MCP: https://code.claude.com/docs/en/mcp

**Hashtags:** #MCP #ModelContextProtocol #ClaudeCode #AIIntegration

---

### 12. Few-Shot Examples or JSON Schema? Use Both, and Iterate Like You Mean It

![Few-Shot or JSON Schema](images/Few-Shot%20or%20JSON%20Schema.png)

**Extracted text**

- Category label: GUIDES
- Headline: Few-Shot or JSON Schema?
- Subtitle: Use both, then iterate
- Diagram labels: JSON schema box: severity High, module checkout, summary ...; Example 1; Example 2; Example 3 (highlighted); few-shot
- Footer: Claude Code study series | 12/15

**Diagram description:** A dark JSON snippet card beside three stacked example cards.

**Diagram (redrawn)**

```mermaid
flowchart LR
    subgraph SCH["JSON schema"]
        J["{ severity: High,<br/>module: checkout,<br/>summary: ... }"]
    end
    subgraph FS["few-shot"]
        E1["Example 1"] --- E2["Example 2"] --- E3["Example 3"]
    end
```

**Article:** [12_Few_Shot_Examples_or_JSON_Schema_Use_Both_and_Iterate_Like_You_Mean_It.doc](12_Few_Shot_Examples_or_JSON_Schema_Use_Both_and_Iterate_Like_You_Mean_It.doc)  
*Examples teach Claude what you mean. Schemas guarantee what you get. And a weak first draft is just a diagnostic waiting to be read.*

**Sources cited in this article**

- Claude Platform docs, Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Self-study notes: FewShots-contracts.png
- Claude Platform docs, Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Self-study notes: Iterating Prompts to Improve Output.png

**Hashtags:** #PromptEngineering #StructuredOutput #Claude #LLM

---

### 13. Your Prompt Needs a Test Suite: A Practical Walk-Through of Prompt Evaluation

![Your Prompt Needs a Test Suite](images/Your%20Prompt%20Needs%20a%20Test%20Suite.png)

**Extracted text**

- Category label: GUIDES
- Headline: Your Prompt Needs a Test Suite
- Subtitle: Datasets, graders, scores
- Diagram labels: Case 1: 9; Case 2: 6 (highlighted bar); Case 3: 7; average score 7.3
- Footer: Claude Code study series | 13/15

**Diagram description:** Three horizontal score bars (9, 6, 7) and a circle with the average, 7.3.

**Diagram (redrawn)**

```mermaid
flowchart LR
    C1["Case 1: 9"] --> AVG(("7.3<br/>average score"))
    C2["Case 2: 6"] --> AVG
    C3["Case 3: 7"] --> AVG
```

**Article:** [13_Your_Prompt_Needs_a_Test_Suite_A_Practical_Walk_Through_of_Prompt_Eval.doc](13_Your_Prompt_Needs_a_Test_Suite_A_Practical_Walk_Through_of_Prompt_Eval.doc)  
*If you cannot score a prompt, you cannot improve it. Here is a five-step evaluation loop built from a dataset, a model grader and a code grader.*

**Sources cited in this article**

- Claude Platform docs, Define success criteria and build evaluations: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
- Self-study notes: ClaudeonGCP02.png
- Self-study notes: CLaudeonGCP.png (evaluation workflow, graders, combining scores)
- Claude Platform docs, Prompting best practices (prefilling): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Self-study notes: ClaudeonGCP02.png (direct instructions, XML tags, providing examples)

**Hashtags:** #PromptEngineering #LLMEvaluation #Claude #AIQuality

---

### 14. Chunking, Embeddings and Search: Three Concepts People Confuse in RAG

![Chunk. Embed. Search](images/Chunk.%20Embed.%20Search.png)

**Extracted text**

- Category label: GUIDES
- Headline: Chunk. Embed. Search.
- Subtitle: Three RAG ideas, untangled
- Diagram labels: Doc; chunk 1 to chunk 4; Vector index; BM25 index; Merge (RRF) (highlighted)
- Footer: Claude Code study series | 14/15

**Diagram description:** A document splitting into four chunks, feeding a vector index and a BM25 index, merged by RRF.

**Diagram (redrawn)**

```mermaid
flowchart LR
    D["Doc"] --> K1["chunk 1"] & K2["chunk 2"] & K3["chunk 3"] & K4["chunk 4"]
    K1 & K2 & K3 & K4 --> V["Vector index"]
    K1 & K2 & K3 & K4 --> B["BM25 index"]
    V --> M["Merge (RRF)"]
    B --> M
```

**Article:** [14_Chunking_Embeddings_and_Search_Three_Concepts_People_Confuse_in_RAG.doc](14_Chunking_Embeddings_and_Search_Three_Concepts_People_Confuse_in_RAG.doc)  
*Chunking is how you slice. Tokenization is how the model reads. Search is how you find. Get the order wrong and retrieval quality quietly collapses.*

**Sources cited in this article**

- Self-study notes: TextChunkingTextEmbeddingsTextSearch.png; textchunkingstragtegies01.png
- Self-study notes: bm25lexicalsearch.png
- Anthropic, Introducing Contextual Retrieval: https://www.anthropic.com/news/contextual-retrieval

**Hashtags:** #RAG #Embeddings #InformationRetrieval #BM25 #AIEngineering

---

### 15. Claude on Google Cloud: Servers, System Prompts, Streaming and Prefill Explained

![Claude on Google Cloud](images/Claude%20on%20Google%20Cloud.png)

**Extracted text**

- Category label: PLATFORMS AND INTEGRATIONS
- Headline: Claude on Google Cloud
- Subtitle: Servers, streams and prefill
- Diagram labels: cloud; Your server (highlighted); Claude; App; streaming events (dashed bar)
- Footer: Claude Code study series | 15/15

**Diagram description:** A cloud above a Your server - Claude - App pipeline, with a dashed bar for streaming events.

**Diagram (redrawn)**

```mermaid
flowchart LR
    SV["Your server"] --> CL["Claude"] --> AP["App"]
    CL -. "streaming events" .-> AP
```

**Article:** [15_Claude_on_Google_Cloud_Servers_System_Prompts_Streaming_and_Prefill_Ex.doc](15_Claude_on_Google_Cloud_Servers_System_Prompts_Streaming_and_Prefill_Ex.doc)  
*Never call Claude straight from client code. Then learn the five API ideas that shape everything your server does next.*

**Sources cited in this article**

- Self-study notes: CLaudeonGCP.png
- Claude Platform docs, Streaming Messages: https://platform.claude.com/docs/en/build-with-claude/streaming
- Claude Platform docs, Prompting best practices (prefilling): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Claude Code docs, Claude Code on Google Cloud's Agent Platform (formerly Vertex AI): https://code.claude.com/docs/en/google-vertex-ai
- Claude Code docs, Artifacts: https://code.claude.com/docs/en/artifacts

**Hashtags:** #GoogleCloud #VertexAI #Claude #LLMEngineering #Streaming

---

## Source material

- Self-study PNG captures and notebooks from the author's local `selfstudy` folder (18 PNG files).
- Claude Code documentation: https://code.claude.com/docs/en/overview and its sub-sections.
- Claude Platform documentation: https://platform.claude.com/docs (prompting, structured outputs, streaming, tool use, evaluation).
- Anthropic Engineering, *Building effective agents*: https://www.anthropic.com/engineering/building-effective-agents
- Anthropic, *Introducing Contextual Retrieval*: https://www.anthropic.com/news/contextual-retrieval

## Where the docs updated the notes

- **Shift+Tab and plan mode (04):** a cycle through permission modes, not a two-state toggle.
- **Projects (03):** Claude Code now has its own Projects feature (public beta) with a coordinator and worker threads.
- **Agent SDK settings (05):** omitting `settingSources` loads user, project and local settings; the notes recorded an opt-in.
- **Task tool name (09):** the docs call it `Agent`, with `Task` as an alias.
- **Commands versus skills (07, 08):** command files still work; the docs say custom commands have merged into skills.
- **Prefilling (13, 15):** unsupported on the last assistant turn for Claude 4.6 models per the prompting guide.
- **JSON schema keywords (12):** structured outputs do not support `minLength` or `maxLength`.

## Limits and caveats

- The Skilljar course page returned HTTP 403 to automated access; none of its content was used or cited.
- Some long documentation pages were returned only partly verbatim; articles use only facts clearly stated.
- Several source PNGs are very large collages; small print that was not legible was not used.
- Temperature and stop-sequence points (article 15) come from the author's notes, not from documentation text that was read.
- Product behaviour changes quickly. Check the linked documentation before relying on a detail.
- Cover images are original illustrations created for this series.

## Publishing tips

- Open a `.doc` in Word, copy the whole page, and paste into LinkedIn's article editor; upload the matching cover from `images/` as the article cover.
- Headings, bullets and tables are standard Word styles. Check table rendering after pasting.
- Each article ends with a Sources list and hashtags ready to post.
