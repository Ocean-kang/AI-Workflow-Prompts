# AI-Workflow-Prompts

[简体中文](./README.md) · **English**

<p align="center">
  <img src="./assets/readme/hero.en.svg" width="100%" alt="Research workflow from inputs through a prompt to results.">
</p>

**Reusable research workflows and prompt templates, designed primarily for ChatGPT on the web.**

Use structured workflows for reading papers, surveying a field, developing research code, and preparing presentations. Each workflow defines the inputs, steps, and expected deliverables.

## Choose a workflow

Open the folder for your task and choose a prompt.

| Task | What it helps you do |
| --- | --- |
| [Paper reading](./paper-reading/) | Skim a paper, read it in depth, or analyze its contribution. |
| [Research process walkthrough](./paper-research-process/) | Trace how a paper connects its research question, design, evidence, and conclusions. |
| [Literature search](./domain-paper-search/) | Find, screen, and organize papers in a research field. |
| [Literature review](./literature-review/) | Synthesize a collection of papers into a critical review. |
| [Research ideation](./research-ideation/) | Generate research ideas or assess an existing idea for novelty and overlap with prior work. |
| [Research code](./code-generation/) | Understand, generate, modify, and debug research code. |
| [Research presentations](./presentation-generation/) | Plan the slides, then use the plan and source materials to create a PPTX file. |
| [General templates](./templates/) | Write or adapt prompts, workflows, and output formats. |

## How to use

1. **Choose a prompt.** Pick a template from the table above.
2. **Provide your materials.** In ChatGPT, attach relevant materials such as paper PDFs, ZIP archives of code, logs, or notes. Attach the Markdown prompt file or paste its contents. For a literature search, you can start with just a topic.
3. **State your goal and get started.** Describe what you want to accomplish and use one of the two modes below.

Most prompts are written in Chinese. If you want the result in English, specify that in your request.

Replace `{PROMPT_FILE}` with the name of the prompt file and `{USER_GOAL}` with your goal. Replace `{REQUIREMENTS}` with any additional requirements or delete that line if it does not apply.

### Direct Mode

Use the direct version when your goal and materials are clear. ChatGPT starts as soon as it has the required inputs, uses the template defaults for optional settings, and asks for clarification only when essential information is missing.

```text
Use the attached or pasted prompt ({PROMPT_FILE}) and run it with the materials I provided.

My goal is {USER_GOAL}.
Additional requirements (optional) — {REQUIREMENTS}
```

### Interactive Mode

Use a `*-interactive.md` template when you want to clarify the goal, focus, or output before work begins. The interactive template contains the full workflow and can be used on its own.

```text
Use the attached or pasted interactive prompt ({PROMPT_FILE}).

My initial goal is {USER_GOAL}.
Review the materials and ask any necessary questions first.
Wait until I explicitly tell you to start before running the workflow.
```

Answer any questions, then reply with `Start` or explicitly tell ChatGPT to proceed.

Review the evidence for key conclusions and note any uncertainty or limits caused by missing materials.

---

[Workflow specification](./SPEC.md) · [Repository maintenance guidelines](./AGENTS.md) · [MIT License](./LICENSE)
