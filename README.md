# Agent review templates for coding and research

Status: reusable templates, not installed or activated. Coding template prepared 24 October 2026; academic companions added 8 December 2026.

Skills are reusable instructions. The main agent follows them and creates independent reviewer subagents when needed. This repository contains three templates:

| Skill | Purpose | Use with |
| --- | --- | --- |
| [research-workflow](skill/research-workflow/SKILL.md) | Coordinate research, reading, synthesis and writing with reviewed stage outputs | academic-review and any relevant research/writing skills actually available |
| [academic-review](skill/academic-review/SKILL.md) | Check source support, interpretation, methods and scholarly deliverables | Standalone or a research-workflow checkpoint |
| [agent-code-review](skill/agent-code-review/SKILL.md) | Check implementation, requirements and project context | Coding tasks, including research analysis code |

No skill is installed by downloading or cloning this repository. The `skill/` directory is a package folder, not an active skill discovery location. Both default-instruction snippets remain `.txt` files. No active `AGENTS.md`, agent configuration, hook or automation is created by this package.

## Academic research and writing

Choose the stages that fit the task; review each completed stage or substantial section, then the integrated deliverable when required.

| Stage | Output | Review focus |
| --- | --- | --- |
| Search | Source list and search/screening record | Question coverage, source identity and search limits |
| Extraction | Evidence table with inspected source passages | Accurate findings, methods, units and limitations |
| Synthesis | Claim-evidence map and outline | Comparability, contrary evidence and justified inference |
| Draft | Section or report | Citation support, reasoning and calibrated claims |
| Final | Complete deliverable | Current evidence, references, figures, numbers and formatting |

The coordinator chooses from the skills actually available; this package does not include a literature database, paper-access subscription or a dedicated writing/export tool. It can work directly with supplied sources. Review usually uses fresh evidence and argument/method reviewers; a small task can use one combined reviewer. Reviewers inspect frozen artifacts and return findings; the author makes repairs.

One ledger covers both academic skills. The default is an initial review plus at most two repair/review passes per declared checkpoint, with a total cap of three times the declared checkpoint count. Renaming, reopening or nesting calls cannot reset it. A source/claim change invalidates affected downstream reviews. PASS applies only to the stated checkpoint and artifact version; material defects return CHANGES_REQUIRED, while missing critical evidence or independent coverage returns INCOMPLETE.

Sources retain identity, access level and passage locators. An abstract-only or inaccessible source is never silently treated as inspected full text. Research conclusions remain distinct from software correctness and from publication approval.

Useful resources:

- [Stage guide](skill/research-workflow/references/stages.md)
- [Workflow and budget record](skill/research-workflow/assets/workflow-record.md)
- [Source and claim evidence table](skill/research-workflow/assets/evidence-table.md)
- [Academic reviewer prompts](skill/academic-review/references/reviewer-prompts.md)
- [Academic review record](skill/academic-review/assets/review-record.md)
- [Future academic session-default snippet](ACADEMIC-AGENTS-snippet.txt)
- [Academic validation and limits](validation/academic-validation-report.md)

To use the templates in a future session without installing them, download the repository and provide its local path:

> Use the research-workflow skill at [absolute package path]/skill/research-workflow/SKILL.md and its sibling academic-review skill for this research task. Use the relevant available reading and writing skills, keep source evidence traceable, and independently review the agreed stage outputs before treating them as accepted. Follow the bounded shared review budget and disclose incomplete checks. Do not install skills or change persistent settings.

To review an existing report only:

> Use the academic-review skill at [absolute package path]/skill/academic-review/SKILL.md to review this report against my question and supplied sources. Return evidence and method/argument findings tied to the exact candidate. Do not install or activate persistent defaults.

For a future installation, copy/install each entire selected skill folder, including its references, assets and metadata. Research-workflow uses academic-review, so keep both available. Only if persistent defaults are later requested, merge the academic snippet into the appropriate instructions while preserving existing guidance. Installation and cross-agent compatibility must be verified in the target environment. The synthetic validation examples below do not establish those capabilities.

## Coding workflow

The original coding setup turns the supplied diagram's three ideas into an operating procedure: check implementation, check context, and leave consequential decisions with the person responsible. The diagram's company anecdotes and numerical claims are not treated as verified evidence.

## The team

| Role | Responsibility | Deliverable |
| --- | --- | --- |
| Main agent: implementer and coordinator | Establish acceptance criteria, write code, run checks, collect independent reviews, reconcile evidence, make bounded repairs | Versioned candidate and final review record |
| Correctness reviewer | Find concrete bugs, regressions, weak tests, failure cases and interface problems | Findings with locations, triggers and evidence |
| Context reviewer | Compare behavior with the user's request, repository decisions, callers, data contracts and constraints | Requirement coverage, contradictions and missing context |
| Optional specialist | Examine the main additional risk: numerical/scientific validity, security, migration, performance or UI behavior | Focused evidence for that risk |
| Human owner | Resolve material ambiguity, accept explicit tradeoffs and authorize consequential actions when needed | Decision on a concrete result, under the existing authorization policy |

The main agent can write and coordinate. The independent reviewers do not write the implementation they review. Use separate fresh contexts and withhold the author's persuasive explanation and other reviews until initial findings are returned. Different roles reduce duplicated attention; agreement is not proof and shared model blind spots remain possible.

```mermaid
flowchart TD
    A[Requirements and acceptance criteria] --> B[Implement and run relevant checks]
    B --> C[Freeze candidate version]
    C --> D[Correctness review]
    C --> E[Context review]
    C --> F[Specialist when warranted]
    D --> G[Reconcile evidence]
    E --> G
    F --> G
    G --> H{Material findings or evidence gaps?}
    H -->|Fixable within scope and budget| I[Repair and rerun affected checks]
    I --> C
    H -->|None| J[Reviewed result and evidence]
    H -->|Unresolved after budget or needs a decision| K[Concrete unresolved issues]
```

Default budget: initial review plus at most two repair-and-review rounds, three review passes total. Stop early when the criteria are met. Do not restart the counter by renaming the candidate or assigning a new agent.

## Effort per change

| Change | Review arrangement |
| --- | --- |
| Small, local, low-consequence code edit | One fresh reviewer covers correctness and context; direct inspection or existing relevant checks may suffice |
| Normal behavioral change | Two fresh reviewers in parallel: correctness and context |
| Change with substantial scientific, security, data, compatibility or operational consequences | Those two plus a relevant specialist and stronger targeted evidence |

Choose by consequence and uncertainty, not line count. For a large change, review bounded components and then their integration. Respect available concurrency; queue roles rather than silently omit them. An independent reviewer failure means incomplete coverage until replaced or reported.

## What counts as a reviewed result

The exact candidate is identified; the requirements and necessary project context were checked; relevant validation has observed results; no material defect or requirement remains unresolved. Every finding is either fixed and rechecked, disproven with evidence, or explicitly recorded as an accepted/deferred limitation where appropriate. A clean agent review is not a guarantee of correctness or an approval to merge, deploy or publish.

The report distinguishes PASS, CHANGES_REQUIRED and INCOMPLETE. If a required test cannot run or essential context is missing, say INCOMPLETE. If code changes after review, the affected review and checks become stale. See the skill for the precise decision rules.

For numerical research, passing software tests establishes only the tested behavior. Scientific review also considers units, signs, dimensions, missing values, tolerances, independent reference cases, provenance and whether reported outputs actually finished. Physical validity and production completion need their own evidence.

## Files and use

- [Skill entrypoint](skill/agent-code-review/SKILL.md): reusable orchestration procedure.
- [Reviewer prompts](skill/agent-code-review/references/reviewer-prompts.md): fresh-context role instructions.
- [Review record](skill/agent-code-review/assets/review-record.md): a compact packet and results template.
- [Future session-default snippet](AGENTS-snippet.txt): instructions to opt in later.

To try it in one future coding session without installing it, paste this request and provide the absolute path to this package:

> Use the agent-code-review skill at [absolute package path]/skill/agent-code-review/SKILL.md for this coding task. Establish acceptance criteria, implement the requested change, then run independent review and bounded repair before reporting completion. Keep review tied to the final candidate and report any incomplete checks. Do not install the skill or change persistent settings.

For future persistent activation, copy only the `skill/agent-code-review` folder into an appropriate skill location, then merge the snippet into the intended active instructions file without replacing existing guidance. Current official documentation lists project `.agents/skills/` and personal `~/.agents/skills/` locations. Global instructions normally live at `~/.codex/AGENTS.md` (or the configured Codex home); check for overriding files and project instructions. Start a fresh session and verify the skill and instruction sources are loaded. None of those activation steps has been performed here. [Skills](https://learn.chatgpt.com/docs/build-skills), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

This is an instruction-based workflow using available subagent tools. It is not an event hook or a CI merge gate. If mandatory enforcement outside agent behavior is later required, implement a separate CI policy against the exact reviewed revision. Codex supports subagents and custom roles, but instructions asking a reviewer to avoid edits do not create a separate read-only sandbox. [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents).
