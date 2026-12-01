# Honorare — Decisions

A consolidated list of the important decisions taken. Each one has a short rationale and a trigger for revisiting it.

## Product and scope

### D-001: The product is named Honorare

Checking INPI/domain availability is the owner's responsibility and is still pending. In code, packages, and infrastructure, use `honorare` (lowercase) and `Honorare` (PascalCase).

**Revisit:** if INPI or the domain compromises it.

### D-002: The MVP focuses on UNIMED

The structure is pluggable (`IPricingRuleSet`) for other operadoras, but the initial implementation covers UNIMED only. Each Unimed Singular is a separate `Operadora` in the model.

**Revisit:** when the first customer asks for another operadora.

### D-003: Manual entry in the MVP, OCR in phase 2

The current customer uses spreadsheets. The MVP replicates the manual flow. OCR via a multimodal LLM (already validated by the owner) arrives in phase 2.

**Revisit:** after the MVP stabilizes, once 100+ guias/month make typing a bottleneck.

### D-004: PWA instead of Flutter

The customer wanted a native app "because a competitor has one". Decision: PWA first (it installs like an app, with a home-screen icon). Flutter as phase 2 if real usage justifies it and the customer wants store presence.

**Trade-off:** no distribution through the App Store / Google Play; no iOS biometrics in the MVP.

**Revisit:** after 6 months of real PWA usage, with adoption-rate data in hand.

### D-005: SaaS billing lives outside the system in the MVP

A single customer. The subscription is billed by manual boleto/PIX under a direct contract. Blocking a delinquent customer happens through the `Tenant.Status` field, edited manually by the admin.

**Do not implement:** a gateway, webhooks, plans, automatic NFS-e, trials.

**Revisit:** once there are 3+ paying customers, or when the manual operation becomes a bottleneck.

## Architecture

### D-006: Stack — .NET 10 + Angular + PWA + Postgres

.NET 10 backend with EF Core. Angular frontends for the admin web and the physician PWA. PostgreSQL as the database. pnpm for JS/TS.

**Revisit:** if there is a strategic decision to change the stack (unlikely during the MVP).

### D-007: A single monorepo

One repository with `apps/`, `packages/`, `infra/`, `tools/`, `docs/`. pnpm workspaces for JS; the backend is managed by the dotnet CLI outside the workspaces.

**Do not use Nx/Turborepo in the MVP** — the complexity does not pay off.

**Revisit:** once there are 5+ apps/packages and real pain in managing them.

### D-008: Bounded contexts — Identity, Catalog, Faturamento, Reporting

Four bounded contexts in the backend, inside a single solution. App is the composition root.

Hierarchical dependency: `Reporting → Faturamento → Catalog → Identity`. Never the reverse.

**Revisit:** if a responsibility shows up that fits none of the four.

### D-009: Faturamento (Portuguese), reserving Billing for the SaaS

The current bounded context for billing against operadoras is called `Faturamento`. The name `Billing` is reserved for a future SaaS-subscription context.

Mixing English (`Identity`, `Catalog`, `Reporting`) with Portuguese (`Faturamento`) is a deliberate decision — `Faturamento` resonates with the industry's vocabulary.

**Details in ADR-005.**

### D-010: Multi-tenant from day 1

Every operational entity has a `TenantId`. A global query filter in EF Core enforces it. Even with a single customer, the multi-tenant structure is non-negotiable (LGPD + the near future).

**Do not revisit.** This is a foundational decision.

### D-011: A single DbContext

One `AppDbContext`, with configurations per bounded context in separate folders. Do not use one DbContext per context.

**Revisit:** if cross-context transactions become painful (unlikely at this size).

### D-012: A fresh schema, no legacy data migration

The current system is in testing (not production). We are free to rewrite the schema from scratch. Old data will not be migrated.

### D-013: No procedure versioning in the MVP

The procedure table can be replaced wholesale on re-import. A snapshot of the values used is stored in each `Calculo` to guarantee historical explainability even without formal versioning.

**Revisit:** if the customer disputes historical values after a table change.

### D-014: URLs by subpath — `/admin/`, `/app/`, `/api/v1/`

The same domain, with Nginx routing subpaths. Not subdomains.

**Trade-offs:** a PWA on a subpath is more fragile (service worker scope, base href, iOS); auth cookies are shareable; one SSL certificate.

**Revisit:** if the PWA hits structural problems with the subpath.

### D-015: The API is versioned as `/api/v1/` from the start

The backend and its clients (admin Angular, PWA Angular, a future Flutter app) are not deployed together. Backward compatibility requires versioning from the outset.

### D-016: OpenAPI as the source of truth

The backend generates OpenAPI; the TypeScript client is generated automatically into `packages/api-contracts/`. Both Angular apps consume it via `workspace:*`. **No hand-written HTTP client.**

### D-017: Two separate Angular apps (admin-web, medico-pwa)

Not a single Angular app with lazy loading. Rationale: PWA configuration, bundle size, distinct mental contexts, independent deployment.

**They share:** `@honorare/api-contracts` only.

## Design principles

### D-018: Radical YAGNI

Do not add a pattern without concrete present-day pain:

- No CQRS, no MediatR
- No repository (EF Core already is one)
- No AutoMapper (manual mapping)
- No Clean Architecture with physical layers

### D-019: No speculative interfaces

One class = one implementation. An interface only with multiple real implementations.

**Legitimate exceptions:**

- `IPricingRuleSet` (UNIMED is the first of several planned operadoras)
- `IGatewayPagamento` (future, once `Billing` is created)

### D-020: Flat structure per context

Subfolders inside a bounded context only when the file count justifies them. Do not create `Domain/`, `Application/`, `Infrastructure/`.

## Validation

### D-021: 15–20 real UNIMED cases as the gold standard

The calculation engine is validated against the customer's real, already-paid guias. Those cases live in `Faturamento.Tests/Calculo/CasosReais/` and are the source of truth — not the rules documentation.

**Critical open item:** obtain those cases before implementing the engine.

## Tooling

### D-022: Claude Code with a tight scope per task

Every prompt: limited scope, an explicit definition of done, "don't improve things in passing". Investigation before action. Migrations always reviewed, never applied automatically.

### D-024: Google OAuth 2.0 as the only authentication method in the MVP

No passwords, no magic links, no MFA, no email invitations. Users are pre-registered by the SaaS admin (email + role); the `GoogleId` is associated on the first login. `PasswordHash` is always null.

**Rationale:** it eliminates the entire password attack surface; the Brazilian B2B audience has high Google Workspace/Gmail penetration; the Google provider is built into ASP.NET Core Identity with no extra infrastructure.

**Revisit:** when a user without a Google account shows up (add a magic link as a fallback), or when volume justifies MFA.

**Do not implement in the MVP:** magic links, passkeys (WebAuthn), additional social logins (Apple/Microsoft), self-service account recovery, email invitations.

### D-025: Three fixed roles — SaasAdmin, TenantAdmin, Medico

No fine-grained per-resource RBAC. Roles are sufficient for an MVP with a single customer.

| Role          | Access            | Isolation                              |
| ------------- | ----------------- | -------------------------------------- |
| `SaasAdmin`   | Global SaaS panel | None                                   |
| `TenantAdmin` | Tenant panel      | `TenantId` via the global query filter |
| `Medico`      | Physician PWA     | `TenantId` + an explicit `MedicoId`    |

JWT claims: `sub`, `role`, `tenant_id` (absent for SaasAdmin), `medico_id` (present for Medico only).

**Revisit:** when there are multiple profiles within one tenant (e.g. a read-only admin vs. a write admin).

### D-026: `ICurrentUser` as the only bypass point for the global query filter

`AppDbContext` injects `ICurrentUser` (a scoped service). The `TenantId` global query filter checks `ICurrentUser.IsSaasAdmin` before filtering. No other mechanism may bypass the filter.

`MedicoId` isolation does not use a global filter — it is an explicit `Where` on the physician endpoints, to avoid interfering with administrative queries.

**LGPD rule:** every SaaS admin route that touches a specific tenant's data takes `tenantId` as a route parameter and validates its existence — this guarantees auditability without breaking isolation.

**Revisit:** never — this abstraction is simple and works for any future expansion of roles.

### D-027: `ApplicationUser` does not implement `ITenantEntity`

`ApplicationUser` is managed globally (the SaaS admin needs to reach users in any tenant). The `TenantId` global query filter **does not apply** to it.

Any code querying `_db.Users` in a tenant context (e.g. `AdminService`) must include `.Where(u => u.TenantId == tenantId)` explicitly. Omitting that filter is an LGPD leak.

**Revisit:** never — it is an intentional structural exception to the multi-tenant model.

### D-028: The role is derived dynamically, it is not a database column

`AuthService.DeriveRole(user)` encapsulates the logic: `TenantId == null → SaasAdmin`, `MedicoId != null → Medico`, `else → TenantAdmin`. Always use that static method — never read a `Role` column, which does not exist.

**Revisit:** when a fourth role appears (it would require new logic in the method and a new JWT claim).

### D-029: A TenantAdmin cannot deactivate themselves

`AdminService.UpdateUserStatusAsync` rejects with `ForbiddenError` when `userId == currentUser.UserId && !isActive`. This prevents accidental self-lockout — the SaaS admin is the only one who can deactivate a TenantAdmin, via the SaaS panel.

**Revisit:** never — it is a security rule with no legitimate exception.

### D-030: `Procedimento` is per tenant (no global table)

Each billing company keeps its own procedure table. There is no shared global CBHPM table in the MVP.

**Rationale:** each Unimed Singular may use a specific version of the CBHPM table in force; tenants need to enable/disable codes for their own workflow; custom internal fields are anticipated.

**Revisit:** if real demand appears for a global table shared across tenants.

### D-031: `Porte` is stored as a string (not an enum)

The `Procedimento.Porte` field is `string(4)`, not an enum.

**Rationale:** CBHPM has ~17 surgical portes; a string avoids maintaining an enum every time new portes appear. Semantic validation belongs to the calculation domain, not to the database.

**Revisit:** never — a convenience decision with no real cost.

### D-032: `TipoRuleSet` is stored as a string in the database

`.HasConversion<string>()` in EF Core for the `tipo_rule_set` column.

**Rationale:** direct readability in the database without a JOIN; it makes debugging and ad-hoc queries easier. The enum stays in the code for type safety.

**Revisit:** never.

### D-033: CSV import with upsert (`ExecuteUpdate` + `AddRange`)

The `POST /api/v1/admin/procedimentos/importar-csv` endpoint upserts by `(TenantId, CodigoTuss)`.

**Rationale:** it allows re-importing the complete table without losing data; it removes the need for incremental synchronization; D-013 (no versioning in the MVP).

**Revisit:** once table versioning exists (F2.3 or post-MVP).

### D-034: Hard delete in the MVP for Operadora and Procedimento

No soft delete on the `Operadora` and `Procedimento` entities. `ExcluirAsync` is a physical DELETE, with a TODO to block it when an associated `Guia` exists (F3.1).

**Rationale:** there are no guias yet; soft delete adds complexity with no real benefit in the MVP.

**Revisit:** when implementing F3.1 — the TODO in the service must become a real validation.

### D-037: The `OrdemProcedimento` enum was replaced by `PercentualOrdem decimal`

The `OrdemProcedimento` enum (Único/Principal/SecundarioMesmaVia/SecundarioViaDiferente) was abolished in F3.8. `ItemGuia.PercentualOrdem decimal` stores the factor directly (e.g. 1.0, 0.7, 0.5, 0.4). `OrdemProcedimentoModifier` applies the value with no conditional logic.

**Rationale:** UNIMED's analytical CSV has progressions beyond the 2nd procedure (100%/70%/50%/40%/30%/20%/10%), and each Unimed Singular may have its own progression. A fixed enum did not represent that reality; a decimal, parameterizable through `TabelaOrdemOperadora`, solved it.

**Revisit:** never — the enum is not coming back. Adding new positions is just adding rows to `TabelaOrdemOperadora`.

### D-035: The CSV separator is `;` (semicolon)

The import format uses `;` instead of `,`.

**Rationale:** Excel and LibreOffice spreadsheets in a Brazilian locale export `;` by default. Using `,` would force a manual conversion before upload.

**Revisit:** never — it is the target audience's convention.

### D-036: The Operadora and Procedimento screens live in `admin-web` (not the SaaS panel)

Operadoras and procedures are tenant data, managed by the `TenantAdmin`.

**Rationale:** each tenant has its own operadora configuration and procedure table; the SaaS admin does not need to manage that.

**Revisit:** never — a clear separation-of-responsibilities decision.

### D-038: A successful determination is a mandatory prerequisite for creating a guia

> **Amendment (D-044, 2026-06-08):** the part about the deflator was reverted. `DeflatorPrestador` was
> removed entirely (always 100% in practice) and `SemDeflator` no longer exists. The `SemDeflator`
> rejection reason and the deflator pre-validation in the import no longer apply. The rest of this
> decision (rejection on `SemTabela`/`Indeterminado`, pre-flight, exceptions) remains in force.

No guia can be created or updated unless **every item is calculated successfully** by the engine (`SituacaoApuracao.Calculado`). The engine runs pre-flight with temporary IDs before anything is persisted. If any item returns `SemTabela` or `Indeterminado`, the operation is rejected with a descriptive message stating how many items failed and why.

**Intentional exceptions:**

- **Package** guias (`EhPacote = true`) have `ValorApurado` filled in manually — the determination is not invoked.
- Operadoras with `TipoRuleSet.Nulo` are exempt — they have no calculation engine.

**Revisit:** see D-044 for the removal of the deflator.

### D-039: `ACRESCIMO = 0,00%` in the UNIMED CSV is not urgency

The `ACRESCIMO` column of the UNIMED analytical CSV holds `0,00%` on most lines (no urgency) and `30,00%` on lines with an urgency uplift. The field is not a boolean — it is a percentage. Only values **strictly greater than zero** activate the `EhUrgencia` flag on `ItemGuia`.

Detecting urgency by the presence of any non-empty string caused every guia to be incorrectly marked as urgent, inflating `ValorApurado` by 30% without cause.

**Revisit:** if UNIMED starts using uplift values other than 0% and 30%.

### D-040: `POST /recalcular` for synchronization after catalog changes

The `POST /api/v1/admin/guias/{id}/recalcular` endpoint discards the existing `Calculo`, clears `ValorApurado` on every item, and re-runs the engine. It is needed when:

- A deflator or table is added after the guia was already created (legacy guias from before D-038).
- Catalog values are corrected and the calculation needs updating.

Recalculation does not change `ValorLiquidado` (set via CSV import or inline editing — not by the engine) nor the guia's status.

**Package guias:** recalculation is rejected with an error — `ValorApurado` is manual.

**Revisit:** once bulk recalculation exists (per prestador/operadora) — today it is per individual guia.

### D-041: `ValorApurado` can be overridden manually by the operator in the recurso context

The `PATCH /api/v1/admin/guias/{id}/itens/{itemId}/valor-apurado` endpoint lets the `TenantAdmin` correct an item's `ValorApurado`, overriding the engine's result.

**Rationale:** the engine covers the general UNIMED rules, but atypical cases (one-off agreements, special codings, procedures with no exact match in the table) produce values the operator recognizes as wrong. The manual correction is the documented escape hatch — the recurso PDF shows the corrected value as "VL CORRETO". `ValorApurado = null` clears the override and reverts the item to "not determined". A negative or zero value is rejected with 422.

**Do not use it in bulk** — to recalculate after a catalog change, use `POST /api/v1/admin/guias/{id}/recalcular` (D-040).

**Revisit:** if a per-item audit trail is demanded (a `FoiEditadoManualmente` flag) — not tracked today.

### D-042: The Demonstrativo and reconciliation module was removed

The `ItemDemonstrativo ↔ ItemGuia` matching step adds no value when entry is manual (D-003). `ValorLiquidado` and `MotivoGlosa` are written directly on `ItemGuia` — via CSV import or inline editing. Do not rebuild it.

**Revisit:** never — a structural MVP decision.

### D-043: `LocalAtendimento` is informational free text on the guia, with a backfill that never overwrites

`Guia` has `LocalAtendimento string` (varchar 200, NOT NULL, default `''`) — free text, **not** an enum and **not** an input to the calculation engine. The determination is driven by `Acomodacao`; `LocalAtendimento` exists only for display (list, detail, and per-guia in the recurso and the PDF).

**Backfill without overwriting:** the CSV import (`ImportacaoGuiaCsvService`, `LOCAL ATENDIMENTO` column) only fills the field while the guia's is still empty. A guia that already has a place filled in is **never** overwritten by a re-import — the value the operator edited manually wins over the CSV.

**The recurso has no field of its own:** `Recurso` does not store a place of service; the detail view and the PDF show the place **of each included guia**. The "Local" segment only appears when the value is non-empty.

**Revisit:** if the place of service starts influencing a calculation rule (today it is purely informational), or if UNIMED requires an aggregate place per recurso.

### D-044: `DeflatorPrestador` removed — `valor_base` is the full table value

The `DeflatorPrestador` entity (a percentage negotiated per prestador/operadora/position, a multiplier over the table value) was **always 100%** in practice: all 10 ground-truth E2E scenarios used `100m`, and the only values ≠100 lived in pure-math tests. Since `valor_base = TabelaProcedimento.Valor × 1.0 = TabelaProcedimento.Valor`, the entity was pure data-entry friction with no effect on the determined values. **Removed entirely** — the entity, the table (`DropTable("DeflatoresPrestador")`), the DTOs, the CRUD endpoints, the `SemDeflator` status, and the associated UI.

**Amendment to D-038:** the deflator is no longer a prerequisite for creating or importing a guia. `SemDeflator` no longer exists; the deflator pre-validation in `ImportacaoGuiaCsvService` was removed. Rejections on `SemTabela` and `Indeterminado` (and the engine's pre-flight) **remain** unchanged.

**Do not confuse this** with the assistant-position discounts (1st asst ×0.6 · 2nd ×0.4 · 3rd ×0.3): those live in `PosicaoExecutorModifier` and **remain** in the engine, untouched.

**Revisit:** if UNIMED starts negotiating per-prestador deflators ≠ 100% — reintroduce it as a multiplier over `valor_base`.

### D-045: Adding an item to a guia is append-only and determines only the new item

The operator can add an item to an existing guia — including one already `EmRecurso` — from the recurso's guias screen (`recurso-guias`), through the granular `POST /api/v1/admin/guias/{id}/itens` endpoint (`GuiaService.AdicionarItemAsync`). The operation is **append-only**: it creates the item, determines **only that item**, and **never** touches pre-existing items or their `ValorLiquidado`/`MotivoGlosa`/manually corrected `ValorApurado` (D-041).

**Why determining a single item is safe:** the engine (`UnimedRuleSet.ApurarItemAsync`) calculates each item using **only that item's own attributes + the operadora** — there is no cross-item context. So determining the new item in isolation produces the same result as determining the whole guia, with no side effects on the others.

**Methods forbidden inside `AdicionarItemAsync`** — both are destructive for a guia that already carries recurso data:

- `AtualizarAsync` runs `ExecuteDeleteAsync` on every `ItensGuia` and recreates them from scratch → it loses `ValorLiquidado`/`MotivoGlosa`.
- `RecalcularAsync` calls `SetValorApurado(null)` on every item → it erases the manual `ValorApurado` corrections (D-041).

`AdicionarItemAsync` instead adds the item, determines it, and **appends** its `PassoCalculo` entries to the existing `Calculo` (creating it if there is none yet), continuing the `Sequencia` numbering.

**Creation semantics inherited from D-038:** a non-priceable item on a non-package guia (`SemTabela`/`Indeterminado`) is rejected with a `ValidationError`; a **package** guia (`EhPacote = true`) requires a manual `ValorApurado` and does not invoke the engine. That is why `EhPacote` is exposed in `GuiaNoRecursoDto`, so the frontend can show the manual-value field in the modal.

**Revisit:** if some day a UNIMED rule starts depending on cross-item context (none exists today) — adding an item would then require re-determining the whole guia and this decision would fall.

### D-046: The recurso number is manual (digits), pre-filled with the month before issuance (2026-06-09)

`Recurso.Numero` is no longer generated automatically from the issue date (`DataEmissao.ToString("yyyyMM")`, the original F4.1 behavior); it is now **entered by the operator**. Rules:

- A **digits-only text** field, `varchar(20)` (previously `varchar(6)` — migration `AumentaRecursoNumeroParaVinteCaracteres`). It is a **string, not an integer**, because leading zeros are significant and must be preserved (e.g. `00042`).
- **Required**, validated on the server in `RecursoService.CriarAsync`/`AtualizarAsync` → `ValidationError` → HTTP 422, following the same validation pattern as `CatalogService`. The `Recurso` entity merely persists the value (trimmed); **there is no number derivation in the backend any more**.
- **Pre-filled** in `RecursoFormComponent` with the `YYYYMM` of the **month before** the issue date (e.g. issued `2026-01-15` → `202512`), following the date until the operator edits the field manually. It is only a UX suggestion — the "previous month" rule lives in the frontend only, not in the backend.

**Why the previous month:** the recurso is assembled in the current month over periods from the previous closed month; the number reflects the period being disputed, not the issue date.

**Why validate on the server and not only in the form:** `Numero` composes the PDF filename (`RECURSO_{Numero}_{Operadora}.pdf`) sent to the operadora. An empty number — or one invented by a backend default — would be the opposite of "manual and required". That is why the `yyyyMM` derivation was removed from the entity rather than kept as a fallback.

**Frontend — the `[value]` + signal trap:** the input filters non-digits in the handler; when the user types a letter after valid digits, the sanitized value equals the signal's value and `signal.set()` is a no-op → Angular does not repaint the DOM and the invalid character stays visible. The handler rewrites `input.value` explicitly to force the repaint (a cousin of the `[value]` on `<select>` rule in CLAUDE.md).

### D-047: `IFileStorage` is the third sanctioned speculative interface

CLAUDE.md's general rule is "no speculative interfaces". `IFileStorage` is the third declared exception, alongside `IPricingRuleSet` and `IGatewayPagamento`. Rationale: swapping local disk for S3/Supabase is a concrete future need (multi-cloud, scalable SaaS), not a hypothetical one. The cost of abstracting **now** is minimal; the cost of refactoring later (with production data and several callers depending on the concrete implementation) is high.

The initial implementation (`LocalFileStorage`) uses local disk for development and Docker Compose. In production it is enough to swap the DI registration (`AddSingleton<IFileStorage, S3FileStorage>()`) without touching any domain service.

**Constraints:** the domain stores only an **opaque key** (`LogoKey`) — never the bytes. The `content-type` is derived from the key's extension. Path traversal is rejected in the concrete implementation (not in the contract), since it is an infrastructure detail.

### D-048: `IncluidoNoRecurso` — non-destructive exclusion of recurso items

The operator can remove an item from a guia in the recurso without destroying it. The `ItemGuia.IncluidoNoRecurso bool` flag (default `true`) controls visibility in the PDF and on screen, leaving the item intact everywhere else in the system (billing, calculation, physician portal). The operation is reversible through `PATCH /api/v1/admin/recursos/{id}/guias/{guiaId}/itens/{itemId}/inclusao` with `{ "incluido": bool }`.

**Invariant:** excluding the last included item of a guia in the recurso raises `InvalidOperationException` (→ 409) — a guia in the recurso must have at least one item visible in the PDF.

**Automatic reset:** when the guia is removed from the recurso (`RemoverGuiaAsync`), `ItemGuia.RemoverDoRecurso()` resets `IncluidoNoRecurso = true` on every item of that guia, with no side effects on other guias.

**Why not delete the item:** the item may have `ValorLiquidado`/`MotivoGlosa` filled in by the CSV import and may appear in the physician portal. Destroying it would lose auditable data. The flag preserves traceability while allowing fine control over the recurso's content.

### D-049: `CodigosNaoRecorriveis` + mixed guia — bulk recurso behavior

The tenant keeps `CodigosNaoRecorriveis List<string>` (`text[]` in Postgres) — a list of TUSS codes the customer does not want to see in automatic recursos (e.g. consultations). Two derived flags on `GuiaDto`:

- `NaoRecorrivel = true` — **every** item of the guia has an NR code. The bulk action skips the guia; the individual `AdicionarGuiaAsync` still works (escape hatch).
- `MistaComNaoRecorriveis = true` — **some** (not all) items are NR. The bulk action includes the guia but calls `ExcluirDoRecurso()` on the NR items automatically. The "at least one included item" invariant is guaranteed by the very definition of a mixed guia.

The two flags are mutually exclusive. The distinction arrived in two steps: NREC created `NaoRecorrivel` for "any NR item"; GMIX refined it to "all items NR" and added `MistaComNaoRecorriveis` — the GMIX version is the current state.

**Why the granularity is per guia and not per item:** in practice, consultations are always standalone guias (no guia mixes a consultation with surgery in the customer's real data). The mixed-guia case emerged as an exception discovered after NREC shipped, not as a planned case.

**Revisit:** if a tenant configures codes that occur mixed with disputable procedures across many guias, the automatic exclusion of NR items by the bulk action could surprise them. The screen already shows the "Contém não recorrível" badge as a visual cue.

### D-050: The multiple-procedure cascade is unified by descending value and fixed in the engine

The progression rule for multiple procedures is no longer an input (the statement's `% VIA` field or a per-operadora configuration); it is now **computed automatically by the engine** (`UnimedRuleSet`) on every determination.

**Fixed cascade:** 100% / 50% / 40% / 30% / 20% / 10% / 10% (8th procedure onward → 10%). A single constant in the engine (`_cascata` in `UnimedRuleSet`). Not configurable per operadora.

**Grouping:** by `(GuiaId, PosicaoExecutor)`. Each executor position is an independent ranking group — a surgeon competes only with surgeons, each assistant with their own, the anesthesiologist among their own anesthetic acts.

**Ordering within the group:** descending base value (`TabelaProcedimento.Valor` for surgical items; the reference value from `TabelaPorteAnestesico` for the anesthesiologist). Tie-break: `ProcedimentoId` → `ItemGuiaId` (ascending), for reproducibility.

**The access route was abolished as a ranking criterion:** the "same route" × "different route" distinction is gone. The statement's `% VIA` is ignored in the calculation. The configurable `TabelaOrdemOperadora` was removed entirely (entity, table, endpoints, and the `TipoViaOrdem` enum).

**Temporal scope:** it applies to new determinations only. Guias already calculated before this change are not reprocessed automatically.

**Rationale:** the customer reported that UNIMED adopted the unified cascade regardless of route. The per-operadora configuration was never used in practice; keeping `% VIA` as an input caused confusion (that statement field carries the semantics of a payment made, not of a calculation rule). Fixing the cascade in the engine removes configuration friction and guarantees that every determination follows the same progression.

**Revisit:** if a Unimed Singular negotiates a progression different from the standard cascade — reintroduce per-operadora configuration.

### D-023: CLAUDE.md at three levels

- Root: general monorepo rules
- Per app: specific rules (Angular, .NET, PWA)
- Per bounded context (backend): domain-specific rules

The Project Knowledge on Claude.ai holds only the distilled documents (`PROJECT.md`, `ARCHITECTURE.md`, `DOMAIN.md`, `DECISIONS.md`, `NEXT_STEPS.md`).
