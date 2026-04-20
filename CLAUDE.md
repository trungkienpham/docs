# KiotViet Codebase - Claude Code Instructions

## CRITICAL RULES

### Documentation Policy
- **NEVER** create .md files for analysis, summaries, bug reports, or task lists without explicit user permission
- Present findings directly in chat

### Resource Label Rules
| Project Type | System | Location | Access Pattern |
|---|---|---|---|
| Backend (.NET) | KVMessage .resx | `kiotviet-resources/` | `KVMessage.{key}` |
| POS Frontend | gettext .po | `kiotviet-pos.kv-app-retailer/po/` | `translate` directive |
| Manager Legacy | Own system | `kiotviet-manclient/KiotViet.Spa/` | Own localization |
| Modern Manager | @ngx-translate | `kv-man-app-v3/assets/i18n/` | `{{ 'KEY' \| translate }}` |

- **NEVER** hardcode user-facing strings. **NEVER** use kiotviet-resources in frontend projects.
- Backend resources: only **Vietnamese** and **English**. Always update `.Designer.cs` when adding new keys.

### CSS Policy
- **NEVER** modify CSS/SCSS files. Reuse existing classes; for new elements, add class names but zero CSS rules.

### Database Policy
- Edit **original .sql source files** directly in `kiotviet-retail-database`
- **NEVER** generate liquibase migration scripts — user creates those manually
- Always include `RetailerId` column for shard tables

### Multi-Tenant Safety
- Every database query **MUST** filter by `RetailerId`
- Missing this filter = data leak across ALL retailers

### Code Patterns
- Use ServiceStack `Service` classes, NOT Web API controllers
- Use service layer for DB access, NOT DbContext in controllers
- Use AngularJS 1.5 syntax in legacy projects, NOT Angular 2+
- Property injection in API classes, constructor injection in modern .NET
- Error messages via `KVMessage.{key}`, never hardcode strings

---

## Efficiency Rules

### Rule 0: Auto-Route Every Task
**On EVERY new task, BEFORE doing anything else, determine the workflow:**
1. **Bug/Error/Issue** → use `/fix-bug` (includes triage + trace + fix)
2. **New feature/Story** → use `/dev-feature` (includes triage + plan + implement)
3. **Just need info** → use `/jira-ticket`
4. **User already specified the repo** → go there directly

These orchestrator skills handle triage automatically — you do NOT need to identify the repo yourself. Just invoke the right skill and it will route.

### Rule 1: Never Read Code Without a Target
**Do NOT read any source code until the target repo is identified.**
The orchestrator skills (`/fix-bug`, `/dev-feature`) identify the target in Phase 1 by:
1. Checking Jira ticket **components field** (most reliable signal)
2. Matching keywords to repos
3. Asking the user if ambiguous

### Rule 2: Scope Searches Narrowly
- **NEVER** grep/glob across all repos from `E:\Code_Project\`
- Scope to identified target: `path: "E:/Code_Project/{repo-name}"`
- Use subagents (Explore type) for heavy exploration — keeps main context clean

### Rule 3: Use the Right Workflow Skill
| Situation | Skill |
|---|---|
| Bug/error/issue | `/fix-bug` (auto-triages) |
| New feature/story | `/dev-feature` (auto-triages) |
| Just need ticket info | `/jira-ticket` |
| Just need a plan | `/plan-feature` |
| Know the repo already | `/work-on` (context-load in fork) |

### Rule 4: Layer Order
Implementation: `Database → Entity → Service → API → Resources → Frontend`
Build chain: `resources → core → feature toggles → APIs → frontends`

### Rule 5: Confirm Before Coding
- Present diagnosis/plan BEFORE writing code. Wait for user confirmation.

### Rule 6: Core Branch Awareness
| Target API | Required Core Branch |
|---|---|
| kv2.kv4forDev | `master`/`develop` |
| kiotviet-api.mobile | `develop_mobile` |
| kiotviet-api.public / kiotviet.internalapi | `develop_public` |

### Rule 7: Minimize Context
- `work-on-*` skills run in `context: fork`
- Use subagents for searching, main context for decisions and coding
- Read only specific files/lines needed, not entire directories

---

## Quick Diagnosis

| Symptom | Cause | Fix |
|---|---|---|
| White screen | Missing build | `npm run build:dev` |
| 404 on API | Route mismatch | Check `[Route]` attribute |
| 401 Unauthorized | Auth/permission | Check `[RequiredPermission]` |
| 500 error | Service exception | Check Serilog logs |
| Wrong translation | Missing key | Check KVMessage / .po files |
| Stale behavior | DLLs not synced | Rebuild core + copy DLLs |

---

## Shared References (on-demand, NOT loaded every turn)

| Reference | Purpose | Used By |
|---|---|---|
| `references/architecture.md` | System overview, dependency graph, project map | plan-feature, check-dependencies |
| `references/project-routing.md` | Keyword→repo→branch mapping, build scripts | All skills (triage phase) |
| `references/dotnet-patterns.md` | Deep .NET/ServiceStack/EF6 code patterns | work-on, new-api-endpoint, review-code |

---

## Skills (14 total)

### Orchestrators (auto-triage, auto-route)
- **/fix-bug** — Bug workflow: triage → trace → diagnose → fix → verify
  - `references/common-issues.md` — KiotViet-specific bug patterns
- **/dev-feature** — Feature workflow: triage → plan → implement → verify
  - `references/layer-checklist.md` — Structured layer impact analysis
  - `references/verification-checklist.md` — Post-implementation verification

### Task-Specific
- **/jira-ticket** — Load Jira ticket context
- **/plan-feature** — Plan across affected layers (uses shared references)
- **/new-api-endpoint** — Create ServiceStack endpoints (uses dotnet-patterns.md)
- **/trace-bug** — Diagnose through request flow
- **/review-code** — Review against conventions (uses dotnet-patterns.md)
- **/extract-legacy-logic** — Extract business rules
- **/work-on [project]** — Context-load any project (runs in isolated fork)
  - `references/dotnet-api.md` — ServiceStack API project patterns
  - `references/dotnet-core.md` — kiotviet-core service/entity patterns
  - `references/dotnet-modern.md` — .NET 8 Clean Architecture + CQRS
  - `references/frontend-legacy.md` — AngularJS 1.5 (POS + Manager)
  - `references/frontend-modern.md` — Angular 18 (Modern Manager)

### Utilities
- **/build-and-sync** — Build core + sync DLLs
- **/check-dependencies** — Dependency impact + rebuild order
- **/add-resource-label** — Add localization labels
- **/add-feature-flag** — Create feature toggles
- **/sync-instructions** — Sync CLAUDE.md files

---

## Per-Project Instructions

Each sub-project has its own `CLAUDE.md` with project-specific patterns. Tracked clones in `.claude/instructions/`.
Use `/sync-instructions` to re-sync after edits.
