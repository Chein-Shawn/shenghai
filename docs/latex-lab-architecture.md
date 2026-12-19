# Aztex web tool

The web interface, installed app name and icons use Aztex. TeXlyre attribution, AGPL license and source links appear in About Aztex. Existing report storage identifiers remain compatible. No native app strings or screens are changed by this separate branding update.

The existing homepage and native app remain unchanged. A Pages workflow fetches the separate AGPL source repository [Chein-Shawn/Aztex](https://github.com/Chein-Shawn/Aztex), builds it with pinned dependencies and adds `/latex/` to the existing `docs/` website. Corresponding modified source is included at `/latex/source.zip`.

## C4 review

- People: report initiator and collaborators, each using GitHub sign-in and private-repository write permission.
- Static website: the owner's GitHub Pages serves editor code, template, fonts and browser compiler assets; Actions performs deployment builds.
- Browser: IndexedDB local copies, Yjs/WebRTC peer editing, source comparisons, Git backup creation, WASM LaTeX compilation and PDF preview.
- Owner's Cloudflare: thin OAuth broker, authenticated connection signaling, metadata-only membership checks and signed GitHub push notifications. The deployment uses only `SignalHub`; no central report/user database.
- User's GitHub: private report source, attachments, history and Yjs recovery checkpoints. Browsers transfer these directly to GitHub using a user access token kept only in memory.
- Optional local helper: official Codex CLI uses the user's ChatGPT subscription, produces reviewed edits; model computation occurs at OpenAI.

All browsers can save local copies and manually back up. One online browser is elected to auto-commit, with handoff after departure. Every commit checks remote versions and updates the branch without force. External differences pause backups for review. All browsers closed means no background Git worker continues. No paid TURN relay is enabled, so restrictive networks can prevent live peer editing.

The app still uses owner resources for static downloads, builds, OAuth, signaling and permission verification. It does not compile user reports or proxy their assets through Cloudflare. Full ownership/privacy/limits and local versus live validation evidence: [Aztex architecture](https://github.com/Chein-Shawn/Aztex/blob/main/docs/VOCALDIVE_ARCHITECTURE.md).

## Localization review

The separate web tool adds Traditional Chinese and English onboarding/status/review copy while retaining upstream advanced translations. This change adds no native app screens or strings; its fourteen shipped locales and localization-free core are unchanged. The existing bilingual website is copied without editing its text.

## Deployment status

The static editor is published at `/latex/` and the configured peer API is deployed at `lab-api.vocaldive.com`. The GitHub App is installed only on the owner's private example report. Live health, origin restrictions and actual GitHub source/recovery writes with stale-commit rejection passed. Interactive user OAuth and first report initialization are still pending; API-level checks do not establish the complete browser workflow.

The Pages workflow rebuilds website assets and deployment changes, excluding Markdown-only documentation commits to avoid unnecessary compiler builds. Source changes in the separate Aztex repository require an intentional deployment workflow run.

## Aztex onboarding update (2026-12-20)

A small information button beside GitHub sign-in and repository authorization opens concise function mappings, the user/app permission intersection and an A/B private repository example. Aztex sign-in explains the three standard GitHub authorization statements and shares navigation with the report list. The list offers search, recent reports, sorting, and in-app connect/create actions. Browsers list installed private writable repositories and call GitHub directly to create a private repository; this adds no Cloudflare report endpoint or user database. The deployed App currently needs the narrow Repository creation write permission enabled before creation can be used. The UI indicates this capability rather than silently requesting broader administration access.

Same-tab GitHub authorization preserves a short-lived report draft in sessionStorage. The fixed OAuth callback returns with a completion marker; the browser reloads authorized repositories before opening a previously chosen project. App installation updates additionally require the owner to enable Redirect on update in official GitHub settings. No URL parameter grants repository access.

Editor backup state remains visible; sharing/history controls move to one menu. AI, compile and settings remain accessible. Traditional Chinese and English web copy were updated; native app locales remain unchanged. New component/service tests, TypeScript and production build pass. This revision has no new visual browser QA or completed real-user OAuth claim.

Initialization now reports actual transfer bytes and file stages, releases only its own failed reservation, and preserves recoverable local template data. The dashboard header is constrained to its main column; the separate app icon uses an Aztex Sun Stone illustration. These add no central report storage. Traditional Chinese and English copy are updated; native app locales remain unchanged.
