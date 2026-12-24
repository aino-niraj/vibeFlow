# Workflow map

Vibe turns a conversation into an approved plan, builds the application against AppOps contracts, and gives the user a preview and an export. The plan is the handoff between the research and generation models. The compiler keeps page IDs, queries, actions, and record bindings consistent across the handoff.

## From the first message to an AppOps application

```text
Start or reopen a conversation
├── Read saved conversation → restore its revision, messages, and available previews
└── Send a message or answer
    ├── Greeting or question → respond in chat
    └── Build request → Research and understand
        ├── A decision is open → ask a targeted question → merge the next answer
        └── Requirements ready → user approves drafting
            └── Plan and manifest
                ├── User requests a change → validate and save a new manifest revision
                └── User confirms build and style
                    └── System design
                        ├── Typed entity, action, page, and route contracts
                        ├── Shared visual direction and per-page design guidance
                        └── AppOps design review
                            ├── Failed contract → preserve the plan and surface the blocker
                            └── Passing design → Code and validate the first page
                                └── First preview opens
                                    ├── Generate and check remaining pages in the background
                                    ├── Repair eligible issues and recheck affected pages
                                    └── Compile and review the full AppOps application
                                        ├── Blocking finding → show the appropriate recovery
                                        └── Accepted result
                                            ├── Preview and Export JSON
                                            ├── Sync workspace and artifact references to Now & Next
                                            └── Connected AppOps Designer import and runtime
```

## Model ownership

| Segment | Model | Work |
| --- | --- | --- |
| Research through manifest | Groq GPT-OSS 120B | Interpret build intent when needed, extract updates, ask questions, and produce the product plan and manifest |
| After build confirmation | The conversation's generation model, Luna by default when configured | Propose typed entity details and design guidance, author pages, inspect screenshots, repair eligible presentation issues, and inspect review evidence |
| Across the workflow | Deterministic Vibe code | Merge confirmed decisions, validate the plan, derive supported operations, compile AppOps JSON, persist revisions, and apply validation gates |

GLM remains a selectable generation family where available. The service records the choice on the conversation. Requests that only load state, select a listed style, poll progress, or sync an accepted result do not introduce an additional model call.

## Phase handoffs

| Phase | Input | Durable output |
| --- | --- | --- |
| Research and understand | New message or answer, confirmed requirements, conversation context | Requirement memory, provenance, open decisions, `RESEARCH.md`, `REQUIREMENTS.md` |
| Plan and manifest | Confirmed scope, authored requirements, valid surface and operation contracts | Product model, scoped manifest revision, implementation plan, `PLAN.md`, `MANIFEST.json` |
| System design | Accepted manifest and style, approved entities and actions | ApplicationIR, design guidance, `SYSTEM-DESIGN.md` |
| AppOps design review | Design for the accepted manifest | Executability and product-experience results, review ID and scope in `VALIDATION.md` |
| Coding | Reviewed design, current page, approved sections, fields, and bindings | Validated page presentations, progress checkpoints, compiled AppOps package, `BUILD-SUMMARY.md` |
| AppOps build review | Whole-app compilation, page evidence, and available runtime verification | Build review in `VALIDATION.md` and an accepted revision when delivery gates pass |

`MANIFEST.json` in the phase documents is a planning record. The application export is the native AppOps document with the compiled pages, schemas, supported actions, and bindings. The delivery review records which checks ran for each artifact.

## Where work resumes

| User action | What Vibe uses next |
| --- | --- |
| Reply to a clarification | The current question ID and saved requirement decisions |
| Ask to change a draft plan | The current manifest revision and the authorized change |
| Retry an unfinished build | The matching revision, its current checkpoints, and the unfinished work |
| Reopen a completed build | The accepted product revision and its saved export and evidence |
| Edit a built app | The accepted base revision and the scope of the new request |

Read [Research and manifest](02-research-and-manifest.md) next, or go straight to the [request and prompt reference](05-request-and-prompt-reference.md).
