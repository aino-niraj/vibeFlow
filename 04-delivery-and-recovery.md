# 04. Delivery and recovery

## From first preview to a complete app

After you select **Build app** and confirm the visual direction, Vibe generates the first page. The **Preview** tab shows build activity while that page is preparing. As soon as the page is ready, you can inspect it while the remaining pages build in the background. The activity card by the chat composer shows the current step and the number of pages ready. Open **Manifest** to revisit the approved plan or **Preview** to browse pages that have finished.

Use the preview's page list or a supported link in the generated page to change pages. Switch among desktop, mobile, and tablet views to inspect the layout. Actions that need live data or execution, such as saving a record, can show a message next to the control directing you to AppOps Builder for testing.

Once all planned pages are present, Vibe checks the assembled AppOps application. It can retry unfinished pages after a recoverable generation failure and attempt visual improvements for eligible pages before it asks for help. The accepted app becomes available in **Preview** and **Export JSON** when compilation succeeds. See [Design and generation](03-design-and-generation.md) for how Vibe creates and checks the pages.

## Understand the build outcome

| What you see | What you can do |
| --- | --- |
| **Application ready** | Inspect the accepted app, export its AppOps JSON, or open it from a connected AppOps workspace. The build report records whether production and runtime checks passed. |
| **Draft ready** | Preview, export, or open the editable app in a connected workspace. Vibe uses this outcome when the app passes the required functional, technical, and responsive checks and the remaining issues concern visual polish. The report records `deliveryStatus: DRAFT_READY` and `productionReady: false`. |
| **Preview ready for review** | Open the flagged pages and read the findings. Choose **Try another improvement** when offered. **Continue with this preview** is available only for review findings the service allows you to accept. If the review blocks delivery, address the findings or review the app plan before exporting. |
| **Build paused** | Check **Why it paused** near chat. Use **Retry build** when the first preview is still pending, **Resume build** when a recoverable build already has pages, or **Review app plan** when the plan needs attention. |

The compiler and visual checks govern delivery in Vibe. Runtime evidence depends on the connected AppOps checks recorded for that build. For a deployment decision, inspect that evidence and test the app in the intended environment with the intended permissions and data.

## Stop, leave, and resume

- Select **Stop build**, then confirm, to finish work already in progress and hold the remaining work. The plan and saved pages remain available. Use **Resume build** to continue from the saved build.
- If you leave the view, the confirmation explains what is saved and whether work may continue in the background. Reopen the conversation from **Recent** to see its current status. Unsent messages and unsubmitted answers can be recovered in the same browser when local storage is available. Review the recovered text and selections before sending.
- If a planning turn fails, **Retry planning** resumes from saved requirements. When an update can be retried, chat offers **Retry last step**. If an update fails validation, the last accepted version is still available in **Preview**.

## Export and sync

**Export JSON** in the Preview toolbar downloads the accepted AppOps service document for the current version. The download stays available when Now & Next sync is deferred or the workspace is disconnected.

In a connected workspace, Now & Next can receive the approved product plan before the pages are complete. Once a validated app is accepted, it can also receive delivery status and traceability from features and stories to the delivered artifacts for that revision, such as pages, routes, and data operations. Vibe keeps its generated phase documents with the revision. Now & Next receives their metadata, including document name, phase, revision, and content digest. The planning references can include `RESEARCH.md`, `REQUIREMENTS.md`, `PLAN.md`, and `MANIFEST.json`. Completed build evidence can add `SYSTEM-DESIGN.md`, `VALIDATION.md`, and `BUILD-SUMMARY.md`.

Use **Open** to view the synced workspace. If sync is deferred or fails, connect the AppOps environment if needed and choose **Retry sync**. The retry uses the saved revision and keeps the app available while syncing.

## Open and test in AppOps Builder

From a connected AppOps workspace, choose **Open in AppOps Builder** to import the accepted service in a Designer tab. **Test in Designer** requests the import followed by runtime Preview. When Designer confirms the import, Vibe can show **Open in Designer** and, when a runtime link is returned, **Open Preview**. Use runtime Preview to verify navigation, live reads, and write workflows under the environment's permissions.

If the browser blocks the Designer tab, allow it and use **Retry import** when offered. Follow a sign-in or permission message if Designer needs access to create the service. If the import was interrupted and its result is uncertain, check **Builder Home** for the service before trying again. When the current Vibe workspace is disconnected, use **Export JSON** or reopen Vibe from a connected AppOps workspace to import and test.

## Continue editing or restore a version

After delivery, describe changes in the same chat. Name the target and the desired outcome when you can. Vibe prepares and validates a candidate against the current version while Preview keeps the accepted app available. A successful update creates a new accepted version. If another tab has already advanced the app, choose **Open latest version** and review the recovered edit before sending it again.

Choose **Versions** to preview an earlier accepted build. **Restore this version** and **Confirm restore** create a new current version from the selection and keep the other versions in the timeline. Use **Retry sync** if the restored revision needs to be reflected in Now & Next.

## How the Builder tracks delivery

The UI reads `GET /VibeService/conversations/{conversationId}/presentation/progress` during the first-preview turn. Once a first preview is available, it attaches to the background operation through `POST /presentation/build` and polls `GET /presentation/build`, using the same conversation prefix. `GET /presentation/pages/generated` supplies pages as they finish. The completed build response carries the AppOps JSON, report, accepted revision, and sync state. Stop and resume act on that conversation's build. Version restore also checks the current revision so an older tab can detect a conflict before replacing the app.

[Back to the workflow](01-workflow.md) · [Request and prompt reference](05-request-and-prompt-reference.md)
