# 02. Research and manifest

Vibe turns a conversation into a versioned app plan. It gathers requirements across short turns, checks whether the remaining decisions affect the product, and drafts a manifest for approval. Planning calls use Groq's `openai/gpt-oss-120b` by default. The service selects the model by request purpose. The conversation's presentation family applies to generation after the manifest.

## Start a conversation

The Builder sends messages and question answers through `POST /VibeService/conversation/turn`. The same conversation ID ties together the transcript, requirement memory, pending question, and manifest revisions. The endpoint supports blocking responses and operation-based progress. See [Request and prompt reference](05-request-and-prompt-reference.md) for the request shapes.

A simple greeting gets a built-in reply. Recognized build requests, answers, and workflow commands can also be routed with deterministic rules. Ambiguous turns can use `interaction_decision` with `prompts/conversation/interaction_decider.md`. The prompt receives the current state and message and returns a typed routing decision.

Product-state summaries come from the saved conversation. Explicit platform questions can use retrieved AppOps material via `platform_qa`. Product-domain questions can use `knowledge_answer`. Both are optional conversational routes with their own prompts and the operator's model configuration.

## Research and understand

The Research role uses `prompts/phase_pipeline/01-research-and-understand.md`. The prompt composer loads the shared instructions, the handoff contract, the role, and the AppOps reference. A service-specific adapter adds the native JSON behavior for each request. The host saves the facts and renders documents.

| Purpose | When it runs | Inputs and output |
| --- | --- | --- |
| `requirement_extraction` | A message adds product information that needs interpretation. | The latest message, saved requirements, and a bounded conversation summary produce a typed requirement patch and evidence quotes. Established requirement memory takes precedence over a repeated summary. |
| `requirement_readiness` | The structured memory has no known required dimensions missing. Explicit delegation can take a deterministic path. | The saved requirements and open dimensions produce a readiness verdict, summary, rationale, advisory uncertainties, and critical missing dimensions. |
| `clarification_question` | The current turn needs a product decision and no deterministic question already covers it. | Requirements, missing fields, and question history produce one question with an exact requirement field, single- or multi-select options, or free text. |

Vibe merges the patch into requirement memory and tracks its source. It checks evidence from the user's latest message before adding consequential facts, preserves explicit exclusions, and keeps a closed list of named pages when the user supplies one. Structured answers update the pending field through the same requirement authority. Explicit identity choices, named schemas, and supported simple briefs can be captured by rules.

When authentication is unresolved, Vibe asks a built-in question before planning. The answer governs the actors, pages, and service capabilities eligible for the plan. After the core facts are recorded, an optional working name can be chosen in planning. Readiness and confidence are separate. An unresolved critical decision cannot become ready on the strength of a confidence score.

The **Requirements ready to review** checkpoint offers more questions or **Proceed to manifest**. The checkpoint summary is rendered from saved state. Users can add details in ordinary chat before proceeding. An explicit request to proceed can use the already-supplied minimum requirements, and delegated choices can skip additional clarification after authentication is settled.

## Plan and manifest

The normal draft call is `product_plan`, using `prompts/phase_pipeline/02-plan-and-manifest.md` and the native `PlannerDraft` contract. Inputs include the canonical requirement inventory, recent user-authored details, explicit page scope, entity and relationship authority, and applicable AppOps service capabilities. A deployment with agentic product planning enabled can add a bounded, read-only lookup of one AppOps capability through the same planning route.

The model returns a proposed product hierarchy, actors, entities, surfaces, actions, ordered journeys, and requirement coverage. The service resolves references and checks the candidate against user authority. Each selected-record page needs compatible entry context. A form must own its actual inputs and write action, and the success path must reach its declared destination. The planner also checks requested and excluded scope, dependency ordering, and consistency between the product graph and manifest.

A valid plan creates a saved product model and build plan and commits a manifest revision. The Builder receives a `manifest_preview` with the revision, semantic page and data plan, and the change summary. The Research and Plan handoffs are projected from the same state as `RESEARCH.md`, `REQUIREMENTS.md`, `PLAN.md`, and a documentary `MANIFEST.json`. The app's approved manifest is the versioned compiler input. The documentary manifest describes its scope and handoff.

Invalid provider output can receive bounded correction attempts with the specific validation reason. If the plan still cannot pass, Vibe reports the paused planning step and preserves the requirements for a retry. A concurrent, newer planning attempt retains ownership of the conversation.

## Refine and approve

The user can give feedback against the current manifest revision. The Plan role's `manifest_refine` request sends the current editable manifest, the requested change, and relevant requirements. The response contains bounded operations on that manifest. Vibe checks those operations and their result before saving a revision. Failed local edits leave the current manifest available for review.

Changes to authored scope, entity schema, relationships, or executable workflows return to `product_plan` with updated requirements. That keeps the product model, build plan, and manifest on the same revision. Presentation or wording adjustments can use the targeted refinement path.

Approving the manifest with **Build app** or **Finalize now** starts the generation lifecycle. The approved revision and its authoritative requirements become the inputs for [Design and generation](03-design-and-generation.md).

[Back to the workflow](01-workflow.md)
