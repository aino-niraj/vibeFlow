# Design, generation, and verification

This chapter follows the default HTML/CSS build from an accepted app plan to an AppOps export. [Research and manifest](02-research-and-manifest.md) covers how the plan is created. [Delivery and recovery](04-delivery-and-recovery.md) covers what you can do with a saved build.

## Accept the plan and choose a style

When you build from the plan in Vibe Builder, **Choose how your app should feel** shows style options with sample colors, type, and spacing. **Save design & build** saves the choice against the manifest revision and starts generation. Vibe selects compatible layouts for the individual pages. A client using the design API can also submit supported per-page layout choices. When a build starts directly from the manifest, Vibe derives the design defaults from the plan and its requirements. The build freezes its style and layout inputs for that revision.

New conversations default to **OpenAI GPT-6 Luna** for post-manifest design, authoring, and review when Luna is configured. Deployments without Luna configured default to **GLM**. You can also select GLM where it is available. The presentation family is chosen at the beginning of the conversation and saved with it. GPT-OSS 120B handles the research and manifest requests described in the previous chapter. Request identifiers such as `experimental_glm_html_composition` identify the interface contract. The saved presentation family determines which model receives it.

## Turn the manifest into a design

1. **Prepare the native contracts.** Vibe validates the manifest and checks platform capability limits. It completes the field definitions for approved entities, applies authored identity and relationship rules, and maps approved operations to AppOps Synthetics. It then builds the Application IR, an intermediate representation of pages, sections, routes, data sources, actions, and bindings. The entity, operation, page plan, and IR checkpoints can be reused for a compatible build.
2. **Design the app and each page.** The system designer receives the app goal, approved theme, navigation, and the native sections, controls, and actions available to each page. UI UX Pro Max supplies design guidance. The model proposes a shared visual identity and a plan for each page’s hierarchy, grouping, spacing, and responsive behavior. Vibe records the accepted design and its input digest in the system design checkpoint. If the model call fails, the build can use the deterministic design already available in the IR.
3. **Check the design.** Before coding, deterministic checks confirm that required journeys are reachable, data and selected-record identity can reach their destinations, actions have supported bindings, and surfaces have the fields, controls, and content they need. The AppOps validator reviews those check results and can add observations tied to their IDs. Vibe derives the verdict from the checks and saves the review with the manifest revision and design digest. A failed required check pauses the build and preserves the plan. If model inspection is unavailable, the deterministic checks still determine the verdict.

## Build the preview and the remaining pages

Vibe starts with the first page in the compiled page list. The coding request supplies the approved page brief, shared visual style, allowed sections and assets, route and data bindings, field and action identifiers, and the design review ID. Its `capabilityCatalog` contains the HTML and CSS subset available to that page. The model returns constrained HTML and CSS. Vibe checks the returned structure against supported AppOps elements and the page contract, then lowers it into a typed page composition. The compiler owns executable bindings, operation mappings, runtime identifiers, and platform-specific output. [AppOps capability catalog and request payloads](05-request-and-prompt-reference.md#appops-capability-catalog-and-request-payloads)

The first accepted page opens in **Preview**. Vibe saves its composition and can carry shared visual decisions into the other pages. It queues the remaining pages in the background and can reuse pages whose evidence still matches the current build. Each page is checked before it is added to the preview. Vibe retries recoverable unfinished work and keeps accepted pages available while a repair runs. Preview fixtures can help you see the layout and test navigation. They represent sample content for preview rendering.

## Validate the whole application

With screenshot review enabled, Vibe checks new authored pages across desktop, embedded, and mobile viewports by default. Browser measurements cover geometry such as overflow, clipping, contrast, and touch targets. The visual critic uses screenshots and those measurements to suggest improvements within the approved page. Vibe can run a bounded targeted repair, validate the result again, and retain the stronger accepted version.

Once the page set is complete, Vibe checks cross-page consistency, compiles the compositions with the approved entities and Synthetics, and validates the complete AppOps JSON. These checks cover native document and flow contracts, portable import, and the separation of preview fixtures from runtime data. The build review records native compilation, presentation quality, and any available AppOps runtime evidence against the exact output digest and design review.

An environment configured for runtime verification can import a disposable copy into AppOps and check its rendering and navigation. Business writes and access rules require their own observed evidence. With runtime verification disabled, the delivery records mark runtime verification as unverified. When the required delivery checks clear and only eligible visual polish remains, Vibe can offer the validated export as **Draft ready** after automatic repair. A required technical or functional failure keeps the build paused for recovery.

## Request order and saved outputs

The phase prompt package combines the shared instructions and handoff contract with the System Designer, AppOps Validator, or Coder role, the AppOps reference, and the response format for that request. Vibe assembles the phase documents from the accepted artifacts and recorded checks. See [Request and prompt reference](05-request-and-prompt-reference.md) for the prompt inventory.

| Order | Request purpose | Role and saved output |
| --- | --- | --- |
| 1 | `finalize_entities` | System Designer with the entity contract. Approved field definitions become the entity checkpoint. A reusable checkpoint or an empty entity inventory can skip the call. |
| 2 | `phase_system_design` | System Designer. The shared design and validated page-level visual plans become the `system_design` checkpoint and feed `SYSTEM-DESIGN.md`. |
| 3 | `phase_design_review` | AppOps Validator in design mode. Check outcomes, optional observations, and the review ID become the `design_review` checkpoint. |
| 4 | `experimental_glm_html_composition` | Coder. Vibe saves validated HTML/CSS and a native page composition for the first page and each remaining authored page. |
| 5 | `html_css_visual_critic` and, when needed, `experimental_glm_targeted_presentation_repair` | AppOps Validator for screenshot evidence and Coder for a scoped correction. Vibe saves the visual evidence and accepted composition together. |
| 6 | `phase_build_review` | AppOps Validator in build mode. A new review or an exact matching saved review is linked to the compiled artifact. Vibe saves the report with `VALIDATION.md` and `BUILD-SUMMARY.md`. |

Deployments can enable a design, UX, and composition advisory pass through `agentic_design_direction`, `agentic_design_ux`, and `agentic_design_composition` when the build uses design defaults. They can also select a reduced screenshot review schedule. The alternate `current` presentation pipeline has its own theme, page-planning, and content requests, including `finalize_theme`, `finalize_experience_plan`, and `finalize_content`. The checkpoints and background preview sequence above describe the default `html_css` path.
