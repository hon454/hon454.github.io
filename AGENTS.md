# Repository Guidelines

## Project Overview

Firefly is a feature-rich static blog theme built with Astro 7, Svelte 5 islands,
and TypeScript. It is a fork of Fuwari with multilingual content support and
extended blog, media, and personalization features.

## Project Structure & Architecture

Main source code lives in `src/`: routes in `src/pages`, layouts in
`src/layouts`, reusable UI in `src/components`, styles in `src/styles`, content
in `src/content`, helpers in `src/utils`, i18n in `src/i18n`, and custom
Markdown/HTML plugins in `src/plugins`. Static files served directly belong in
`public`, source-managed images in `src/assets`, documentation in `docs` and
`Firefly-Docs`, and build automation in `scripts`.

### Astro + Svelte Hybrid

- Use `.astro` components for static content and layouts.
- Use `.svelte` components for interactive UI such as search, settings,
  pagination, and archives; mount them with the appropriate `client:*`
  directive.
- Swup.js provides SPA-like page transitions across multiple container targets.

### Configuration

Features are toggled and configured through TypeScript modules in `src/config`,
with matching definitions in `src/types`. Prefer exports from the
`src/config/index.ts` barrel and imports from `@/config` when available. Keep
config modules and their types aligned.

Important configuration modules include:

- `siteConfig.ts`: core site settings, theme, pages, and pagination.
- `sidebarConfig.ts`: sidebar layout and widget ordering.
- `commentConfig.ts`, `analyticsConfig.ts`, and `fontConfig.ts`: feature-specific
  settings.

The layout system is centered on `Layout.astro`, which owns the HTML shell,
theme initialization, analytics, and Swup hooks, and `MainGridLayout.astro`,
which owns the page grid, sidebars, navbar, wallpaper, and footer.

### Content Collections

`src/content.config.ts` defines:

- `posts`: Markdown/MDX blog posts with metadata such as title, publication
  date, tags, category, draft, pinned, password, and comments.
- `spec`: special pages such as the about page and guestbook.
- `dynamic`: Markdown microblog entries with publication date, pinned state,
  and location.

## Blog Writing Guidance

For tasks that create, rewrite, polish, or review authored blog content in
`src/content/posts`, or when the user asks for the established hon454 voice:

- Always read `.agents/docs/blog-writing/voice-profile.md` first.
- For drafting or creating a post, then read `.agents/docs/blog-writing/writing.md`.
- For editing or auditing existing prose, then read `.agents/docs/blog-writing/editing.md`.
- Read `.agents/docs/blog-writing/examples.md` only when examples would help resolve
  voice or genre choices.
- For posts in the `에이전틱 게임 개발 워크플로우` series, also read
  `.agents/docs/blog-writing/series/agentic-game-dev-workflow.md`. It holds the
  series decisions and per-post plan, not voice rules.
- Before handing off changed prose, read `.agents/docs/blog-writing/evaluation.md`
  and perform its contextual review.

The files in `.agents/docs/blog-writing/` are the single source of truth for blog
voice and editing policy. Do not duplicate those rules in skills or invoke a
general humanizer as a required stage.

### Post Dates

- Post lists sort by the `published` value alone. When another post already
  has the same publication date, write `published` with a time, for example
  `2026-11-09T21:40:00+09:00`, so the newer post sorts first. A date-only
  value ties with the other post and falls back to file-name order.

### Post Tags

- Use English lowercase kebab-case for post `tags` (e.g. `agent-skill`).
- Reuse existing tags for the same concept and remove duplicates within each post.

### Path Aliases

`tsconfig.json` maps `@components/*`, `@assets/*`, `@constants/*`, `@utils/*`,
`@i18n/*`, and `@layouts/*` to their corresponding `src` directories, and
`@/*` to `src/*`.

## Career Document Guidance

Before creating, rewriting, polishing, or reviewing the following content, read
[Career Document Guidelines](docs/career-document-guidelines.md):

- Resume: `src/content/spec/resume.md`
- CV (career description): `src/content/spec/cv.md`
- Portfolio: `src/content/spec/portfolio.md`
- Project articles: `src/content/projects/`

Use that document as the single source of truth for their purpose, scope, and
cross-document consistency. Keep the writing rules there rather than duplicating
them here. Blog posts remain subject to Blog Writing Guidance above.

## Build, Test, and Development Commands

Use `pnpm`; the `preinstall` script enforces it. The exact runtime and package
manager requirements in `package.json` are authoritative; the current minimum
Node.js version is 22.23.0.

- `pnpm dev` or `pnpm start`: run the Astro development server at
  `localhost:4321`.
- `pnpm preview`: preview the production build locally.
- `pnpm check`: run Astro diagnostics.
- `pnpm type-check`: run TypeScript with `--noEmit --isolatedDeclarations`
  across `src` and `scripts`.
- `pnpm format`: format `src` and `scripts` with Biome.
- `pnpm lint`: run Biome checks and fixes on `src` and `scripts`.
- `pnpm build`: run the complete production pipeline and write output to
  `dist`.
- `pnpm new-post <filename>`: scaffold a blog post.
- `pnpm new-dynamic <content>` or `pnpm new-d <content>`: scaffold a dynamic
  microblog entry.
- `pnpm lqips`: regenerate `src/constants/lqips.json`.

The production pipeline runs LQIP generation, optional VNDB cover generation,
the Astro build, unused Pio asset pruning, font subsetting, inline script
minification, and Pagefind indexing. Treat the `build` script in `package.json`
as the source of truth for its exact order.

LQIP data in `src/constants/lqips.json` is generated and committed. Icon data
in `src/constants/icons-data.json` is also committed and consumed by
`src/components/common/Icon.svelte`, but it is not generated by the current
build pipeline.

`generate-vndb-covers.ts` writes downloaded covers to the gitignored
`public/vndb-covers` directory and no-ops unless VNDB is configured for static
cover downloads. `prune-pio-assets.ts` removes disabled Live2D or Spine assets
from `dist` after Astro copies `public`.

## Scroll Performance Constraints

Scroll-linked work in `src/utils` is rAF-throttled and must remain inexpensive
on mobile.

- `fullscreen-wallpaper-utils.ts` quantizes `--fullscreen-blur` to 2 px steps
  and caches the `--overlay-blur` maximum, refreshing it through a
  `MutationObserver` on `#wallpaper-wrapper`. Avoid per-frame
  `getComputedStyle` calls or continuous full-screen `filter: blur()` writes.
- `grid-layout-utils.ts` keeps `updateSidebarStickySpacing()` on the per-scroll
  path. It must not perform layout reads such as `offsetHeight`. Cache sidebar
  top-container visibility through `refreshSidebarStickyState()` during
  initialization or navigation.
- The fullscreen blur ramp can be disabled per device through
  `backgroundWallpaper.fullscreen.blurRamp.enable.{desktop,mobile}`. When it is
  disabled, fullscreen mode has no blur on that device and the corresponding
  settings control is hidden. Keep the matching `Firefly-Docs` documentation
  synchronized.

## Post Cover Images

Generate or edit blog covers, illustrations, and technical diagrams only when
the user explicitly requests that image work. Writing, polishing, reviewing,
publishing a post, or syncing upstream does not authorize image generation.
When the user requests blog image work, first read
[Blog Image Guidelines](docs/blog-image-guidelines.md). Do not load that guide
as a routine stage of blog writing or infer a generation request from it.

Post-card covers use centered cropping. Keep text, logos, and other essential
content near the center with sufficient padding, and verify new covers in both
list and grid layouts.

## Coding Style & Naming Conventions

Biome is the formatter and linter. It uses tabs for indentation and double
quotes for JavaScript and TypeScript strings. Astro, Svelte, and Vue files have
selected relaxed lint rules configured in Biome.

Keep Astro and Svelte components in `PascalCase` (`PostCard.astro`,
`Search.svelte`), configuration modules in `camelCase` ending with `Config.ts`,
and utilities in descriptive kebab case such as `date-utils.ts`. The
`scripts/subset-font.d.ts` file is a hand-written ambient declaration for the
untyped `subset-font` package. Avoid unrelated formatting churn.

## Testing Guidelines

There is no dedicated unit-test framework configured. Before submitting
changes, run `pnpm check`, `pnpm type-check`, and `pnpm build` for rendering,
content, or generated-asset work. For visual or interactive changes, verify
with `pnpm dev` or `pnpm preview` and describe the results in the PR.
Attach or upload screenshots only when the user explicitly requests screenshot
attachments. Local screenshots may be used for QA, but do not commit them or
include them in PR descriptions or comments without that request. Name future
tests near the feature they cover, using the local file name as the stem.

A versioned pre-commit hook in `.githooks/pre-commit` runs `biome ci ./src`, the
same check as the Code quality workflow. `pnpm install` enables it through the
`prepare` script, which sets `core.hooksPath`. This check also lints SVG files
under `src`, which need a non-empty `<title>`. Fix reported errors instead of
bypassing the hook with `--no-verify`.

## Deployment

- Vercel is configured through `vercel.json`.
- Cloudflare Workers is configured through `wrangler.jsonc`; use the
  `CF_WORKERS` environment variable where required.
- Production output is written to `dist`.

## Git & GitHub Workflow

- Use Conventional Commits for every commit. Follow
  `type(optional-scope): imperative summary`, using focused types such as
  `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, or `chore`.
- This repository uses `main` as its default branch. The `CuteLeaf/Firefly`
  upstream repository uses `master`. Always name the branch explicitly when
  fetching or integrating upstream changes. Treat `origin/main` as the PR base
  and `upstream/master` as the upstream source.
- Work on a focused feature branch, keep commits and PRs scoped to one concern,
  and never push changes to `upstream`.

### Template Upstream Updates

This repository was created from a GitHub template and does not share Git
history with `upstream`. Treat Firefly updates as vendored source updates.

- Never merge or rebase `upstream/master` directly into `main`, and do not use
  `--allow-unrelated-histories` to connect their histories.
- Start an update branch from `origin/main`. Read the latest
  `Upstream-Target` commit trailer and use it as the base revision for the next
  update.
- Apply only the upstream delta between that base revision and the new target,
  using three-way conflict resolution where necessary. Preserve local content
  and configuration intentionally.
- Record the complete update as exactly one
  `chore(upstream): sync Firefly to <short-sha>` commit with
  `Upstream-Repository`, `Upstream-Base`, and `Upstream-Target` trailers.
- Every upstream update includes writing a corresponding blog post in
  `src/content/posts/`, unless the user explicitly asks to skip it. A request
  to proceed with an upstream update authorizes writing and publishing the post without a
  separate request. Read and follow the Blog Writing Guidance above, including
  the upstream-update genre rules in `.agents/docs/blog-writing/writing.md`
  and the final contextual review in `evaluation.md`. Base the post on the
  changes actually applied and validation actually performed. Publish it with
  `draft: false` as part of the update unless the user explicitly requests a
  draft. This workflow provides publication authorization under the general
  Blog Writing Guidance. Include the post in
  the update PR and its validation; if committed separately, use a focused
  `docs` commit while retaining exactly one vendor-update commit.
- Run `pnpm check`, `pnpm type-check`, and `pnpm build`, then update `main`
  through a PR. Do not force-push `main` during routine updates, and merge
  without adding a separate merge commit so one vendor-update commit remains.

### Pull Request Guidelines

- Write every PR title in Conventional Commit style, for example
  `feat: add archive filters` or `ci: target the main branch`.
- Use English Markdown section headings in PR descriptions and write the
  explanatory content under them in Korean. Include at least `## Summary`,
  `## Changes`, and `## Validation`; add `## Notes` or `## Breaking Changes`
  when relevant. Keep commands, paths, and identifiers in their original form.
- When contributing to the upstream project, use English for PR titles,
  descriptions, comments, and review replies.
- Record validation commands and results in the PR body, link related issues
  when available, and report known failures rather than omitting them.
- Do not upload or attach screenshots to a PR unless the user explicitly requests
  screenshot attachments. A request to create or update a PR, or a visual change
  by itself, does not authorize screenshot attachments. Omit the Screenshots
  section unless attachments were explicitly requested.
- Discuss major features or design changes in an issue or discussion before
  implementation.

## Security & Generated Files

Do not commit secrets, tokens, or service keys in configuration files. Keep
deployment-specific values in the target platform environment. Review generated
or build-related files such as `dist`, `src/constants/lqips.json`, and
`src/constants/icons-data.json` before committing them.
