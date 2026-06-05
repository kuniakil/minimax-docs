> ## Documentation Index
> Fetch the complete documentation index at: https://platform.minimax.io/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# M-series Usage Tips

> Prompt patterns for using MiniMax Token Plan models effectively in coding, tool-use, agentic, and long-context workflows.

These patterns help you write stronger prompts for MiniMax Token Plan models. Each subsection pairs a weak prompt with a stronger one and explains why the stronger version is easier for the model to follow.

Token Plan models are currently language-only, so handle images, audio, and video with another tool before passing context to the prompt.

<Tip>Jump to the topic you need — **General principles** for everyday quality, **Tool use** for agentic workflows, **Long context** for large source packages.</Tip>

## General principles

### Be clear and direct

The model responds best when the task, constraints, and desired output are explicit. Tell it what to build, what to prioritize, and what a good answer should look like.

**Golden rule:** Show your prompt to a colleague who has no context on the task. If they would be confused, the model will be too.

<section title="Example: Building a dashboard">
  **Less effective:**

  ```text theme={null}
  Create a visualization website
  ```

  **More effective:**

  ```text theme={null}
  Create an enterprise-grade data visualization website.

  Requirements:
  - Include charts, filters, drill-down views, and export actions.
  - Prioritize fast scanning for business analysts.
  - Use a polished dashboard layout instead of a marketing landing page.
  - Return the implementation plan before writing code.
  ```
</section>

### Add context to improve performance

When you explain why a constraint matters, the model can choose better tradeoffs. Context is especially valuable for formatting, safety, accessibility, and workflow constraints.

<section title="Example: Formatting for text-to-speech">
  **Less effective:**

  ```text theme={null}
  Do not use document symbols
  ```

  **More effective:**

  ```text theme={null}
  Your response will be read aloud by a text-to-speech model. Use plain text only, avoid document symbols, and keep sentences short enough to sound natural when spoken.
  ```
</section>

<Tip>Add intent whenever the model could satisfy the literal instruction in a way that misses the real use case.</Tip>

### Use examples effectively

A few well-crafted examples (few-shot or multishot prompting) usually beat abstract style instructions. When adding examples, make them:

* **Relevant:** mirror your actual use case.
* **Diverse:** cover edge cases and at least one ambiguous input.
* **Concrete:** show the exact output style, not just the topic.

<section title="Example: Product description style">
  **Less effective:**

  ```text theme={null}
  Write an engaging product description for a smart thermos.
  ```

  **More effective:**

  ```text theme={null}
  Write a product description for a smart thermos.

  Good example:
  This desk lamp uses full-spectrum LED technology that simulates natural morning light to gently wake you up. It features 6 brightness levels for reading, working, and resting.

  Avoid this kind of vague description:
  This desk lamp is great, the light is comfortable, and the design is nice.

  Now write the smart thermos description in the same concrete, benefit-led style.
  ```
</section>

For classification, structured extraction, or edge-case handling, give 3 to 5 diverse examples instead of one.

<section title="Example: Ticket classification">
  **Less effective:**

  ```text theme={null}
  Classify each ticket as bug, feature request, or question.
  ```

  **More effective:**

  ```text theme={null}
  Classify each ticket as bug, feature request, or question.

  Examples:
  - "App crashes when I open settings" → bug
  - "Add dark mode to the export panel" → feature request
  - "How do I export to PDF?" → question
  - "Crashes after requesting a new export option" → bug (the crash is the report; the feature mention is context)
  - "Is this expected behavior?" with no other detail → question (do not classify as bug without confirmation)
  ```
</section>

<Tip>Include 3–5 diverse examples for hard pattern-matching tasks. Repeating similar examples wastes tokens without teaching the model anything new.</Tip>

### Use prompt templates

For repeated tasks, turn the prompt into a reusable template with named variables. This makes it easier to test across many inputs, compare versions, and keep behavior stable.

<section title="Example: Customer support reply">
  **Less effective:**

  ```text theme={null}
  Reply to this customer complaint politely.
  ```

  **More effective:**

  ```text theme={null}
  You are a support specialist for [product name].

  Customer message:
  [customer message]

  Known facts you can use:
  [known facts]

  Write a reply that:
  - Acknowledges the customer's issue in the first sentence.
  - Explains the next step using only the known facts above.
  - Does not promise compensation, refunds, or timelines unless they appear in the known facts.
  - Ends with one clear action for the customer.
  ```
</section>

Variables make the task, inputs, and guardrails visible, which helps when you debug regressions in production prompts.

### Match the output language

When the input mixes languages or you need a specific output language, say so explicitly — for example, "Reply in Chinese even if the source is in English." Without this, the model tends to follow the dominant input language.

## Output and formatting

### Structure prompts with clear sections

When your prompt mixes instructions, source material, examples, constraints, and output requirements, label each section so the model can tell them apart. Bold headers or labels with a trailing colon work better than running text.

<section title="Example: Reviewing a launch plan">
  **Less effective:**

  ```text theme={null}
  Review this launch plan and tell me what to improve. Keep it practical. The audience is the sales team. We care about enterprise customers and partner motions. Also make a table.

  [long launch plan]
  ```

  **More effective:**

  ```text theme={null}
  Task: review the launch plan and identify the highest-impact improvements.

  Context: the audience is the sales team. Prioritize enterprise customers and partner motions.

  Source:
  [long launch plan]

  Output format:
  Return a table with columns: Area, Issue, Recommendation, Priority.
  Keep each recommendation actionable and under 40 words.
  ```
</section>

Use short, descriptive labels — Task, Context, Source, Constraints, Output format. A bold header or trailing colon is enough to mark each section. Keep the structure flat; deep nesting hurts readability.

### Set role, format, and length

Role instructions work best when they define expertise, scope, and decision criteria. Output instructions work best when they specify sections, fields, and length limits that are easy to verify.

<section title="Example: Backend code review">
  **Less effective:**

  ```text theme={null}
  You are a senior engineer. Review this code and be concise.
  ```

  **More effective:**

  ```text theme={null}
  You are a senior backend reviewer focused on correctness, reliability, and maintainability.

  Diff to review:
  [diff]

  Return exactly these sections:
  1. Summary — 3 bullets maximum
  2. Blocking issues — table with File, Risk, Recommendation
  3. Non-blocking suggestions — 5 bullets maximum

  Do not rewrite the entire file. Only suggest changes directly related to this diff.
  ```
</section>

Prefer concrete output contracts — section names, table columns, bullet limits, scope boundaries. Avoid vague asks like "be detailed" or "make it short" when the output must fit a downstream workflow.

## Long context

Token Plan models support long context windows for both input and output. Long context works best when source material is clearly delimited, indexed, and followed by a specific task.

### Place the task after the source

For long inputs, write your question or task **after** the source documents, not before. The model is more likely to keep the task in focus when it is closest to its own response.

<Tip>Of all long-context techniques, placing the task at the end of the prompt has the largest single impact on answer quality.</Tip>

### Index and delimit source material

<section title="Example: Multi-document executive brief">
  **Less effective:**

  ```text theme={null}
  Read all of this and summarize the important parts.

  [very long notes, specs, meeting transcripts, and code snippets]
  ```

  **More effective:**

  ```text theme={null}
  Sources (oldest first):

  **launch-plan** — 2026-04-12
  [launch plan]

  **pricing-notes** — 2026-04-18
  [pricing notes]

  **meeting-transcript** — 2026-04-21
  [meeting transcript]

  Task: produce an executive brief for the launch owner. If sources conflict, prefer the newest dated source and call out the conflict.

  Output format:
  - Decision summary — 5 bullets maximum
  - Risks — table with source references
  - Open questions — owner, blocker, next action
  ```
</section>

For very large inputs, ask the model to quote or summarize the relevant parts of each document before answering. Grounding in quotes cuts noise and makes the final answer easier to verify.

## Tool use

Token Plan models support tool calling. Strong tool-use prompts define when tools should be used, when they should not be, and how tool results should be combined into the final answer.

### Tool definitions

Define each tool with a clear name, purpose, inputs, return shape, and failure behavior. The model should understand the tool contract before it decides to call the tool.

<section title="Example: Documentation search tool">
  **Less effective:**

  ```text theme={null}
  Use search when needed.
  ```

  **More effective:**

  ```text theme={null}
  Tool: search_docs

  Purpose: search internal documentation for factual product or policy details.

  Use when:
  - The user asks about current product behavior, limits, pricing, or release notes.
  - You need a source before making a claim that may change over time.

  Do not use when:
  - The user asks only for rewriting, formatting, or brainstorming.
  - The answer is already fully supported by the provided context.

  Arguments:
  - query: concise keyword query
  - product_area: optional product or feature area

  Return: a list of results with title, URL, date, and snippet.

  Failure: if two searches fail, stop retrying and explain what could not be verified.
  ```
</section>

### Parallel tool calls

Tell the model to parallelize independent tool calls. Keep calls sequential only when one result determines the next query or action.

<section title="Example: Cross-source bug check">
  **Less effective:**

  ```text theme={null}
  Check the docs, the issue tracker, and the changelog, then tell me whether this bug is already fixed.
  ```

  **More effective:**

  ```text theme={null}
  Check these independent sources in parallel:
  - documentation search — current expected behavior
  - issue tracker search — matching bug reports
  - changelog search — recent fixes

  After all results return, answer:
  - Is the bug already fixed?
  - Which source supports that conclusion?
  - What should the user do next?
  ```
</section>

<Tip>Use parallel calls for independent read-only lookups. Use sequential calls for workflows like "find the customer, then update that customer's record."</Tip>

### Avoid overeagerness

In agentic workflows, set clear stopping rules. The model should use tools when they materially improve the answer, not just to appear busy.

<section title="Example: Tool-use guardrails">
  **Less effective:**

  ```text theme={null}
  Use any available tools to solve the task.
  ```

  **More effective:**

  ```text theme={null}
  Use tools only when they materially improve the answer.

  Rules:
  - Answer directly when the question is conceptual or based only on provided context.
  - Search before making claims about current prices, releases, incidents, or policies.
  - Ask for confirmation before destructive actions, purchases, messages, or external writes.
  - If a tool fails twice, stop retrying and explain the blocker.
  - Keep tool arguments minimal and specific.
  ```
</section>

## Thinking and reasoning

### Control reasoning depth

Ask for deeper analysis when the task involves planning, debugging, tradeoffs, or long-horizon execution. Ask for a direct answer when the task is extraction, rewriting, or formatting.

<section title="Example: Migration plan analysis">
  **Less effective:**

  ```text theme={null}
  Think step by step for every request, then answer.
  ```

  **More effective:**

  ```text theme={null}
  Use deeper reasoning for this migration plan.

  First analyze:
  - compatibility risks
  - data migration order
  - rollback strategy
  - tests that must pass before release

  Then return only the final plan:
  1. Recommended approach
  2. Key risks and mitigations
  3. Release checklist
  4. Open questions

  Keep the reasoning concise in the final answer. Do not include hidden chain-of-thought or unrelated exploration.
  ```
</section>

For simple requests, be explicit that no deep analysis is needed:

```text theme={null}
Extract the company names from the text below. Return a JSON array only. No explanation.
```

### Reduce hallucinations

For tasks where the model might invent facts — citations, API references, version-specific behavior, customer data — give it explicit permission to refuse and provide reference material it can quote.

<section title="Example: Grounded billing answer">
  **Less effective:**

  ```text theme={null}
  Answer the user's billing question.
  ```

  **More effective:**

  ```text theme={null}
  Answer the user's billing question using only the policies below.

  Policies:
  [billing policy]

  If the answer cannot be supported by these policies, reply:
  "I cannot confirm this from current policy — please ask billing support."

  Quote the exact policy line you relied on at the end of your answer.
  ```
</section>

Three patterns reduce hallucinations:

* **Permission to refuse** — explicitly tell the model what to say when it does not know.
* **Reference grounding** — require the model to quote or cite the source it used.
* **Boundaries before generation** — state the allowed sources, time range, or product version before the task, not after.

## Agentic and long-task workflows

For long-running tasks, give the model a small number of active goals at a time. This helps it maintain state, track decisions, and avoid juggling too many partially related tasks in parallel.

### Single-window state tracking

The model can maintain strong task state inside one long context window. Keep the working plan, current status, and open questions visible in the prompt or project notes.

<Warning>In tools that support context compression (such as Claude Code), keep system prompts concise. The model may terminate tasks early when approaching context capacity thresholds.</Warning>

### Multi-window workflow

When a task naturally breaks into phases, split it across windows.

<Steps>
  <Step title="Phased processing">
    Use the first window to set up the framework, tests, and scripts. Use the next window to iterate through the remaining tasks.
  </Step>

  <Step title="Structured testing">
    Ask the model to create `tests.py` or `tests.json` to track test cases during long iterations.
  </Step>

  <Step title="Initialization scripts">
    Create `init.sh` to start servers and run tests, avoiding repeated setup in new windows.
  </Step>

  <Step title="Restart vs compression">
    Use compression for one continuous task. Start a fresh window for a new task or a major change in direction.
  </Step>

  <Step title="Maximize context usage">
    Ask the model to finish the current part thoroughly before moving on.
  </Step>
</Steps>

Recommended system prompt for long tasks:

```text theme={null}
This is a very lengthy task. Make full use of the available context window. Complete each part thoroughly before continuing, and avoid exhausting tokens before the task is complete.
```

## Evaluate and iterate

Treat important prompts like product configuration. Keep a small evaluation set, compare prompt versions, and record what changed.

<section title="Example: Prompt iteration workflow">
  **Less effective:**

  ```text theme={null}
  Try a few prompt tweaks until the answer looks better.
  ```

  **More effective:**

  ```text theme={null}
  Prompt iteration workflow:
  1. Define success criteria — correctness, format compliance, tool-use accuracy, tone.
  2. Prepare 10–30 representative test cases, including edge cases.
  3. Run the current prompt and the candidate prompt on the same cases.
  4. Compare outputs side by side and record regressions.
  5. Update the prompt only when the candidate improves the target metric without breaking required behavior.
  6. Save a short changelog — what changed, why, and which cases improved.
  ```
</section>

This workflow helps you improve prompts without accidentally optimizing for a single impressive example.
