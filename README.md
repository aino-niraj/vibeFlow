# Vibe Builder workflow

Follow a Vibe conversation from the first message to a validated AppOps application export. This guide explains what each request does, which system prompt and model it uses, and what the next phase receives.

## Documentation tree

```text
vibeFlow/
├── README.md
├── 01-workflow.md
├── 02-research-and-manifest.md
├── 03-design-and-generation.md
├── 04-delivery-and-recovery.md
├── 05-request-and-prompt-reference.md
└── 06-walkthrough.md
```

| Chapter | Covers |
| --- | --- |
| [01 · Workflow map](01-workflow.md) | The complete build tree, model split, and phase handoffs |
| [02 · Research and manifest](02-research-and-manifest.md) | Individual chat turns, clarification, readiness, planning, and manifest revision |
| [03 · Design and generation](03-design-and-generation.md) | App style, ApplicationIR, design checks, page authoring, and AppOps compilation |
| [04 · Delivery and recovery](04-delivery-and-recovery.md) | Preview, build status, retry and stop, export, Now & Next, and Designer |
| [05 · Request and prompt reference](05-request-and-prompt-reference.md) | HTTP requests, model purposes, system prompt sources, and conditional calls |
| [06 · Worked example](06-walkthrough.md) | An app built through short messages, with the handoffs and checks at each step |

## Import into a docs platform

Use this README as the parent page and import the numbered Markdown files in order. Keep their filenames for relative links, or map the links to the imported page IDs. Code blocks use Markdown only. The overview includes a plain-text tree that renders without a diagram plugin.

The guide describes the phase-based HTML/CSS build flow. Prompt names identify their source files or native instructions. The routing tables distinguish the standard build from optional paths. Local validation covers conversation, preview, and export, while connected AppOps runtime proof depends on the target environment.
