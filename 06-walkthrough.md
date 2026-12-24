# Worked example · Workshop Desk

Workshop Desk is a small scheduling app. Teachers can browse a workshop directory and add a workshop. Each workshop has a title, date, and room. Saving takes the user back to the directory.

This example follows the final synthetic test. Messages and request IDs below are representative and safe to reuse as examples.

## 1. Describe the app in short turns

| Send one message at a time | What the conversation should retain |
| --- | --- |
| “I need Workshop Desk to keep a small school's workshop schedule.” | App name and product goal |
| “Teachers should open a Workshop Directory to see the workshops.” | Actor and browse journey |
| “They also need an Add Workshop page that saves a workshop and returns to the directory.” | Create journey and its success destination |
| “A workshop has a title, a date, and a room. Skip registration and attendance.” | Fields and exclusions |
| “Keep only Workshop Directory and Add Workshop. No sign-in for this demo.” | Exact page scope and authentication decision |

Answer any actual clarification with the relevant choice. The research phase merges the new facts with earlier decisions and asks a follow-up when a consequential choice remains. For example, the answer payload uses the question ID and option returned by Vibe instead of inventing a label.

```json
{
  "conversationId": "<conversation-id>",
  "turnId": "<new-turn-id>",
  "input": {
    "type": "answer",
    "questionId": "<returned-question-id>",
    "freeText": "No sign-in is required for this demo."
  }
}
```

Send it to `POST /VibeService/conversation/turn`. Once Vibe offers the readiness checkpoint and the scope looks right, select **Draft app plan** to send the planning turn.

## 2. Review the manifest

GPT-OSS 120B receives the confirmed scope under the Plan and Manifest prompt. The accepted manifest should preserve these product facts.

- **Pages** · Workshop Directory and Add Workshop.
- **Entity** · Workshop with title, date, room, and the compiler-compatible record identity.
- **Journey** · Open Workshop Directory, go to Add Workshop, submit a new Workshop, and return to Workshop Directory.
- **Exclusions** · Sign-in, registration, and attendance remain out of scope.

The name “workshop schedule” describes the app's purpose. A separate schedule record needs its own evidence, such as a declared data contract or an authored operation that uses it. The final synthetic run exported only the Workshop entity.

## 3. Confirm the design and build

Choose one of the offered styles and confirm **Build app**. The selected style belongs to the current manifest revision. The build uses the configured generation family, which was Luna in the test.

| Phase | Model or host action | What to check |
| --- | --- | --- |
| Typed design | Vibe derives the AppOps contracts and Luna proposes bounded design guidance | The form maps to the field types for Workshop. The save action and success destination remain explicit. |
| Design review | Vibe runs the two deterministic preflights and Luna inspects their evidence | The review is tied to the current design. A passing design releases its pages for generation. |
| First preview | Luna authors the approved entry page and Vibe compiles it for preview | Workshop Directory appears. Remaining generation can continue while the user previews it. |
| Remaining pages and build review | Luna authors and reviews the form as needed. Vibe compiles the whole package and records the results. | Add Workshop opens from the directory. The native form action saves a Workshop and returns to the directory. |
| Delivery | Builder presents the accepted result and enables Export JSON | Both pages and only the authorized entity are available in the export. |

## 4. Read the verification at the right boundary

| Boundary | Evidence |
| --- | --- |
| Chat and manifest | The dialogue, exact page list, one entity, and the approved create journey |
| Preview | Chrome opened the directory and followed the link to Add Workshop. Desktop and mobile rendering and availability of JSON export were checked. |
| Export | The native package passed static validation. Its compiled create flow targets Workshop and returns to the directory. |
| Connected runtime | An environment with AppOps Designer and live execution would be needed to prove import and a persisted record write. Those checks were unverified in the standalone run. |

The accepted result was labeled **Draft ready**. Its phase records include the design and build reviews and identify the checks that ran. See [Delivery and recovery](04-delivery-and-recovery.md) for how to interpret that status and continue to AppOps Designer.
