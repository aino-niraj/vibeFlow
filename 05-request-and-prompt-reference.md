# Request and prompt reference

This chapter separates Builder requests from the model calls inside them. A chat turn can perform several model calls, or resolve entirely from saved state and deterministic rules. Build requests may enqueue work whose model calls run later in a background worker.

## System prompt assembly

The phase-based calls use `phase_system_prompt()` in `app/services/phase_prompts.py`. The system message is assembled in this order.

1. `shared-system.md` supplies the common phase rules.
2. `handoff-contract.md` defines the phase handoffs and evidence.
3. The assigned role file describes the specialist's task.
4. `appops-context.md` describes platform concepts.
5. The Vibe host contract sets the current subtask and response boundary.
6. Native instructions specify the exact output expected by that caller. Examples include requirement updates, a product graph, HTML and CSS, or review observations.

The role files and common material live in `prompts/phase_pipeline/`. Each call sends task data separately as its user message or structured context. For structured output, the caller can provide a response schema and apply a local semantic validator before admitting the result. Vibe writes the phase documents from admitted state and recorded evidence.

| Role key | Role source | Where used |
| --- | --- | --- |
| `research` | `01-research-and-understand.md` | Extraction, readiness, clarification |
| `plan` | `02-plan-and-manifest.md` | Whole-product planning and scoped manifest refinement |
| `design` | `03-system-designer.md` | Typed entity design and per-page visual guidance |
| `validate` | `04-appops-validator.md` | AppOps design review, screenshot inspection, and AppOps build review |
| `code` | `05-coder.md` | Page authoring and scoped page repairs |

## AppOps capability catalog and request payloads

The Vibe Service catalog lives at `app/data/appops_ui_capabilities.v11.json`. It records supported runtime capabilities, native field controls, composition patterns, and the portable HTML and CSS dialect. `app/services/appops_ui_capability_catalog.py` loads it. Vibe combines the catalog with the approved application and page contracts to determine which controls, fields, data sources, and actions a specific page can use. The same catalog applies to Luna and GLM.

The provider request puts instructions in the `system` message and the task-specific JSON in the `user` message. Vibe assembles that JSON on the server. The response schema defines the expected output shape. Local validation checks whether the result can be compiled and executed with the supplied AppOps capabilities.

| Model request | System instructions | Vibe-generated user payload |
| --- | --- | --- |
| `product_plan` (GPT-OSS 120B) | Plan role, shared AppOps context, and planner rules for a valid product graph. | Confirmed requirements, relevant service context, required surfaces, and journey contracts. |
| `phase_system_design` (Luna when selected) | Designer role, approved section and control rules, and the UI UX Pro Max design workflow. | The approved theme, navigation destinations and shell options, page-specific section IDs, native targets, controls, display fields, actions, states, and design guidance. The response is a typed visual plan for the app and pages. |
| `experimental_glm_html_composition` (Luna or GLM) | Coder role and rules for portable HTML and CSS, canonical IDs, and compiler-owned behavior. | A page-specific `capabilityCatalog` with eligible tags, attributes, CSS rules, and spacing. Separate fields supply the approved visual blueprint and the page’s field, action, collection, and data-source contracts. The response is constrained HTML and CSS. |
| `experimental_glm_targeted_presentation_repair` (Luna or GLM) | Coder role and the boundaries of the authorized repair. | A scoped baseline, the relevant capability constraints, and evidence for the defect. |

Choosing **Build app** starts System Design and authoring for the first preview. The background build uses the same page-authoring path for the remaining pages. Vibe checks the model output against the page scope and uses its native compiler to create AppOps elements, bindings, and flows.

With debugging enabled, open **Debug → Live conversation trace** and expand an `llm.request` entry. Check `purpose` and `model` to identify the call, then inspect `systemPrompt`, `userPrompt`, and `responseSchema`.

## Builder requests

Examples below use `/VibeService` as the prefix. For the conversation-specific build endpoints, `{id}` is a conversation ID.

| Request | When the UI uses it | Model work |
| --- | --- | --- |
| `GET /VibeService/model-families` | Show available generation models on a new conversation | Reads model availability and the default family. |
| `POST /VibeService/conversation/turn` with `input.type=message` | Send requirements, request a plan, revise a plan, or confirm build | [Turn model calls](#turn-model-calls) or first-preview generation, according to state and intent. |
| Same turn endpoint with `input.type=answer` | Answer an open question using its returned `questionId` | Merges the answer and may continue research or planning. |
| Same turn endpoint with `input.type=command` and `command=export_state` | Reopen and hydrate the conversation | Reads the saved snapshot. |
| `GET /VibeService/conversation/operations/{operationId}` | Poll a turn submitted with `responseMode=operation` | Reads the turn operation and its final response. |
| `GET /VibeService/conversations/{id}/design` | Load style options for the current manifest | Derives available application-design choices. |
| `POST /VibeService/conversations/{id}/design` | Confirm a `styleId` and any supplied supported `pageLayouts` for a `manifestRevision` | Validates and saves the selection. |
| `GET /VibeService/conversations/{id}/presentation/pages/generated` | Restore generated pages and preview availability | Reads compiled preview state. |
| `POST /VibeService/conversations/{id}/presentation/page` | Explicit single-page authoring API for a supplied `pageId` | Can enter [generation](#generation-model-calls), validate the page, and save its result. The regular Preview tab browses accepted pages from the generated-page snapshot. |
| `GET /VibeService/conversations/{id}/presentation/progress` | Show current page-generation progress | Reads the current progress snapshot. |
| `POST /VibeService/conversations/{id}/presentation/build` | Start or retry a background build, or submit an eligible review decision | Enqueues work for the accepted revision. A successful first preview normally starts this work automatically. |
| `GET /VibeService/conversations/{id}/presentation/build` | Poll application build progress and retrieve the completed result | Reads operation status, progress, review detail, or the accepted AppOps package and report. |
| `POST /VibeService/conversations/{id}/presentation/build/stop` | Request a stop for the matching build or first-preview turn | Updates operation state. |
| `POST /VibeService/conversations/{id}/presentation/appops-json` | Request server-side whole-application compilation or export | Applies current compiler and acceptance checks. Builder can download an already accepted package locally. |
| `POST /VibeService/conversations/{id}/now-next/retry` | Retry a deferred connected sync | Sends accepted workspace and traceability data through the existing integration. |
| `GET /VibeService/conversations/{id}/versions` | Show saved versions | Reads accepted revisions. |
| `POST /VibeService/conversations/{id}/versions/{revision}/restore` | Restore an accepted version | Commits the selected saved snapshot as a new accepted revision. |

The typed turn request includes optional `conversationId` and `turnId`, one `input`, and optional context for release scope such as `baseRevision` and `presentationModelFamily`. `turnId` lets a retry reuse a successful result for the same turn. Read `responseType` and the typed payload as well as the HTTP status. An HTTP 200 can carry a chat error. The response can contain a question, readiness checkpoint, manifest preview, first-preview result, or state snapshot.

## Turn model calls

| Purpose | System prompt source | When called and what it returns |
| --- | --- | --- |
| `interaction_decision` | `prompts/conversation/interaction_decider.md` via the prompt registry | If local intent rules do not settle the route, classify the turn. A greeting or an explicit control action can resolve locally. |
| `requirement_extraction` | Research role plus the native extraction contract in `requirement_extractor.py` | Submit new requirement evidence and the relevant saved context. Return a typed patch with evidence for claims. Vibe grounds and merges it. |
| `requirement_readiness` | Research role plus the readiness contract in `requirement_readiness_service.py` | Where readiness needs evaluation, summarize the current requirements and identify consequential gaps. |
| `clarification_question` | Research role plus the native question contract in `question_engine.py` | If a question needs authoring, return its text and choices. Known follow-ups can reuse a deterministic question. |
| `product_plan` | Plan role plus `prompts/conversation/product_plan.md` and the native planner contract | Draft the product model, pages, entities, and journeys from the confirmed requirements. Canonicalization and validation admit the manifest or send bounded repair feedback. |
| `manifest_refine` | Plan role plus `prompts/conversation/manifest_refine.md` and the scoped-edit contract | Return authorized changes to the current draft. Vibe validates the resulting revision. |
| `product_evolution` | `prompts/conversation/product_evolution.md` via the prompt registry | Optional after acceptance, when a semantic product-change request needs a scoped proposal against the existing revision. |
| `platform_qa` and `knowledge_answer` | The corresponding `prompts/conversation/` file or registry default | Optional chat answers about the platform or domain. Utility routing is separate from generation. |

The research and planning purposes route to GPT-OSS on Groq. The runtime default is GPT-OSS 120B in the documented build. The code retains registered compatibility purposes such as `manifest_draft`; the standard phase workflow uses `product_plan` to create the manifest.

## Generation model calls

| Purpose | System prompt source | When called and what it returns |
| --- | --- | --- |
| `finalize_entities` | Designer role plus `prompts/conversation/entity_generate.md` | Enrich the approved entity inventory with typed fields when needed. The result stays within the accepted schema scope and entity list. |
| `phase_system_design` | Designer role plus the native visual-design contract in `phase_generation.py` | Design a shared visual identity and compose each admitted page. Vibe checks the plan against the approved shell options, page IDs, and section IDs. |
| `phase_design_review` | Validator role in design mode plus the review-observation contract in `phase_generation.py` | Inspect recorded design scope and the deterministic executability and product-experience checks. The host derives the verdict from those checks. |
| `experimental_glm_html_composition` | Coder role plus the native page authoring, correction, or visual-refinement instructions in `experimental_glm_composition.py` | Author or revise one page within its frozen design and executable contracts. The normal output is constrained HTML and CSS. |
| `html_css_visual_critic` | Validator role in rendered-page mode plus the screenshot critic contract in `product_experience_visual_review.py` | Inspect the page at captured viewport sizes with its render geometry and protected design brief. Return scoped findings and repair suggestions. |
| `experimental_glm_targeted_presentation_repair` | Coder role plus the authorized CSS-only or HTML-subtree repair contract | Repair a specific eligible visual or authoring defect within its allowed boundary. |
| `phase_build_review` | Validator role in build mode plus the review-observation contract in `phase_generation.py` | Inspect the compiled artifact's native, presentation, and available runtime evidence. This review links back to the passing design review. |

Luna is the generation family for new conversations when configured and no different available family is selected. Purpose names with `glm` remain stable for compatibility and route through the conversation's selected generation family.

### Optional and deterministic branches

- Optional agentic planning still works on the whole-product planner contract. Optional agentic design can add `agentic_design_direction`, `agentic_design_ux`, and `agentic_design_composition` calls. Their specialist instructions are in `agentic_design.py`.
- Alternate or legacy presentation paths can use the theme, page planner, section layout, and content prompts in `prompts/conversation/`. These calls are separate from the standard phase-based HTML/CSS build. An optional UX advisor has its own registered route.
- Manifest reconciliation, record-identity and relation proofs, mapped Synthetic assembly, ApplicationIR, native compilation, automated structural checks, and artifact hashing are deterministic. Provider retries and advisory model observations do not replace those checks.

## Source map

| Area | Source in Vibe Service |
| --- | --- |
| HTTP entry points and background builds | `app/api/conversation.py` |
| Typed chat wire protocol | `app/contracts/turn_request.py` and `app/contracts/turn_response.py` |
| Conversation and lifecycle routing | `app/orchestration/turn_orchestrator.py` |
| Model ownership and prompt budgets | `app/services/llm_service.py` |
| Prompt composition and role files | `app/services/phase_prompts.py` and `prompts/phase_pipeline/` |
| AppOps UI catalog and allowed form controls | `app/data/appops_ui_capabilities.v11.json` and `app/services/semantic_ux_policy.py` |
| System Design and page authoring payloads | `app/services/phase_generation.py` and `app/services/experimental_glm_composition.py` |
| Artifact projection and sync | `app/services/phase_artifacts.py` and `app/services/now_next_integration.py` |

See the [worked example](06-walkthrough.md) for the requests and model handoffs in a concrete build.
