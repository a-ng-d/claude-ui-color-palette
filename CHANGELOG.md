# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.11] - 2026-12-18

### Removed

- `preview_palette` image from the quick preview options of `scale-palette` (Step 2) and `uicper` (Phase 2.1): the tool was removed from the UI Color Palette MCP server (1.2.7) because its markdown image URL carried the palette data to an external server when rendered. Previews are the readability report, inline swatches, or a swatch board drawn in the connected design tool

## [1.0.10] - 2026-12-18

### Changed

- `generate-source-colors` prompt mode: Claude now proposes the source colors itself from the user's description (with roles and a short reason for each), instead of calling the `generate_colors_from_prompt` MCP tool. The tool was removed from the UI Color Palette MCP server (1.2.6) because it forwarded the prompt to a third-party AI model (Mistral AI)
- README: the "Third-party AI model notice" is replaced by an "AI models" note: no skill or tool sends your requests to another AI model

## [1.0.9] - 2026-11-16

### Added

- `ui-color-palette-report-palette` skill: renders a self-contained HTML readability report of a palette — every shade with its swatch, hex, value in the palette's color space (OKLCH, LCH, Lab…), WCAG 2.2 ratio and level for light and dark text, APCA Lc and recommended usage, readability score (weight 400 / 700), best text color and contrast against the theme background, plus a global synthesis (global contrast score, WCAG AA and APCA Lc 60 pass rates, readability index, verdict, findings). The page is assembled from a Markdown template (`references/report-template.md`) and the compact `get_palette` rows, and renders itself in the browser; contrast values are read from the API, color-space values are derived with chroma-js-identical formulas
- `uicper` Phase 2.1 and `scale-palette` Step 2: the readability report is now the default preview; the inline swatches and the `preview_palette` image remain as quick-preview options
- `audit-palette` skill and `palette-auditor` agent: the audit can be exported as a readability report, with the remediations passed as recommendations

### Changed

- Contrast wording moved from WCAG 2.1 to WCAG 2.2 (the contrast criteria are unchanged)
- README: a "Third-party AI model notice" states that `generate_colors_from_prompt` forwards the user's prompt to a Mistral AI model, which writes the colors; all other tools are computed by the UI Color Palette engine
- Commits and pull requests from `palette-codegen`, `generate-code` and `generate-semantic-code` now go through the `github` MCP server (GitLab: server added by hand)
- `uicper` is no longer forced as the default agent; its description now asks Claude to delegate palette workflows to it. The README shows how to make it your default agent
- Framer MCP server: the official `https://mcp.framer.com/mcp` (OAuth) replaces the Unframer URL
- Penpot MCP server: fixed to Penpot Cloud (`https://design.penpot.app/mcp/stream`), with the MCP key sent in a `userToken` header from the sensitive `penpot_token` option instead of the URL. Self-hosted Penpot is added by hand (`claude mcp add`, see README)

### Removed

- Vendored community skills `gh-cli` and `gitlab-cli-skills`: their scripts read GitHub/GitLab tokens from the user's machine, which the Anthropic directory policy holds for review. The `github` MCP server covers the same workflows
- `settings.json` (plugin settings are accepted only from verified organizations)
- `skills-lock.json` (skills CLI lock file, now git-ignored) and `.github/CODEOWNERS`: the directory refuses package-manager lock files from non-verified organizations
- `figma-desktop` and `sketch` MCP servers: the directory accepts servers on the user's own machine only from verified organizations. Both are added by hand with one command (see README)
- `gitlab` MCP server and the `penpot_url`, `framer_mcp_url` and `gitlab_url` options: their addresses depended on user values the directory cannot check. GitLab is added by hand (`claude mcp add`, see README)

## [1.0.8] - 2026-10-18

### Changed

- Plugin icon moved into the plugin manifest folder as a PNG (replaces the SVG asset)

## [1.0.7] - 2026-10-16

### Added

- Directory listing fields in `plugin.json`: `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl`, resolving the warnings raised by the Anthropic directory review

### Changed

- `homepage` now points to `https://ui-color-palette.com/claude`

## [1.0.6] - 2026-07-25

### Fixed

- UI Color Palette MCP server URL updated to `https://mcp.ui-color-palette.com/mcp` (`.mcp.json`, README, CHANGELOG) — replaces the interim `workers.dev` URL

## [1.0.5] - 2026-06-05

### Changed

- `palette-color-systemer` agent: added Step 2.5 — explicit theme strategy choice before bindings are proposed. Two strategies are now supported: **Strategy A (primitive modes)** where `get_palette` handles all theme variations at the primitive level and semantic tokens use a single binding, and **Strategy B (semantic modes)** where each token has an explicit per-theme binding via `overrides` and the semantic collection has one mode per theme in design tools. The chosen strategy is recorded and propagated to all deploy steps (Figma, Penpot, Sketch, Framer)
- `palette-color-systemer` agent: binding proposal table now adapts to the chosen strategy — single-column (ref only) for Strategy A, two-column (light / dark) for Strategy B
- `palette-color-systemer` agent: clarified that `get_palette` resolves all theme variations at the primitive level for all themes; shade-index overrides in the color system are only for deliberate per-token design deviations (Strategy A) or expected across most tokens (Strategy B)
- `palette-color-systemer` agent: Step 7 next-actions for Figma and Penpot now pass the strategy from Step 2.5 — no longer asks the mode/set question again at deploy time
- `build-color-system` skill: Step 0 now includes a theme strategy decision (A vs B) before gathering bindings, with a comparison table; the chosen strategy is stored alongside `SystemData` and `SystemConfiguration` for use by deploy steps
- `build-color-system` skill: Workflow updated to include strategy selection as step 3, and deploy next-actions (Figma, Penpot) now reference the strategy directly

## [1.0.4] - 2026-06-02

### Changed

- MCP Servers table: Penpot entry updated to reflect the variabilized URL (the `penpot_url` option followed by `/mcp/stream?userToken=…`)
- Prerequisites: Penpot entry updated — references `/plugin config` for token setup instead of the removed penpot-mcp local install requirement
- `plugin.json`: added `penpot_url` user config key (non-sensitive) for the Penpot instance base URL; supports both Penpot Cloud (`https://design.penpot.app`) and self-hosted instances
- `.mcp.json`: Penpot server URL now composed from the `penpot_url` and `penpot_token` user options (`<penpot_url>/mcp/stream?userToken=<penpot_token>`) — base URL is no longer hardcoded

## [1.0.3] - 2026-06-02

### Fixed

- `figma/generate-variables`: arc and dark theme `gl` values are now correctly applied per mode — the normalized row model and sync behaviour explicitly state that `gl` is taken from the matching theme row, preventing light theme values from silently overwriting arc/dark mode values
- `figma/generate-styles`: same fix for paint styles — each themed style now uses the `gl` from its own theme row instead of the first row found
- `penpot/generate-tokens`: arc and dark theme `hex` values are now correctly applied per token set — each themed set uses only the rows where `themeName` matches, preventing flat hex values across all themes
- `penpot/generate-styles`: same fix for local color styles — each themed style now uses the `hex` from the matching theme row
- `palette-color-systemer` agent: clarified "primitive cascade handles it" for arc themes — shade-index overrides are only needed when the stop label must change across themes, not when the hex value already differs per mode

### Changed

- README: installation flow now leads with the Yelbolt marketplace (`/plugin marketplace add yelbolt/claude-marketplace` → `/plugin install ui-color-palette@yelbolt`); direct GitHub install moved to "Alternative"; added explicit `Update` command

## [1.0.2] - 2026-05-23

### Added

- `palette-color-systemer` agent: new specialized agent for guided semantic color system design — suggests taxonomy patterns (Role × State, Role × Prominence × State, Surface × Content, Custom), proposes intelligent default bindings derived from palette color ids and shade stops, flags unresolvable tokens, batches adjustments before calling `get_color_system`, and displays the token matrix
- `color-systemer` orchestrator: Phase 2.5 now enforces a hard primitive gate — `PaletteData` or `base` + `themes` must be in context before entering the color system phase; delegates immediately to `palette-color-systemer` instead of handling taxonomy inline
- `color-systemer` orchestrator: added `palette-color-systemer` to the specialized sub-agents list and delegation rules

### Changed

- `figma/generate-semantic-variables`: the skill now asks whether the semantic collection should use **one mode per theme** (mirrors primitive structure, enables standalone theme switching) or a **single flat mode** (theme adaptation handled entirely at the primitive level) before creating the collection
- `penpot/generate-semantic-tokens`: the skill now asks whether to create **one set per theme** (`systemName/themeName`, enables Penpot theme switching) or a **single flat set** (`systemName`, theme adaptation handled entirely at the primitive level) before generating token sets
- `build-color-system` skill: Step 7 next-action descriptions for Figma and Penpot updated to inform the user of the mode/set strategy question they will encounter at deploy time
- `palette-color-systemer` agent: Step 7 next-action descriptions for Figma and Penpot updated to match

## [1.0.1] - 2026-05-23

### Fixed

- `palette-codegen` agent: added explicit file modification permission and step-by-step GitHub/GitLab workflow (branch → commit → push → PR/MR) via `gh-cli` and `gitlab-cli-skills`
- `color-systemer` agent: added overflow rule — when `get_palette` response exceeds the token limit, `base` and `themes` are used directly for downstream tools instead of reading the overflow file
- `scale-palette` skill: added overflow handling table (code export, display, audit, design tool push) with targeted `grep` extraction strategy; removed sequential chunk-reading
- `scale-palette` skill: fixed theme configuration — `"default theme"` is now reserved exclusively for the base theme (`id: "00000000000"`, `name: "None"`); all named themes (Light, Dark, etc.) correctly use `"custom theme"` and the base theme is always included in the array
- MCP schema (`schemas.ts`): clarified `id`, `name`, and `type` descriptions for `ThemeConfiguration` to match the correct default/custom theme rules

## [1.0.0] - 2026-05-14

### Added

- Initial release: plugin configuration, `plugin.json`, MCP server wiring, and LICENSE

#### Skills

- `generate-source-colors` — generate source colors from an image URL (k-means), a natural language prompt (Mistral AI), or a base color (harmony type)
- `scale-palette` — build a full palette via `get_palette` and export as code/tokens (CSS, SCSS, Tailwind v3/v4, SwiftUI, UIKit, Compose, DTCG, CSV, Style Dictionary, …)
- `build-color-system` — build a semantic color system (`SystemData`) from a taxonomy schema and bind it to palette primitives
- `audit-palette` — audit color pairs for WCAG 2.1 and APCA compliance with a global contrast score and remediation guidance
- `manage-palettes` — browse, publish, share, update, and delete palettes on the platform
- `help` — command list and usage guide

#### Platform integration skills

- `ui-color-palette-figma` — sync palette variables, styles, and swatch board previews to Figma via MCP; includes color extraction from Figma selections
- `ui-color-palette-framer` — sync palette styles and generate previews in Framer via MCP; includes color extraction from Framer components
- `ui-color-palette-penpot` — sync palette tokens and generate swatch previews in Penpot via MCP; includes color extraction from Penpot layers
- `ui-color-palette-sketch` — sync palette variables and generate previews in Sketch via MCP; includes color extraction from Sketch layers

#### Agents

- `color-systemer` — top-level orchestrator for multi-step workflows (generate → audit → export, generate → sync to design tool, retrieve → publish → export). Configured as the default agent
- `palette-auditor` — WCAG/APCA audits, risk detection, and remediation guidance
- `palette-codegen` — normalized palette projection and code/token generation
- `palette-publisher` — published palette retrieval, publication, update, visibility management, and deletion
- `palette-transitioner` — transition from `PaletteData` to variables, tokens, styles, swatches, and preview/document artifacts in design tools

#### Community skills (bundled)

- `figma-variables-tokens-generator` — generate a fully connected Figma design token system from a chat prompt
- `penpot-uiux-design` — create professional UI/UX designs in Penpot using MCP tools
- `sketch-implement-design` — translate Sketch layers into production-ready code
- `gh-cli` — GitHub CLI comprehensive reference
- `gitlab-cli-skills` — GitLab CLI command reference and workflows

#### MCP servers

- UI Color Palette (`https://mcp.ui-color-palette.com/mcp`) — core palette engine
- Figma remote (`https://mcp.figma.com/mcp`)
- Figma Desktop (`http://127.0.0.1:3845/mcp`)
- Penpot (`npx mcp-remote http://localhost:4401/sse`)
- Sketch (`http://localhost:31126/mcp`)
- Framer (user-specific URL)
- GitHub (`https://api.githubcopilot.com/mcp/`)
- GitLab (user-specific instance URL)
