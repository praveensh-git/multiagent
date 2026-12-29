# Project Pulse implementation plan

## Summary

Build a polished, responsive Project Pulse dashboard using the four assigned files below. The repository currently provides no application framework, dependencies, or app implementation: the README is an exercise introduction, `app/` is empty, and `.vscode/tasks.json` only starts the exercise terminal. Keep the solution dependency-free and use browser-native HTML, CSS, and JSON unless the Orchestrator resolves an open question otherwise. Do not alter the exercise task.

## Ordered implementation steps

1. **Agree on the page contract and visual direction.**
   - **Designer:** Define the dashboard hierarchy, project-card content needs, responsive behavior, and accessibility expectations. Specify stable `.dashboard` and `.project-card` hooks, along with status and priority treatments.
   - **Coder:** Confirm the data fields the page needs and the launch approach before implementing files.
   - **Dependency:** This agreement precedes markup and styling work so the page structure, data, and visual system fit together.

2. **Create the project data and semantic page.**
   - **Coder — `app/project-data.json`:** Define a small, realistic, deterministic set of project records with the fields needed for names, status, priority, and useful dashboard context. Keep the JSON valid and self-contained.
   - **Coder — `app/index.html`:** Build the page shell and dashboard content with semantic landmarks, an informative heading, readable project cards, visible status and priority, and accessible text labels. Use the agreed CSS hooks. Do not add a framework or an unassigned runtime file.
   - **Dependency:** Use the agreed content contract from step 1. If the page is static, keep its sample cards consistent with the JSON records.

3. **Style and refine the dashboard.**
   - **Designer — `app/styles.css`:** Implement the agreed hierarchy as a polished dashboard, not a bare page. Provide clear typography, spacing, contrast, card surfaces, status badges, priority emphasis, and responsive layout. Include the deterministic `.dashboard` and `.project-card` selectors.
   - **Designer:** Review the markup for keyboard/screen-reader clarity, visible focus where interactive elements exist, and understandable status/priority distinctions that do not rely on color alone.
   - **Coder:** Make only the markup adjustments needed to connect the agreed structure to the stylesheet.
   - **Dependency / parallelism:** Once the HTML structure and hook names are agreed in step 1, Designer styling and Coder data/page implementation can proceed in parallel. They must coordinate any structure or data-contract changes before merging their work.

4. **Add a deterministic launch configuration.**
   - **Coder — `.vscode/launch.json`:** Add strict JSON with no comments. Set `cwd` to `${workspaceFolder}/app` and configure the launch to open `index.html` directly rather than showing a directory listing. Use a stable configuration name and deterministic launch values; do not modify `.vscode/tasks.json`.
   - **Dependency:** The target page path is fixed by step 2. The launch configuration can be authored in parallel with step 3 once the browser launch mechanism is agreed.

5. **Validate the integrated result.**
   - **Coder:** Check that `app/project-data.json` parses, `app/index.html` resolves `styles.css` correctly, and the launch JSON parses and points at the page with the required working directory.
   - **Designer:** Inspect the dashboard at a wide and narrow viewport; verify card hierarchy, responsive behavior, readable contrast and spacing, keyboard focus (if controls exist), and status/priority clarity.
   - **Both:** Confirm no dependencies or unassigned files were added, and that `.vscode/tasks.json` remains unchanged.

## Responsibility split

| Role | Owns | Review / coordination |
| --- | --- | --- |
| Designer | `app/styles.css`; visual hierarchy, responsive behavior, accessibility and design acceptance criteria | Agree on HTML hooks and content needs before styling; review final markup and behavior |
| Coder | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` | Define and keep the data/page contract consistent; connect the stylesheet; ensure launch configuration is strict, deterministic, and opens the page |

The Designer may request small markup changes, but the Coder owns the HTML. Any change to the agreed data shape or markup hooks must be communicated to the other role before integration.

## Dependencies and work sequencing

- First agree on the page/data contract and stable CSS hooks.
- After that agreement, HTML/data work and CSS work may run in parallel, with coordination on contract changes.
- The launch configuration may be prepared in parallel after the page path and launch mechanism are settled; final launch validation waits for the page to exist.
- Integrated visual, accessibility, and configuration validation is sequential and happens after all four files are present.

## Edge cases

- Keep JSON syntactically valid, including correct quoting, commas, and escaping.
- Ensure status and priority remain understandable without color; use text labels and sufficient contrast.
- Avoid card overflow or unusably cramped content at narrow widths and with longer project names or status labels.
- Do not present decorative or non-interactive elements as controls; if controls are added, make them keyboard-operable with visible focus and accessible names.
- If the JSON is not loaded dynamically, avoid implying that it powers the page and keep the page’s sample records aligned with it.
- Ensure the launch target remains `app/index.html` when launched from the workspace and does not depend on a directory listing or an unspecified server.

## Validation expectations

- Parse `app/project-data.json` and `.vscode/launch.json` with a JSON parser; verify launch JSON contains no comments.
- Open `app/index.html` using the assigned launch configuration and confirm it renders the dashboard rather than a directory listing.
- Check that the stylesheet loads and `.dashboard` and `.project-card` are present and applied.
- Inspect at desktop and narrow/mobile viewport widths; verify the content remains readable and cards reflow without horizontal overflow.
- Review semantic structure, keyboard navigation/focus for any controls, status/priority text, and contrast.
- Confirm only the four assigned implementation files are in scope and `.vscode/tasks.json` is untouched.

## Open questions

- Should `app/project-data.json` be a reference/seed dataset alongside static HTML, or must the dashboard load and render it dynamically? No JavaScript file is assigned and the repository provides no runtime, so dynamic loading would require an explicit scope decision.
- Which browser/VS Code debugger is available for `.vscode/launch.json`? The repository has no existing launch configuration or app runtime from which to infer a supported browser target.
- What project domain, sample records, and status/priority vocabulary should the exercise use? If unspecified, use clearly illustrative neutral examples and consistent labels.
