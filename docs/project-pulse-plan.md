# Project Pulse dashboard implementation plan

## Summary

Build a lightweight, static Project Pulse dashboard for contributors. The app will be served from `app/`, load project records from `app/project-data.json`, render accessible project cards in `app/index.html`, and use `app/styles.css` for a polished responsive design. `.vscode/launch.json` will provide the **Run Project Pulse Dashboard** configuration, run `python3 -m http.server 5500` from `app/`, and open `http://localhost:%s/index.html` so the dashboard frontend is shown instead of a directory listing.

The implementation is intentionally dependency-light: no package manager or build step is required. The browser must be able to fetch the JSON through the launch server; opening `index.html` directly with `file://` is not part of the supported preview flow.

## Implementation phases

### Phase 1: Establish the data contract and page structure

1. **Coder creates `app/project-data.json`.**
   - Use a top-level `projects` array.
   - Include at least three representative projects so the dashboard has meaningful visual states.
   - Every project object must contain `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Use concise contributor-facing strings. Keep status and priority values consistent enough for the UI to map them to clear badge styles.
   - Keep the JSON strict: no comments, trailing commas, or unsupported values.

2. **Coder creates `app/index.html`.**
   - Use the exact document title and visible heading **Project Pulse**.
   - Link `styles.css` with a relative `href`.
   - Load `project-data.json` through a browser fetch from the same server origin.
   - Define a semantic page shell with a header, dashboard container, project collection, and a status/error region.
   - Give the project collection a deterministic `.dashboard` hook and give each generated project a deterministic `.project-card` class.
   - Render `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
   - Use semantic elements and accessible labels. For example, use a heading hierarchy, a `<main>` landmark, a `<section>` for the project collection, and `<article>` elements for cards.
   - Add a small, explicit loading state and an informative error state if fetching or parsing data fails.
   - Keep the JavaScript inline and simple: fetch JSON, validate that `projects` is an array, render cards with DOM APIs or safe text nodes, and report errors without crashing the page.
   - Do not use `innerHTML` with JSON-derived strings; render data through `textContent` to avoid injecting project strings into markup.
   - Preserve the `project-card` class exactly, and expose status/priority values in visible text.

3. **Designer reviews the data-to-markup contract before styling.**
   - Confirm the HTML hooks, heading structure, card fields, loading state, and error state are sufficient for the intended information hierarchy.
   - Specify status and priority treatments without changing the data contract.
   - Define the responsive breakpoint, card grid behavior, spacing scale, typography, color contrast, and badge states.

**Dependency:** `app/index.html` and `app/project-data.json` must agree on the `projects` array and field names. The Coder should create the data contract first, then build the page against it. The Designer may review the contract while the Coder is creating the page, but final markup hooks must be stable before CSS work is completed.

### Phase 2: Apply the visual system

4. **Designer owns `app/styles.css` and creates the polished dashboard design.**
   - Include `.dashboard` and `.project-card` selectors exactly.
   - Establish a clear first view: Project Pulse title, concise explanatory context, and a responsive grid of project cards.
   - Use rounded corners (`border-radius`) and elevation (`box-shadow`) for visible, polished cards.
   - Use readable typography, generous spacing, restrained color, and consistent alignment.
   - Make status and priority visually distinct, with a clear priority treatment and status badges.
   - Provide accessible contrast and visible keyboard focus if interactive elements are introduced.
   - Create a responsive layout that moves from a multi-column desktop grid to a single-column mobile layout without horizontal scrolling.
   - Include loading and error states in the visual system.
   - Avoid decorative effects that reduce readability or make the dashboard feel like a generic template.
   - Keep CSS deterministic and maintainable; use reusable custom properties for colors and spacing where helpful.

**Dependency:** `app/styles.css` depends on the stable selectors and field layout defined by `app/index.html`. The Designer should not alter HTML or JSON file scope. The Coder should not edit CSS unless the Orchestrator explicitly expands that file scope.

### Phase 3: Add runnable preview support

5. **Coder creates `.vscode/launch.json` as strict JSON with no comments.**
   - Add a configuration named exactly **Run Project Pulse Dashboard**.
   - Use a launch configuration that can execute `python3 -m http.server 5500`.
   - Set `cwd` to `${workspaceFolder}/app` so the server serves `app/`, not the repository root.
   - Configure `serverReadyAction` to open `http://localhost:%s/index.html` after the server is ready.
   - Use a server-ready pattern that captures the port from the Python server output.
   - Ensure the URI format ends in `/index.html`, so VS Code opens the dashboard frontend rather than a directory listing.
   - Keep the configuration deterministic: fixed port `5500`, fixed configuration name, and no environment-specific absolute paths.

**Dependency:** `.vscode/launch.json` depends on `app/index.html` existing at `app/index.html`, but it does not depend on the visual details. It can be created in parallel with the app files once the `app/` path and launch behavior are agreed.

## File assignments and ownership

| File | Primary owner | Responsibilities and boundaries |
| --- | --- | --- |
| `app/project-data.json` | Coder | Create the top-level `projects` array and every required project field. Do not add build-system metadata or unrelated files. |
| `app/index.html` | Coder | Create the semantic page shell, fetch/render logic, deterministic hooks, loading/error states, and required visible fields. Do not redesign CSS or change the JSON schema. |
| `app/styles.css` | Designer | Create the complete visual system, responsive layout, card styling, status/priority treatments, and accessible states. Do not change HTML or JSON. |
| `.vscode/launch.json` | Coder | Create strict launch JSON with the exact configuration name, `app/` working directory, Python server command, and dashboard URL. Do not alter app implementation files. |

The Orchestrator is responsible for resolving any contract mismatch across these file assignments. The Planner does not edit implementation files.

## Agent responsibilities

### Designer responsibilities

- Define the dashboard's information hierarchy and visual hierarchy.
- Decide card layout, spacing, typography, responsive behavior, color treatment, status badges, and priority emphasis.
- Ensure the UI is contributor-friendly, accessible, readable, and polished rather than a bare page.
- Use the exact `.dashboard` and `.project-card` selectors and make the visual states clear.
- Review `app/index.html` only for design compatibility, but make all CSS edits in `app/styles.css`.
- Report design decisions and validation recommendations to the Orchestrator.

### Coder responsibilities

- Implement `app/project-data.json`, `app/index.html`, and `.vscode/launch.json` within the assigned scope.
- Use clear, explicit JavaScript and deterministic JSON.
- Validate JSON syntax, DOM-facing field names, fetch behavior, and launch configuration syntax.
- Keep error handling informative and avoid silent failures.
- Do not change `app/styles.css`; any CSS requirement change must be routed through the Orchestrator and Designer.
- Report files changed, validation performed, and any remaining risk.

### Orchestrator responsibilities

- Use this plan to form phases and issue explicit file scopes.
- Prevent overlapping edits to the same file.
- Resolve contract issues between the data, markup, CSS, and launch configuration.
- Verify the integrated result rather than accepting isolated file checks.
- Keep the learner in control of git operations; do not stage, commit, or push.

## Dependencies and parallel work decisions

### Sequential work

1. Confirm the project-data schema (`projects`, `name`, `owner`, `status`, `recentActivity`, `priority`).
2. Create `app/project-data.json`.
3. Create `app/index.html` against that schema.
4. Stabilize the HTML hooks and field layout.
5. Create `app/styles.css` against those hooks.
6. Integrate and validate all files together.

The data contract should be settled before the page's renderer is finalized. The HTML hooks should be settled before CSS styling is finalized. The launch configuration should be checked only after `app/index.html` exists at the expected path.

### Parallel work

- The Coder can create `app/project-data.json` and `.vscode/launch.json` in parallel because they have separate file scopes and do not depend on each other's content.
- The Coder can create `app/index.html` after the data schema is fixed; the Designer can review the markup contract in parallel with the Coder's initial HTML implementation.
- The Designer can create `app/styles.css` while the Coder finishes the data and launch files, provided the HTML selectors and card structure are already agreed.
- The Coder and Designer should not edit the same file in parallel.

### Work that must not be parallelized

- Do not have the Designer and Coder edit `app/styles.css` simultaneously.
- Do not finalize CSS before the HTML's `.dashboard`, `.project-card`, and field layout are stable.
- Do not begin integrated browser validation before all four files exist.
- Do not alter the JSON schema after HTML rendering has been implemented without updating and re-validating both files.

## Edge cases and risks

- **Empty or malformed JSON:** The page should show a clear error instead of rendering a blank dashboard. The Coder should validate that `projects` is an array before rendering.
- **Missing project fields:** The renderer should make missing values obvious in an error or fallback state rather than silently producing an incomplete card.
- **Unexpected status or priority values:** The UI should still render readable text; CSS should use a neutral fallback class or style rather than relying on a value-specific class for every possible string.
- **JSON injection:** Project strings must be inserted with `textContent`, not interpreted as HTML.
- **Direct-file preview:** Fetching JSON may fail under `file://`. The supported preview is the launch server, and the plan should not claim direct-file support.
- **Server path:** A server launched from the repository root would expose a directory listing or the wrong URL. `cwd` must be `${workspaceFolder}/app`.
- **Wrong launch URL:** The launch URI must include `/index.html`; a root URL alone can expose a directory listing.
- **Port conflict:** Port `5500` must be available. If it is not, stop the existing process or use the agreed fixed configuration only after the Orchestrator approves a change.
- **Responsive readability:** Cards must not overflow at narrow widths, and status/priority labels must remain readable.
- **Accessibility:** Color cannot be the only indicator; status and priority text must remain visible. The page needs a sensible heading order and accessible loading/error announcements.

## Validation expectations

### Static validation

1. Verify all four required files exist:
   - `app/index.html`
   - `app/styles.css`
   - `app/project-data.json`
   - `.vscode/launch.json`
2. Parse `app/project-data.json` with `python3 -m json.tool` and confirm it has a top-level `projects` array.
3. Confirm every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
4. Parse `.vscode/launch.json` with `python3 -m json.tool` and confirm it is strict JSON with no comments.
5. Confirm `.vscode/launch.json` has the exact configuration name **Run Project Pulse Dashboard**, `cwd` set to `${workspaceFolder}/app`, the command `python3 -m http.server 5500`, and a `serverReadyAction` URI format of `http://localhost:%s/index.html`.
6. Confirm `app/index.html` contains the exact visible title **Project Pulse**, references `styles.css`, references or loads `project-data.json`, and includes the `.project-card` rendering hook.
7. Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.

### Integrated browser validation

1. Run **Run Project Pulse Dashboard** from VS Code Run and Debug.
2. Confirm the launch server starts from `app/` on port 5500.
3. Confirm the browser opens `http://localhost:5500/index.html`, not a directory listing.
4. Confirm the page shows the Project Pulse heading and at least one visible project card.
5. Confirm every rendered card shows its project name, owner, status, recent activity, and priority.
6. Confirm the card count matches the `projects` array.
7. Confirm status and priority are visible as text and have distinct visual treatment.
8. Resize the browser to a narrow viewport and confirm the layout becomes a readable single-column view without horizontal overflow.
9. Check keyboard focus and heading order with basic accessibility inspection; confirm color is not the only way status or priority is conveyed.
10. Stop the preview server after validation.

### Failure checks

- Temporarily request a missing JSON path or otherwise simulate a fetch failure, then confirm the page displays an informative error state rather than a blank screen. Restore the supported path before handoff.
- Confirm malformed JSON is not silently accepted; the page should report a parse/load error.
- Confirm the launch server does not expose a repository directory listing at the dashboard URL.

## Completion criteria

The dashboard is complete when:

- The four assigned files exist and each has only its intended ownership scope.
- The project data contract and HTML renderer agree.
- The dashboard displays polished, accessible project cards from JSON.
- The responsive CSS uses `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- The launch configuration starts the server from `app/` and opens `index.html`.
- Static checks and the VS Code launch/browser flow pass.
- The Orchestrator can explain which agent handled each file and report the validation outcome.

## Open questions

- None for the required scope. The plan uses the fixed port `5500`, fixed launch name, fixed `app/` working directory, and fixed `index.html` URL specified by the repository brief and exercise steps.
- If VS Code's available launch configuration schema differs from the expected node-terminal configuration, the Coder should use the smallest schema-compatible configuration that still runs `python3 -m http.server 5500`, sets `cwd` to `${workspaceFolder}/app`, and opens `http://localhost:%s/index.html`. The Orchestrator must approve any schema adjustment before implementation.
