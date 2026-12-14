# UUI Studio AI Workspace tool reference

The Windows Alpha exposes the `uui-authoring` v2 tools below to the model inside Studio. Call `uui_get_contracts` first to read the installed build’s `capabilityCatalog`, exact input schemas, public component definitions, and event contracts. Use the catalog from the running build when it differs from this reference.

For a public link in a Website, propose an approved `uui-rich-text` component with `Toolbar: "display"` and sanitized anchor markup in `Content`. This mode renders without editor controls. An enabled link retains normal browser navigation for HTTP, HTTPS, and `mailto:` destinations. Website preview and export use the same component mode.

## Read and plan

| Tool | Required arguments | What it does |
| --- | --- | --- |
| `uui_get_contracts` | None | Read the capability catalog, UUI definitions, property bindings, and public runtime declarations. |
| `uui_get_project` | None | Read the active saved Form, event module, manifest, Form directory, targets, messages, and revision. |
| `uui_read_form` | `formId` | Read another saved Form by stable ID without activating it. Returns both target and active revisions. |
| `uui_list_field_translations` | `locale`, `formId`, `status`, `cursor`, `limit` | Read static field keys, source hashes, text, and translation status. Use an empty Form ID for all Forms. |
| `uui_list_assets` | `cursor`, `limit` | List only current project asset metadata. Start pagination at zero and use a limit from 1 to 50. |
| `uui_select_asset_file` | `category` | Ask the user to choose one file in a native picker. Category is `image`, `document`, or `data`. Selection returns an opaque ticket, basename, size, and SHA-256. |
| `uui_get_services` | None | Read the declared managed development services, method schemas, and health checks. |
| `uui_service_status` | None | Observe the active project’s owned managed services. |
| `uui_propose_plan` | `understanding`, `steps`, `checks`, `scope` | Submit affected targets and verification steps for native user approval. `scope` is a JSON object encoded as a string. Wait for Studio approval. |
| `uui_report_capability_gap` | `understanding`, `missingCapabilities`, `evidence`, `nextSteps` | Record a terminal, non-executable capability report. |

## Execute after Studio approval

| Tool | Required arguments | What it does |
| --- | --- | --- |
| `uui_apply_changes` | `expectedRevision`, `operationId`, `operations` | Atomically save the approved component, event, translation, or project changes. `operations` is a JSON array encoded as a string. |
| `uui_import_asset` | `selectionId`, `sha256`, `destination` | Save the user-selected bytes to a new file under `assets/`. Approve the exact ticket, digest, and destination in `scope.assets`. |
| `uui_test_app` | `expectedRevision`, `steps` | Build and run 1–80 fixed test steps. `steps` is a JSON array encoded as a string. |
| `uui_run_app` | None | After a passing test at the current revision, open the Windows APP or the verified Website on a local loopback preview. |
| `uui_revert_change` | `expectedRevision`, `operationId`, `changeId` | Revert an eligible task-owned save. Use a fresh operation ID. Later edits, project-settings batches, and multi-Form batches can prevent automatic revert. |
| `uui_start_service` | `serviceId` | Start an approved, previously declared managed service with pinned inputs and a health check. |
| `uui_stop_service` | `serviceId` | Stop the approved service owned by the current task. |
| `uui_service_request` | `serviceId`, `method`, `params` | Invoke an approved, declared method through the local managed gateway. `params` is a JSON object encoded as a string. The tool reports response metadata and result key names. |

## Explicit responsive rules

Read `authoring.responsive` from `uui_get_contracts` for the installed build’s writable properties, accepted values, and precedence. Use an approved `set` operation on a component declaring `Responsive`. Its value is a JSON array of flat rules. Each rule has a unique positive `maxWidth` in CSS pixels and one or more supported overrides declared on the component. Studio rejects unsupported fields or values before saving. The smallest matching `maxWidth` wins for each property.

The threshold includes the endpoint and uses the immediate rendered parent’s content width (`clientWidth` minus horizontal padding). This example hides a note above 700 px and shows it at or below 700 px. A hidden component occupies no layout space.

```json
{"kind":"set","name":"HelperNote","properties":{"Visible":false,"Responsive":[{"maxWidth":700,"Visible":true}]}}
```

Studio shows approval-gated tools during execution. Each call still needs a native grant for the current task and its approved scope. Read the current revision before saving or testing. Declare exact changes to project settings in `scope.projectChanges`, exact localization changes in `scope.messages`, and managed service actions and methods in `scope.services`. Propose a new plan before expanding the scope.

For visual QA, declare `renderImages: true` in the proposed plan scope. With staged approval, also declare it in the stage containing the visual test. Native approval discloses delivery to the configured AI connection. The test receipt includes revision-bound render evidence, and Studio supplies available verified PNGs as actual model images on the same task for the built-in OpenAI, Claude and Gemini connections. DeepSeek and Custom retain local evidence. Use synthetic test data, inspect the images separately from functional assertions, and test again at the same viewport after a visual repair. See [real interaction testing](../ai-interaction-pilot.md).

Use the fixed reveal action to scroll a named rendered component into view before taking its visual checkpoint. This does not activate the component. Mark checkpoint steps with `capture: true` for up to two APP scenes or one Website scene per viewport, in addition to the final frame. Windows APP receipts attest isolation for native `uui.data.localRecords`. Use one `reopen` action to verify fictional data in the same isolated test run after the APP closes normally and starts again. Malformed steps, build errors and failures before test initialization use the ordinary tool-call budget only. Live assertion and interaction failures use the live-run budget.

## Website workflow

1. Read the project and its contracts. For a Website’s HTML title, approve the exact setting operation `{"kind":"setting","key":"windowTitle","value":"My Website"}`. Change Form content and events through ordinary authoring operations.
2. For an image, ask the user to select it, approve and import the exact asset, then set the image’s `Source` to its project-relative `assets/…` path.
3. Test the saved revision. Website actions are `observe`, `click`, `type`, `select`, `reveal`, and `resize`. Use public component names and check `text`, `value`, `visible`, `disabled`, or `layout`. For example, a fixed step is `{"action":"observe","observe":"Footer","property":"visible","expected":true}`.
4. Website tests default to isolated Microsoft Edge viewports at 1280×900 and 390×844 CSS pixels. A test containing `resize` uses one Edge page starting at 1280×900 and resizes it without a reload. Pass integer `width` (240–1920) and `height` (240–1200), with no `target`, e.g. `{"action":"resize","width":752,"height":900}`. Observe the parent’s `layout.usableWidth` and the target’s `visible` value at, above, and below the threshold, then resize back. Each checkpoint records its actual viewport. Review the rendered images, button contrast, and full page in the browser as part of visual acceptance.
5. Run the passing revision to open a private local preview. Testing and preview refreshes leave the last static export available. To refresh the files in `Build/Website`, explicitly build the Website from Studio before publishing through a separate hosting workflow.

`uui.chooseDirectory()` is a public Windows APP event API with a user gesture. It is called by the running APP’s approved event code. The authoring tool `uui_select_asset_file` serves the separate Studio workflow for selecting a file to import. The authoring tools give the model scoped access to the current Studio project. The catalog does not expose shell execution, arbitrary filesystem browsing, an external MCP server, or a remote publish tool.
